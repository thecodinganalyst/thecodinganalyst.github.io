---
title: "Building LeaveMaestro with AI: From an Idea to a Working Application"
excerpt_separator: "<!--more-->"
categories:
  - Blog
tags:
  - LeaveMaestro
  - AI-Assisted Development
  - Software Engineering
  - Side Project
---

I wanted to find out what it actually takes to build an application *with* AI, rather than just ask AI to generate a few snippets of code. The experiment became [LeaveMaestro](https://github.com/thecodinganalyst/LeaveMaster), an open-source, multi-tenant leave management application.

The question was not simply, "Can AI write code?" It was: **Can I use AI to help me design, implement, test and operate a real application while I remain responsible for the engineering decisions?**

This is the first of four posts about what I tried, how I approached it and what I learned. The code and its current state are available in the [LeaveMaestro repository](https://github.com/thecodinganalyst/LeaveMaster).

<!--more-->

## Why a leave management application?

Leave management sounds simple at first: apply for leave, approve it and display a balance. That simplicity is deceptive. Once I started thinking about a real application, I had to account for staff records, reporting lines, different types of leave, entitlement policies, calendars and permissions.

It was a useful domain for an AI-assisted development experiment because I could understand the business requirements and check whether the generated implementation made sense. An impressive-looking interface would not be enough. The application would have to calculate and protect real business data correctly.

I also wanted something beyond a disposable proof of concept: a product-shaped application with frontend, backend, database, deployment, documentation and automated tests.

## How I worked with AI

My development time came in fragments, often just five or ten minutes between work and family commitments. Over roughly three months, rather than coding through long uninterrupted sessions, I used those small windows to keep moving the project forward.

I used ChatGPT as a discussion and planning partner, and GitHub's development workflow as the place where changes became inspectable code. A typical cycle looked like this:

1. Describe a small feature in business terms: the actor, their goal and the expected outcome.
2. Work through the data model, security implications and edge cases before accepting an implementation.
3. Use AI assistance to produce or revise code, configuration, tests and documentation.
4. Review the proposed changes and run the relevant validation.
5. Investigate what failed, tighten the requirement and repeat.

This wasn't a magical one-shot prompt. The value was in **short iterations with explicit acceptance criteria**.

## The first engineering choices

I chose a familiar Java/Spring backend and a React frontend so I could judge design and implementation quality rather than rely blindly on the tool. LeaveMaestro's [current codebase](https://github.com/thecodinganalyst/LeaveMaster) uses Spring Boot, Spring Security, JPA, Flyway, React, Refine and Ant Design.

Refine and Ant Design reduced the amount of custom administration UI I needed to build. The backend retained ownership of leave rules and access control. PostgreSQL became the production data store, with a lighter local/test setup.

A multi-tenant design mattered from the outset. A leave application that works for one team is very different from a service that must keep different organisations' data isolated. The tenant boundary had to exist in the backend, not merely in a dropdown or a frontend filter.

## What emerged

The project grew beyond its first leave application screen. The current repository includes staff and tenant administration, leave types, entitlement policies, approvals, calendars, role-based authorization, a React self-service interface and an AI assistant. It also includes automated validation, documentation and cloud deployment configuration.

That is a meaningful outcome for a side project built in fragmented sessions. But **feature count is not the same as readiness**: every additional workflow creates new combinations to test, especially around tenant isolation and leave rules.

## What I would do differently

The biggest temptation with AI-assisted development is to accept fast visible progress as evidence that the hard work is done. I learned to treat the generated code as a proposal, not as a decision.

Before asking for another screen, I should ask: Who is allowed to do this? Where does the business rule live? What should happen on a failed request? What test would prove it?

AI helped me move through unfamiliar and repetitive work. My engineering background helped me recognize when the output was merely plausible.

In the [next post]({% post_url 2026-11-10-leavemaestro-02-architecture-and-cloud-deployment %}), I walk through how the application was structured and deployed, including the unexpected production issues that made the architecture more concrete.
