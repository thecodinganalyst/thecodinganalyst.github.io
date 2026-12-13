---
title: "Building LeaveMaestro with AI, Part 4: Why Tests, Feedback Loops and Engineering Judgment Still Matter"
excerpt_separator: "<!--more-->"
categories:
  - Blog
tags:
  - LeaveMaestro
  - AI-Assisted Development
  - Testing
  - Playwright
  - Software Quality
---

AI can make software appear to progress astonishingly quickly. A new screen appears; an endpoint compiles; a pull request goes green. It is tempting to treat each of those milestones as evidence that the feature works.

Building [LeaveMaestro](https://github.com/thecodinganalyst/LeaveMaster) taught me that the faster I could produce code, the more deliberately I had to verify its behavior.

<!--more-->

## A green build isn't a working application

I encountered situations where a backend service deployed successfully but a browser flow still failed. A login might succeed while the next authenticated request returned an error. A frontend route could become a blank page. A manager might unexpectedly see a request outside their reporting line.

None of these problems is disproved by "the project compiles."

I ended up thinking about validation at several levels:

| Level | What it answers |
|---|---|
| Unit tests | Does this specific business rule behave as designed? |
| Integration tests | Do the persistence, API, authentication and service layers work together? |
| Frontend tests | Does a component render and react correctly? |
| Browser end-to-end tests | Can a person complete the actual workflow? |
| Live AI evaluations | Does the model/tool interaction stay useful and within policy? |
| Post-deployment smoke tests | Can the real hosted application complete its essential journeys? |

The layers catch different classes of defects. No single one replaces the rest.

## Business scenarios, not just code coverage

Code coverage can tell me that a line ran. It cannot prove that the right employee received the right leave balance or that a manager was blocked from approving another team's request.

I used scenario-based regression tests to make important business behavior explicit. Examples include:

- A staff member submits leave and a permitted manager approves it.
- The employee sees the updated application status and balance.
- Staff cannot see other staff members' protected data.
- A manager cannot act on an unrelated manager's request.
- Employment dates, eligibility and leave policy boundaries are respected.
- Tenant and role boundaries are enforced even when a caller bypasses the frontend.

These negative scenarios are particularly important for multi-tenant software. "The button is hidden" does not count as authorization testing.

The project now provides a [business regression reporting approach](https://github.com/thecodinganalyst/LeaveMaster/blob/main/docs/testing/automated-regression.md) alongside the normal backend/frontend coverage checks. A published report is tied to a successful run, while failing runs retain their diagnostic artifacts rather than replacing the last good report.

## Testing an AI feature is a different kind of feedback loop

For the assistant, I tested questions and actions such as checking a balance, handling a follow-up, denying an unauthorized lookup and requiring confirmation before applying leave.

A live language model can choose a different sequence of tool calls across runs. That is why I separated deterministic application checks from live evaluations.

The application must always enforce the safety invariants: tenant boundaries, permissions and confirmation. The evaluation can then assess whether the assistant selects useful tools, preserves conversational context and gives a clear answer.

When a live test failed, the next step was not always to rewrite the prompt. I needed to inspect whether the problem came from the test setup, provider quota, incorrect tool routing, backend authorization, browser timing or model behavior.

There were flaky browser checks as well as genuine failures. Retries might help diagnose an intermittent problem, but they should not become an excuse to ignore a security-sensitive failing scenario.

## Where AI helped—and where it didn't

AI made it easier to generate scaffolding, suggest implementation approaches, document decisions and explore fixes across unfamiliar services. It was particularly useful in short bursts of development time.

It did not automatically know which business rule was correct, what trade-off I wanted or whether an apparent fix opened a new security gap.

I found myself repeatedly returning to three questions:

1. **What exactly must be true?** Define an observable acceptance criterion, including failures and unauthorized cases.
2. **How will I prove it?** Choose a test that exercises the actual boundary, not just a mocked happy path.
3. **What did the running system do?** Compare the intended behavior with CI results, traces, logs and the deployed user journey.

That is the feedback loop I now associate with engineering using AI: specification, implementation, evidence, correction.

## The result and the remaining work

LeaveMaestro has grown into a real application codebase with cloud deployment, leave workflows, a permission model, an embedded AI assistant and multiple levels of tests. That is substantial progress for a side project developed in fragments.

But a working repository is not the same as a finished commercial product. Continued work is needed around edge-case correctness, usability, performance, accessibility, security review, data governance and operational confidence as features expand.

For anyone experimenting with AI-assisted development, my recommendation is not to start with the cleverest prompt. Start with a domain you can verify, define boundaries clearly, and build a feedback loop that makes incorrect behavior visible.

The point isn't to prove that AI can replace an engineer. It is to find out how an engineer can use AI to build more effectively **without giving up responsibility for the result**.

You can explore the implementation, tests, workflows and documentation in the [LeaveMaestro source repository](https://github.com/thecodinganalyst/LeaveMaster).
