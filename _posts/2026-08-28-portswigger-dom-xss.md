---
published: false
layout: post
title: "XSS Across DOM, Reflected, and Stored Contexts"
date: 2026-08-28
platform: "PortSwigger Web Security Academy"
difficulty: "Medium"
category: "Web Security"
description: "Six PortSwigger labs tracing DOM, reflected, and stored XSS through HTML, link targets, selectors, attributes, and inline JavaScript."
reading_time: "5 min"
tags: [web, xss, dom-xss, javascript, jquery, burp-suite]
techniques: [source-to-sink tracing, event handlers, URL scheme abuse, context breaking]
tools: [Burp Suite, browser devtools]
disclaimer: "These observations come from intentionally vulnerable training labs."
toc_items:
  - id: "method"
    label: "The source-to-sink method"
  - id: "dom-labs"
    label: "DOM XSS labs"
  - id: "reflected-stored"
    label: "Reflected and stored contexts"
  - id: "takeaways"
    label: "Takeaways"
---

I worked through six [PortSwigger Web Security Academy XSS labs](https://portswigger.net/web-security/cross-site-scripting). I started with an ordinary value, found where it appeared, then identified the browser context that would parse it. Search input appeared in several cases, but where it landed changed both the proof and the fix.

## The source-to-sink method {#method}

| Case | Source | Sink | Observed effect |
| --- | --- | --- | --- |
| DOM HTML | Search query in `location.search` | `innerHTML` assignment | JavaScript alert |
| DOM link | Feedback return URL in `location.search` | Back link's `href` | Script ran on link activation |
| DOM selector | URL fragment after `hashchange` | jQuery selector construction | Browser print action in the challenge |
| Reflected attribute | Blog search query | Quoted search input value | Event handler evaluated |
| Stored link | Comment website field | Comment author link's `href` | Script ran on clicking the saved link |
| Reflected script | Blog search query | Inline JavaScript string | JavaScript alert |

## DOM XSS labs {#dom-labs}

### 1. DOM XSS in an innerHTML sink

A normal search echoed my text above the results. The page script took the value from the URL query and assigned it to `innerHTML`. The browser parsed my test input as markup and showed an alert. For a plain search label, assigning text via `textContent` removes the HTML interpretation entirely.

### 2. DOM XSS in a jQuery anchor href

On the feedback page I traced the back link to a query-controlled return path. I consulted Udemy's explanation of JavaScript link destinations and used ChatGPT for a secondary explanation of the sink. The client used the value as a navigation destination without restricting the scheme. Activating the link ran script and showed the script-readable cookie value within the lab.

The interaction mattered. The first lab interpreted input during rendering, and this lab interpreted it when I clicked the link. Use a fixed return route or validate both the URL scheme and destination before assigning the link.

### 3. DOM XSS in a jQuery selector on hash change

I inspected the auto-scroll behavior and found a handler that decoded the fragment, built a selector from it and tried to scroll a matching post into view. I confirmed the page shipped jQuery 1.8.2 and used [Snyk's version listing](https://security.snyk.io/package/npm/jquery/1.8.2) as research context. The lab-specific evidence came from tracing the page code and observing the browser's print action when the fragment changed.

<figure class="evidence"><img src="{{ '/assets/writeups/portswigger-dom-xss/selector-outcome.webp' | relative_url }}" alt="Web Security Academy hashchange selector lab marked solved" loading="lazy"><figcaption>The browser-side fragment test completed the jQuery selector lab.</figcaption></figure>

Avoid constructing selectors from raw URL input. A lookup against existing elements with explicit text comparisons removes the need to parse a user-derived selector. Keep the library current as a separate layer of defense.

## Reflected and stored contexts {#reflected-stored}

### 4. Reflected XSS in a quoted HTML attribute

The page encoded angle brackets. I inspected the returned markup and saw my search term inside a quoted input value. The quoting boundary was unsafe, allowing input to become an event-bearing attribute on the existing element. The lab reported success after the browser evaluated it.

<figure class="evidence"><img src="{{ '/assets/writeups/portswigger-dom-xss/attribute-outcome.webp' | relative_url }}" alt="Academy reflected attribute XSS lab header and solved banner" loading="lazy"><figcaption>This completion crop excludes the search field and test input.</figcaption></figure>

The template must encode for the entire HTML attribute context. A check limited to angle brackets leaves delimiters relevant to that context uncovered.

### 5. Stored XSS in a comment author link

I followed the website field from the comment form into the author name's link. The value persisted after submission, and clicking the stored author link showed an alert. Unlike the feedback link, this case put the same URL-scheme problem in saved content that a later reader could open.

Validate URLs before storing them and enforce safe schemes during rendering. Attribute escaping alone does not make an arbitrary navigation destination safe.

### 6. Reflected XSS in a JavaScript string

I used a unique search term to trace the reflection into the analytics snippet. The code placed it in a quoted JavaScript value before building a tracking request. Encoding the value for the later URL use did not protect the earlier script-string boundary. The recorded alert established that the browser executed code at that boundary.

Move data out of inline code where possible, or use a serializer designed for embedding data safely in the chosen JavaScript context.

## Takeaways {#takeaways}

Trace where each value enters and how the browser interprets it. The tests exercised three distinct moments: insertion into the DOM, a user activating a link, and a script evaluating a reflected string. Fixes should address the parser at the first unsafe boundary.
