---
title: "Not Every Cloud Outage Is an Attack: What Microsoft Said About Azure Storage"
slug: microsoft-azure-storage-outage-december-2026
category: Cloud
tags: Azure, Microsoft, Outage, Cloud, Status Page, Incident Response
excerpt: Microsoft's December 13 Azure storage outage came with a status page that shows the cause, the timeline, and the early finding that it was not a cyberattack.
date: 2026-12-15
---

![Flowchart: your service is down, open the vendor status page, does it name a cybersecurity event? No leads to tracking the timeline and checking your own dependencies; Yes leads to following the vendor's security steps, then patching and rotating keys](assets/images/microsoft-azure-storage-outage-december-2026/outage-or-attack.svg)
*When a service goes down, the vendor's status page decides your next step.*

On Sunday, December 13, parts of Azure Storage stopped responding in several regions. Apps that save files or data there slowed down or failed. Microsoft's status page explains what happened.

**An outage and an attack can look the same from your dashboard, so read the cause before you act.**

### What happened

- **Start.** About 17:20 UTC on December 13, storage failures began across several Azure regions.
- **Cause.** Microsoft said a background program called RDAgent, which manages the servers under Azure Storage, was "unexpectedly terminating or failing to start." Later, Microsoft reported "indications of memory corruption" in that program, and linked it to a recent software or configuration change.
- **Fix.** Microsoft paused deployments at 19:20 UTC. It then tested a recovery step that restarted the program, and expanded it by 23:46 UTC.
- **End.** Normal service returned at about 04:30 UTC on December 14.

:::break

### Was it an attack?

> "During the early stages of our investigation, we found no evidence that this incident was caused by a cybersecurity event."
> ~ Microsoft Azure status history, December 13 to 14, 2026

That was Microsoft's early finding. Its later update named a software fault, not an attack. Treat the cause as preliminary until the full Post-Incident Review is published.

### A second disruption the next day

On December 14, from 10:55 to 16:00 UTC, some Azure DNS customers in West Europe saw intermittent name-resolution failures. Microsoft said some DNS resolver nodes became unhealthy, and services that depend on DNS, including Entra ID, were affected.

Times of India also reported a West Europe networking issue for Microsoft 365 under incident MO1591835. Treat that as a separate report until Microsoft links them.

### Keep the two Microsoft stories apart

Reuters also reported on December 14 that AI-powered hacks reached NASA and other government bodies through a flaw in Microsoft's IIS web server. Microsoft's own Azure report says the storage incident was not a cybersecurity event. No source I checked links the two.

### These are initial findings

This outage is one event, and the cause may change in Microsoft's final report. Your own risk depends on which Azure services your apps use. Check your own dependencies before you draw a conclusion about your systems.

### Your move

Open the Azure status history page today, and list every app you run that depends on Azure Storage. Send that list to the person who owns your cloud account, and ask them which one would stop first.
