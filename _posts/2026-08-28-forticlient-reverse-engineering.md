---
published: false
layout: post
title: "FortiClient Android Lab: Recovering Credential Material from AES-CBC"
date: 2026-08-28
platform: "Android Security Lab"
difficulty: "Medium"
category: "Reverse Engineering"
description: "An authorized reverse-engineering exercise tracing a stored value from the APK's profile data into a hardcoded AES-CBC implementation."
reading_time: "4 min"
tags: [android, reverse-engineering, jadx, aes, aes-cbc, credential-storage]
techniques: [APK inspection, static tracing, cryptographic analysis]
tools: [JADX, MuMu Player, Android shell, Python, ChatGPT]
disclaimer: "These observations come from an authorized training environment."
toc_items:
  - id: "lab-setup"
    label: "Lab setup"
  - id: "stored-material"
    label: "Stored material"
  - id: "crypto-trace"
    label: "Crypto trace"
  - id: "takeaways"
    label: "Takeaways"
---

I wanted to find out whether I could recover a password I entered into the FortiClient Android training sample. I started with the profile setup and the app’s local files, changed one test input, and followed the resulting storage change into the Java code.

## Lab setup {#lab-setup}

I used MuMu Player for the Android lab and opened the APK separately in JADX. I had Kali available over SSH for supporting tools and IDA Pro as an option for native code. The storage path I followed was visible in the decompiled Java.

I began in **Add VPN** to see what kinds of profiles the app supported. The setup screen offered SSL VPN and IPsec VPN. The saved profile I later examined was marked as SSL in its preferences.

<figure class="evidence" id="figure-vpn-profile">
  <img src="{{ '/assets/writeups/forticlient-reverse-engineering/vpn-profile.png' | relative_url }}" alt="FortiClient’s Add VPN screen offers SSL VPN and IPsec VPN, with IPsec selected on screen." width="1916" height="828" loading="lazy">
  <figcaption>The Add VPN screen offers both SSL VPN and IPsec VPN. IPsec is selected in this setup capture. <a href="{{ '/assets/writeups/forticlient-reverse-engineering/vpn-profile.png' | relative_url }}">Open full-size VPN setup PNG</a></figcaption>
</figure>

I selected **Connect** on the saved profile and got a prompt for a username and password. That gave me the input to vary when checking what the app saved. The prompt shows a connection attempt beginning. My notes do not establish a successful VPN connection.

<figure class="evidence" id="figure-vpn-login">
  <img src="{{ '/assets/writeups/forticlient-reverse-engineering/vpn-login-prompt.png' | relative_url }}" alt="FortiClient displays a login dialog with empty username and password fields over the saved profile." width="1916" height="1034" loading="lazy">
  <figcaption>Selecting Connect brought up the saved profile’s username and password prompt. <a href="{{ '/assets/writeups/forticlient-reverse-engineering/vpn-login-prompt.png' | relative_url }}">Open full-size VPN login prompt PNG</a></figcaption>
</figure>

Prior manifest inspection identifies the supplied APK as FortiClient **5.2.5.0103** (version code **502050103**). The screenshots do not establish which build was installed during the original run.

## Stored material {#stored-material}

I started with local storage because I could already read FortiClient’s private app data from the Android shell in my test environment. The directory listing included `shared_prefs`, which gave me a place to look for saved profile settings. That access was part of my lab setup. The notes leave the exact shell privileges and device configuration unverified.

<figure class="evidence" id="figure-app-directory">
  <img src="{{ '/assets/writeups/forticlient-reverse-engineering/app-data-directory.png' | relative_url }}" alt="An Android shell lists the FortiClient private data directory, including shared_prefs." width="1951" height="160" loading="lazy">
  <figcaption>The app’s data directory contains a shared preferences folder alongside its configuration and runtime files. <a href="{{ '/assets/writeups/forticlient-reverse-engineering/app-data-directory.png' | relative_url }}">Open full-size app data listing PNG</a></figcaption>
</figure>

In the shared preferences, I found an XML file for the SSL profile. It showed the test username in readable text alongside a separate field, `ssl.resu`, containing a hexadecimal string. The field looked relevant, but its name and format were too little to tell me what it held.

I changed the test password and read the same profile again. The visible profile details and username stayed the same. The value of `ssl.resu` changed and the new string was shorter.

| What I compared | First capture | After the password change |
| --- | --- | --- |
| Visible SSL profile details and username | Original profile and readable test username | Same visible profile details and username |
| `ssl.resu` | A hexadecimal string | A different, shorter hexadecimal string |

This tied the stored field to the password change. The comparison left open how the app produced the value and whether I could reverse it, so I searched for the field name in JADX.

## Crypto trace {#crypto-trace}

JADX returned eight references across code and resources. The sixth result caught my eye because it passed a transformed string into the preference write. That was the point where I could start tracing what happened to the input before the app saved it.

<figure class="evidence" id="figure-preference-search">
  <img src="{{ '/assets/writeups/forticlient-reverse-engineering/jadx-preference-search.png' | relative_url }}" alt="A JADX text search shows eight matches for the stored SSL preference, with the write operation highlighted." width="1644" height="908" loading="lazy">
  <figcaption>JADX found eight references. The highlighted result is the one that writes the preference. <a href="{{ '/assets/writeups/forticlient-reverse-engineering/jadx-preference-search.png' | relative_url }}">Open full-size JADX search results PNG</a></figcaption>
</figure>

I opened the full method to check the surrounding code. It confirmed that the helper transformed the string, wrote the result into the shared preference, and applied the edit. I then followed the transformation itself.

<figure class="evidence" id="figure-preference-write">
  <img src="{{ '/assets/writeups/forticlient-reverse-engineering/jadx-preference-write.png' | relative_url }}" alt="The complete Java helper transforms its string argument, writes it to SharedPreferences, and applies the edit." width="884" height="120" loading="lazy">
  <figcaption>The full helper shows the transformation happening before the preference write is applied. <a href="{{ '/assets/writeups/forticlient-reverse-engineering/jadx-preference-write.png' | relative_url }}">Open full-size preference write PNG</a></figcaption>
</figure>

The decompiled Java showed that the app used AES in CBC mode and saved the ciphertext as hexadecimal. It also showed that the app bundled a fixed encryption key and a fixed initialization vector. The key management was the issue I could demonstrate here. With access to both the stored value and the app’s bundled material, I could recover the password in this exercise.

I shared the decompiled logic with ChatGPT, which helped draft the Python proof of concept. My notes record that, when I ran it on the first stored value, the output matched the first password I had entered. I had read the username separately from the XML. The second capture documents the storage change only. There is no separate recovery result for the second password in my notes.

## Takeaways {#takeaways}

Changing one input pointed me to the relevant field. Reading the Java explained why it changed, and the script output verified recovery for one test password. That result applies to the tested sample, the SSL profile, and the local access I had in the lab. I did not establish the same behavior for IPsec, other builds, an ordinary sandboxed app, or a remote user.

For a design review, I’d first ask whether the client needs to retain a reusable password. If it does, I’d check whether the storage design protects that password with a device-bound key instead of one bundled with the app.
