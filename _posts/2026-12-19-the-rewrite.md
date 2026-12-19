---
layout: post
title: "The Rewrite"
date: 2026-12-19 09:00:00 -0800
tags: [flux, ai, architecture, rust, workflow]
summary: "A Flux update: the refactor I let the agents do piece by piece ran for hours and then gave up. So the old code is in a folder called old, and I'm rewriting Flux from a blank window, architecture first."
---

This is kind of a rehash of [Letting It Crank](/2026/12/18/letting-it-crank/), but it's an update, and I want to say it again: in my opinion, the let-it-crank workflow does not work. Maybe I'm doing something wrong. But it doesn't work.

### The refactor that gave up

Here's where we're at. I got some really good features out of Flux, but something about the code didn't seem right. (For scale: the old Flux is version 0.6.0, 861 commits, and the app crate alone had grown to 44,600 lines.)

So I asked Grok and Claude, trying to get multiple opinions: should we do a rewrite, or a refactor in place? Both kept saying refactor in place. That's the safer thing. It's not necessarily the better thing.

In the end, it couldn't do the refactor. It was the same story as before: it spent hours going piece by piece, and then it just gave up. I was very shocked. I still don't know why it couldn't do it.

In the end, letting it crank produced code that just wasn't very good. The same thing happened with the first version of my [Vulkan engine](/2026/10/02/everything-in-main/).

### A blank window

So now I'm doing the rewrite. I started up a new agent, put all the old code in an `old/` folder, and restarted the repo from a blank window, so that I can control the architecture.

Literally a blank window. Right now the new Flux is a white window and three crates: one for the OS side (the window and the event loop), one for the engine, and one for the renderer. The renderer doesn't know anything about the window system. In the old Flux, it did. That's the [game engine shape](/2026/12/18/letting-it-crank/) I talked about last time, and it's how both of my game engines work.

I keep saying I don't know if this is necessary, because I don't know if the code matters. But right now it matters to me. So I'm going to do my best to set up the architecture well from the beginning. Hopefully that puts guardrails in place, so AI matches the new features to it a little better later. We'll see how it goes.

### Cancun

It's about 5 a.m. on Saturday. I still have some Opus left this week and a little bit of Fable, and Fable resets at 2 p.m. today. I'm just going to keep working on it.

Tomorrow I'm headed to Cancun, for some fun at the beach over the holidays. Part of that fun will definitely be working this out. Hopefully I'll have a prototype back up by the end of the week.

See you, space cowboy.
