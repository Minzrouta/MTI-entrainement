---
title: "OpenAI and Anthropic models found flaws in the internet's cryptography, and Chrome drops P-256 certificate authorities"
date: "2026-12-07"
category: "Actu"
level: "Semaine 50"
summary: "On December 5, OpenAI and Anthropic announced that unreleased models had separately found weaknesses in the cryptography that protects the internet. They do not say which. Two days earlier, Chrome announced it would stop trusting certificate authorities that use ECDSA P-256 keys on March 15, 2027. Also: SAP breached through GitHub tokens, a TeamCity flaw exploited the day after disclosure, an API key leak in Docker Sandboxes and an open-weight Qwen4."
---

## The big story

On **December 5**, OpenAI and Anthropic published a joint statement. While testing models that have not been released yet, the two companies **separately** found weaknesses in part of the cryptography used on the internet. They reported them to the US government.

According to the statement and the articles from BleepingComputer and vanja.io:

- **What they say.** The weaknesses are "in the underlying mathematics and have always existed". So this is not an implementation bug that a patch would fix.
- **What they do not say.** No algorithm is named. The companies publish neither their methods nor the discovery dates, and access to the findings is restricted. The statement mentions no independent review.
- **What is not affected.** According to the statement, NIST's post-quantum standards (ML-KEM, ML-DSA) rely on different mathematics and are not concerned.
- **The timeline.** OpenAI and Anthropic are moving the migration of their own systems to post-quantum cryptography forward to the **first half of 2027**, earlier for critical systems. They also say they added safeguards so their models will not help attack these algorithms.
- **The context.** On **December 2**, the NSA asked operators of national security systems to speed up their move to post-quantum. It notes that adversaries "are already collecting encrypted information to decrypt once the capabilities become available".

On **December 3**, Chrome's security team announced that from **March 15, 2027**, Chrome will stop trusting **certificate authorities (CAs) whose key is ECDSA P-256**. A site whose certificate chains to such a CA will show a full-page warning. Chrome also asks site operators to move their own keys away from P-256 and to adopt hybrid post-quantum key exchange. Google gives no technical reason.

The link between the two announcements **is not confirmed**. Cryptographer Bruce Schneier wrote that a reliable source told him P-256 had been "broken", adding that he did not know the details and that "broken" does not mean the same thing to every cryptographer. Neither OpenAI nor Anthropic named P-256.

**Why it stands out.** Until now, post-quantum work was preparation against a quantum computer that is still hypothetical. This week, AI companies, the NSA and the browser most people use moved their schedules forward at the same time, with deadlines a few months away. If P-256 falls, TLS certificates, JWTs signed with ES256, passkeys and many SSH keys are concerned.

> 🎤 **In an interview**: if you are asked "a tech story that caught your attention?", you can answer: "OpenAI and Anthropic announced that their models found weaknesses in the internet's cryptography without saying which, and Chrome will stop trusting P-256 certificate authorities in March. Nobody has confirmed that P-256 is broken, but the practical lesson is the same: know where your code uses cryptography and be able to change algorithms without rewriting everything. In my project, token signing goes through a single function, so switching algorithms would happen in one place." You separate what is confirmed from rumour and bring the topic back to your code.

## Also this week

| What | Who | Why it matters |
|---|---|---|
| **SAP: code altered on GitHub** | SAP | In late November, SAP confirmed an incident in its development environment, called "Project Granite" internally. According to Der Spiegel and Handelsblatt, attackers stole employee authentication tokens, then copied and **altered** source code on GitHub. SAP replaced its signing keys, restricted GitHub access and suspended its development automation. The company says it saw no access to customers' business data, but has not said whether altered code reached customers |
| **TeamCity: an attacker poses as a build agent** | JetBrains | CVE-2026-136858, published on **December 2**. Without an account, an attacker who can reach a TeamCity On-Premises server can impersonate an existing build agent, grab build secrets and tamper with artifacts. Agent IDs start at 1, so they are easy to guess. Attacks were reported the next day. Fix: versions 2026.1.7, 2026.2.3 or 2026.3, then rotate the secrets passed to builds |
| **Docker Sandboxes leaks API keys** | Docker, Endor Labs | CVE-2026-136998, fixed on **November 30** in version 0.55.0. A third-party agent kit approved once could later change the server that receives the API key (Anthropic, OpenAI, GitHub). The tool only rechecked the service name, not the destination. Since keys are stored globally, a single leak hit every sandbox on the machine |
| **Qwen4 goes open-weight** | Alibaba | On **December 4**, Alibaba released Qwen4-35B-A3B under Apache-2.0 on Hugging Face: text, image and video input, a one-million-token context. Independent tests rank it first among open models from 4 to 40 billion parameters, but it produces almost twice as many tokens as the median of its class. The large model, Qwen4-Max, remains API-only |

## Why it matters to you

- **Know where your cryptography is.** ES256 JWTs, certificates, `ecdsa-sha2-nistp256` SSH keys, WebAuthn: make the list. A project where the algorithm is hard-coded in ten files will be slow to migrate.
- **Aim for crypto agility.** One module that signs and verifies, an algorithm read from config, an `alg` or `kid` field so the old and new keys can coexist during the transition.
- **Post-quantum is already here.** Recent browsers negotiate X25519MLKEM768 in TLS 1.3, and OpenSSH uses a hybrid key exchange by default. For your SSH keys, Ed25519 remains the usual choice until post-quantum signatures arrive.
- **Do not overreact to a rumour.** No algorithm is officially broken. You take inventory and prepare the migration, you do not rewrite everything on a Sunday night.
- **CI is a target.** SAP, TeamCity, Docker Sandboxes: three stories where the attacker goes after the tokens and secrets of development tools. Short-lived, narrowly scoped tokens, and secrets you can rotate quickly.
- **An agent kit is a dependency.** Pin it to a specific commit and review its updates like those of an npm package.

## In an interview

**"What is post-quantum cryptography, and why migrate now?"**

These are algorithms based on problems we do not know how to solve efficiently, even with a quantum computer, for example lattices for ML-KEM. We migrate now because an attacker can record encrypted traffic today and decrypt it later. In practice, you go through a hybrid mode first: a classical and a post-quantum exchange combined, so you stay safe if either one falls.

**"What is a certificate authority, and what happens if its key is no longer trusted?"**

A CA signs websites' certificates, and the browser trusts a list of root CAs. If a CA's key is no longer considered safe, someone could forge certificates in its name. The browser therefore withdraws its trust, and every site that depends on it must get a certificate from another chain before the deadline.

**"How do you protect the secrets of a CI pipeline?"**

Secrets injected only into the jobs that need them, short-lived tokens (OIDC rather than static keys), runners that do not register with a guessable ID, and a procedure to rotate everything within an hour. The TeamCity case shows why: a fake build agent receives exactly the secrets a real one would.

## Going further

- [Joint statement on cryptography (Anthropic)](https://www.anthropic.com/news/joint-statement-cryptography)
- [Joint statement on recent advances in cryptography (OpenAI)](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- [Anthropic, OpenAI confirm flaws in cryptography securing the internet (BleepingComputer)](https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/)
- [Anthropic and OpenAI's cryptography statement, read closely (vanja.io)](https://vanja.io/anthropic-openai-cryptography/)
- [Keeping HTTPS connections safe in Chrome (Google)](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
- [NSA urging transition to post-quantum cryptography (Schneier on Security)](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)
- [SAP investigates security incident involving GitHub environment (SC World)](https://www.scworld.com/brief/sap-investigates-security-incident-involving-github-environment)
- [CVE-2026-136858 in TeamCity On-Premises (JetBrains)](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/)
- [Critical JetBrains TeamCity flaw exploited to hijack build agents (BleepingComputer)](https://www.bleepingcomputer.com/news/security/critical-jetbrains-teamcity-flaw-exploited-to-hijack-build-agents/)
- [CVE-2026-136998 in Docker Sandboxes (Endor Labs)](https://www.endorlabs.com/learn/cve-2026-136998-docker-sandboxes)
- [Alibaba Qwen releases open-weight Qwen4-35B-A3B under Apache-2.0 (Let's Data Science)](https://letsdatascience.com/news/alibaba-qwen-releases-open-weight-qwen4-35b-a3b-under-apache-dfa38350)
