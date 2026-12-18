---
layout: post
title: "Letting It Crank"
tags: [flux, ai, workflow, architecture, rust]
summary: "In July I said I'd stop reading the Flux code and just let the agents crank. Flux got really good. Then an overnight run burned my last Fable reset and got almost nowhere, and adding a branch list to one button touched 34 files. Here's where the experiment failed."
---

I've been doing a massive push on Flux, starting at the end of November.

I've been jumping around a lot between side projects. I got to take a month off from work, a benefit from the job, and I [spent it in Korea](/2026/09/28/phoning-it-in/). During that month I did a lot of work on my game engines. I'd mentioned I was starting [a C++ Vulkan engine](/2026/09/30/rip-off/), as if I needed another side project, and I put a lot of work into that in October.

Then, I don't know why, I decided to pick up Flux again.

Flux was last on this blog in July. I had a plan, I'd lost interest, and I said I was going to just [let it crank](/2026/07/13/nightcap-lets-crank-it-up/): stop reading the code and let the agents build. I even wrote, "I do not care how bad the code is when it gets there."

That's what I did. I lost interest again for a while, but when I picked it back up, I kept letting it crank.

### What got built

I made some really good progress. Tabs that work great. A tabs sidebar, plus a shorter icons-only sidebar with a little progress indicator that tells you when your agent is thinking. A lot of quality-of-life work on the blocks: right-click to copy, rerun your last command, stuff like that. Themes. A command palette.

I'll show all of that in a video later.

### Three weeks of Fable

Here's where I really messed up, and this is the danger.

Anthropic gave us two Fable resets to use before March. I decided to spend both on Flux, and I burned through basically three weeks of Fable.

And I was making really good progress. But because I wanted Flux to be a real project, I kept adding process: more tests, end-to-end tests, self-reviews, Grok reviews. I never stepped back and looked at the workflow as a whole.

The last reset was earlier this week. I planned out the next features and set it to crank through them overnight, Monday into Tuesday. The main one is a diff review panel, a place to review your Git changes, very similar to what Warp has. Plus some other things on my roadmap that a real terminal needs.

I woke up early Tuesday, before the gym, and checked. It had hardly gotten anywhere.

I couldn't figure out why, but I didn't dig in. I figured it would be done by noon, so I let it run while I was at my day job. After work I looked again, and it still hadn't finished anything.

I was shocked. It was only Tuesday, my Fable and a lot of my Opus were already worn down for the week, and this was my second and last Fable reset.

That's when I started getting desperate. It was just too ridiculous. So I started yelling at my agents, asking why it was so slow when it was running all this work in parallel. The answer: each branch was taking two to five hours. Every branch went through multiple rounds of Fable and Grok reviews. It had also built a check chain that took forever: my pre-commit hook had bloated to something like 15 to 20 minutes. And Claude had set it up to run six branches at a time, so my computer was chugging through six of those at once.

None of that worked.

I quit that session and opened a new Claude to audit the workflow and fix it. The new one was still slow, and it was still spinning up worktrees. I just deleted one of Claude's temporary worktrees, and I think it was something like 200 gigabytes. Mostly Rust build artifacts, plus screenshots. Gigabytes and gigabytes, six or seven worktrees at a time.

So I brought in Grok to audit Claude, and that's where I am right now. Grok has cleaned up the workflow and cleared out a lot of that junk. The tests are still there. But Grok doesn't build out in worktrees. It does one thing at a time.

I'm still working out a better workflow for Flux. My website and mobile apps have pre-commit and pre-push hooks and lean on GitHub CI, and I'm trying to make Flux work more like them. We'll see how that goes.

So that's the first failure. I let it go too far because I wasn't auditing the workflow. I've built a good workflow on my other projects, and I had Claude copy it for Flux, but I never checked what it actually built. I thought it matched what I'd been running Sunday and Monday. It didn't. That's where my judgment needed to come in, and I paid for it in tokens.

### The code

The second failure is about the code.

I'm still trying to decide how much we should care about code. That's why, on this project, I was okay letting Claude crank and build it however it wanted.

Uncle Bob says you shouldn't care about the code. Well, no, that's too strong. He doesn't say that. He says you [have to care about the architecture](/2026/07/07/blade-runners/). And I wasn't. I'd already seen this in October, when AI [put everything in main](/2026/10/02/everything-in-main/) on my Vulkan port.

I do still care about architecture. Maybe not every line, but the architecture. When I looked at the code, I saw a massive amount of bloat from building out these features, and I didn't like it.

Here's one example. Adding a branch list to one button touched 34 files across six of my Rust crates,[^button] so all six had to recompile. That's one of the costs of bad architecture, especially in a compiled language like Rust. It isn't acceptable.

So I have Grok doing a refactor, pulling things apart the way I would. Flux isn't a game engine, but game engines are where I understand architecture best, so I'm structuring it like one. There's an OS layer at the bottom, like a game engine has. Above it there's one engine. A game would have a bunch of scenes; Flux effectively has one, so I'm treating the engine as a view controller that builds the UI views from whatever the inputs are.

I went back and forth between two options. One, have Grok or Claude do a full rewrite in the architecture I want, pulling in current code where it fits. Two, refactor piece by piece, since we have the tests. It's doing the piece-by-piece version right now, but I'm fully prepared to end up doing the rewrite.

### Guardrails

Both failures are related: right now, my judgment still has to be in the architecture.

The workflow failure is easy to see. I let the agent design the workflow, then let it run overnight without checking it. The code is less clear. I don't know yet if it matters. My hunch is that it does, especially when a small change recompiles crates that didn't need to change.

So that was the longer-term experiment: just let it crank. I still think that might be fine. But you have to put the guardrails in, and the guardrails are good architecture from the start.

That's what I did with the mobile apps for my other side project. Build the boundaries and seams between your components and a decent flow for how the app works, and AI will follow it. You have to watch it a little, but AI is very good at following patterns that are already there.

Flux didn't have any patterns to follow. I've said before that [I'm not experienced with Rust](/2026/04/25/nightcap-twenty-one-posts-deep/), and I'm not experienced with terminals either. The only desktop apps I've really built are Windows apps, and those were game engines. So even when I read this code, I didn't connect it to the architecture I know the way I should have.

The point is, it didn't work.

Maybe the code doesn't matter as much as I think. The product is getting really good: Flux is usable, and it doesn't have performance issues. Yet touching 34 files and recompiling six crates to add a branch list to one button is not the way to go.

That's what I mean when I say it failed.

### What's next

For now, I'm improving the architecture and I'm going to keep going on Flux. I'm having fun with it.

It's definitely more than a terminal, the same way Warp is more than a terminal, because that's how I want to use agents. I run agents in my terminal, across a lot of tabs. In iTerm I usually end up with multiple windows, but once I can group tabs (which I'm building), I won't need them. I also want to look at my code. I can do that in VS Code, or I can build it into Flux. We'll see where that goes.

I'm still working on the Git diff pane, so I can see the actual changes per file. But VS Code already does a lot of that, so right now I'm focused on making the terminal itself better.

I'll probably make a YouTube video showing some of these changes and post it later.

See you, space cowboy.

[^button]: To be fair, a branch list is a real feature, not a one-line tweak, so it had to reach into the Git code. It was still too big: 1,086 lines added across 34 files, in six of the twelve crates Flux had that day.
