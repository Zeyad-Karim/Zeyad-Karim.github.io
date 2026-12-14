---
published: false
layout: post
title: "Testing Server-Side Authorization Across a Role-Change Workflow"
date: 2026-12-13
permalink: /writeups/server-side-role-change-authorization/
platform: "Fictional workflow"
difficulty: "Intermediate"
category: "Web Security"
description: "A defensive test matrix for actor permissions, pending approval, replay, and durable role changes."
reading_time: "5 min"
tags: [web, authorization, access-control, test-matrix, workflow]
techniques: [authorization review, state-transition testing, regression verification]
toc_items:
  - {id: policy, label: "Fictional workflow and policy"}
  - {id: matrix, label: "Expected outcome matrix"}
  - {id: verify-a-fix, label: "Verifying a fix"}
---

In my [PortSwigger access-control write-up]({{ '/writeups/portswigger-access-control/' | relative_url }}), the role-change cases showed why the server must authorize the transition that writes the new role. I use a fictional workspace here to turn that observation into a review plan. All outcomes below are expected outcomes for that design. The example has no implementation or measured results.

## Fictional workflow and policy {#policy}

A regular workspace member can view their own membership. A workspace administrator can propose changing a member to **editor** and confirm their own pending proposal. The server stores the proposal with its initiating actor, workspace, target, original role, requested role and expiration. Only the same authorized administrator can commit it while the proposal is valid and the target still has the original role. A commit changes the role and consumes the proposal in one transaction.

Use distinct test identities for the member, proposing administrator, another administrator in the same workspace and an administrator in a different workspace. Seed independent fixtures for each row so earlier successes cannot make later cases ambiguous.

## Expected outcome matrix {#matrix}

| Actor role | Requested action | Workflow state | Expected decision | Expected state change |
| --- | --- | --- | --- | --- |
| Unauthenticated | Start role change | No proposal | Require sign-in | No proposal or role change |
| Member | Propose own promotion | No proposal | Deny | No proposal or role change |
| Same-workspace administrator | Propose member → editor | Target is a member | Allow | Create one pending proposal, keep role |
| Same-workspace administrator | Commit | No proposal | Reject | Keep role, create no proposal |
| Member | Commit an administrator's proposal | Pending | Deny | Keep role and proposal state |
| Different administrator in same workspace | Commit another actor's proposal | Pending | Deny under this design | Keep role and proposal state |
| Administrator in another workspace | Commit | Pending in first workspace | Deny | Keep roles and proposal state in both workspaces |
| Proposing administrator | Commit with altered target or role | Pending | Reject | Keep all roles and preserve original proposal |
| Former administrator | Commit | Pending, actor permission revoked | Deny | Keep target's role, record denial |
| Proposing administrator | Commit | Expired or target's original role has changed | Reject as stale | Keep current role, no success event |
| Proposing administrator | Commit authorized change | Pending and valid | Allow | Target becomes editor, proposal consumed once |
| Proposing administrator | Repeat commit | Consumed | Reject or return the prior result idempotently | No further role write or success event |
| Proposing administrator | Submit two concurrent commits | Pending and valid | At most one commit | One transition, one consumed proposal, one success event |

## Verifying a fix {#verify-a-fix}

1. **Find every mutation path.** Review routes, methods, older API versions and any shared service or job that applies the role change. Check that all paths resolve identity on the server, enforce the same policy and use the relevant workspace and membership records. Validate proxy normalization and confirm that request routing or navigation metadata cannot supply privileges.
2. **Check the proposal binding.** Review approval and commit together. Verify that the proposal is associated with the requesting actor, target, tenant, requested role and expiry. Changes to those inputs require a new proposal. Test an administrator who loses permission after proposing but before committing.
3. **Assert durable state.** Read the canonical membership and proposal records independently of the action response. For denials, verify no role write or success event. For success, verify the target role, proposal consumption and one audit event with the resolved actor and scope. If permissions are cached, use a fresh session or a permission check that reflects the expected invalidation behavior.
4. **Check atomicity and retries.** Run the authorized race and replay tests against seeded test data. Verify the commit compares pending state and performs the role write together with proposal consumption. Check rollback behavior when a dependent write fails and ensure a retry cannot apply the change twice.

The most important assertion is the business outcome. An “unauthorized” response paired with an updated membership is a failed test. A successful response also needs a durable, correctly scoped state transition and a corresponding audit trail.
