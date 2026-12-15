---
title: "How I Turned an Old Android Tablet into a Dashboard for Two Laptops and Three AI Assistants"
summary: "I wanted to know which laptop could handle another job and how much of my AI subscriptions I had left. Getting both answers onto an old tablet took a little detective work."
date: 2026-12-13
draft: true
authors:
  - me
tags:
  - AI Research Assistant
  - Coding
---

At one point while building this dashboard I asked Codex why Zed, the editor I use to write code, was taking up between 50 and 99% of my laptop's processing power. I only had a few conversations open with AI assistants. What could possibly be taking up that much of the CPU?

It turns out that one of those conversations had started a Python program to run a series of trials. In the few seconds we measured, the program was using about 61% of the laptop's processing power. Zed itself was using about 2%. Windows was counting the work Claude had started under the editor I'd used to ask for it.

<!--more-->

## Which laptop should I use?

I work on two Windows laptops with two additional monitors, a switch that lets me share peripherals between the computers, and Microsoft's Mouse Without Borders so I can move the cursor from one computer to the other. I also work on the same set of projects on both machines. It's easy enough to start a job on one laptop and move over to the other to work on something else.

The complication is that I can run out of two different things. If a Python program is tying up most of the processing power or memory on one laptop, I can run the next one on the other. If I've used up my Claude allowance for the next few hours, moving my mouse over to the next screen and opening Claude on the other computer won't help. I'm still using the same subscription.

I've [written before about how I divide up research tasks among AI assistants](/blog/reference_checker/). Sometimes I'd like to know how much of my weekly allowance I have left before deciding which one to use. And with two computers and all that screen space, my solution was, of course, to add another screen.

I had an old Android tablet that I could leave plugged in on my desk. I wanted to glance down at it and see how busy each machine was, how much of my allowance I had left with Claude, Codex and Gemini, and when each limit would reset.

## How do you ask an AI how much you can still ask it?

One of my first questions was whether I'd end up using some of my quota just to keep asking how much I had left. Fortunately, there's already a little open-source project called [Quota Desk](https://github.com/isanchez-aguilar/quota-desk) that can collect usage information from the coding tools I use. I asked Codex to help me try it out.

We got readings for Codex and for Google's Gemini models through Antigravity. Claude's card stayed blank. I opened a new Claude conversation in Zed, refreshed the quotas, and still had nothing. Then I started Claude Code in a terminal window in the very same editor. Up came both numbers.

The difference was where Claude was sending the information. In the terminal, Claude Code can pass the percentages to a little program that draws a status line at the bottom of the window. Quota Desk could pick them up there. I usually work in Zed's conversation panel, though, and I liked the features I'd lose by moving all those conversations to the terminal.

Zed lets you look at the messages going back and forth between the editor and the assistant. I opened the log and found a long list of updates, most of which didn't say anything about my quota. Then I spotted one that had several plausible answers to the question of how much I'd used.

| What I saw in one update | What it measured |
|---|---|
| 201,371 out of 1,000,000 | How much information the current conversation was taking up in Claude's working context |
| 14% | How much of my five-hour subscription allowance I'd used |
| 7% | How much of my weekly allowance I'd used |

The two numbers I wanted were already coming through with the replies. We put a small program between Zed and Claude that passes the messages along and saves those two readings and their reset times for Quota Desk. I can keep using the conversation panel, and there's no need to send Claude an extra question. The tradeoff is that if I haven't used that connection recently, the reading can be old. That's why there's a time stamp under each assistant.

## The graphs worked for half a second

The rest seemed fairly straightforward. Each computer reports its CPU and memory use every five seconds. One laptop combines the readings with the quotas and serves a web page over my home network. I opened the page in Chrome on the tablet, and there were all the numbers. I asked Codex to add some colored bars so I could read them from my chair.

Codex checked that the page contained the graphics. I refreshed the tablet. Just text. We tried a fresh link and thicker bars. Still just text.

Then I noticed that the bars *did* appear, for about half a second each time I hit refresh. The laptop was sending a perfectly good page with the bars on it. A second bit of code running in the browser was promptly replacing them with the old text display. We took that step out and let the laptop draw the whole page every time. The bars stayed put.

Now I can also tap **Trend** on either laptop's card to see the last 15 minutes. If I look down and see 95% CPU, I can check whether I just happened to catch a brief spike or whether the computer has been busy for the last quarter of an hour. To find out *what* it's doing, I still have to look at the processes running on that machine.

Chrome was still taking up a good chunk of the tablet with a row of tabs and an address bar. I only needed the address bar once, when I typed in the address. Now I tap **Fullscreen** and get that space back. Every five seconds the browser replaces just the cards, so I can leave the dashboard up all day and switch between bars and graphs without bringing the tabs back. If I reload the whole page, I have to tap **Fullscreen** again.

## What happens when I unplug the laptop?

I wanted to leave the tablet running all day. That got a little less convenient when I realized I also had to remember which terminal windows I could close. When the second laptop stopped reporting, I could still see its old numbers on the tablet. Now a laptop that hasn't checked in for 15 seconds shows up as offline, and Windows starts the programs in the background when I sign in.

Then I unplugged the Ethernet cable. My laptop could still get online over Wi-Fi, but the two connections had different addresses on my home network. I'd given the tablet and the second laptop directions to the Ethernet address. I'd even told the dashboard to start up at that particular address, which it couldn't do anymore.

The updated setup lets the dashboard listen on either connection on my home network. I can give the other devices the computer's local name, provided they can look it up on the network. The tablet also keeps the last readings on screen with a disconnected message while it tries again. I'm much more interested in knowing that a reading is ten minutes old than in seeing a perfectly drawn graph of it!

## Trying it on your own desk

I put [Desk Dashboard on GitHub](https://github.com/AaronScherf/desk-dashboard) with instructions for setting up the computers and keeping the tablet awake while it's plugged in. You can start with just the hardware readings. If you use the supported coding assistants from a terminal, the same setup should work whether you write code in Vim, IntelliJ or Zed. The extra program I used for Zed's Claude conversations is still specific to my setup and lives outside the public project.

The dashboard is meant for a trusted home network. Anyone who can reach the page can see the readings. The tablet just needs a browser.

I'm curious how other people who run several jobs at once keep track of them. If you had room for one more number on that little screen, what would you want to see?
