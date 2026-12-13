---
title: "Building LeaveMaestro with AI, Part 3: An AI Assistant That Can Act—With Guardrails"
excerpt_separator: "<!--more-->"
categories:
  - Blog
tags:
  - LeaveMaestro
  - Spring AI
  - MCP
  - AI Agents
  - Application Security
---

Once LeaveMaestro could manage leave through ordinary screens, I wanted to explore a more interesting question: what if an employee could simply ask, "How many days of leave do I have?" or "Apply for leave next Friday"?

That became **Ask LeaveMaestro**, an AI assistant embedded in the application. The technical challenge was not making a language model produce convincing sentences. It was making sure those sentences and tool calls could never bypass the application's rules.

<!--more-->

## What I wanted the assistant to do

I wanted the assistant to support useful, real tasks: reading a person's leave balance, explaining an entitlement, finding relevant applications and proposing a leave request. The user's role should still determine which records and operations are visible.

This is an important distinction. A chatbot that answers generic HR questions is quite different from a chatbot that interacts with employee records.

I built on the existing Spring backend, exposing business operations as tools rather than creating a second set of leave logic inside prompts. The [current implementation](https://github.com/thecodinganalyst/LeaveMaster/blob/main/README.md) uses Spring AI, an MCP tool contract and configurable AI providers.

## The model is not the authority

My core design rule became:

> The AI model can interpret intent and choose an appropriate operation. The application must own identity, authorization, calculations and state changes.

A model can be persuaded to say "I am an administrator." That does not make the user an administrator.

The backend resolves the authenticated user, tenant and permissions through Spring Security. Tools are made available only where the actor is authorized, and the underlying service checks still apply.

Likewise, I do not want a model calculating leave balances by improvising a formula from a partial prompt. The backend should return the authoritative balance or entitlement, with the model explaining the result.

## Reading data and changing data are different risks

A read operation can be executed through an authorized tool. A write needs a stronger boundary.

For a request such as "Apply for two days of annual leave," the [documented confirmation flow](https://github.com/thecodinganalyst/LeaveMaster/blob/main/docs/assistant-security.md) works like this:

1. The model proposes an operation and its arguments.
2. The backend stores that proposed action and issues an expiring opaque confirmation token.
3. The user explicitly confirms.
4. The backend checks the user, tenant, permissions and token validity **again**.
5. Only then does it execute the stored operation and record the result.

The browser sends the confirmation token, not a fresh editable version of the model's tool arguments. An already executed token returns the stored result rather than applying the same leave request twice.

This protects against double-clicks, retries and permissions that might have changed between the proposed action and confirmation.

## Mistakes I encountered

Working with a real language model exposed behavior that ordinary deterministic tests did not prepare me for.

**Tool selection can fail.** The assistant may choose the wrong operation, fail to find the right tool or request too much data. Purpose-built, well-described business tools are more reliable than asking the model to assemble complex application behavior from unrelated records.

**More explanation is not always better.** I saw how a technically detailed answer could bury the one fact the employee actually wanted. The assistant should answer the question first and offer the deeper calculation only when necessary.

**Data access patterns matter.** An assistant request might retrieve a JPA object and then pass it through another asynchronous or external interaction. Lazy-loaded relationships can fail outside their persistence context. AI-facing tools should return complete, deliberate DTOs rather than leaking persistence entities.

**Provider failures are not always application failures.** Model availability, invalid keys, exhausted quotas, rate limits and timeouts all look different. Retrying a temporary provider failure can help; retrying an invalid model name only wastes time.

**Long-running model/tool exchanges create timeout problems.** The application has several layers of timeout: the browser-facing proxy, the backend, provider calls and retries. Reducing unnecessary tool round trips is often better than simply increasing every timeout.

These lessons are captured more fully in the [AI learnings document](https://github.com/thecodinganalyst/LeaveMaster/blob/main/docs/ask-leavemaestro-ai-learnings.md).

## What makes the assistant safer to operate?

The current implementation documents backend reauthorization, explicit write confirmation, replay protection, audit records, redaction of sensitive fields, per-user/tenant rate limiting, bounded provider retries, timeouts and a circuit breaker.

I also learned to include a correlation identifier in user-safe error reporting so that a failed conversation could be traced in Cloud Logging without exposing secrets or full prompts.

None of these measures means an AI feature is infallible. They reduce the damage that a wrong model decision, duplicated request or operational failure could cause.

## The result

Ask LeaveMaestro moved the project beyond a simple AI demonstration. It became an exercise in integrating probabilistic behavior with a deterministic business application.

My biggest takeaway is that **an agent should not receive more trust just because it speaks naturally**. If an operation matters, it must have the same authorization, validation and audit rules whether triggered by a button, an API client or a language model.

In the [final post]({% post_url 2026-12-13-leavemaestro-04-testing-ai-generated-software %}), I cover how I tried to establish confidence in the application with tests, live evaluations and a more disciplined AI-assisted workflow.
