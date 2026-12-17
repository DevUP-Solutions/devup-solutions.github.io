---
layout: post
title: "You Can Only Fix What You Can See"
description: "\"Are we affected?\" is an inventory question. What the November API Management advisory showed about having an overview of your Azure environment, and four questions to answer for every resource."
date: 2026-12-18 09:00:00 +0100
categories: [Helium, Security]
tags: [Azure, API Management, Security, Key Vault, Governance, Health Check]
author: "Mattias Lögdberg"
comments: true
---

In November, everyone running Azure API Management got the same question from their manager, their customer or their security team:

> Are we affected?

The short answer: if that question takes days to answer, the advisory is not your biggest problem. The missing overview is.

## What the advisory asked of us

On 22 November, Microsoft told customers about a security issue in the API Management Classic tiers. Microsoft had already closed it, on 19 November. What remained was our part: find the instances that were not network isolated, and rotate every secret they held or pointed to, including the ones in Key Vault. I wrote about the details in [Microsoft Fixed the Platform. The Configuration Is Still Ours.]({% post_url 2026-11-24-azure-api-management-advisory-fix-the-configuration %})

Rotating a secret is known work. There is a guide for it.

To get there, you first had to know:

- Which instances do we have, and on which tier?
- Were they isolated, with the right ports locked down?
- Which secrets do they hold, and which do they reference?
- Which systems do those secrets open?
- Who owns each of them?

None of those are security questions. They are inventory questions.

## Without the overview, every advisory becomes a project

Microsoft listed the potentially impacted resources in Azure Service Health, and that helped. But a list of resources doesn't tell you what a secret opens, or who can approve changing it.

So somebody starts a spreadsheet. Somebody else searches for the person who built the integration four years ago. When the work is done, the spreadsheet is forgotten, and the next advisory starts from zero.

I don't think this is carelessness. Azure environments grow one project at a time. Each decision made sense when it was made. Nobody was asked to keep the whole picture.

## This time it was API Management

Next time it will be another service. The questions will be almost the same.

For every resource, we should be able to answer four things:

1. **Is it exposed?** Who can reach it, and from where?
2. **What does it hold?** Keys, secrets, certificates, data.
3. **Who owns it?** A person or a team, not "the project".
4. **What did we agree it should look like?** Without an agreed target, nobody can say whether the configuration is wrong.

The fourth is the one I would push hardest for. A finding without a target is an opinion. A finding against something the team has agreed on is a task.

## A picture from last year is not a picture

Configuration changes every week. Somebody opens public access to test something. A key is added because the deadline is tomorrow. A documented environment starts to age the day the document is saved.

That is why we built Helium to check configuration every day. It shows what is configured, what should be fixed, and how to fix it. It does not tell you whether somebody has read a secret. For that, you still need your logs.

But it does mean that "are we affected?" doesn't have to start with an empty spreadsheet.

## Try it before the holidays

Pick one service you depend on. Set a timer for ten minutes and answer the four questions above.

If you make it, good. Do the next one in January.

If you don't, you have found your first task for 2027, and you found it in a quiet week instead of during an incident.

If you want help with the whole environment, that is what our [Azure Health Check](https://www.devup.solutions/campaign/azure-health-check) is for: prioritized findings, a ranked plan and a walkthrough with your team. It needs read-only access and one kickoff call, and most are delivered within 14 days.
