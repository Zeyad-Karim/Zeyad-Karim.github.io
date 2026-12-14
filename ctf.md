---
layout: page
title: "CTF & Competition Writing"
description: "Zeyad Karim's competition write-ups on forensics, firmware, Android, web security, and geolocation."
permalink: /ctf/
---

## Undercut {#undercut}

**VuwCTF 2025 · Forensics · Second blood**

Six JPEGs and a plausible image-metadata clue led me through steganography and carving tests. The breakthrough was a compression signature in the GPT partition identifiers.

{% assign undercut_note = site.posts | where: "url", "/writeups/undercut-gpt-partition-metadata/" | first %}
{% if undercut_note %}[Read the portfolio edition]({{ undercut_note.url | relative_url }}) · [Medium original](https://z3y4d-k4r1m.medium.com/vuwctf-2025-undercut-forensics-challenge-second-blood-689a705f0781){% else %}[Read Undercut on Medium](https://z3y4d-k4r1m.medium.com/vuwctf-2025-undercut-forensics-challenge-second-blood-689a705f0781){% endif %}

## Bootloader {#bootloader}

**HeroCTF 2025 · Firmware analysis**

I reversed the ARM U-Boot image and examined firmware in memory. An AES table helped localize a candidate key, and the key was validated when decrypting the challenge ciphertext produced the flag.

[Read Bootloader on Medium](https://z3y4d-k4r1m.medium.com/heroctf-2025-bootloader-misc-challenge-embedded-exploitation-80a48e931403)

## Vault Raider {#vault-raider}

**CyCTF 2025 Qualifications · Android reverse engineering**

JADX exposed how the Java code combined several inputs. Runtime analysis helped bridge the remaining JNI call and validate the resulting challenge output. [Related Android research]({{ '/writeups/allsafe-android/' | relative_url }})

[Read Vault Raider on Medium](https://z3y4d-k4r1m.medium.com/cyctf-2025-qualifications-vault-raider-mobile-challenge-a8a9ae2018d9)

## inSpace {#inspace}

**Helwan Cyber Arena CTF, organized by Cyshield · Web · First blood**

I traced clues from front-end assets into the challenge's API and identified an unsafe trust boundary in a diagnostic feature. The original write-up records the solve as first blood.

[Read inSpace on Medium](https://z3y4d-k4r1m.medium.com/first-blood-in-cyshield-ctf-helwan-university-os-command-injection-flag-only-solve-73ba55b83df1)

## Where’s Legally Distinct Waldo {#wheres-legally-distinct-waldo}

**PatriotCTF 2025 · OSINT**

I documented four campus geolocation solves while competing with **Ast3roids**. The searches combined reverse images, signs and distinctive paths with aerial imagery, sightlines and Street View.

[Read Where’s Legally Distinct Waldo on Medium](https://z3y4d-k4r1m.medium.com/patriotctf-2025-osint-all-four-wheres-legally-distinct-waldo-challenges-8abd62b5b174)
