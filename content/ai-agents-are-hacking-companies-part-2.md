---
title: "Part 2 of 2: AI Agents Are Breaking In. Here Is How Companies Fight Back."
slug: ai-agents-are-hacking-companies-part-2
category: Security
tags: AI Agents, Cybersecurity, Credentials, Secrets, Zero Trust, Incident Response
excerpt: The fixes for AI-run break-ins are mostly simple. Here are the four doors to close, the release check, and the tickets each role can open this week.
date: 2026-12-14
---

![Flowchart: the release check. Write code, scan for secrets, test like an attacker, check the doors, ship. Four doors below: shrink, shorten, gate, watch](assets/images/ai-agents-are-hacking-companies-part-2/defense-pipeline.svg)
*The check that belongs in front of every release.*

Part 1 showed how an AI break-in works.

This part shows where to stop one.

**Rules are not enough. Limit what the data can do.**

### Four doors to close

- **Shrink.** Close every system that does not need the internet.
- **Shorten.** Replace permanent keys with ones that expire in hours.
- **Gate.** A person approves any money move or record change.
- **Watch.** Alert on sudden bursts, and cut access automatically.

### A developer's week

Most developers spend the week on tickets, pull requests, and a deadline.

Security work loses that fight unless someone names it as a ticket.

So the job is small: pick the card that matches your role.

### The developer's first hour

Open your repo and run **gitleaks** once.

It flags passwords and keys sitting in your code. Note every hit, then rotate the ones that are live.

### Test like an attacker

A yearly penetration test measures human-speed attacks.

Your team lead can book an automated scan of staging before each release.

> "Eliminating permanent, open-ended machine credentials in favor of short-lived tokens."
> FBI IC3, December 2026

### Why teams get stuck

**Nobody owns the robot.** A team adds an AI tool, and security never sees it. A Deloitte survey found 31 percent of UK generative AI users use tools their employer does not know about.

**Old paths stay open.** Basic authentication left on for publishing, or a deploy tool with broad access, is a door nobody watches.

### If a key leaks

Assume everything that key could reach is exposed.

Revoke it, rotate the secrets it touched, then check for unauthorized cloud changes.

### Your tickets this week

![Board: three columns for developer, team lead, and manager. Each has three ticket cards with an owner and a time estimate](assets/images/ai-agents-are-hacking-companies-part-2/ticket-board.svg)

### These are initial findings

These are the easy starting points, not the full list.

Every company builds and ships software differently, so the real work starts with your own systems and your own team.

### Your move

Pick one card from your column.

Open the ticket before your next standup, and send this article to the person who owns your deploy pipeline.
