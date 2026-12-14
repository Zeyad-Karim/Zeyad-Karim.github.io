---
layout: page
title: About
description: "Cybersecurity Engineer"
permalink: /about/
---

<div class="about-grid">
  <div class="about-intro">
    <p><strong>z3y4d</strong> is Zeyad Karim's public notebook for learning offensive security through controlled, reproducible practice.</p>
    <p>The work here focuses on understanding how systems fail: enumerate the surface, trace the trust boundary, validate the finding, and write down the evidence. The archive spans vulnerable Linux machines, web-security labs, Android applications, reverse engineering, and Active Directory.</p>

    <h2>Focus areas</h2>
    <div class="skills-grid">
      <div class="skill-item">Web &amp; API security</div><div class="skill-item">Active Directory</div><div class="skill-item">Android pentesting</div><div class="skill-item">Reverse engineering</div><div class="skill-item">DFIR fundamentals</div><div class="skill-item">Security automation</div>
    </div>

    <h2>Working principles</h2>
    <ul>
      <li>Keep testing inside an intentionally vulnerable, CTF, academy, or otherwise authorized environment.</li>
      <li>Prefer evidence and clear attack paths over tool lists.</li>
      <li>Separate what the source material proves from what remains an open question.</li>
    </ul>

    <div class="social-links"><a href="https://github.com/Zeyad-Karim" target="_blank" rel="noopener">github ↗</a><a href="{{ '/writeups/' | relative_url }}">research library →</a></div>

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
    <dl><dt>alias</dt><dd>z3y4d</dd><dt>practice</dt><dd>offensive security<br>security research</dd><dt>toolbox</dt><dd>Kali · Nmap · Burp<br>Metasploit · Frida · JADX</dd><dt>publishing</dt><dd>Jekyll / GitHub Pages</dd></dl>
  </aside>
</div>
