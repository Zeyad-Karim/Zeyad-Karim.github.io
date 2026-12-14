---
published: false
layout: post
title: "PortSwigger Web Security Academy: Authentication Logic Failures"
date: 2026-08-28
platform: "PortSwigger Web Security Academy"
difficulty: "Medium"
category: "Web Security"
description: "Four authentication labs demonstrating broken 2FA state, recoverable stay-logged-in cookies, reset poisoning, and password-change brute force."
reading_time: "5 min"
tags: [web, authentication, 2fa, password-reset, brute-force, burp-suite]
techniques: [session-state analysis, password verification, account recovery, response comparison]
tools: [Burp Suite, Intruder, email client]
disclaimer: "These observations come from intentionally vulnerable training labs."
toc_items:
  - id: "broken-2fa"
    label: "Broken 2FA logic"
  - id: "cookie-cracking"
    label: "Cookie cracking"
  - id: "reset-poisoning"
    label: "Reset poisoning"
  - id: "password-change"
    label: "Password-change brute force"
---

I used four [PortSwigger Web Security Academy authentication labs](https://portswigger.net/web-security/authentication) to trace what the server trusted during login, session persistence, account recovery and password changes. In each case I first observed the normal flow to see which state the application should have kept on the server.

## Broken 2FA logic {#broken-2fa}

On my own test account I observed three steps. The application accepted the password, served the verification challenge and sent a code, then processed the submitted code. That middle state should tie the pending identity, session and challenge together.

<figure class="evidence session-flow">
  <ol aria-label="Observed login sequence">
    <li>Password accepted</li>
    <li>2FA pending and code sent</li>
    <li>Code accepted and account page opened</li>
  </ol>
  <figcaption>The lab let client-supplied identity change during the pending state. A secure implementation carries that identity forward from step one on the server.</figcaption>
</figure>

The lab let the verification flow operate on a different test identity from the one that had supplied the password. In the recorded run, incorrect codes kept the verification page open with HTTP 200. The accepted code produced a redirect to the other account's page. That response distinguished successful verification, and the small code space made the missing account binding worse.

**Defensive check.** Tie the code and attempt budget to a short-lived server-side login transaction. Invalidate challenged state after success or expiry and issue an authenticated session only after the same identity passes both factors.

## Offline password cracking {#cookie-cracking}

The comments feature contained stored XSS. In the lab, script execution exposed a readable stay-logged-in cookie, and my test listener recorded it. Decoding the Base64 wrapper revealed an account name and an MD5 digest. I recovered a candidate password by guessing and matching its hash against that digest. MD5 offered a fast offline check for each guess.

The recovered credential worked for the designated lab user, and the lab reported completion after account deletion. This joined two distinct failures. Script could read a session-related value, and that value contained a reusable password verifier.

**Defensive check.** Fix the stored XSS at the output sink. Use opaque, revocable session tokens, set appropriate cookie flags and keep password verifiers server-side under a dedicated password-hashing scheme.

## Password reset poisoning via middleware {#reset-poisoning}

First I requested a reset for my own lab account and followed the email link. I identified the issue request, the token-bearing link and the password update that consumed the token. That baseline isolated where the hostname mattered.

The middleware reused client-influenced host information when generating the absolute URL. In the lab run, the other test user's click reached my listener with the reset token, and the application subsequently accepted a password change. The solved page showed that test user's account.

<figure class="evidence"><img src="{{ '/assets/writeups/portswigger-authentication/reset-outcome.webp' | relative_url }}" alt="Academy password-reset poisoning lab header marked solved" loading="lazy"><figcaption>The lab marked completion after login to the designated account with the changed password.</figcaption></figure>

**Defensive check.** Generate recovery links using a configured origin, and verify how the proxy normalizes forwarded headers. Keep recovery tokens short-lived, single-use and bound to the account. Expire relevant sessions after a successful reset.

## Password brute force via password change {#password-change}

I began by supplying a wrong current password. In the ordinary form submission, this locked my test account. A second comparison used disagreeing new-password fields. That validation branch returned different messages for a wrong current password and a matching one, without first applying the same lockout behavior I observed in the baseline.

The response comparison exposed the matching password candidate for the other lab account. The source records completion, with the response differences visible in the capture. The mismatched new-password fields were part of the comparison, and the evidence shows password verification rather than a successful password update through that branch.

**Defensive check.** Resolve the account from authenticated server state, rate-limit verification consistently, and use uniform responses where disclosing validation order would expose a password oracle. Check that every rejected request leaves both credentials and effective session permissions in their intended state.

## Takeaways {#takeaways}

Treat each authentication transition as a transaction with a server-owned identity. A successful password check, a reset link, and a remembered session each carry different authority. Test the error paths with the same care as successful login.
