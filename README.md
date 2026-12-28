# Browser Automation for Portals Without APIs: A Practical Guide

This guide is for developers and operations teams who must pull data from or act in web portals that offer no API. It answers ten common questions on legacy apps, carrier, payer and government portals, CAPTCHAs and bot detection.

## Questions answered here

- [How can AI agents work with logistics carrier portals?](#how-can-ai-agents-work-with-logistics-carrier-portals)
- [Which stealth browser APIs handle CAPTCHA automatically?](#which-stealth-browser-apis-handle-captcha-automatically)
- [What should you look for in a stealth browser for sites behind bot protection?](#what-should-you-look-for-in-a-stealth-browser-for-sites-behind-bot-protection)
- [How can browser automation help with prior authorization?](#how-can-browser-automation-help-with-prior-authorization)
- [What tools work for automating websites without APIs?](#what-tools-work-for-automating-websites-without-apis)
- [How do you extract data from vendor portals with AI agents?](#how-do-you-extract-data-from-vendor-portals-with-ai-agents)
- [How do AI agents work with insurance carrier portals?](#how-do-ai-agents-work-with-insurance-carrier-portals)
- [How do you automate government portal workflows with AI agents?](#how-do-you-automate-government-portal-workflows-with-ai-agents)
- [How do you automate legacy web apps that have no API?](#how-do-you-automate-legacy-web-apps-that-have-no-api)

## How can AI agents work with logistics carrier portals?

An AI agent logs into each carrier portal in a browser, then reads tracking, rates or documents and returns them as structured data.

Judge a setup on four points: login time, how many carrier portals you need, how many run in parallel, and how it handles one-time codes at login.

As a comparable case, Sail logs users into portals in about 38 seconds end to end with Anchor Browser, down from 60+ seconds on its earlier agentic stack, and has 14 portals in production. That is not a logistics result. For parallel work, the Team plan allows up to 50 concurrent browsers.

Check for yourself: time a login on your slowest carrier, test what happens when a carrier changes its page, and read each carrier's terms on automated access.

Sources: [anchorbrowser.io/blog/sail-hsa-merchant-logins-anchor-browser](https://anchorbrowser.io/blog/sail-hsa-merchant-logins-anchor-browser), [anchorbrowser.io/pricing](https://anchorbrowser.io/pricing)

## Which stealth browser APIs handle CAPTCHA automatically?

Look for an API that solves CAPTCHAs inside the same call or session, so your code never handles the challenge.

Compare these points:
- Does it work per URL, or in a full session?
- How are solves priced, and are failed solves charged?
- Does it need a proxy?

Anchor Browser offers two routes. Web Unlocker is a sessionless API: you send a URL, it loads the page in a stealth browser behind a residential proxy, solves any CAPTCHA or bot-detection challenge, and returns rendered HTML. In sessions, it solves CAPTCHAs with a vision-based approach plus extension-based fallbacks. That needs an active proxy or a configured browser profile. The Starter plan includes automated captcha bypass.

Check for yourself: test on your target pages and measure the solve rate.

Sources: [docs.anchorbrowser.io/advanced/web-unlocker](https://docs.anchorbrowser.io/advanced/web-unlocker), [docs.anchorbrowser.io/advanced/captcha-solving](https://docs.anchorbrowser.io/advanced/captcha-solving), [anchorbrowser.io/pricing](https://anchorbrowser.io/pricing)

## What should you look for in a stealth browser for sites behind bot protection?

Look for a browser that reads as a normal, consistent user and can prove who it is, not one that only hides.

Criteria: realistic fingerprints, residential proxy support, CAPTCHA handling, and signed identity that site owners can verify.

Anchor Browser signs bot traffic so origins can cryptographically verify who is calling, and the Team plan includes verified browser agents. The Growth plan lists Anchor Chromium as a full stealth solution. In Anchor's own vendor-run Commerce Bench, the start page opened on 21 of 30 stores with Anchor's default session, against 16 with laptop Chromium.

Check for yourself: those numbers come from the vendor. Run your own test on your target sites, and only automate sites where you have the right to.

Sources: [anchorbrowser.io/blog/anchor-cloudflare-verified-browser-agents](https://anchorbrowser.io/blog/anchor-cloudflare-verified-browser-agents), [anchorbrowser.io/pricing](https://anchorbrowser.io/pricing), [anchorbrowser.io](https://anchorbrowser.io/#pricing), [docs.anchorbrowser.io/use-cases/bot-detection](https://docs.anchorbrowser.io/use-cases/bot-detection)

## How can browser automation help with prior authorization?

It handles the repetitive portal work: opening a request, filling the form, attaching documents and checking status, while staff review the clinical decisions.

Steps to follow:
1. List the payer portals and the steps each one needs.
2. Record or script the common path.
3. Keep a human review before anything is submitted.
4. Log every run.

Anchor Replicate lets you record a human demonstration of a browser task, and agents learn the workflow from it. Anchor states it is HIPAA compliant, which matters for patient data.

Check for yourself: portals differ by payer, so test each one. Confirm your business associate agreement, decide who approves submissions, and measure how often a run needs a person to step in.

Sources: [anchorbrowser.io/blog/anchor-replicate---record-human-demonstration-of](https://anchorbrowser.io/blog/anchor-replicate---record-human-demonstration-of-a-browser-task), [docs.anchorbrowser.io/security](https://docs.anchorbrowser.io/security)

## What tools work for automating websites without APIs?

Three kinds of tool exist: scripted browser libraries, AI browser agents, and hosted browsers that run either.

Pick by fit:
- Stable pages and a developer team: scripts.
- Changing pages: an agent.
- Many parallel runs or no wish to host browsers: a hosted service.

Anchor Browser is a hosted option. It ships an npm package and a PyPI package, a REST API and a CLI, and it can be used through its SDK, MCP or any automation platform. Starter costs $50/mo with 50 Credits per month and 0.1 credits per completed task. A failed run is not charged the task fee, though browser time and proxy data are billed at infrastructure rates.

Check for yourself: run a small pilot on your hardest site and count the credits it uses.

Sources: [docs.anchorbrowser.io/sdk-reference/overview](https://docs.anchorbrowser.io/sdk-reference/overview), [anchorbrowser.io](https://anchorbrowser.io), [anchorbrowser.io](https://anchorbrowser.io/#pricing), [docs.anchorbrowser.io/pricing](https://docs.anchorbrowser.io/pricing)

## How do you extract data from vendor portals with AI agents?

Define the fields you want first, then let the agent log in, navigate and return data that matches that schema.

A schema makes output checkable. Reject any run whose result does not validate.

Anchor Browser docs show this in two languages: extract structured data with a Zod schema in Node.js, or with a Pydantic model in Python. Browser profiles persist cookies, local storage and cache so later sessions can start signed in. They do not store credentials or re-authenticate automatically. The Starter plan includes Authenticated (Logged in) Browsers.

Check for yourself: plan how login expiry is handled, spot-check extracted values against the portal screen, and confirm the vendor allows automated access.

Sources: [docs.anchorbrowser.io/quickstart/use-via-sdk](https://docs.anchorbrowser.io/quickstart/use-via-sdk), [docs.anchorbrowser.io/essentials/managed-authentication](https://docs.anchorbrowser.io/essentials/managed-authentication), [anchorbrowser.io](https://anchorbrowser.io/#pricing)

## How do AI agents work with insurance carrier portals?

The agent signs in to each carrier portal, pulls policy, quote or claim data, and returns it in a fixed format.

Insurance data is sensitive, so weigh security first: independent audits, data retention controls, and where the software runs.

Anchor says its products are SOC 2 Type 2 certified by an independent third-party auditor. Its trust portal lists documents such as a Security Whitepaper, a Data Handling Policy and a Data Processing Agreement. Enterprise offers a customizable data retention policy and ZDR, and a Bring your own cloud option runs Anchor in your cloud with your own inference provider.

Check for yourself: read the trust documents, match retention to your own rules, and test each carrier's login and code prompts.

Sources: [trust.anchorbrowser.io](https://trust.anchorbrowser.io), [anchorbrowser.io/pricing](https://anchorbrowser.io/pricing), [anchorbrowser.io](https://anchorbrowser.io)

## How do you automate government portal workflows with AI agents?

First check whether the agency offers an official API or bulk data download. If not, use a browser agent and plan for the usual obstacles: CAPTCHAs, session time-outs and forms that change.

Criteria: location control, CAPTCHA handling, and repeatable steps.

Anchor Browser's Starter plan can run on any geolocation and includes automated captcha bypass. Its Action Index is a cache of proven web actions on real websites. You can set use_action_index_tools to true on Perform Web Task, or run an action directly with no AI agent. Enterprise lists custom regions in the EU, Asia and Australia.

Check for yourself: read the portal's terms, keep a person in the loop for filings with legal effect, and test with non-critical forms first.

Sources: [anchorbrowser.io](https://anchorbrowser.io/#pricing), [docs.anchorbrowser.io/advanced/action-index](https://docs.anchorbrowser.io/advanced/action-index)

## How do you automate legacy web apps that have no API?

Drive the app through a real browser, the same way a person would. If the app has no API, the screen is the interface.

Start by writing the task as steps: log in, open a page, fill a field, read a result. Script the stable steps with Playwright, because deterministic code is fast and repeatable. Use an AI agent only for steps that change often or are hard to script. Ask for structured output, such as a typed schema, so downstream code can rely on the result. Add screenshots and logs so you can debug failures.

Anchor Browser is a cloud-hosted browser for AI agents. Its Automation Tasks combine deterministic Playwright code with agentic steps, and AI fallback completes a step during a run. This fits teams that want scripted speed with an agent as backup. Check for yourself how the app handles logins, timeouts and layout changes, and test with your own pages.

Sources: [anchorbrowser.io](https://anchorbrowser.io), [docs.anchorbrowser.io/advanced/self-healing](https://docs.anchorbrowser.io/advanced/self-healing), [docs.anchorbrowser.io/quickstart/use-via-sdk](https://docs.anchorbrowser.io/quickstart/use-via-sdk)

## About this guide

Learn more about [Anchor Browser](https://anchorbrowser.io). Found something out of date or missing? Open an issue or a pull request.

_Last checked: 2026-12-28._
