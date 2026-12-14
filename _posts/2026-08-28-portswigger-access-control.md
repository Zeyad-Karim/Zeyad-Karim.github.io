---
published: false
layout: post
title: "PortSwigger Web Security Academy: Access Control Bypasses"
date: 2026-08-28
platform: "PortSwigger Web Security Academy"
difficulty: "Medium"
category: "Web Security"
featured: true
description: "Four authorization labs showing why URL, method, workflow-step, and referrer checks cannot replace server-side permission enforcement."
reading_time: "4 min"
tags: [web, access-control, authorization, burp-suite, http]
techniques: [route normalization, method consistency, workflow analysis, authorization]
tools: [Burp Suite, Repeater]
disclaimer: "These observations come from intentionally vulnerable training labs."
featured_order: 2
toc_items:
  - id: "url-control"
    label: "URL-based control"
  - id: "method-control"
    label: "Method-based control"
  - id: "workflow-control"
    label: "Workflow-step control"
  - id: "referrer-control"
    label: "Referrer-based control"
---

I worked through four [PortSwigger Web Security Academy access-control labs](https://portswigger.net/web-security/access-control). I compared a legitimate request with one from a lower-privilege session where the lab supplied both roles. I treated the resulting account state as the stronger evidence whenever I could see it in the application.

## URL-based control {#url-control}

A direct request to the administrative URL was denied with HTTP 403. The front end made that decision using one path while the back end could route using a separate URL override header. The admin user list became visible when the two layers disagreed about which path the request addressed.

The run then exercised the delete action for the designated lab account and received a redirect to the admin area. My notes record the case as complete. The captured request and redirect document the action, while the screenshots stop short of showing a refreshed list with the account absent.

**Defensive check.** Use the same normalized route for authorization and dispatch. Strip untrusted forwarding and override metadata at the boundary, and check permissions independently inside the administrative handler.

## Method-based control {#method-control}

I first recorded an administrator's legitimate role-change request. The comparable request from my regular session returned an authorization error. A different HTTP method reached the same role-changing behavior with weaker checks. The final dropdown labeled my regular test account as an administrator, and the lab marked the case solved.

<figure class="evidence"><img src="{{ '/assets/writeups/portswigger-access-control/method-outcome.webp' | relative_url }}" alt="Solved banner and roster showing the test account with ADMIN status" loading="lazy"><figcaption>The post-action roster shows the test account acquired the administrator role.</figcaption></figure>

**Defensive check.** Restrict the supported methods and apply the same authorization policy across every handler that can mutate roles. A failed request must leave the role unchanged.

## Workflow-step control {#workflow-control}

The legitimate workflow had two requests. One selected the account and requested a role change, and a later one confirmed the change. The first request enforced the administrative boundary. The final action accepted a lower-privilege session without an authorized first step.

The app marked the lab solved and displayed the admin-panel link in my regular account's session after the change. The important transition is the server applying the new role after the separate confirmation step.

<figure class="evidence"><img src="{{ '/assets/writeups/portswigger-access-control/workflow-outcome.webp' | relative_url }}" alt="Solved banner and admin-panel navigation on the test account page" loading="lazy"><figcaption>The administrative link appeared in the regular test account after the role change.</figcaption></figure>

**Defensive check.** Require current permission and a valid server-side pending action at commit time. Bind pending state to the actor, target and proposed role, and consume it once.

## Referrer-based control {#referrer-control}

The final lab trusted the request's claimed navigation context. The role-change handler treated an administrative referrer as evidence of privilege. My lower-privilege account gained the admin-panel link after the state-changing request, and the lab showed a solved banner.

**Defensive check.** Authorize using the authenticated principal and the requested operation. Referrer or origin checks can contribute to CSRF defenses, while role policy still belongs on the server.

## Takeaways {#takeaways}

The first case exposed a routing boundary. The other three exposed inconsistent enforcement around the same kind of state change. A reviewer should verify who can change a role and confirm the stored role independently of the HTTP status or the page that initiated the request.

I turned that last check into a concrete review plan in [Testing Server-Side Authorization Across a Role-Change Workflow]({{ '/writeups/server-side-role-change-authorization/' | relative_url }}).
