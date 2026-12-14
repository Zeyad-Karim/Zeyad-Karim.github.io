---
published: false
layout: post
title: "Kioptrix Level 1: Two Paths to Root via Apache and Samba"
date: 2025-09-22
platform: "VulnHub"
difficulty: "Easy"
category: "VulnHub"
featured: false
description: "A dual-path compromise of an intentionally vulnerable Red Hat VM through legacy mod_ssl and Samba services."
reading_time: "4 min"
tags: [linux, apache, mod-ssl, samba, privilege-escalation]
techniques: [service enumeration, version correlation, privilege verification, failure diagnosis]
tools: [Nmap, SearchSploit, Metasploit, arp-scan]
disclaimer: "These observations come from an authorized training environment."
toc_items:
  - {id: "scope-and-discovery", label: "Scope and discovery"}
  - {id: "apache-path", label: "Apache / OpenFuck"}
  - {id: "samba-path", label: "Samba trans2open"}
  - {id: "takeaways", label: "Takeaways"}
---

I followed two routes to root on Kioptrix Level 1. The HTTPS route first gave me a shell as Apache’s service account and stopped at a failed dependency download. The Samba route opened its own shell, where my first identity check returned `root`.

## Scope and discovery {#scope-and-discovery}

I started with ARP Scan on the private VM network to see which hosts answered on `eth0`. It received four replies even though it could not open the local files it uses to look up MAC vendors.

<figure class="evidence" id="figure-arp-scan">
  <img src="{{ '/assets/writeups/kioptrix-level-1/arp-scan.png' | relative_url }}" alt="ARP Scan output shows four replies on eth0 and two vendor lookup warnings." width="1374" height="436" loading="lazy">
  <figcaption>ARP Scan received four replies, including one from 10.0.2.5. <a href="{{ '/assets/writeups/kioptrix-level-1/arp-scan.png' | relative_url }}">Open full-size ARP Scan PNG</a></figcaption>
</figure>

I checked the `10.0.2.0/24` subnet again with Netdiscover. It returned the same four addresses. I recognized the first three from my VM setup and selected `10.0.2.5`, the remaining address, for the service scan.

<figure class="evidence" id="figure-netdiscover">
  <img src="{{ '/assets/writeups/kioptrix-level-1/netdiscover.png' | relative_url }}" alt="Netdiscover’s Unique Hosts view lists the same four responders, including 10.0.2.5." width="1181" height="316" loading="lazy">
  <figcaption>Netdiscover confirmed the same four addresses on the lab subnet. <a href="{{ '/assets/writeups/kioptrix-level-1/netdiscover.png' | relative_url }}">Open full-size Netdiscover PNG</a></figcaption>
</figure>

Nmap found six open TCP ports on `10.0.2.5`. I used the banners and protocol details to decide what to look at next.

<figure class="evidence" id="figure-service-inventory">
  <img src="{{ '/assets/writeups/kioptrix-level-1/service-inventory.png' | relative_url }}" alt="Nmap report for 10.0.2.5 shows six open TCP ports, service banners, and an OS fingerprint." width="1069" height="962" loading="lazy">
  <figcaption>Nmap recorded six open TCP ports, an Apache banner, and a separate Linux kernel estimate. <a href="{{ '/assets/writeups/kioptrix-level-1/service-inventory.png' | relative_url }}">Open full-size Nmap inventory PNG</a></figcaption>
</figure>

| Port and service | Evidence from the run |
| --- | --- |
| 22 SSH | OpenSSH 2.9p2, protocol 1.99. The scanner also reported SSHv1 support. |
| 80 HTTP and 443 HTTPS | Apache httpd 1.3.20 on Red Hat Linux. The banner also reported the mod_ssl 2.8.4 module and the OpenSSL 0.9.6b library. |
| 111 RPC | rpcbind version 2. |
| 139 NetBIOS/SMB | Samba smbd in workgroup `MYGROUP`. |
| 32768 RPC status | RPC status service, version 1. |

Nmap separately estimated a Linux 2.4.x kernel, with a fingerprint range of 2.4.9–2.4.18. The exact kernel release was unverified. The `1.3.20` in the web banner was the Apache httpd release.

I looked up the SSH version first. The route I considered required authentication, and I had no working SSH credential. I set that branch aside and moved on to the web service. RPC stayed at the inventory stage.

## Apache / OpenFuck {#apache-path}

I used SearchSploit to look up the Apache web banner. The search returned several possibilities, so I focused on the entries for mod_ssl because the HTTPS banner showed that module in use and the scan reported SSLv2 support. The catalog gave me a candidate to test. The version match alone did not establish that it would work.

<figure class="evidence" id="figure-apache-search">
  <img src="{{ '/assets/writeups/kioptrix-level-1/apache-search.png' | relative_url }}" alt="SearchSploit results for the Apache banner include several entries for the legacy mod_ssl stack." width="2536" height="736" loading="lazy">
  <figcaption>The SearchSploit results include mod_ssl entries alongside matches for other Apache-related software. <a href="{{ '/assets/writeups/kioptrix-level-1/apache-search.png' | relative_url }}">Open full-size SearchSploit results PNG</a></figcaption>
</figure>

I built the OpenFuckV2 test locally. Its startup banner confirmed that the executable launched and credited SPABAM and the earlier OpenSSL tooling it built on. The first run negotiated SSL with the lab service and opened a shell. I checked the process identity immediately. `whoami` returned `apache` and `pwd` returned `/tmp`. I had reached the web-service account.

<figure class="evidence" id="figure-apache-identity">
  <img src="{{ '/assets/writeups/kioptrix-level-1/apache-identity.png' | relative_url }}" alt="The first web shell returns apache for whoami and /tmp for pwd." width="227" height="158" loading="lazy">
  <figcaption>The first shell reported apache as its user and /tmp as its working directory. <a href="{{ '/assets/writeups/kioptrix-level-1/apache-identity.png' | relative_url }}">Open full-size Apache identity PNG</a></figcaption>
</figure>

The first run also tried to download a source file for its local privilege-escalation stage. I went back through the error lines to see where it had stopped. The log said it connected to the external server on port 443, then printed `Unable to establish SSL connection.` The compiler subsequently reported that the source file was missing and that it had no input files. The file never arrived on that attempt. The transcript establishes a failed SSL negotiation with that server and leaves the cause of the failure open.

I made the missing dependency available from my Kali VM inside the lab and repeated the test. This time the download returned HTTP 200 and saved the complete file. When I checked the resulting shell, `id` returned UID and GID 0, and `whoami` returned `root`. That later transcript is the evidence for OS root on the Apache route.

## Samba trans2open {#samba-path}

The initial scan identified Samba on port 139 without giving me a precise Samba version. I ran Metasploit’s SMB version probe to narrow that down before choosing a test. The probe could not identify the host more precisely, but it returned the string `Unix (Samba 2.2.1a)`. That gave me a version to investigate.

<figure class="evidence" id="figure-samba-version">
  <img src="{{ '/assets/writeups/kioptrix-level-1/samba-version.png' | relative_url }}" alt="The Metasploit SMB version probe reports Unix and Samba 2.2.1a at 10.0.2.5 on port 139." width="1543" height="585" loading="lazy">
  <figcaption>The SMB probe returned the Samba 2.2.1a version string without identifying the host more precisely. <a href="{{ '/assets/writeups/kioptrix-level-1/samba-version.png' | relative_url }}">Open full-size Samba version probe PNG</a></figcaption>
</figure>

I tested the Samba trans2open issue in a separate run against the SMB service. The tool reported several new command-shell sessions. In the shell I checked, `pwd` showed `/tmp` and `whoami` returned `root`. The identity check establishes that this shell already had OS root. The transcript shows no intervening local elevation, and this route did not depend on the Apache foothold.

## Takeaways {#takeaways}

Both routes reached OS root, but the intermediate identity check changed how I read the Apache result. A working HTTPS shell had given me access as `apache`, and the failed download stopped the separate local step. I confirmed UID 0 only on the later run. The Samba shell reported `root` on its first identity check. For a defensive review, I’d treat the obsolete web/TLS and SMB components as separate exposure points and check what privileges each service can hand to a new process.
