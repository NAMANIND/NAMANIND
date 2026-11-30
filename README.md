<img width="14088" height="3528" alt="Group 47 (3)" src="https://github.com/user-attachments/assets/5cbae7ed-3fad-43df-8777-b3b371b6c1e5" />

# Naman Rai

I build tools that let AI agents use the web, and the full-stack products around them. Indore, India. Previously founding engineer at Roger (YC S24).

[X](https://x.com/naman_rai_) · [LinkedIn](https://www.linkedin.com/in/namannrai) · [namanrai.tech](https://namanrai.tech)

## What I'm building now

**[Browser Layer](https://github.com/NAMANIND/browser-layer)** is a terminal browser for AI agents. Pages become short text maps, and every action answers with what the agent needs for the next decision, so it takes fewer round trips. `npm i -g browser-layer`
- Self-run benchmark: 14 tasks x 5 runs, Haiku, small fixture sites. Browser Layer 69/70 at 4.06M tokens, Browser Use 1.0 CLI 70/70 at 7.78M tokens. Newer Browser Use versions exist; I will re-run.

**[Beacon](https://trybeacon.space)** is a Chrome extension plus MCP relay that lets an agent drive your logged-in browser. Pages come back as compact text where each control has a stable id (`n12`), so the agent clicks ids instead of guessing selectors or reading screenshots. The agent skill is in [beacon-skill](https://github.com/NAMANIND/beacon-skill).

## Systems I've built

**[Easerp](https://github.com/NAMANIND/Easerp)**: payroll, GST billing and expenses with traceable funds for small businesses. Multi-tenant. One API serves three clients (mobile, desktop, super admin), and a proxy picks the right page set for the same URL. A client can run up to three firms. TypeScript, Next.js.

**[Roger Sheet](https://github.com/NAMANIND/roger-sheet)**: a BullMQ-style job queue that uses Google Sheets as the datastore and Apps Script as the worker, with reusable "processors" for job logic and a Next.js UI. A way to get queues with zero infra.

**[Evolve](https://github.com/NAMANIND/evolve)**: fitness tracker. Expo (React Native) app that records exercise video, Node/Express and MongoDB backend, S3 for video, Docker, CI/CD through GitHub Actions to a self-hosted runner on EC2.

**[LaunchJury](https://github.com/NAMANIND/launchjury)**: point it at a repo and it researches how similar products launched, drafts the launch assets, and has seven specialist personas score them.

**At Roger (YC S24)**: LinkedIn agent that sends connection requests and messages within rate limits; scheduling agent that times follow-ups from actual accept and send times; CRM connector through Pipedream that reads a customer's schema, maps pipeline stages, validates the mapping before sync, and requires human approval for destructive actions.

## Earlier work

[Power Tab](https://chromewebstore.google.com/detail/power-tab-save-share-mana/mmonhlejcmgecfbihofklieljhphkkan) (tab manager, Chrome Web Store) · [Automatic WiFi Login](https://github.com/NAMANIND/Automatic-Wifi-Login) (multi-ID campus WiFi login with keepalive) · ASSENT Connect (React Native, iOS + Android, freelance) · IENCA voting sites (Next.js, Firebase) · Shodh, Clock Chat (hackathons)

## Stack

TypeScript, Node.js, Next.js, React Native / Expo, Tailwind, MongoDB, Firebase, Docker, GitHub Actions, AWS (S3, EC2). Chrome extensions (MV3), MCP.

## How I work

I write down the contract first (tool shapes, API boundaries, docs/ folders), then build against evals and benchmarks I can re-run. Details are in each repo.
