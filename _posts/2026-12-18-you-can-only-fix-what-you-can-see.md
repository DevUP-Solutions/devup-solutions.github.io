---
layout: post
title: "What did we leave open in Azure?"
description: "We found 28 endpoints that accepted unauthenticated requests. Here is how to check your own Azure services for open endpoints, direct access and static keys."
date: 2026-12-18 09:00:00 +0100
categories: [Helium, Security]
tags: [Azure, API Management, Security, Managed Identity, Governance, Health Check]
author: "Mattias Lögdberg"
comments: true
---

A customer asked us to look through their Azure subscriptions. They were a bit worried about what we’d find.

We found 28 endpoints that accepted requests without authentication. We also found static keys in use across the environment, and network access had been set up differently from one service to the next.

The first question I’d ask about those 28 endpoints is how many we meant to leave open. I can see how some of them end up that way. Another team needs to test an integration, so you open an endpoint for them. The integration goes live and everyone moves on. Who goes back to check whether that endpoint still needs to be public?

## What happens if a key gets out?

In November, Microsoft reported attackers using automation to find exposed secrets and using stolen application credentials to access Azure resources. That same month, the Azure API Management advisory left teams working out which credentials they needed to rotate and which integrations depended on them. [Microsoft’s report on exposed secrets](https://www.microsoft.com/en-us/security/blog/2026/11/05/threat-actors-use-agentic-ai-tooling-to-find-and-abuse-exposed-secrets/) · [Our API Management advisory post]({% post_url 2026-11-24-azure-api-management-advisory-fix-the-configuration %})

Say one of your keys ends up in a repo. What does it open? Who else uses it? What would you test after rotating it?

Depending on what you log, you might see when a request came in and where it came from. If three applications share the same key, the key itself can’t tell you which one made the request. And if you only know about two of those applications, you might find out about the third when you rotate it.

That’s one reason I’d go back to the connections we said we’d move to managed identity. Where it’s supported, you can give the application its own identity and scope the access to what it needs. Then you can test the connection, check whether anything else still uses the old key, and retire it.

![Example of a Function App identity with Storage Blob Data Reader scoped to one container, compared with Contributor on the resource group.]({{ '/assets/images/azure-function-app-permissions.svg' | relative_url }})

## Pick one Azure service and check it today

Take an App Service, Function App or API you already know. Give yourself 15 minutes to answer three questions.

1. **Can someone call it without signing in?** Check which routes accept anonymous requests and whether you meant them to.
2. **Can callers reach it directly?** If you expect requests to go through API Management or another gateway, check whether callers can also reach the backend.
3. **Which keys does it still use?** Find one connection that uses a static key. Work out what the key can access, who else uses it and whether that connection can move to managed identity.

If I know which application I’m worried about, I’d start there. Across several subscriptions, I’d use Helium to get that first list. Which App Services still have public access enabled? Which API Management backends still use API keys? Once I have the resources in front of me, I can go to the team with a specific question. After they’ve made and tested a change, the next scan can show whether the Azure configuration changed as intended. If you need help with that first pass, that’s what we do in an [Azure Health Check](https://www.devup.solutions/campaign/azure-health-check).

We also found a few Azure services the customer no longer needed. They’ve since shut them down, and the savings over a year will more than cover the cost of the health check.

If an application came to mind while reading this, open it today. Pick one thing you said you’d fix after go-live. If you can fix and test it this week, do it. If you need another team, agree who owns it and put a date on it.
