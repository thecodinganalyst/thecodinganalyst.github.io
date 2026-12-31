---
title: "Security should be built in, not bolted on"
excerpt_separator: "<!--more-->"
categories:
  - Blog
tags:
  - Cybersecurity
  - Security by Design
  - Shift-Left Security
  - DevSecOps
  - Software Quality
---

Recent reports of data breaches reinforce the importance of incorporating security practices throughout the software development lifecycle.

Security should not be treated merely as a compliance exercise, a penetration test before go-live, or a remediation activity following an incident. By then, addressing fundamental security flaws can be significantly more complex and costly.

<!--more-->

Adopting **Security by Design and Shift-Left Security** means proactively addressing security risks from the requirements and design stages, rather than reacting to vulnerabilities after deployment.

Some practical examples include:

- **Broken access control** — Write automated tests to verify that users cannot access another user's confidential information, beyond testing successful business transactions.
- **Credential leakage** — Implement secrets management and automated secret scanning rather than relying solely on developers' vigilance.
- **Vulnerable dependencies** — Incorporate dependency scanning into CI/CD pipelines to identify known vulnerabilities before deployment.
- **Cloud misconfiguration** — Enforce secure infrastructure configurations through Infrastructure as Code and automated security checks.
- **Sensitive data exposure** — Incorporate data minimisation, encryption and log masking into application design from the outset.

With the growing adoption of AI-assisted development, software delivery is accelerating. Our security practices must evolve alongside this increased development velocity.

Security is a shared responsibility across business analysts, architects, developers, testers, product owners and operations teams, rather than the sole responsibility of cybersecurity specialists.

Embedding security into acceptance criteria, engineering standards and the Definition of Done helps establish a culture where security becomes part of everyday development.

**Security is not a separate deliverable. It is an inherent characteristic of quality software.**

Building secure applications should be a continuous engineering discipline, not a reactive response to unfortunate incidents.
