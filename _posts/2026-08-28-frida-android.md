---
published: false
layout: post
title: "Frida 0x1: Finding the Input That Unlocks the Flag"
date: 2026-08-28
platform: "Android Security Lab"
difficulty: "Easy"
category: "Reverse Engineering"
description: "Static analysis found the input relationship and a Caesar-encoded flag; Frida then provided an alternate runtime path."
reading_time: "3 min"
tags: [android, frida, jadx, reverse-engineering, caesar-cipher]
techniques: [control-flow tracing, string decoding, method hooking]
tools: [JADX, Frida, MuMu Player]
disclaimer: "These observations come from an authorized training environment."
toc_items:
  - id: "static-triage"
    label: "Static triage"
  - id: "caesar-decoding"
    label: "Caesar decoding"
  - id: "dynamic-path"
    label: "Dynamic hook"
  - id: "takeaways"
    label: "Takeaways"
---

I opened Frida 0x1 in MuMu Player, entered an arbitrary number, and tapped **Submit**. The app answered with “Try again.” That exact phrase gave me something to look for in the code of this training challenge by DERE-ad2001. [Frida Labs](https://github.com/DERE-ad2001/Frida-Labs)

<figure class="evidence" id="figure-initial-challenge">
  <img src="{{ '/assets/writeups/frida-android/initial-challenge.png' | relative_url }}" alt="Frida 0x1 shows a masked number entry, a Submit button, and a Try again toast." width="694" height="1237" loading="lazy">
  <figcaption>My first submission left the number prompt in place and showed “Try again.” <a href="{{ '/assets/writeups/frida-android/initial-challenge.png' | relative_url }}">Open full-size initial challenge PNG</a></figcaption>
</figure>

## Static triage {#static-triage}

I searched JADX for “Try again” and found it in the method that checks the submission. The app took a generated number, doubled it, added four, and compared that result with my input. If the values differed, it showed the failure toast. If they matched, it showed a success toast and ran through a separate loop to transform an embedded string for display.

<figure class="evidence" id="figure-static-check">
  <img src="{{ '/assets/writeups/frida-android/jadx-input-check.png' | relative_url }}" alt="JADX shows both branches of the input check, plus the loop over an embedded string in the success branch." width="1293" height="539" loading="lazy">
  <figcaption>The decompiled method shows where the number is checked and where the success branch transforms the embedded string. <a href="{{ '/assets/writeups/frida-android/jadx-input-check.png' | relative_url }}">Open full-size JADX input check PNG</a></figcaption>
</figure>

The comparison explained which branch the app would take. The loop explained where the displayed text came from. Because its input was already in the APK, I could work out the text from the code before trying the runtime path.

## Caesar decoding {#caesar-decoding}

Once I understood the input check, I looked at what the success branch did to the embedded text. This is the decompiled character loop excerpt I copied into my original note. In that view, the lowercase wraparound block appears empty.

```java
if (cCharAt >= 'a' && cCharAt <= 'z') {
    cCharAt = (char) (cCharAt - 21);
    if (cCharAt < 'a') {
    }
} else if (cCharAt >= 'A' && cCharAt <= 'Z' && (cCharAt = (char) (cCharAt - 21)) < 'A') {
    cCharAt = (char) (cCharAt + 26);
}
```

My earlier inspection of the APK in JADX’s fallback view confirmed the missing detail. Both letter branches subtract 21 and add 26 when the result falls below the start of their case range. That is a Caesar shift five places forward with wraparound. Uppercase stays uppercase, lowercase stays lowercase, and digits and punctuation pass through unchanged.

The lowercase `s` is where my original note went wrong. Its character code is 115. Subtracting 21 gives 94, which is below lowercase `a` at 97. Adding 26 gives 120, the code for lowercase `x`. The digits stay put, so `0s1` becomes `0x1`. Both original success screens show that exact ending in `FRIDA{BABY_HOOK_0x1}`.

## Dynamic hook {#dynamic-path}

I used Frida 17.3.0 with the Android x86-64 server in my MuMu Player lab to test the number check in two ways.

### Test 1 · Changing the generated value

I wanted to know whether changing the generated value would change which input the app accepted, as the static check predicted. I made the app use a fixed value and submitted the number that corresponded to it. The first success screen shows the decoded flag and the “Yey you guessed it right” toast. That confirmed that the app took its normal success branch with the changed value.

<figure class="evidence" id="figure-controlled-runtime">
  <img src="{{ '/assets/writeups/frida-android/runtime-controlled-success.png' | relative_url }}" alt="Frida 0x1 shows the decoded flag and a success toast after the first runtime test." width="692" height="1096" loading="lazy">
  <figcaption>In the first runtime test, the app accepted the submission and displayed the decoded flag. <a href="{{ '/assets/writeups/frida-android/runtime-controlled-success.png' | relative_url }}">Open full-size first runtime result PNG</a></figcaption>
</figure>

### Test 2 · Observing the generated value

I wanted to know whether observing the app’s own generated value would be enough to predict what it would accept. I left that value intact, observed it at runtime, and used the relationship I found in JADX to predict the accepted input for that run. My terminal recorded the prediction. I then submitted it and checked the app itself. The second success screen shows the toast and the same decoded flag, confirming that the prediction held for that run.

<figure class="evidence" id="figure-observed-runtime">
  <img src="{{ '/assets/writeups/frida-android/runtime-observed-success.png' | relative_url }}" alt="Frida 0x1 shows the same decoded flag and a success toast after the second runtime test." width="649" height="892" loading="lazy">
  <figcaption>The second runtime test reached the same success screen using the generated value observed for that run. <a href="{{ '/assets/writeups/frida-android/runtime-observed-success.png' | relative_url }}">Open full-size second runtime result PNG</a></figcaption>
</figure>

## Takeaways {#takeaways}

Reading the APK explained the number check and how the embedded text became the flag. Watching the app run confirmed that its success branch displayed that same text both when I controlled the generated value and when I observed the value it produced. Those conclusions apply to the Frida 0x1 training APK I examined.
