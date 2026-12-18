---
title: "Part 1 of 2: Microsoft Outages Repeat the Same Five Patterns"
slug: microsoft-outage-patterns-part-1
category: Cloud
tags: Azure, Microsoft 365, GitHub Actions, Copilot, Outage, Incident Analysis, Resilience
excerpt: I read eleven Microsoft-linked outage reports from the past year, and most came from a change, spread through a shared service, and worsened by retries.
date: 2026-12-15
---

![Grid of eleven Microsoft-linked incidents against five patterns: change or rollout, shared dependency, retry or overload, health check, and multi-region spread](assets/images/microsoft-outage-patterns-part-1/incident-patterns.svg)
*Eleven incidents, five patterns. A dot means the report names that pattern.*

Microsoft's cloud and its products have had many outages in the past year. Each report names a cause, and the causes repeat.

**Most of these outages started with a change, spread through a shared service, and were made worse by retries.**

### The five patterns

- **Change or rollout (8 of 11).** A config change, a deployment, or an update caused the failure. The Azure Front Door outage on October 29, 2025 came from an inadvertent configuration change.
- **Shared dependency (11 of 11).** Services depended on one storage system, one DNS resolver, one cache, or one gateway. When that part failed, every service on it failed too.
- **Retry or overload (7 of 11).** Clients retried failed requests, and the retries overloaded the service. GitHub's October 30, 2026 Actions incident involved a retry storm that failed about 90% of connection attempts.
- **Health check (5 of 11).** Automated health checks marked healthy servers as unhealthy, and the servers restarted in a loop. On September 29, 2026, an Azure OpenAI health check depended on a database connection, so it kept restarting servers.
- **Multi-region spread (5 of 11).** The failure crossed regions. In the November 2026 Microsoft 365 outage, automatic traffic redistribution spread the failure worldwide, according to the final report.

:::break

### What it means for GitHub Actions and Copilot

GitHub is not a separate island. Its October 30, 2026 Actions incident was caused by maintenance on a network gateway that linked GitHub to Redis clusters in an Azure region. A problem in one cloud can reach a developer tool that looks unrelated.

> "More generally, consider evaluating the reliability of your applications using guidance from the Azure Well-Architected Framework."
> ~ Microsoft Azure status history, September 30, 2026

### What the sample does not show

These eleven reports come from status pages I could read, and they are not every outage. Coverage for early 2025 and early 2026 is thin, so the two-year picture is partial. I tagged each report myself, and another reader might tag one differently.

### These are initial findings

The patterns are a starting point, not a full map of Microsoft's failures. Your risk depends on which services your team uses and how they connect. Map your own dependencies before you decide anything about a vendor.

### Your move

Write down the five services your team uses most, such as Entra ID, Azure Storage, DNS, GitHub Actions, and Copilot. Next to each one, note what breaks in your work if it stops for two hours. Share the list with the person who owns your cloud account.

Part 2 turns these patterns into a resilience plan that does not rely on one provider.

For the December 13 incident in detail, read [the Azure Storage outage report](microsoft-azure-storage-outage-december-2026.html).
