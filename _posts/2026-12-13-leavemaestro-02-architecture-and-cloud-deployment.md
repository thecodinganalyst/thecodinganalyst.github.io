---
title: "Building LeaveMaestro with AI, Part 2: Architecture, Cloud Deployment and the Reality of Production"
excerpt_separator: "<!--more-->"
categories:
  - Blog
tags:
  - LeaveMaestro
  - Spring Boot
  - Google Cloud
  - Terraform
  - DevOps
---

Building a working application locally is satisfying. Making it available on the internet, with authentication, a database, repeatable deployments and manageable cost, is an entirely different exercise.

For [LeaveMaestro](https://github.com/thecodinganalyst/LeaveMaster), I deliberately went beyond a local demo. I wanted to explore how far a small side project could go using managed cloud services and infrastructure as code—without turning infrastructure management into another full-time job.

<!--more-->

## How the components fit together

The [current architecture](https://github.com/thecodinganalyst/LeaveMaster/blob/main/docs/architecture.md) separates the web application from the API and managed services:

| Responsibility | Choice | Why I used it |
|---|---|---|
| Web application | React, Refine, Ant Design, hosted on Firebase Hosting | Ready-made UI patterns and a managed static frontend |
| Backend | Spring Boot on Google Cloud Run | Familiar Java stack with a container-based deployment model |
| Application data | Supabase PostgreSQL | Managed relational database without operating PostgreSQL myself |
| Infrastructure | Terraform on Google Cloud | Repeatable, reviewable configuration |
| CI/CD | GitHub Actions | Validate changes and deploy from a controlled source repository |
| Secrets | Google Secret Manager | Keep runtime credentials outside source control |
| Documentation | GitHub Pages | Publish developer and operator notes alongside the project |

The production frontend is served from Firebase Hosting. Requests to backend paths are rewritten to Cloud Run. That lets the browser use a single application origin instead of handling a separate API origin unnecessarily.

The application also has a marketing presence, but that is distinct from the authenticated application and its backend.

## Why I used Terraform

I wanted the infrastructure to be reconstructable from code rather than a collection of settings I would eventually forget in the cloud console.

Terraform describes the Cloud Run deployment, associated identities, storage and secret references. GitHub Actions can then validate infrastructure changes as part of the same review process as application changes.

There is still a bootstrap boundary: an initial Google Cloud project, billing and appropriate permissions must exist before Terraform can manage the resources inside it. **Infrastructure as code reduces manual configuration; it doesn't eliminate cloud account ownership.**

For CI/CD access to Google Cloud, the repository uses Workload Identity Federation instead of committing a long-lived service-account key. That was an important security choice even for a personal project.

## The deployment problems were the learning

Some of the most useful lessons came from failures that were not obvious from the application code:

**A build can succeed while the application still fails.** A backend container may deploy, but startup readiness, database connectivity, authentication or the actual browser journey can still be broken. I added health/readiness checks and continued to test access through the deployed interface.

**Same-origin routing matters.** Firebase rewrites, session cookies, CSRF and OAuth redirects interact. A request that works against Cloud Run directly may behave differently when routed through the public frontend. LeaveMaestro uses the Firebase-compatible `__session` cookie and keeps production API calls on the same origin.

**A deployed frontend is not the same thing as a provisioned hosting site.** Infrastructure creation and uploading the frontend build are separate operations. The deployment pipeline has to do both parts reliably.

**Serverless can still have cold starts.** Low traffic is good for cost, but a first request can take longer than a subsequent one. Smoke tests and live evaluations need to account for startup and retry behavior without hiding genuine failures.

**Storage costs deserve attention.** Retained container images and other build artifacts can accumulate even when only the latest Cloud Run revision receives traffic. I learned to inspect Artifact Registry retention rather than assuming a small application implies zero operational cost.

These weren't reasons to abandon the architecture. They were reasons to make deployment behavior observable and predictable.

## What did it cost?

At one stage, the application's idle/low-traffic hosting bill was under approximately **US$1 per month**. That was an observation for the usage at the time—not a promise that the full system, the AI provider or accumulated artifacts would remain at that cost. I also encountered additional Artifact Registry charges from image storage.

The real cost picture includes more than monthly hosting: development subscriptions, provider API usage, build/storage retention and the time spent investigating failures all count.

## What I learned

Cloud Run, Firebase, Supabase and Terraform were an effective combination for learning because each service took away a category of infrastructure administration. But their boundaries still needed design.

The crucial progression was from **"my code runs"** to **"a user can sign in, complete a workflow, and I can diagnose a failure when it doesn't work."**

If you are exploring a similar stack, the [deployment guide](https://github.com/thecodinganalyst/LeaveMaster/blob/main/docs/cloudrun-deployment.md) and [environment/routing notes](https://github.com/thecodinganalyst/LeaveMaster/blob/main/docs/environments-and-domains.md) show the concrete setup and constraints.

The [next post]({% post_url 2026-12-13-leavemaestro-03-building-an-ai-assistant-with-guardrails %}) looks at the part of the experiment that required the most deliberate guardrails: allowing an AI assistant to interact with leave-management data and actions.
