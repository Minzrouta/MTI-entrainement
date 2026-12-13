---
title: "One --host too many: the Vite dev server flaw is being exploited"
date: "2026-12-14"
category: "Actu"
level: "Semaine 51"
summary: "On December 11, CISA added a flaw in Vite's development server to its catalog of exploited vulnerabilities. A single HTTP request is enough to run code on the machine, as long as the server is reachable from the network. The fix has been out since November 10. Also: NemesIIS, an ASP.NET flaw exploited within hours of its patch, GPT-6.3 Astra and a UK investigation into Meta blocking rival AI agents on WhatsApp."
---

## The big story

On **December 11**, CISA, the US cybersecurity agency, added **CVE-2026-140097** to its Known Exploited Vulnerabilities (KEV) catalog. The flaw affects **Vite's development server**, the one `npm run dev` starts in most recent React, Vue or Svelte projects.

According to Vite's security advisory (GHSA-p4f5-76q4-ffq7) and the analyses published this week:

- **The bug.** The dev server generates virtual modules (`__vite-browser-external:…`, `__vite-optional-peer-dep:…`) by copying part of the URL into JavaScript code **without escaping it**. A crafted URL therefore injects code into the generated module.
- **Why it is serious.** Vite trusts the code it generates itself. The injected code can import files outside the allowed area (`.env`, keys), and because Vite evaluates some expressions with `eval`, it runs inside the server's Node process. No account, no click: **one HTTP request is enough**. CVSS 4.0 score: 9.1.
- **The condition.** The dev server has to be **exposed to the network**, with `--host` or the `server.host` option. By default, Vite only listens on `localhost` and cannot be reached from outside. Analysts put a Docker container with a published port in the same category.
- **The fix.** Released on **November 10**: versions 6.4.6, 7.3.8, 8.1.7, 8.2.5 and 8.3.7. The 4 and 5 lines get no fix, so you have to move to a newer major version.
- **The exploitation.** On **December 10**, Unit 42 (Palo Alto Networks) reported attacks on public Vite dev servers. According to the analyses cited by Tuskira, the attackers install a Havoc implant, a remote control tool, loaded in memory.

One interesting detail: Vite's advisory notes that the report was written "with AI assistance".

**Why it stands out.** A dev server is not built for the internet: no authentication, access to the project's files, code reloaded on the fly. Yet people often expose it without thinking, to test on their phone, show a demo from a VPS or run a container. One month between the fix and the attacks is how long many projects take to update dev dependencies they assume are harmless.

> 🎤 **In an interview**: if you are asked "a tech story that caught your attention?", you can answer: "The Vite dev server flaw that got exploited this week. It only affects servers started with `--host`, but that is exactly what you do to test on mobile or show a demo. It made me check my projects: the dev server stays on localhost, and what is online is the static build served by nginx." You show that you know the difference between a dev environment and a production one.

## Also this week

| What | Who | Why it stands out |
|---|---|---|
| **NemesIIS, an ASP.NET flaw exploited within hours** | Microsoft | CVE-2026-142748, CVSS 9.8, fixed on **December 8**. One HTTP request is enough to run code on an IIS server running classic ASP.NET (.NET Framework 3.5 and 4.x), including with the default applications. GreyNoise saw the first attacks on **December 9**, and Huntress counted more than 3,000 affected servers by the evening of the 10th. CISA asks admins to install the fix, then rotate the ASP.NET machine keys, which attackers steal. ASP.NET Core and .NET 5+ are not affected |
| **GPT-6.3 Astra** | OpenAI | Released on **December 11** in ChatGPT and Codex for paying users, a month after a poorly received GPT-6.2 Astra. It handles audio and video directly and offers a persistent mode that can work "for hours, or sometimes more than a day" on one task. API prices unchanged: $8 per million input tokens, $40 per million output tokens. OpenAI rates it "critical" for cybersecurity because it is better at turning a known flaw into an exploit |
| **Meta and AI agents on WhatsApp** | UK competition regulator | On **December 9**, the regulator opened an investigation because Meta prevents rival AI agents from working on WhatsApp. It is considering interim measures without waiting for the end of the investigation |
| **Another Microsoft IIS flaw** | Microsoft | CVE-2026-105519, fixed in an emergency out-of-band update on **December 10**: it lets an unauthenticated attacker bypass IIS access restrictions, and it is already exploited. For NemesIIS, this update is needed on top of the December 8 one |

## Why it matters to you

- **`--host` is not harmless.** To test on mobile, stay on your local network and stop the server afterwards. For an online demo, deploy the build (`npm run build`), never `npm run dev`.
- **Dev dependencies count too.** Vite, webpack and ESLint plugins run on your machine, with access to your files and environment variables. `npm audit` or Dependabot on the project covers them.
- **A container does not protect everything.** `docker run -p 5173:5173` on a VPS publishes the port to the internet, whatever the machine's firewall says.
- **The gap between fix and attack is measured in hours.** NemesIIS was exploited the day after it was disclosed. At that pace, only same-day updates are enough.
- **Patching is not always enough.** If a secret could have been read (machine keys, `.env`), rotate it. The patch closes the hole, it does not make stolen keys useless.

## In an interview

**"What is the difference between a dev server and a production server for a front-end app?"**

The dev server compiles on the fly, reloads code on every change and gives access to the project's sources, without authentication: it is meant for the developer's machine. In production, you serve the build output, static files, behind a server like nginx or a CDN. Exposing the dev server means exposing your disk and your Node process.

**"What is code injection, and how do you protect against it?"**

It is when user-controlled data ends up interpreted as code. Here, a piece of URL copied into a JavaScript module. You protect against it by escaping or validating everything that comes from outside, and above all by not building code through string concatenation, let alone passing it to `eval`. It is the same principle as prepared SQL statements.

**"What do you do when a critical flaw hits one of your project's dependencies?"**

I check whether my version is affected and whether the exploitation condition applies, here an exposed server. I update, rerun the tests, then ask what might have leaked during the exposure window: if anything could have, I rotate the secrets. All of this is faster when dependency updates are automated and the CI is reliable.

## Going further

- [Security advisory GHSA-p4f5-76q4-ffq7 (Vite, GitHub)](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7)
- [CISA adds CVE-2026-140097 to its catalog (CISA)](https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog)
- [CVE-2026-140097, exploited per Unit 42 (Tuskira)](https://www.tuskira.ai/advisories/cve-2026-140097)
- [Vite dev server flaw is now exploited: check your host setting (DEV Community)](https://dev.to/eric_culus/vite-dev-server-flaw-cve-2026-140097-is-now-exploited-check-your-host-setting-cii)
- [Critical vulnerabilities impacting ASP.NET and .NET Framework (CISA)](https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerabilities-impacting-aspnet-and-net-framework-require-immediate-patching)
- [NemesIIS: affected versions and fixes (Aikido)](https://www.aikido.dev/blog/nemesiis)
- [NemesIIS exploitation on IIS servers (Huntress)](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet)
- [OpenAI launches GPT-6.3 Astra (MacRumors)](https://www.macrumors.com/2026/12/11/openai-gpt-6-3-astra/)
- [LLM Meter, week of December 12 (Implicator)](https://www.implicator.ai/llm-meter-week-of-dec-12-2026/)
