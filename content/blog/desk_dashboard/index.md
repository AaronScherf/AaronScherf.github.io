---
title: "Building a Custom Dashboard to Track my Agent Quotas and PC Stats"
summary: "Avoiding sudden quota timeouts and overloaded RAM using open source tools and an old tablet."
date: 2026-12-13
draft: false
authors:
  - me
tags:
  - AI Research Assistant
  - Coding
---

TLDR: Try out my open source [Desk Dashboard](https://github.com/AaronScherf/desk-dashboard) to track PC stats and agent quotas!

While exploring a few research ideas, I noticed my laptop suddenly freezing up; I opened the task manager and saw something was using 99% of my laptop's processing power. I only had a few AI agent windows open in Zed, reviewing some articles, nothing memory intensive. What could possibly be taking up that much of the CPU?

It turns out that one of those agents had started a Python program to run a series of data exploration trials based on the research literature it found, trying to be "helpful". On other occasions, I've seen agents run large Python test suites that take up my entire RAM and hit out-of-memory errors before I can notice. A general workflow problem I've also had is hitting agentic quota limits suddenly, because I hadn't been tracking my ongoing usage and reallocating agent tasks appropriately. I needed a way to track my PC stats and agent quotas in one place, so I built a custom dashboard that shows everything in one place, that can run on an old Android tablet and act as my "Desk Dashboard".

<!--more-->

## Tracking my Laptop Stats and Agent Quotas

I multitask across projects a lot, so agentic workflows that let me brainstorm some plans in advance and then just monitor their progress throughout the day while working on other things are super useful. However, I don't have a top-end PC, just a couple of old laptops with limited CPU and RAM (not to mention a GPU), so hitting hardware limits can slow down or even crash my ongoing processes. Coordinating agents to keep track of my resource limits and monitor each other's behavior is quota-intensive; having six agents constantly checking on each other would waste a lot of tokens and slow progress. It's easier for me to serve as the "orchestrator", knowing when to prompt agents to implement processing intensive tasks so they don't conflict, but keeping my task manager open to watch my CPU and RAM usage was distracting. I also knew that my old backup laptop could take on some of this workload, since my project files are shared between them through common GitHub repos, but allocating tasks between them was another layer of coordination.

Separately, despite a lot of task routing optimizing in my agent protocols, I was still hitting sudden quota limits for the five-hour windows. I use Claude Code, ChatGPT Codex, and Gemini Antigravity, so I can easily route between them and avoid the limits, but doing so means knowing how close I am to the 5-hour limit per subscription. Running /usage or /status to check my quotas repeatedly was tedious. I found a great open source option on GitHub called [Quota Desk](https://github.com/isanchez-aguilar/quota-desk) for tracking agent stats locally, but I wanted to combine it with my PC stats, to have all the info I needed in one dashboard.

Finally, rather than take up precious monitor space just leaving a window open, I decided to repurpose an old Android tablet that I could leave plugged in on my desk. I wanted to glance down at it and see how busy each machine was, how much of my allowance I had left with Claude, Codex and Gemini, and when each limit would reset. 

The result is my simple [Desk Dashboard](https://github.com/AaronScherf/desk-dashboard), which queries both my laptops RAM and CPU stats as well as my agent quotas to display them in a single minimal dashboard view.

## Building the Dashboard

Building the app with Codex itself was fairly simple. Qouta Desk already had the infrastructure to check my agent threads for the quota limit info that is sent by each agent, whether I access them from the command line interface or in an IDE agent manager like Zed or IntelliJ. Adding a CPU and RAM tracker to each of my laptops was a simple Windows background process. My main laptop combines the readings with the quotas and serves a web page over my home network, initially built as a simple Node.JS page to visualize everything in simple bar graphs with a dedicated card per laptop or AI subscription. 

![Bars compare CPU and RAM use on two laptops. Below, Claude Code, Codex and Gemini show their remaining five-hour and weekly quotas.](desh_dash_bars.jpg)

I added a **Trend** button on either laptop's card to swap the bar graphs with line graphs tracking my computer stats for the last 15 minutes. If I look down and see 95% CPU, I can check whether I just happened to catch a brief spike or whether the computer has been busy for the last quarter of an hour. 

![Full-screen line charts show 15 minutes of CPU and RAM use. Both laptops have brief CPU spikes while memory use stays relatively steady.](desk_dash_graph.jpg)

I also added a **Fullscreen** button to hide the Chrome tab header, freeing up the extra space so my tablet can show just the dashboard. I set the Android tablet to kiosk mode in the Developer Options and just leave it plugged in showing the page. I can lock the tablet when I'm away from my desk, then log back in when I sit down and the dashboard is already there.

A few technical fixes made sure the background processes tracking my laptop stats restart when I turn on the computer or whenever the process crashes, so I don't have to manually restart anything. Another fix ensured the dashboard checks when my IP address shifts from connecting my laptop over my wired LAN cable or my home wifi, so unplugging my laptop doesn't break the dashboard.

## Trying it on your own desk

The whole "app" is available for free through my [Desk Dashboard page on GitHub](https://github.com/AaronScherf/desk-dashboard) with instructions for setting up the computers and keeping the tablet awake while it's plugged in. You can start with just the hardware readings or agent quotas. If you use the supported coding assistants from a terminal, the same setup should work whether you write code in Vim, IntelliJ or Zed. 

I did need an extra layer for tracking my Claude quota on [Zed](https://zed.dev/), since Claude doesn't integrate well with third-party agent managers; if you run Claude from the terminal in the CLI mode it works fine, but using it in a thread or other ACP might need an extension to track the quota.

The dashboard is meant for a trusted home network, so be careful about publishing IP addresses or connections to your subscriptions. Anyone who can reach the dashboard page over your network can see the readings and potentially intercept your data.

I'm curious how other people who run several jobs at once keep track of them. If you had room for one more number on that little screen, what would you want to see?
