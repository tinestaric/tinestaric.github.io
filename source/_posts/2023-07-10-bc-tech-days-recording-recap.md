---
layout: post
title: "BC Tech Days Recordings Recap"
date: 2022-07-10 08:00:00
comments: false
categories: bctechdays
image: /images/bctechdays2023.svg
---
Another edition of BC Tech Days has concluded. Unfortunatelly I couldn't make it this year, but "luckily all sessions are recorded!". <br><br> That's what we all say, but who then actually takes the time to watch any of them? Not many. <br><br>We all love learning new things, but it's not really surprising that it's hard to find the 29 hours to watch all the sessions and the keynote recording.<br><br> This year, that's exactly what I did. I went through every recording, and wrote a summary of each session, to give everyone who missed the live event a better understanding of what was actually shared and give you an easier time deciding which of the recording you want to watch. I've grouped the sessions, to make it easier for you to find the sessions worth watching if you're only interested in a specific area.

## List of sessions
### [Opening Keynote](#opening-keynote-1)
### AI 
- Microsoft Presents: Introducing Microsoft Dynamics 365 Copilot
- Smarter Apps in Less Time: Copilot and ChatGPT Integration for BC Developers

### Power Platform
- Microsoft Presents: What's new in Power Platform development: Power Automate and workflows
- How to connect Power Virtual Agent and Business Central
- Connecting to Dataverse: do's, don'ts, and how not to make all your data public by accident
- Microsoft Presents: Introducing flexible Power App solutions for Business Central

### Integrations
- API best practices
- Azure Functions Deep Dive for Dynamics 365 Business Central developers: present and future

### Upgrade
- Microsoft Presents: What's new in cloud migration and upgrade
- [Challenges and Best practices for upgrading to the latest Business Central on Cloud](#challenges-and-best-practices-for-upgrading-to-the-latest-business-central-on-cloud)

### Client
- Microsoft Presents: What's new in Business Central clients for AL developers
- Microsoft Presents: Ease permission management in your applications, levering the latest permission system enhancements
- Business Central Reporting demystified

### Maintainance
- Feature Management for Continuous Delivery
- Microsoft Presents: Unlock the Power of AL extension toolset: A detailed overview of AL code debugging and navigation
- Testability - The Hammer and the Nail
- Microsoft Presents: Demystifying AppSource development
- Microsoft Presents: Locking in AL: Runtime and explicit AL control

### Coding
- Microsoft Presents: What's new in AL
- The System App in examples. How to develop more with less lines of code
- The Power of Interfaces: Unleashing Their Full Potential in AL

### Interesting
- Experiments for BC - Wasm? Codespaces? Linux? Wtf!
- Microsoft Presents: Lessons learned from migrating to .NET Core

## Opening Keynote
### Presenters: Vincent, Evgenij and Steffen <br>
The keynote consisted of Microsoft sharing their focus in the upcoming months, which is obviously AI, showing off what they've shipped in the most recent release wave. As it has become the norm, they had the "From the Lab" sections, where they share what's in the workshop for the future. I really liked the thought that Evgenij shared, that 6 months ago, at the previous TechDays, Vincent showed some cool new features in the Lab section, saying that these may or may not end up in the product, and now, the customers can already use them.

Vincent showed the video about the copilot in Business Central, talked about Microsoft's vision for the feature, and the general pros of BC.

Evgenij demoed the Analysis mode, Power Automate flows from BC, Adaptive Cards for sharing in Teams, External Business Events, demoed the Power App example that connects to BC, and showed how AL developers can start playing around with Azure OpenAI.

Steffen shared the updates for developers, the new AL Explorer, code actions for transitioning to the new page action syntax, demoed the copilot for writing code, using AL-Go for GitHub for CI/CD, and AI in Business Central Telemetry Power BI App.

Vincent took the stage again, to share where we're at with the Open-Source BaseApp project, move to the Application Foundation component, Base App structure, and moved on to the "From the Lab" section. Now these "may or may not come to the product", but here's what was presented: introduction to namespaces in AL, Copilot X and its chat feature for code explanation and unit test proposals and page step recording for automating UI interactions. He then shared what the investment areas are for future releases, and announced the Developer Certification that's coming soon (fall 2023).

## Challenges and Best practices for upgrading to the latest Business Central on Cloud
### Presenters: Stefan and Nemanja<br>
Stefan and Nemanja took the stage to present why and how to move to the cloud and what challenges we can expect during the process.

They showed when the right moment to upgrade is, paying attention to whether your version is not supported, if you want the new features, if the code base is easy or difficult to upgrade, how big your database is, how important the customizations are for your business processes, and whether add-ons are already SaaS supported or if the WebClient is "good enough" for you.

They showed the difference between migration path from a classic client from a previous BC version to the Cloud, and the full process of C/AL to AL code upgrade, conversion to extensions, and data migration.

The most common issues they encountered during the upgrades are server files, DotNet, keys, modified standard functions, report dataset modifications, modified table relations, system tables, direct printing, SQL access, RunOnClient, and obsolete functionality.

For practical DotNet re-implementation tips in use-cases like XML, Stream, HTTP, TempBlob, and others, they shared examples that you can find at: https://bcility.com/bctechdays/

Once the upgrade is complete, the most important parts to verify are pages, reports, data, master data input, and running the automated tests.

They emphasized the limits that extensions bring, as not every property can be extended compared to code customizations of NAV.

The key takeaway is that the complexity of customizations determines the best approach, whether it's targeting the cloud directly or opting for an intermediate step like staying on BC OnPrem. With the Universal Code Initiative imposing penalties for non-optimized code, there is a growing motivation to become SaaS ready.