---
published: false
layout: post
title: "Konoha: From LDAP Discovery to an Active Directory WriteOwner Path"
date: 2026-08-28
platform: "Authorized AD Lab"
difficulty: "Hard"
category: "Active Directory"
featured: true
description: "An Active Directory attack path built from LDAP metadata, anime-themed usernames, AS-REP roasting, and delegated password-reset rights."
reading_time: "4 min"
tags: [active-directory, ldap, kerberos, asrep-roasting, bloodhound, evil-winrm]
techniques: [user enumeration, credential recovery, ACL abuse, APK analysis]
tools: [ldapsearch, Kerbrute, Impacket, Evil-WinRM, BloodHound]
disclaimer: "Reconstructed from the original Konoha write-up for a private authorized Active Directory lab. The original source does not establish a hosting platform or challenge author."
featured_order: 3
toc_items:
  - id: "domain-discovery"
    label: "Domain discovery"
  - id: "user-enumeration"
    label: "User enumeration"
  - id: "first-access"
    label: "First access"
  - id: "acl-path"
    label: "ACL path"
  - id: "takeaways"
    label: "Takeaways"
---

Konoha is the private, authorized AD training lab named in the original write-up. I kept the investigation focused on what the domain evidence and the captured sessions established. The ending shows delegated password changes and a possible access-control path. The final privileged flag remains unverified.

## Domain discovery {#domain-discovery}

An anonymous LDAP RootDSE response identified the domain naming context and the domain controller's DNS name, advertised Kerberos and GSSAPI support, and reported domain and forest functional levels. That gave the service inventory an identity context before any domain login.

The lab's HTTP service used an anime theme. I treated its visible character names as a hypothesis about account naming and used multiple name orderings to avoid relying on a single convention.

## User enumeration {#user-enumeration}

Kerbrute confirmed that some theme-derived candidates mapped to real domain users. The follow-up used Impacket's AS-REP checks to identify an account without Kerberos pre-authentication. The returned authentication material enabled an offline match for a weak lab password.

This established two contributing conditions: the directory exposed an account with pre-authentication disabled, and the password associated with its response was weak enough to recover from candidates.

## First access {#first-access}

The recovered account opened a regular remote PowerShell session through WinRM. The report records a user flag, although the initial file search did not immediately locate it. The next move was to inspect what the account could change inside the directory, where delegated capabilities mattered more than files visible to the shell.

## ACL path {#acl-path}

BloodHound exposed delegated identity relationships, including a possible WriteOwner/DACL path. The lab material also included a Naruto-themed Android APK. Static analysis found a hint and embedded MD5 value that matched a candidate credential for a different lab identity. I keep that APK-derived identity distinct from the account obtained through the Kerberos finding.

The original screenshot records an Impacket DACL edit reporting success. Other captures record successive delegated password resets. The relationship analysis provides context for those actions and for the proposed ownership path. Those are different kinds of evidence. The password reset transcripts record actions taken. The relationship graph identifies possible further control under its collection assumptions. The material stops before a final privileged flag or confirmation of full domain control.

<figure class="evidence"><img src="{{ '/assets/writeups/konoha-active-directory/acl-evidence.webp' | relative_url }}" alt="Impacket terminal status reads DACL modified successfully" loading="lazy"><figcaption>The existing article&#x27;s archived terminal capture records a directory ACL edit. The command and credential are outside this crop.</figcaption></figure>

## Takeaways {#takeaways}

Manage Kerberos pre-authentication exceptions explicitly. Audit who can change account credentials or object ownership, review inherited ACLs on sensitive groups and accounts, and track WinRM access separately from delegated directory privileges. Verify a reviewed graph edge through the exact permission and object it describes before claiming a privilege transition.
