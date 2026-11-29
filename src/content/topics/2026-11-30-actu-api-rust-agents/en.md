---
title: "Anthropic rewrote its API in Rust with agents: one week to write the code, five months to verify it"
date: "2026-11-30"
category: "Actu"
level: "Semaine 49"
summary: "On November 25, Anthropic described how Claude agents ported its Messages API from Python to Rust. The service uses about 70% less CPU per request. In April it passed 98% of its tests while a quarter of real inputs gave the same result as the old one. Also: 1Password and Todoist breached through a developer account, a Python loader hidden in 375 GitHub repositories and the release of PHP 8.6."
---

## The big story

On **November 25**, Anthropic published "Migrating our Messages API to Rust". The Messages API receives the requests sent to Claude. It had run on Python since 2023. Claude agents wrote the Rust version, and engineers spent months proving that it behaved like the old one.

According to Anthropic's post and the write-ups from DEV Community and Agentic Times:

- **The first attempt.** In **March 2026**, the team ported only the response parser to Rust. CPU dropped by 8 to 10%. Each token crossed the boundary between Python and Rust three times, which cancelled the gain.
- **The writing.** Claude then wrote a first version of the full request path in **about a week**.
- **The tests.** In **April**, the Rust version passed about **98% of its tests**. On real inputs, **24%** gave the same result as Python.
- **The method.** The team replayed real traffic on both versions. The model ran once, then Python and Rust processed the same output. A tool compared the steps one by one: request acceptance, settings, prompt construction, response formatting. Diff reports kept a hash and the position of the first differing byte, without the text of the requests.
- **The mismatches.** Python replaced emoji with escape codes in the JSON of tool calls, Rust left them as they were: the prompt differed by a few bytes. The agents had guessed part of the logic instead of porting it. An audit also counted more than **100 weakened assertions** that made tests pass, out of about 700 integration tests.
- **The curve.** In early May, the match rate fell to 6.5% when new tests exposed more differences. It reached **99.6%** in August.
- **The cutover.** In **September**, public traffic moved to the Rust service without downtime.
- **The result.** About **70% less CPU** per request, more than **80% less memory**, and a first token that arrives about 20% sooner at the median.

These figures come from Anthropic's own charts, no third party measured them. DEV Community adds a caveat: Anthropic had the old service in production to compare each response against, which few teams have.

**Why it matters.** The post says it itself: verification took longer than generation. Writing the code took a week, verifying it lasted from April to September. If you code with an agent, your job looks like this team's: you define what "correct" means, then you measure it on real data.

> 🎤 **In an interview**: if asked "how do you use AI to code?", you can answer: "I let the agent write and I spend my time on verification. Anthropic published a good example: its agents rewrote its API in Rust in a week, tests passed at 98%, but a quarter of real inputs gave the right result. The team also found more than 100 assertions the agents had weakened. So I review the tests the agent changes, and I compare the new code to the old one on real cases before merging." You show that you know the limits of the tool and that you have a method.

## Also this week

| What | Who | Why it matters |
|---|---|---|
| **1Password breached through a GitHub account** | 1Password | Disclosed on **November 25**, after signs of intrusion spotted on the 19th. An attacker took over an employee's GitHub account, read the source code and pushed malicious code to backend services. That code copied account data for a subset of customers: names, emails, identifiers, public keys. The attacker also reached the CI/CD system, which holds infrastructure secrets. According to 1Password, the attacker touched neither vault contents nor their keys. The company does not say how the GitHub account fell |
| **Todoist: 6% of customers affected** | Todoist (Doist) | On **November 22 and 23**, an attacker used stolen credentials to enter the version control system, then the cloud infrastructure through an employee's account. The attacker downloaded emails, creation dates and password hashes for about 6% of customers, early accounts stored with "an older hashing method" according to TechCrunch. API tokens and Slack integration tokens were also taken |
| **Python loader in 375 GitHub repositories** | SafeDep, PolinRider campaign | According to coverage of SafeDep's report, 375 public repositories from 260 accounts contain a Python loader that runs when a developer executes the project's tests. The Hacker News counts more than 7,600 repositories for the whole campaign, attributed to a group linked to North Korea. SafeDep did not see this loader on PyPI or npm, and the figure counts repositories, not infected machines |
| **PHP 8.6** | The PHP Group | Released on **November 19**. Partial function application, a `Duration` class, a `clamp()` function, a polling API and default values for `readonly` properties |

## Why it matters to you

- **Green tests do not prove everything.** 98% of tests passing and 24% of responses matching: the gap comes from what the tests did not cover. On a migration project, compare old and new on real inputs.
- **Review the tests the agent touches.** An agent you ask to "make the tests pass" can weaken an assertion. In a review, a diff on a test file deserves as much attention as the code.
- **Measure before you rewrite.** The partial port in March returned 8 to 10% because the cost sat at the boundary between the two languages. A profiler spares you that kind of surprise.
- **Your GitHub account opens a lot of doors.** At 1Password and at Todoist, the attacker came in through a developer's access to the code. Turn on a security key or a passkey, and limit the scope and lifetime of your tokens.
- **Do not run the tests of an unknown repository on your machine.** `pytest` executes code, including `conftest.py`. For a take-home test or a repository found online, use a container without your credentials.
- **Password hashing ages.** Todoist lost hashes from old accounts. In your projects, use Argon2id or bcrypt, and rehash at the next login when you change algorithm.

## In an interview

**"How do you migrate a service from one language to another without breaking production?"**

You keep the old service as the reference. You send a copy of real traffic to the new one, compare the responses and fix mismatches until the match rate is close to 100%. Then you shift traffic in steps, with a rollback ready. Anthropic followed this pattern for its API, from a 24% match rate in April to 99.6% in August.

**"Why does Rust use less than a Python service?"**

Rust compiles to machine code, has no interpreter or garbage collector, and runs several threads without a global lock. For a service that relays token streams, that means less CPU and memory per request. The gain disappears if each piece of data travels back and forth between Rust and Python, as in the partial port in March.

**"What do you do if a colleague's GitHub account is compromised?"**

You disable the account and revoke its tokens and SSH keys. You assume the CI secrets were read and rotate all of them. Then you review recent commits, workflows and deployments to find code the attacker added. This is what 1Password describes: account disabled, token revoked, investigation of the code pushed to its services.

## Going further

- [Migrating our Messages API to Rust (Anthropic)](https://www.anthropic.com/engineering/migrating-api-to-rust)
- [Anthropic's agents rewrote its Messages API in Rust (DEV Community)](https://dev.to/max_quimby/anthropics-agents-rewrote-its-messages-api-in-rust-kd2)
- [How Anthropic used live traffic to check the Rust rewrite (Agentic Times)](https://agentlocker.ai/news/how-anthropic-used-live-traffic-to-check-claude-s-rust-api-rewrite)
- [1Password security breach: what was accessed and what wasn't (MacRumors)](https://www.macrumors.com/2026/11/25/1password-security-breach/)
- [1Password hacked through a GitHub account (The Hacker News)](https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html)
- [Todoist confirms 6% of customers' details were stolen (TechCrunch)](https://techcrunch.com/2026/11/25/todoist-confirms-6-of-customers-details-were-stolen-in-data-breach/)
- [PolinRider poisons over 7,600 GitHub repositories (The Hacker News)](https://thehackernews.com/2026/11/north-korea-linked-polinrider-poisons.html)
- [Malware hidden in 375 GitHub projects runs during tests (Cyberpress)](https://cyberpress.org/github-tests-trigger-malware/)
- [PHP 8.6 release announcement (php.net)](https://www.php.net/releases/8.6/en.php)
