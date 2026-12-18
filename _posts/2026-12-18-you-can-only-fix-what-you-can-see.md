---
layout: post
title: "What did we say we’d fix after go-live?"
description: "The Azure permissions, credentials and public endpoints we meant to revisit after release, and how to start closing those gaps."
date: 2026-12-18 09:00:00 +0100
categories: [Helium, Security]
tags: [Azure, API Management, Security, Managed Identity, Governance, Health Check]
author: "Mattias Lögdberg"
comments: true
---

In September, Microsoft wrote about an Azure incident where attackers used compromised application identities to delete resources, including a Function App and a Key Vault. What stuck with me was that the identities already had the Azure permissions needed to do it. [Microsoft’s incident write-up](https://www.microsoft.com/en-us/security/blog/2026/09/25/storm-3168-agentic-driven-cloud-attacks-using-compromised-service-principals/)

I can see how those permissions end up there. You’re trying to get an integration working, you’ve spent half the morning on access, and someone gives the application Contributor on the resource group. It works. You say you’ll come back and figure out what it actually needs.

Then it’s Friday, the release goes out, and everyone moves on. Six months later, the integration is still working. Who’s going back to look at the permissions?

## How long can we leave it like that?

In November, Microsoft reported that attackers were using automation to find exposed secrets and using stolen application credentials to access Entra tenants and connected Azure resources. The API Management advisory that same month left teams working out what was exposed, which credentials they needed to rotate, and what depended on them. [Microsoft’s write-up on exposed secrets](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/) · [Our API Management advisory post]({% post_url 2026-11-24-azure-api-management-advisory-fix-the-configuration %})

That’s the bit I keep thinking about. Someone can start using a stolen credential while we’re still trying to find the person who knows why the application has access in the first place. And that person might remember the release perfectly well. They just thought we’d fixed it by now.

## Pick the application you just thought of

I’d start with one Azure application where the team already knows there’s some work left to do. Open the App Service or Function App and look at three things.

- **What can its identity do?** If the application has Contributor on the resource group, find out what it actually needs. An app that only reads blobs from one container gives you a pretty clear place to start.
- **Where are we still using keys?** Check how the app connects to storage, databases and APIs. Pick one connection where you can move to managed identity and test it.
- **What did we open up for testing?** Look at the endpoints that are still reachable from the internet. Find out who calls them today and whether they still need that access.

![A Function App that only reads blobs can use Storage Blob Data Reader scoped to one container in place of Contributor on the resource group.]({{ '/assets/images/azure-function-app-permissions.svg' | relative_url }})

Some of those changes need a conversation with another team. Others are things someone can fix and test this week. Start with one where you know who owns it and how to check that the application still works afterwards.

## Where Helium helps

The part I want Helium to take off the team is going through Azure resource by resource just to find where to start. Helium checks the configuration every day and brings back findings tied to specific resources, with steps you can take. Maybe it’s an API Management backend still using an API key. Maybe it’s an App Service with public access enabled and nobody remembers why.

The team decides what the application needs, makes the change and tests it. The next Helium scan verifies the configuration. If you need that first pass across your subscriptions, that’s what we use our [Azure Health Check](https://www.devup.solutions/campaign/azure-health-check) for.

If an application came to mind while you were reading this, I’d start there. Pick one thing you said you’d fix after go-live and see how much work it actually is.
