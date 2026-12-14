---
layout: post
title: "Allsafe: A Practical Android Application Security Assessment"
date: 2026-08-28
permalink: /writeups/allsafe-android/
platform: "Android Security Lab"
difficulty: "Medium"
category: "Android"
featured: true
featured_order: 1
description: "A hands-on assessment of the intentionally vulnerable Allsafe APK, moving from static analysis and local data exposure to component abuse, WebView attacks, TLS interception, and runtime instrumentation."
reading_time: "13 min"
tags: [android, mobile, jadx, adb, frida, firebase, webview, rootbeer]
techniques: [static analysis, dynamic instrumentation, local storage review, IPC testing, traffic interception]
tools: [JADX, ADB, logcat, Frida, Burp Suite]
disclaimer: "This assessment covers the intentionally vulnerable Allsafe Android application in an authorized training environment."
toc_items:
  - id: "assessment-overview"
    label: "Assessment overview"
  - id: "findings-at-a-glance"
    label: "Findings at a glance"
  - id: "insecure-logging"
    label: "1. Insecure logging"
  - id: "hardcoded-credentials"
    label: "2. Hardcoded credentials"
  - id: "firebase-exposure"
    label: "3. Firebase exposure"
  - id: "shared-preferences"
    label: "4. SharedPreferences"
  - id: "sql-injection"
    label: "5. SQL injection"
  - id: "pin-bypass"
    label: "6. PIN bypass"
  - id: "root-detection"
    label: "7. Root detection"
  - id: "flag-secure"
    label: "8. FLAG_SECURE"
  - id: "broadcast-receiver"
    label: "9. Broadcast receiver"
  - id: "webview"
    label: "10. WebView attacks"
  - id: "certificate-pinning"
    label: "11. Certificate pinning"
  - id: "weak-cryptography"
    label: "12. Runtime crypto"
  - id: "conclusion"
    label: "Conclusion"
---

<div class="info-box"><table><tr><td>Application</td><td><code>infosecadventures.allsafe</code></td></tr><tr><td>Objective</td><td>Assess common Android security failures from discovery through validation</td></tr><tr><td>Approach</td><td>JADX review, ADB, logcat, Frida, and intercepted traffic</td></tr><tr><td>Assessment type</td><td>Hands-on Android penetration testing lab</td></tr></table></div>

## Assessment overview {#assessment-overview}

Allsafe is an intentionally vulnerable Android application built to make insecure design decisions visible. That makes it useful for more than collecting flags: each challenge can be treated like a small mobile assessment, with a hypothesis, a test, an observable result, and a remediation.

Allsafe is a training app by [t0thkr1s](https://vwad.owasp.org/app/allsafe-android/). I worked through the application in roughly the same order I would use during a real review. I began with what the running app exposed without decompilation, moved into JADX and on-device storage, followed trust boundaries across Android components, and finished with Frida-assisted runtime testing. The goal was not just to make the challenge say “Done,” but to understand why the control failed.

**Reading path.** Start with the [exported receiver](#broadcast-receiver) for an Android component boundary, continue to the [WebView](#webview) for separate script and file-access proofs, and finish with [runtime cryptography](#weak-cryptography) for what instrumentation exposed inside the application process.

### Methodology

My workflow combined four perspectives:

1. **Runtime observation:** watch logs, application responses, notifications, and network behavior while exercising a feature.
2. **Static analysis:** search UI strings in JADX, trace them to handlers, inspect resources, and identify client-side decisions.
3. **Platform testing:** use ADB to inspect app-private lab data and examine how an exported component handled input from outside the app.
4. **Dynamic instrumentation:** hook selected Java methods with Frida to test whether client-side controls survive runtime modification.

During the lab, I focused on the techniques I actually used. Where the application suggested an alternative approach, such as brute-forcing the PIN or patching the APK, I identified it separately instead of presenting it as a path I performed.

<div class="callout finding"><span class="callout-label">TL;DR</span><p>The recurring weakness was misplaced trust in the client. Values embedded in the APK were recoverable, local controls were mutable, an exported receiver accepted untrusted input, and a WebView processed content with dangerous capabilities. Server-side authorization, strict component boundaries, safe query construction, and minimal client-side secrets would remove most of the practical risk.</p></div>

## Findings at a glance {#findings-at-a-glance}

| # | Finding | Validated result | Primary fix |
| --- | --- | --- | --- |
| 1 | Insecure logging | A submitted secret appeared in process-scoped logcat output | Never log secrets; strip or sanitize production logs |
| 2 | Hardcoded credentials | Static analysis recovered credentials and a development credential path | Keep authentication secrets server-side and rotate exposed values |
| 3 | Exposed Firebase database | The lab database returned data to an unauthenticated REST request | Enforce Firebase Authentication and least-privilege Security Rules |
| 4 | Insecure SharedPreferences | Credentials were stored as readable strings in `user.xml` | Avoid persisting passwords; protect only necessary tokens |
| 5 | SQL injection | A tautology bypassed the login and returned lab records | Use parameterized queries and server-side authorization |
| 6 | PIN bypass | A Base64 constant in `checkPin` disclosed the four-digit PIN | Do not enforce meaningful authorization with a client-only secret |
| 7 | Root detection bypass | Hooking `RootBeer.isRooted()` changed the security decision | Treat root detection as telemetry, not an authorization boundary |
| 8 | `FLAG_SECURE` bypass | Runtime instrumentation removed screenshot protection | Minimize sensitive display data and layer UI hardening with real access control |
| 9 | Exported receiver | An external broadcast controlled the server, note, and notification text | Make the receiver private or protect and validate every input |
| 10 | WebView XSS and file access | JavaScript executed and a device hosts file loaded | Disable unnecessary JavaScript/file access and allowlist content |
| 11 | Certificate pinning bypass | A public Frida hook allowed the request to appear in the proxy | Use pinning as defense in depth and keep server controls authoritative |
| 12 | Runtime crypto exposure | A Frida hook observed key material and `AES/CBC/PKCS5Padding` metadata | Use Android Keystore and authenticated encryption; avoid client-held secrets |

## 1. Insecure logging {#insecure-logging}

**Evidence.** I started with the running app and filtered logcat to the Allsafe process. After I submitted a test value, the tagged log line included that same value in clear text.

<figure class="evidence"><img src="{{ '/assets/writeups/allsafe-android/log-evidence.webp' | relative_url }}" alt="Allsafe log message showing the secret field with its value redacted" loading="lazy"><figcaption>The process-scoped output confirms that the app wrote submitted data into a diagnostic channel.</figcaption></figure>

Access to logs varies with Android version, device privileges, debugging and collection tools. The observation concerns the tested process and its diagnostic output.

**Impact.** Credentials, tokens, personal information, or one-time values can outlive the UI interaction that produced them and become available to people or systems that were never intended to receive them.

**Remediation.** Remove secrets from log messages entirely, use different logging policies for debug and release builds, and automatically strip verbose calls where possible. Android's guidance on [log information disclosure](https://developer.android.com/privacy-and-security/risks/log-info-disclosure) recommends sanitizing non-debug logs and avoiding sensitive values rather than relying on masking a password after it has already entered the logging path.

## 2. Hardcoded credentials {#hardcoded-credentials}

**Evidence.** The login button returned “Under development!” I searched for the message in JADX and followed it to the handler. I found a credential pair in the SOAP request data and a second pair embedded in a development URL in the packaged string resources. The same handler retrieved that resource while assembling a request.

<figure class="evidence"><img src="{{ '/assets/writeups/allsafe-android/request-builder.webp' | relative_url }}" alt="JADX excerpt showing the request builder reading the development string resource" loading="lazy"><figcaption>The request builder used configuration bundled inside the APK.</figcaption></figure>

Static inspection recovered both pieces of credential material. The assessment did not test whether either pair worked against a live service.

**Impact.** A reusable credential can grant every APK recipient the same authority. If development and production environments share secrets, the compromise can cross environment boundaries.

**Remediation.** Remove reusable authentication credentials from the client, rotate any exposed value, separate environments, and perform privileged authentication on a controlled backend. Device-bound cryptographic keys can be held in Android Keystore when the app genuinely needs a local key, but a global server password should not ship in the APK.

## 3. Exposed Firebase Realtime Database {#firebase-exposure}

**Evidence.** I stayed in the resources and found the Realtime Database configuration in the app's string resources. A request without an authenticated session returned a JSON response containing the challenge data. The configuration helped me locate the service. The response established the unauthenticated read.

The source records a read at the time of the lab. Write access and current deployment rules remain unverified.

**Impact.** Permissive rules can expose an entire database tree and, where writes are also open, allow tampering or destructive changes.

**Remediation.** Require Firebase Authentication where appropriate, authorize reads and writes per user and path, validate the shape of incoming data, and test rules in the Local Emulator Suite before deployment. Firebase's [Security Rules documentation](https://firebase.google.com/docs/database/security) makes the trust model clear: access decisions belong in server-enforced rules, not in hidden client configuration.

## 4. Insecure SharedPreferences {#shared-preferences}

**Evidence.** I entered credentials and used the Store Credentials action. With privileged access on the lab device, I inspected the app-private preference file. The XML held both values in readable strings.

<figure class="evidence"><img src="{{ '/assets/writeups/allsafe-android/preferences-evidence.webp' | relative_url }}" alt="SharedPreferences XML entries for username and password with their values redacted" loading="lazy"><figcaption>The credential fields were present in the app-private file after registration.</figcaption></figure>

The Android sandbox constrains ordinary apps on a stock device. This test assumed enough local privilege to read the sandbox and demonstrated the consequence of persisting reusable secrets there. It does not establish access from a separate unprivileged app.

**Impact.** Recovering a reusable password may compromise more than the local session, especially where users reuse credentials.

**Remediation.** Do not persist a user's password. Store a narrowly scoped, revocable session token only when the product requires it; bind sensitive keys to Android Keystore and apply appropriate user-authentication requirements. `SharedPreferences` is a key-value store, not a password vault. Android now recommends [DataStore instead of SharedPreferences](https://developer.android.com/training/data-storage/shared-preferences) for new settings data, but changing the API alone does not make a retained password safe.

## 5. SQL injection {#sql-injection}

**Evidence.** I tested the login form before decompiling. The comparison showed that the input could change the structure of the SQL predicate instead of being bound as data. The login returned several lab records without valid credentials. The screenshot shows the disclosure. Database writes and reach beyond the challenge remain unverified.

**Impact.** In this challenge the immediate result was an authentication bypass and disclosure of lab records. In a real application, the consequence depends on database permissions and reachable queries, but can include unauthorized reads, writes, or deletion.

**Remediation.** Bind untrusted values as parameters rather than concatenating them into SQL, minimize the database privileges available to the query, and enforce authorization independently of a successful lookup. Android's [SQL injection guidance](https://developer.android.com/privacy-and-security/risks/sql-injection) demonstrates replaceable `?` parameters and separate selection arguments so input cannot become SQL syntax.

## 6. Client-side PIN bypass {#pin-bypass}

**Evidence.** The PIN screen rejected an arbitrary value. I found the failure message in JADX and traced it to a comparison against a Base64-encoded constant. Decoding the constant gave me the four-digit PIN, which the application accepted.

<figure class="evidence"><img src="{{ '/assets/writeups/allsafe-android/pin-evidence.webp' | relative_url }}" alt="Allsafe PIN screen success message reading Access granted" loading="lazy"><figcaption>The static recovery was sufficient to satisfy the app&#x27;s local PIN check.</figcaption></figure>

The challenge also suggested guessing or changing the runtime decision. The observed run used static recovery.

**Impact.** Any user who can obtain the APK can recover or modify a client-only PIN check. Base64 changes representation; it provides no secrecy.

**Remediation.** Do not let a local PIN grant server-side privilege by itself. Verify sensitive actions on the backend against an authenticated session, rate-limit attempts where a server verifies a PIN, and store only non-reversible verifiers when an offline local check is truly required.

## 7. RootBeer detection bypass {#root-detection}

**Evidence.** The challenge blocked progress on the rooted test device. I traced the failure message to RootBeer's Boolean result. The library combined checks for root management apps, binaries, system properties, writable paths, test keys, native indicators and Magisk. Frida let me alter the result in the running lab process. The app then took the success branch for a device it considered unrooted.

<figure class="evidence"><img src="{{ '/assets/writeups/allsafe-android/root-evidence.webp' | relative_url }}" alt="Allsafe reports that root is not detected after runtime instrumentation" loading="lazy"><figcaption>The app changed its decision on the same controlled lab device.</figcaption></figure>

The result concerns the caller's reliance on one local signal.

**Impact.** Root detection can raise the cost of analysis and inform risk decisions, but a tester who controls the process can patch call sites, hook library methods, or alter the environment. Treating the result as proof that the device is trustworthy creates a bypassable authorization gate.

**Remediation.** Keep root signals as one input to a proportionate risk model. Enforce high-value authorization and fraud controls server-side, bind requests to short-lived sessions, and use integrity signals with replay resistance where the threat model justifies them. Obfuscation and multiple checks can add friction, but cannot turn the client into a trusted authority.

## 8. `FLAG_SECURE` bypass {#flag-secure}

**Evidence.** Android's FLAG_SECURE asks the platform to keep a window out of screenshots and non-secure displays. Allsafe framed this as an instrumentation exercise. I used the screenshot-protection project by **@eiliyakeshtkar0** from Frida CodeShare. The hook intercepted calls applying the window flags. The logged interception and the captured challenge screen establish the runtime result in this process.

<figure class="evidence"><img src="{{ '/assets/writeups/allsafe-android/screen-evidence.webp' | relative_url }}" alt="Allsafe protected challenge screen with the secret line masked" loading="lazy"><figcaption>The protected screen became capturable in the instrumented environment.</figcaption></figure>

The challenge explicitly scoped this as practice with a controlled process.

**Impact.** The platform flag is useful privacy hardening against casual screenshots and screen sharing, but it does not protect data from a user who controls a rooted or instrumented process.

**Remediation.** Continue using `FLAG_SECURE` for screens where accidental capture matters; Android documents its intended behavior in [`WindowManager.LayoutParams`](https://developer.android.com/reference/android/view/WindowManager.LayoutParams). Also minimize secrets displayed on-screen, expire sensitive views, and keep authorization independent of display controls.

## 9. Exported broadcast receiver {#broadcast-receiver}

**Evidence.** I examined the manifest and found that the note receiver was exported. Static inspection showed that external input could influence both a network destination and a notification. The captured notification contained the text I supplied through a lab broadcast.

<figure class="evidence"><img src="{{ '/assets/writeups/allsafe-android/receiver-evidence.webp' | relative_url }}" alt="Android notification from Allsafe containing the tester&#x27;s benign text" loading="lazy"><figcaption>The notification confirms that externally supplied input reached a user-visible action.</figcaption></figure>

The code path also used a supplied destination for the note request. The runtime evidence here is the notification. The report does not include a matching network capture, so onward delivery and access to protected network destinations remain unverified.

**Impact.** Depending on the receiver's privileges and reachable network, abuse could create misleading notifications, disclose note content to an attacker-selected host, or trigger unintended application behavior.

**Remediation.** Set `android:exported="false"` when the receiver is internal. If external access is intentional, require a signature-level permission, verify caller expectations where possible, constrain destinations to an allowlist, validate every extra, and use HTTPS. Android's [insecure broadcast receiver guidance](https://developer.android.com/privacy-and-security/risks/insecure-broadcast-receiver) recommends making internal receivers private and adding access control to deliberately exported ones.

## 10. WebView XSS and local file access {#webview}

I treated the two objectives separately so I could identify which capability each observation exercised.

### JavaScript execution

**Evidence.** The WebView processed untrusted input as active content and displayed my JavaScript alert. That establishes script execution in this challenge view. The assessment did not exercise native bridges or access another origin.

<figure class="evidence"><img src="{{ '/assets/writeups/allsafe-android/webview-alert.webp' | relative_url }}" alt="JavaScript alert dialog displayed inside the Allsafe WebView" loading="lazy"><figcaption>The alert is the direct evidence of script evaluation. The input area is outside this crop.</figcaption></figure>

### Local file access

**Evidence.** In a separate test, the view accepted a local file URL and displayed the device's hosts file. The result demonstrates local loading for that readable file. Other files, origins and configurations were outside the test.

<figure class="evidence"><img src="{{ '/assets/writeups/allsafe-android/webview-file.webp' | relative_url }}" alt="Allsafe WebView output showing localhost entries from a local file" loading="lazy"><figcaption>The output shows the local file was rendered. The input area is outside this crop.</figcaption></figure>

**Impact.** Script execution can alter rendered content, steal data available to the page, or interact with exposed native bridges. Broad file access can disclose files readable by the app. The actual reach depends on WebView settings, Android version, content origin, and any JavaScript interfaces.

**Remediation.** Do not place untrusted strings into `loadData`/`loadDataWithBaseURL` as executable HTML. Disable JavaScript unless the feature requires it, reject non-allowlisted schemes and origins, set file/content access to false when unused, and prefer `WebViewAssetLoader` for packaged content. Android's [unsafe WebView file inclusion guidance](https://developer.android.com/privacy-and-security/risks/webview-unsafe-file-inclusion) specifically recommends disabling file access APIs and preventing untrusted JavaScript execution.

## 11. Certificate pinning bypass {#certificate-pinning}

**Evidence.** I used the Universal Android SSL Pinning Bypass project by **@pcipolloni** from Frida CodeShare to instrument the lab process. The subsequent challenge request became visible in the proxy. The capture records one HTTPS request in my controlled setup. It does not identify every pinning call site or establish the behavior of other clients.

Pinning can raise the cost of interception and help mitigate a mistakenly trusted or compromised CA. OWASP describes its deployment and maintenance considerations in its [Android pinning guidance](https://mas.owasp.org/MASTG/knowledge/android/MASVS-NETWORK/MASTG-KNOW-0015/).

**Impact.** On a controlled device, bypassing pin validation lets a tester observe and potentially modify requests that the app expected to protect from interception. The server must still reject unauthorized or tampered operations on their own merits.

**Remediation.** Maintain normal TLS validation correctly, use Android Network Security Configuration or a well-maintained library when pinning fits the threat model, plan safe pin rotation, and keep authentication, authorization, integrity validation, and replay defenses on the server. Never send a secret merely because the client uses pinning.

## 12. Weak cryptography and runtime instrumentation {#weak-cryptography}

**Evidence.** I used Intercept Android APK Crypto Operations by **@fadeevab** from Frida CodeShare to observe Java cryptography calls. The output included raw key material and identified the transformation as AES/CBC/PKCS5Padding.

<figure class="evidence"><img src="{{ '/assets/writeups/allsafe-android/cipher-evidence.webp' | relative_url }}" alt="Frida output showing the cipher transformation with the key omitted" loading="lazy"><figcaption>The runtime trace identified the transformation selected in the tested process.</figcaption></figure>

The capture shows exposure at the cryptographic API boundary. It leaves key reuse across installations, IV generation and any separate authentication mechanism unresolved. CBC requires a separate integrity design when callers need to detect modification.

For a smaller example of checking decompiled logic against a running app, see [Frida 0x1]({{ '/writeups/frida-android/' | relative_url }}). [Vault Raider]({{ '/ctf/#vault-raider' | relative_url }}) adds a Java/native example.

**Impact.** An analyst controlling the application process can inspect parameters and data around cryptographic API calls. If the same raw key is embedded across installations, recovering it from one client may compromise every ciphertext protected by that key.

**Remediation.** Generate per-installation keys with a cryptographically secure generator, keep non-exportable key material in [Android Keystore](https://developer.android.com/privacy-and-security/keystore), prefer authenticated encryption, use unique nonces/IVs as required by the selected mode, and keep server-wide secrets off the client. Android's [cryptography guidance](https://developer.android.com/privacy-and-security/cryptography) provides current algorithm and key-storage recommendations.

## Conclusion {#conclusion}

Across Allsafe, credentials, local storage and runtime checks repeatedly placed sensitive decisions inside the client process.

My evidence ranged from a resource or preference artifact to observable runtime behavior. I used the difference to keep the conclusions scoped, especially for Firebase writes, receiver network delivery, and cryptographic key reuse.

The defensive lesson is equally consistent:

- Keep authoritative authentication and authorization on systems the attacker does not control.
- Store less sensitive data, for less time, and never persist reusable passwords without a compelling design requirement.
- Treat Android components and WebViews as trust boundaries with explicit allowlists and least privilege.
- Use platform cryptography and key storage correctly, while assuming the client process can still be inspected.
- Use root detection, pinning, obfuscation, and screenshot restrictions as layered hardening backed by server-side security.

### Future testing {#future-testing}

If I extend this assessment, I would enumerate the remaining exported components, trace the WebView configuration and SQL construction more deeply, test Firebase read and write rules without altering real data, and compare additional static findings with their runtime behavior. I would also identify the precise pinning and cryptographic call sites before applying generic hooks so each bypass targets the application's actual implementation.
