# Gabe

IT and systems operations, AI, automation and data. People bring me the problems they can't solve. That was my job at my last company too.

<img src="stats.svg" alt="Stats: 322k AI replies, 276k tool calls, 28 AI models from 9 labs, 39 scheduled jobs, 15,371 tests, 101 runbooks, 4,222 contributions in the past year" width="100%">

### What I look after

- **Systems and access:** Microsoft 365, Entra, single sign-on, DNS, email delivery
- **Computers and support:** scripted Windows setup, the help desk, and the tickets that get stuck
- **Automation:** scheduled jobs that check their own work and speak up when something's off
- **Data:** daily reporting, and finding out why two numbers don't match
- **AI:** agents doing real work, with limits, tests and a person approving the risky parts

### A few problems I've solved

**Moved a live subscription business to a new billing system.** Hundreds of paying accounts, moved in small batches with a check before and after each one. A few customers did end up billed in both places. I refunded or cancelled the extra, then added a daily check that looks for it. The last full scan found none.

**Fixed a sign-in loop that kept logging a customer out.** An expired login was stuck in the browser, and the site kept trying to use it. I reproduced it, cleared it at the source, reran the same test, then watched the live logs for two days before calling it fixed.

**Got every report to agree on one number.** Several reports gave different answers to "how many customers did we lose?" Some counted the day a person clicked cancel instead of the day they left, and plan changes were counted as new customers. Now there's one definition, and the report fails its own check if an old one sneaks back in.

### How I got here

- **First job, McDonald's:** the youngest manager there, and the fastest promoted.
- **uBreakiFix:** hardware repair.
- **Computer science degree (associate), 2021.**
- **Barcom, 2023 to 2025:** started in IT support and was a software engineer six months later. Cut support tickets by more than half on one project by fixing how the printers and RFID readers talked to the software. Built inventory apps used across 10+ manufacturing plants, made slow databases more than twice as fast, and led a move of old systems to Azure with no downtime.
- **On the side:** control software for a prototype electric rail vehicle. The simulations caught three safety problems before anything was built for real.
- **Since January 2026:** the website, sign-in, billing, reporting and AI for an online membership business.

### Public tools

Most of my work runs inside a business, so most of my repos are private. These aren't:

- [claude-code-guardrails](https://github.com/TGabeCar/claude-code-guardrails): keeps AI agents away from secrets and risky commands
- [mcp-sqlite-explorer](https://github.com/TGabeCar/mcp-sqlite-explorer): lets AI query a database without being able to change it
- [evalkit](https://github.com/TGabeCar/evalkit): tests for prompts, so a model change doesn't quietly break things
- [tokenscope](https://github.com/TGabeCar/tokenscope): shows where AI usage and cost go

### How I work

Small steps, with a way back. If I fix it, I write down how. I use AI for almost everything, and I check what it gives me.
