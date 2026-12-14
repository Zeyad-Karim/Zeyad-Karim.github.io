---
published: false
layout: post
title: "Metasploitable 1: Mapping a Deliberately Broken Attack Surface"
date: 2025-09-23
platform: "VulnHub"
difficulty: "Easy"
category: "VulnHub"
featured: false
description: "A service-by-service investigation across FTP, SSH, Telnet, TikiWiki, Samba, databases, and Tomcat, with privilege verified where the record supports it."
reading_time: "6 min"
tags: [linux, ftp, ssh, telnet, smtp, http, samba, mysql, postgresql, tomcat]
techniques: [service enumeration, credential reuse, upload assessment, privilege verification]
tools: [Nmap, Hydra, Gobuster, Metasploit, Netcat]
disclaimer: "These observations come from an authorized training environment."
toc_items:
  - {id: "surface", label: "The attack surface"}
  - {id: "credential-paths", label: "Credentials and remote access"}
  - {id: "web-path", label: "Web application path"}
  - {id: "service-paths", label: "SMB and database paths"}
  - {id: "takeaways", label: "Takeaways"}
---

I started on the local lab network to find the VM before testing any of its services. ARP Scan got four replies on `eth0`. It could still collect addresses even though it could not read the local files it uses to look up MAC vendors.

<figure class="evidence" id="figure-arp-scan">
  <img src="{{ '/assets/writeups/metasploitable-1/arp-scan-discovery.png' | relative_url }}" alt="ARP Scan reports four replies and two vendor lookup warnings." width="1372" height="404" loading="lazy">
  <figcaption>ARP Scan recorded four responders, including 10.0.2.8. <a href="{{ '/assets/writeups/metasploitable-1/arp-scan-discovery.png' | relative_url }}">Open full-size arp scan discovery PNG</a></figcaption>
</figure>

I cross-checked the `10.0.2.0/24` subnet with Netdiscover. I recognized the first three addresses from my VM setup. With the same four hosts appearing in both tools, I took the remaining address, `10.0.2.8`, into Nmap.

<figure class="evidence" id="figure-discovery">
  <img src="{{ '/assets/writeups/metasploitable-1/host-discovery.png' | relative_url }}" alt="Netdiscover lists the same four ARP responders on the lab subnet." width="1180" height="313" loading="lazy">
  <figcaption>Netdiscover’s unique-host view shows the four addresses again. <a href="{{ '/assets/writeups/metasploitable-1/host-discovery.png' | relative_url }}">Open full-size host discovery PNG</a></figcaption>
</figure>

## The attack surface {#surface}

Nmap reported 12 open TCP ports. I used the banners to decide which services to investigate and checked how far I got with each one, from finding account names to verifying OS root. DNS and AJP stayed at the inventory stage.

<figure class="evidence" id="figure-inventory">
  <img src="{{ '/assets/writeups/metasploitable-1/service-inventory.png' | relative_url }}" alt="Nmap report for 10.0.2.8 with open ports, service versions, and host-script output." width="1166" height="1166" loading="lazy">
  <figcaption>Nmap lists the open TCP ports and service banners for 10.0.2.8. <a href="{{ '/assets/writeups/metasploitable-1/service-inventory.png' | relative_url }}">Open full-size service inventory PNG</a></figcaption>
</figure>

| Port and service | Identification | Observed outcome and privilege |
| --- | --- | --- |
| 21 FTP | ProFTPD 1.3.1 | Three credentials accepted. A manual session exposed more account names through a directory listing. |
| 22 SSH | OpenSSH 4.7p1 Debian 8ubuntu1 | Regular-user shell, followed by verified OS root after local elevation. |
| 23 Telnet | Linux telnetd | Regular-user shell using the same account, followed by verified OS root after local elevation. |
| 25 SMTP | Postfix smtpd | Unauthenticated account enumeration. |
| 53 DNS | ISC BIND 9.4.2 | Inventory only. |
| 80 HTTP | Apache 2.2.8, PHP 5.2.4, TikiWiki 1.9.5 | Application administration and a shell as the web-service account. Escalation stopped there. |
| 139/445 SMB | Samba, with 3.0.20-Debian identified on 445 | Independent shell with verified OS root. |
| 3306 MySQL | MySQL 5.0.51a-3ubuntu5 | Successful authentication and global database grants documented at different addresses. |
| 5432 PostgreSQL | Nmap estimate 8.3.0–8.3.7 | Successful database authentication. |
| 8009 AJP | AJP/1.3 | Inventory only. |
| 8180 Tomcat HTTP | Tomcat 5.5, Coyote 1.1 | Authenticated Manager deployment opened a session. OS identity unverified. |

## Credentials and remote access {#credential-paths}

### FTP and account clues {#ftp-and-ssh}

I started with ProFTPD 1.3.1 to see whether any weak credentials would get me into the FTP service. Hydra reported three valid passwords against `10.0.2.8:21`. I then opened a manual session to see what an authenticated FTP user could actually browse.

<figure class="evidence" id="figure-ftp-listing">
  <img src="{{ '/assets/writeups/metasploitable-1/ftp-directory-listing.png' | relative_url }}" alt="A manual FTP session shows a 230 login response and a parent directory listing." width="981" height="889" loading="lazy">
  <figcaption>ProFTPD accepted the manual login and returned the parent directory listing. <a href="{{ '/assets/writeups/metasploitable-1/ftp-directory-listing.png' | relative_url }}">Open full-size ftp directory listing PNG</a></figcaption>
</figure>

The server replied with status 230 for the login, 250 when I changed to the parent directory, and 226 when it finished sending the listing. I could see directories owned by `msfadmin` and `service`. Those names gave me leads for the other services. The listing only established that I could see the directories from this FTP account.

### SSH login and local elevation {#ssh}

I wanted to see whether the lab reused credentials between services, so I tested one of the FTP matches against OpenSSH on port 22. The login result reported UID 1000, and `whoami` in the new shell returned `msfadmin`. I used the host’s local sudo policy to elevate that session. The later `id` check returned `uid=0(root) gid=0(root) groups=0(root)`.

With root access, I read `/etc/shadow` to see what else that privilege exposed. I compared password guesses against the stored hashes and recorded several weak matches. That came after both the initial SSH login and the local elevation.

### Telnet as a second entry point {#telnet}

I tried the same account on the Telnet service to see whether it offered another way into the VM. Telnet accepted it and opened a command shell. My first `whoami` returned `msfadmin`. After local elevation, `id` reported UID and GID 0 and `whoami` returned `root`. The two services got me to the same regular account, and the host’s sudo policy enabled the later root transition in both sessions.

### SMTP account enumeration {#smtp-and-dns}

I checked what the mail service would disclose without signing in. The greeting identified Postfix on Ubuntu. The enumeration returned service accounts such as `www-data` and `mysql`, along with `service` and `user`, names that also appeared in the FTP listing. That overlap gave me more confidence in the account clues. This branch ended with a list of names.

<figure class="evidence" id="figure-smtp-enumeration">
  <img src="{{ '/assets/writeups/metasploitable-1/smtp-account-enumeration.png' | relative_url }}" alt="Postfix greeting and unauthenticated enumeration output listing lab accounts." width="2541" height="313" loading="lazy">
  <figcaption>The SMTP probe returned a Postfix banner and a list of account names. <a href="{{ '/assets/writeups/metasploitable-1/smtp-account-enumeration.png' | relative_url }}">Open full-size smtp account enumeration PNG</a></figcaption>
</figure>

## Web application path {#web-path}

I used Gobuster to find what Apache served beyond its home page. I stopped the scan at about 43% once I had leads to follow. The redirects for `/twiki` and `/tikiwiki` pointed to wiki applications, and the successful `/phpinfo` and `/phpinfo.php` responses identified a separate resource.

<figure class="evidence" id="figure-web-discovery">
  <img src="{{ '/assets/writeups/metasploitable-1/web-discovery.png' | relative_url }}" alt="Gobuster shows two wiki redirects and successful responses for PHP information pages." width="1766" height="751" loading="lazy">
  <figcaption>Gobuster recorded HTTP 301 responses for the wiki paths and HTTP 200 responses for the PHP information paths. <a href="{{ '/assets/writeups/metasploitable-1/web-discovery.png' | relative_url }}">Open full-size web discovery PNG</a></figcaption>
</figure>

I followed the TikiWiki lead. The application accepted its default administrator credentials, then prompted me to change the password. After changing it and signing in again, I could see editing controls and a much longer Admin menu. The **Backups** entry caught my attention because I wanted to see what kinds of files the application would accept.

<figure class="evidence" id="figure-tikiwiki-admin">
  <img src="{{ '/assets/writeups/metasploitable-1/tikiwiki-admin-menu.png' | relative_url }}" alt="TikiWiki 1.9.5 home page with the administrator signed in and Backups visible in the Admin menu." width="2559" height="1159" loading="lazy">
  <figcaption>The signed-in home page shows the expanded Admin menu, including Backups. <a href="{{ '/assets/writeups/metasploitable-1/tikiwiki-admin-menu.png' | relative_url }}">Open full-size tikiwiki admin menu PNG</a></figcaption>
</figure>

I started a local listener before testing the upload so I could distinguish a file that merely appeared to upload from a script that actually ran and called back.

<figure class="evidence" id="figure-tikiwiki-listener">
  <img src="{{ '/assets/writeups/metasploitable-1/tikiwiki-listener-ready.png' | relative_url }}" alt="A local Netcat terminal reports that it is listening and waiting for a connection." width="714" height="136" loading="lazy">
  <figcaption>The local listener is ready and has yet to receive a connection. <a href="{{ '/assets/writeups/metasploitable-1/tikiwiki-listener-ready.png' | relative_url }}">Open full-size tikiwiki listener ready PNG</a></figcaption>
</figure>

On the **Backups** page, I found a list of saved backups and a file chooser for uploading one. The form gave me a place to test file validation. At this point I had only seen the interface.

<figure class="evidence" id="figure-backup-ui">
  <img src="{{ '/assets/writeups/metasploitable-1/tikiwiki-backups.png' | relative_url }}" alt="TikiWiki Backups page with a backup list, a create option, and an empty upload form." width="2046" height="496" loading="lazy">
  <figcaption>The Backups page shows an existing backup and a file chooser for uploads. <a href="{{ '/assets/writeups/metasploitable-1/tikiwiki-backups.png' | relative_url }}">Open full-size tikiwiki backups PNG</a></figcaption>
</figure>

The form accepted a PHP script in place of a backup. When I checked how the server handled the stored file, the browser reported a successful callback along with a warning that the process had failed to detach. I checked the listener separately to confirm that a connection had arrived.

The callback shell reported `uid=33(www-data) gid=33(www-data)`, and `whoami` confirmed the web-service account. The shell also reported that it had no terminal job control. I tried to move beyond `www-data`, but this branch ended there.

<figure class="evidence" id="figure-tikiwiki-identity">
  <img src="{{ '/assets/writeups/metasploitable-1/tikiwiki-web-service-identity.png' | relative_url }}" alt="The callback terminal reports UID and GID 33, and whoami returns www-data." width="1366" height="480" loading="lazy">
  <figcaption>The callback arrived from 10.0.2.8. Both identity checks show www-data. <a href="{{ '/assets/writeups/metasploitable-1/tikiwiki-web-service-identity.png' | relative_url }}">Open full-size tikiwiki web service identity PNG</a></figcaption>
</figure>

The password-change capture shows `192.168.64.7`, while the web discovery and callback evidence point to `10.0.2.8`. My notes group them under TikiWiki. The available evidence cannot tie the captures to one VM instance or one run.

## SMB and database paths {#service-paths}

### Samba

The NetBIOS banner on port 139 gave me a broad Samba version range, and port 445 and the host-script output narrowed it to Samba 3.0.20-Debian. I used that version to look for a matching issue and found one involving Samba’s username mapping.

I tested that lead and got a fresh command shell. It could list the root directory, but the account check is what established privilege. In that shell, `id` returned `uid=0(root) gid=0(root)` and `whoami` returned `root`. This path reached OS root independently of the earlier SSH and Telnet sessions, with no separate local elevation shown.

### MySQL

I first checked whether MySQL would accept a login. The scanner at `192.168.64.7:3306` identified version 5.0.51a and recorded several failures followed by one success. I also had a separate client transcript from `10.0.2.8`, the host in the main inventory. The client identified the server as MySQL 5.0.51a-3ubuntu5.

In that client session, I checked the grants to find out what the database account could do. The server reported `ALL PRIVILEGES ON *.*` for `root@%` with `GRANT OPTION`. That established global database privileges and the ability to grant them to other accounts. The Linux identity was unverified.

The compatible version banners are the only link between those two captures. The differing addresses leave me unable to tie them to one VM instance or run, or to establish that the scanner result led to the client session.

### PostgreSQL

Nmap estimated PostgreSQL 8.3.0–8.3.7. I looked for a login utility because I wanted to check authentication before drawing any conclusions about database access.

<figure class="evidence" id="figure-postgresql-tool">
  <img src="{{ '/assets/writeups/metasploitable-1/postgresql-login-lookup.png' | relative_url }}" alt="Metasploit lists a PostgreSQL Login Utility as the search result." width="1767" height="352" loading="lazy">
  <figcaption>The tool lookup returned a PostgreSQL Login Utility. <a href="{{ '/assets/writeups/metasploitable-1/postgresql-login-lookup.png' | relative_url }}">Open full-size postgresql login lookup PNG</a></figcaption>
</figure>

The test against `10.0.2.8:5432` recorded several rejected attempts and then one successful login to `template1`. The utility indicated that a session could be opened. My record stops at authentication, before any database session, query, grant check, or OS command.

### Tomcat Manager and the AJP connector

I investigated the HTTP listener on `10.0.2.8:8180`, where the title identified Tomcat 5.5 and the server header reported Coyote 1.1. A search for Tomcat 5.5 turned up several candidates. I chose to investigate authenticated Manager deployment because I wanted to see what deploying an application through Manager could give me.

<figure class="evidence" id="figure-tomcat-lookup">
  <img src="{{ '/assets/writeups/metasploitable-1/tomcat-module-lookup.png' | relative_url }}" alt="Tomcat 5.5 search results list several candidates, including authenticated Manager deployment and upload." width="2491" height="796" loading="lazy">
  <figcaption>The search returned separate Manager deployment and upload entries among the Tomcat candidates. <a href="{{ '/assets/writeups/metasploitable-1/tomcat-module-lookup.png' | relative_url }}">Open full-size tomcat module lookup PNG</a></figcaption>
</figure>

The tool reported that it had deployed and then undeployed an application and opened a Meterpreter session. The transcript ends at the session-open message. I never verified which OS account the session ran under or what privileges it had. The separate AJP connector on port 8009 remained an inventory finding.

## Takeaways {#takeaways}

I got the clearest results when I checked what each service had actually given me. FTP and SMTP exposed account names. SSH and Telnet gave me regular-user shells, and local sudo policy took those sessions to root. Samba reached OS root through its own service. TikiWiki left me at `www-data`, and the Tomcat transcript stopped at a session-open message. The database captures gave me two different results to record: MySQL grants and PostgreSQL authentication.

Those outcomes point to different fixes. I would reduce the number of reachable services, retire Telnet where possible, replace weak or default credentials, and review local sudo policy and application deployment controls independently.
