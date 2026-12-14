---
published: false
layout: post
title: "Undercut: Finding Hidden Data in GPT Partition Metadata"
date: 2026-12-13
permalink: /writeups/undercut-gpt-partition-metadata/
platform: "VuwCTF"
difficulty: "Medium"
category: "DFIR"
description: "My VuwCTF second-blood solve followed six JPEGs and a convincing metadata decoy before finding a compressed stream in GPT partition identifiers."
reading_time: "5 min"
tags: [ctf, dfir, disk-forensics, gpt, bzip2, ascii85]
tools: [The Sleuth Kit, ExifTool, sgdisk, Python, dCode]
techniques: [partition analysis, file carving, metadata inspection, signature recognition]
toc_items:
  - {id: disk-layout, label: "Disk layout"}
  - {id: jpeg-lead, label: "The JPEG lead"}
  - {id: partition-entries, label: "Partition entries"}
  - {id: decode, label: "Validating the stream"}
---

The first partition's unique GUID began with the bytes for `BZh`, the bzip2 signature. The challenge data had been split across six GPT partition identifiers. Finding it gave me second blood on **Undercut**, a forensics challenge by **ssourced** at VuwCTF 2025.

The event ran December 6–7, 2025, in Wellington time. I published the [original account on Medium](https://z3y4d-k4r1m.medium.com/vuwctf-2025-undercut-forensics-challenge-second-blood-689a705f0781) on December 8, 2025. This portfolio edition is dated December 13, 2026. [VuwCTF event listing](https://vuwctf.com/events)

## Disk layout {#disk-layout}

The handout was a 50 MiB disk image presented as a USB drive labeled “LLMs only.” I started with The Sleuth Kit to see what the image contained. The partition listing showed six roughly 5 MiB partitions and a tail region outside them. Each filesystem followed the same pattern: one JPEG, its AppleDouble companion, and an `.fseventsd` directory.

The deliberate repetition gave me a reason to consider image steganography. It also gave me a second hypothesis I would return to later. Six partitions created six copies of several metadata fields, one per entry.

## The JPEG lead {#jpeg-lead}

Before extracting image bitplanes, I searched the full image for readable strings. Most links looked like image-source references. One Flickr URL contained a long encoded segment. After URL and Base64 decoding, it yielded 32 bytes that looked high entropy. That length made a key or digest plausible enough to investigate.

I tested image steganography with and without the suspected passphrase, then inspected low-order bitplanes for structure and file signatures. The extracted streams looked like noise. I also searched and carved the unallocated area and tested the 32-byte value as key material against selected regions. Those tests produced no corroborating artifact. Each result narrowed where I would spend time next while leaving other encodings possible.

I went back to disk metadata. A UTF-16 search turned up nothing useful, the GPT summary showed ordinary partition names, and the first sector looked like a conventional protective MBR. Before dropping the image lead, I used ExifTool to locate the Flickr string. It was in the Document Notes field of the landslide JPEG. That confirmed it belonged to a specific file and had been deliberately placed there. A final passphrase test still produced no useful output, so I moved from metadata inside the files to metadata describing the partitions.

## Partition entries {#partition-entries}

I inspected the first entry in detail with `sgdisk`. The summary had shown each partition's type code. The detailed view included two GUIDs with different jobs.

| Entry field | Job | Observation |
| --- | --- | --- |
| Partition type GUID | Identifies the purpose or type of a partition | The standard Microsoft basic-data type, consistent across the six entries |
| Partition unique GUID | Identifies an individual partition | The first value began with hexadecimal bytes that spell `BZh` |

The type field made the partitions look ordinary. The unique field let the author vary 16 bytes per entry while preserving the normal-looking type and name. A recognizable compression signature at the start of the first unique identifier gave me a specific hypothesis to test across the remaining entries.

<figure class="evidence"><img src="{{ '/assets/writeups/undercut-gpt-partition-metadata/partition-fields.webp' | relative_url }}" alt="Partition information showing the standard type field and unique identifier field separately" loading="lazy"><figcaption>The marked rows separate the standard type GUID from the per-partition identifier. Only the compression signature is visible in the unique field.</figcaption></figure>

## Validating the stream {#decode}

I used the printed unique GUIDs in partition order. Removing the separators and treating the hex pairs as bytes gave 96 bytes across six entries. The resulting sequence decompressed successfully as bzip2 and yielded a printable string. That confirmed I had a coherent stream assembled from the metadata fields.

The final text still looked encoded. I used the dCode cipher identifier to help narrow the possibilities and decoded it as Ascii85. The result matched the challenge flag format and referred back to the GPT pun in the prompt. The compression signature, successful decompression and meaningful decoded result were three distinct confirmations.

The useful pivot came when I could explain where the JPEG clue lived but still had no evidence it led to the answer. At that point the per-entry metadata offered a better hypothesis with a recognizable signature and a way to test all six partitions together.
