---
published: false
layout: post
title: "PortSwigger Web Security Academy: File Upload Validation"
date: 2026-08-28
platform: "PortSwigger Web Security Academy"
difficulty: "Medium"
category: "Web Security"
description: "Three upload labs comparing what the application accepts, where it stores uploads, and how the server decides whether to execute them."
reading_time: "4 min"
tags: [web, file-upload, path-traversal, php, apache, burp-suite]
techniques: [upload validation, path normalization, storage isolation, server execution policy]
tools: [Burp Suite, PHP, Netcat]
disclaimer: "These observations come from intentionally vulnerable training labs."
toc_items:
  - id: "path-traversal"
    label: "Path traversal upload"
  - id: "extension-blacklist"
    label: "Extension blacklist"
  - id: "null-byte"
    label: "Obfuscated extension"
  - id: "takeaways"
    label: "Takeaways"
---

I compared three [PortSwigger Web Security Academy file-upload labs](https://portswigger.net/web-security/file-upload). In each, I followed the same question from the avatar form to the server: what does the application accept, where does it store it, and what does the web server do when serving it?

## Path traversal upload {#path-traversal}

The first lab accepted a PHP upload through the avatar form. Fetching it from the avatar directory returned the script source as text. That gave me a baseline: the validator accepted the bytes but the server did not execute them from that location.

<figure class="evidence"><img src="{{ '/assets/writeups/portswigger-file-upload/avatar-form.webp' | relative_url }}" alt="Avatar upload control in the PortSwigger lab account form" loading="lazy"><figcaption>The profile-image feature provided the entry point for all three comparisons.</figcaption></figure>

The next test showed that the supplied name could influence the storage destination. When the same content reached a parent directory, the server handled it as PHP and returned the lab secret. The contrast in HTTP responses supports a difference in script handling between the two locations. The evidence establishes neither the Unix mode bits nor the exact underlying server directive.

**Defensive check.** Generate storage names on the server, enforce directory containment after normalization and serve uploaded media from a location with no script handlers.

## Extension blacklist {#extension-blacklist}

In the second lab the ordinary PHP upload was rejected. The response identified Apache 2.4.41 on Ubuntu, and the lab accepted a per-directory configuration file. That new configuration associated a different suffix with PHP processing. The later upload was accepted under that suffix and the subsequent request returned the challenge secret.

The contrast separated the upload validator's view of the filename from the server's mapping of that filename to a handler. The PDF records the configuration file being accepted and its effect on handling. It does not establish that an existing configuration file was overwritten.

**Defensive check.** Treat writable directories as data-only, disable per-directory overrides there, and prevent uploads from taking configuration filenames. [Apache's per-directory configuration guide](https://httpd.apache.org/docs/current/howto/htaccess.html)

## Obfuscated extension {#null-byte}

The third lab rejected the normal script name and reported that only JPG and PNG files were allowed. A null-byte sequence exposed a mismatch between the name validated by the application and the effective name used for storage. The server stored the file with a script extension and the response from serving it contained the challenge secret.

This case isolates inconsistent interpretation across layers. The source shows the effective filename and the execution result. It leaves the specific component responsible for truncation unresolved.

**Defensive check.** Reject malformed names and control characters, validate decoded image content, generate a fresh server-side name, and verify the stored object is always served as passive media.

## Takeaways {#takeaways}

| Case | Validation | Storage | Serving behavior |
| --- | --- | --- | --- |
| Path traversal | Script accepted | Destination escaped avatar directory | Returned as text at baseline, executed from parent |
| Extension blacklist | Ordinary script suffix blocked | Configuration and alternate suffix accepted | User-supplied configuration changed the handler |
| Obfuscated extension | Image suffix enforced on the submitted name | Effective name retained a script extension | Server executed the stored file |

A regression check should verify all three boundaries separately. File acceptance, safe storage and passive delivery are distinct outcomes.
