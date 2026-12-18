---
title: "Part 2 of 2: A Resilience Plan That Does Not Rely on One Provider"
slug: microsoft-outage-resilience-part-2
category: Cloud
tags: Resilience, Architecture, Azure, Microsoft 365, GitHub Actions, Hybrid Cloud, Incident Response
excerpt: Build a plan around the five outage patterns, so the work that matters keeps running when any one provider has a bad day.
date: 2026-12-15
---

![Three tiers: tier 1 has a tested fallback, tier 2 degrades gracefully, tier 3 waits for recovery; a notification path sits outside all three](assets/images/microsoft-outage-resilience-part-2/resilience-tiers.svg)
*Three tiers, one notification path that does not depend on the systems that fail.*

Part 1 showed [five patterns](microsoft-outage-patterns-part-1.html): change, shared dependency, retries, health checks, and spread. This part turns each one into a design choice, without blaming a vendor.

The goal is to decide what your team keeps working when a provider has a bad day.

**You cannot prevent a provider's outage, but you can decide which of your services must keep working when one fails.**

### Step 1: Map what depends on what

1. List every service your team uses, including Entra ID, DNS, storage, GitHub Actions, and Copilot.
2. For each one, write the other services it needs to work.
3. Draw the shared parts: the DNS resolver, the identity service, and the storage account that many services use.

### Step 2: Sort them into three tiers

- **Tier 1: stop the business if it fails.** Keep a tested fallback, even a manual one.
- **Tier 2: slow down if it fails.** Degrade gracefully, and tell users what is missing.
- **Tier 3: can wait.** Accept the delay and document it.

:::break

### Step 3: Fix the five patterns in your own code

- **Change.** Roll out your own changes in stages, and keep a freeze during your peak hours.
- **Shared dependency.** Cache what you can, so a short outage does not stop your users.
- **Retry.** Retry with exponential backoff and random jitter, and cap the number of attempts. Microsoft's own post-incident review recommends this pattern.
- **Health check.** Do not restart a server because a database it calls is slow. Check the server itself.
- **Spread.** Keep tier-1 data in a second region, and test that failover works.

### Step 4: Decide when a hybrid setup is worth it

A second provider adds cost and skill requirements. Use it only for a tier-1 service where an outage costs more than the extra work. For everything else, a second region and a tested fallback are usually enough.

### Step 5: Keep the alerts outside the thing that fails

If your status alerts run on the same platform as the service, they can fail with it. Send your team alerts through a second path, such as a mobile push service or a phone tree.

### These are initial findings

This plan is a starting point, not a guarantee. The right tiers depend on your customers, your budget, and your staff. Test the plan before a real outage tests it for you.

### Your move

Pick one tier-1 service today. Write its fallback on one page: what the fallback is, who runs it, and how long it takes to switch. Then turn that dependency off in a test environment for 30 minutes, and note what breaks.

Share the one-page fallback with the person who owns that service, and ask them to review it this week.
