---
layout: page
title: About
description: "Cybersecurity Engineer"
permalink: /about/
---

<div class="about-grid">
  <div class="about-intro">
    <p><strong>I'm Zeyad Karim (z3y4d).</strong></p>
    <p>I investigate authorization, authentication and client-side trust boundaries. My write-ups follow how I tested a hypothesis, what I could verify, and what I would check when reviewing a fix.</p>
    <div class="social-links">
      <a href="{{ '/writeups/' | relative_url }}">research library →</a>
      <a href="https://www.linkedin.com/in/zeyad-karim/">LinkedIn ↗</a>
      <a href="https://github.com/Zeyad-Karim">GitHub ↗</a>
    </div>

    <h2>Selected work</h2>
    {% assign research_urls = site.posts | map: "url" %}
    <ul>
      <li><a href="{{ '/writeups/allsafe-android/' | relative_url }}">Allsafe</a> · Twelve Android findings across local storage, component boundaries, WebView, and runtime controls.</li>
      {% if research_urls contains '/writeups/portswigger-access-control/' %}
      <li><a href="{{ '/writeups/portswigger-access-control/' | relative_url }}">Access Control Bypasses</a> · Four web labs{% if research_urls contains '/writeups/server-side-role-change-authorization/' %}, with a <a href="{{ '/writeups/server-side-role-change-authorization/' | relative_url }}">defensive test matrix</a> for a fictional role-change workflow{% endif %}.</li>
      {% endif %}
      {% if research_urls contains '/writeups/konoha-active-directory/' %}
      <li><a href="{{ '/writeups/konoha-active-directory/' | relative_url }}">Konoha</a> · An Active Directory investigation through LDAP, Kerberos, and delegated permissions.</li>
      {% endif %}
      {% if research_urls contains '/writeups/forticlient-reverse-engineering/' %}
      <li><a href="{{ '/writeups/forticlient-reverse-engineering/' | relative_url }}">FortiClient Android</a> · A controlled comparison and static trace of credential storage in a lab sample.</li>
      {% endif %}
      {% if research_urls contains '/writeups/undercut-gpt-partition-metadata/' %}
      <li><a href="{{ '/writeups/undercut-gpt-partition-metadata/' | relative_url }}">Undercut</a> · Disk metadata forensics from VuwCTF and part of my <a href="{{ '/ctf/' | relative_url }}">competition writing</a>.</li>
      {% endif %}
    </ul>

    <section aria-labelledby="about-projects">
      <h2 id="about-projects">Projects</h2>
      <h3><a href="https://github.com/ahmeddGoharyy/Digital-Forensics-Agent">Malware Triage &amp; Digital Forensics System</a></h3>
      <p>Cyshield R&amp;D team project</p>
      <p>I co-designed a CLI and MCP-based malware-triage pipeline that integrates VirusTotal and Ghidra and produces JSON and HTML reports with indicators of compromise, malware-family attribution, and MITRE ATT&amp;CK mappings. I also performed dynamic analysis in an internet-isolated physical sandbox alongside CAPE Sandbox to investigate runtime behavior, network activity, and persistence.</p>

      <h3><a href="https://khaled0xo1.github.io/phishtank-landing/">PhishTank</a></h3>
      <p>AI-enhanced email phishing detection system · Graduation project</p>
      <p>I built a modular FastAPI pipeline using fine-tuned BERT, URL and header analysis, OCR and QR/PDF extraction, NLLB translation, and LIME explanations. The analyst dashboard combines those signals into Safe, Suspicious, or Malicious verdicts.</p>

      <h3><a href="https://github.com/Zeyad-Karim/TLS-Certificate-Validator-Extension">TLS Certificate Validator</a></h3>
      <p>I co-built a Chrome extension that exposes certificate and connection details using the Chrome DevTools Protocol.</p>
    </section>
  </div>
  <aside class="about-aside">
    <h2>profile.txt</h2>
    <dl>
      <dt>Alias</dt><dd>z3y4d</dd>
      <dt>Practice</dt><dd>Authorized security testing and remediation-focused reporting</dd>
      <dt>Toolbox</dt><dd>Burp Suite · JADX · Frida · Nmap · BloodHound</dd>
      <dt>Competition writing</dt><dd><a href="{{ '/ctf/' | relative_url }}">Portfolio index</a> · <a href="https://z3y4d-k4r1m.medium.com/">Medium</a></dd>
    </dl>
  </aside>
</div>
