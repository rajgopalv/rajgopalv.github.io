---
title: "I've Gone Ad-Free. Mostly…"
description: "Blocking ads and trackers at the DNS level with AdGuard Home, a Raspberry Pi, and Tailscale — and what it actually stops."
pubDate: 2026-12-10
tags: ["privacy", "networking", "self-hosted"]
---

My phone tracks me. My laptop tracks me. I got tired of asking nicely, so I set up my network to just say no.

I already run an ad blocker in Chrome on my desktop. Great browser, zero help on my phone, my TV, or any other app that feels like loading three trackers before it loads a button.

So I stopped blocking ads in the browser and started blocking them at the front door: DNS.

## Blocking before the knock

Every time an app or site wants to reach a server, it first asks DNS to translate a domain name into an address — a knock before the door opens. Ad and tracking domains are no exception. Catch that knock and refuse to answer it, and the connection never happens. No request sent, nothing to collect.

I set up [AdGuard Home](https://adguard.com/en/adguard-home/overview.html) as my own DNS server on a Raspberry Pi. It checks every query against a list of known ad and tracking domains. Known-good queries get resolved like normal. Known-bad ones get politely told to get lost.

![Diagram: apps and browsers query AdGuard Home, which either resolves an allowed domain to an IP address, or returns a blocking response for a blocked one](/images/adguard-flow.svg)

> The part that actually sold me: this covers every app on every device pointed at it — no extension to install per browser, per phone, per smart TV.

## Taking it on the road

One catch: my DNS server lives at home, and I don't. Switch to mobile data or a coffee-shop Wi-Fi, and I'm back to square one — trackers waving me through with a smile.

Carrying the Raspberry Pi around was never going to happen. So instead I carry a tunnel back to it.

I used [Tailscale](https://tailscale.com/) — a VPN that's free for personal use and just quietly connects my devices into their own private network, peer-to-peer when it can, relayed when it has to be. Right now it's just my phone and laptop; more devices will join the tunnel as I get around to it. I pointed those devices' DNS at the Pi's Tailscale address and flipped on DNS override. Now wherever I am, my DNS queries find their way home.

![Diagram: phone on cellular and laptop on Wi-Fi both route DNS queries through Tailscale to AdGuard Home running at home](/images/tailscale-flow.svg)

The Pi stays on the shelf. I was never trying to bring *that* with me.

## One day of saying no

In one day, AdGuard fielded **32,560 DNS queries** and blocked **6,176** of them — **19%**.

![Chart: one day's DNS queries vs. blocked ads and trackers, 19% blocked](/images/daily-stats.svg)

That's not "6,176 ads removed" — it's blocked *attempts*, including trackers that just keep knocking after the first no. But it's still a good day's work for a device the size of a deck of cards, running on just two devices.

## Mostly

DNS blocking works at the domain level, not the content level. If ads and content share a domain — looking at you, YouTube — there's no clean way to separate them, so don't expect this to touch video ads.

A few other honest gaps: trackers sent to domains that *aren't* blocked still get through. Apps that hardcode their own DNS instead of using the system's can route straight around the filter. And everything here depends on the Pi actually being reachable — if it isn't, my setup just falls back to the network's normal DNS rather than breaking the internet, which felt like the only sane default.

The desktop extension isn't going anywhere either — it still catches things in-browser that DNS blocking structurally can't. Between the two, I'm not ad-free. I'm just a much more annoying person to advertise to.
