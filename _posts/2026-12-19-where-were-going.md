---
layout: post
title: "Where We're Going"
tags: [ai, rust, laravel, php, opinion]
summary: "Laravel just shipped a Rust version, built in about two months. If we don't write the code anymore, why would we keep trading speed and type safety for languages that were only ever easier for humans? Not a rant. Just how crazy the possibilities are right now."
---

These are my ideas, but they're not only mine.

Laravel is the PHP framework I use for my website side projects. On December 1 they released a beta of [Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust), and a day later a beta of [Laravel Go](https://laravel.com/blog/introducing-laravel-for-go). Laravel's [benchmarks](https://laravel.com/blog/laravel-rust-benchmark) say the Rust version is something like 18 times faster.[^eighteen] Granted, that's probably not really true for most apps. Your app probably isn't a game, and it probably isn't real time. But the exact number doesn't matter.

The key is this. I haven't started migrating, and a lot of people won't for a while. It isn't 1.0 yet, because there are still a lot of packages they're building for it, so probably not many people have moved. It's going to be a different system. But Laravel Rust got made in about two months. Taylor Otwell, who created Laravel, [wrote](https://laravel.com/blog/a-letter-to-the-laravel-community) that agents made it possible "to reimagine Laravel in two months instead of fifteen years."

I saw somebody joke about Rust recently, and about rewriting our stacks. It was clearly a joke. But I don't think people realize what's coming. Our work is going to be totally different. It's so hard to predict where we'll be five years from now, but this is a perfect example. There are a massive number of haters. But there's a perfectly good reason to go this way, and I think it's the correct direction.

### Why we picked the slow languages

PHP is slower than C++ or Rust. Python is slower. Pick your languages: they're all slower than Rust or C++. Kotlin isn't necessarily slower, since it compiles to the same JVM bytecode Java does. Whatever.

Swift is slower than Objective-C. When I wrote the SIMD math for my game engine, I originally wrote it in Objective-C. Then I tried it in Swift, and I ended up using Swift's SIMD, I think because then I didn't have to do the bridging. Writing code is easier in Swift, and safer, and that's awesome. But that's the opposite of the argument we care about now.

For the most part, though, it doesn't matter. I've written a full 2D game engine in Swift, with thousands and thousands of particles, and it runs at 60 frames a second. Swift isn't Bash-versus-C++ slower. And your banking app isn't real time.

SwiftUI does behave worse than UIKit. Again, in most apps it doesn't matter. But SwiftUI can redraw too many times, depending on what you're doing, and you don't have full control over when it draws.

I work at Meta. I don't work on News Feed, and I don't know the details, but this isn't a secret. Facebook [built its own Objective-C++ UI framework](https://engineering.fb.com/2015/03/25/ios/introducing-componentkit-functional-and-declarative-ui-on-ios/) to render News Feed back in 2015. Think about an app that complex: lists that need updating from multiple API endpoints, or multiple connections, in parallel. Comments refreshing in real time. Things updating and resizing when you don't control when or how. People still prefer screens like that in Objective-C and UIKit, because you get better control, and there SwiftUI is much slower. If you think that's not true, and you think you can write something better, please apply at Meta.

The reason it was fine that they're slower is that they were supposedly easier to learn and easier to work in. Especially the interpreted languages: you don't have to recompile a binary every single time.

But this goes back to my [slop post](/2026/12/19/theres-always-been-slop/), about creating and about whether we even read code. The fact is, if you're on the cutting edge of AI right now, you're probably not writing code. I don't write code by hand anymore. I haven't for basically all of 2026. I've had AI write tons of code for me. Flux alone is something like 147,000 lines of Rust.[^lines] A lot of that is tests. And all of it was written by AI. That's the point: I didn't write it.

So if we don't write code anymore, why do we care? Why would we trade speed of execution, or compile-time safety, for a slower, less type-safe language?

In my opinion, we wouldn't, and we shouldn't. That's obviously the same argument Otwell is making. When he [introduced Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust), he wrote that "humans will increasingly neither write nor manually read application code at scale. In that world, strong guardrails, strict compilers, and batteries-included conventions matter more than ever."

I just think that's correct.

### Is it slop?

Some people on Hacker News have already called Laravel Rust's code slop. Otwell's own letter says it's "not a 'slop fork.'"

I argued with AI about this, and my answer is: it's a beta. Laravel has matured over 15 years. This came out in two months. It might not be the best-written code at this point, but it's not even 1.0. It's an open source project built from a very popular web framework.

So it could be slop right now. That doesn't mean a damn thing. It's a two-month-old project that's suddenly getting eyeballs, and people are fixing it. By December 13 it had 475 merged pull requests and about 210,000 downloads. If it's slop, it will quickly be not slop. That's a fact.

And again, the question is: do we care if it's slop, if it's massively faster? That's the argument from [my last post](/2026/12/19/theres-always-been-slop/). The whole point of not-slop code is that it's easy to read and easy to change. With AI, we don't read it, and it's easy to change.

### Capacity

Here's what I mean when I say we have no idea what's coming. I was even arguing with AI about this.

If our servers suddenly have way more capacity, because we can run 18 times faster or whatever the real number is, we can do more. Obviously there's still network latency. But we can stream movies, so whatever. Server capacity looks a lot different if code runs 18 times faster, and those improvements might get even bigger.

I don't know the exact direction. But any time we gain capacity, people do stuff to fill that void, and I think it's going to happen all over. The web is just one place.

I'm talking about servers right now, but think about the front end. Everyone's using JavaScript. What if AI is writing front-end frameworks too, ones that run 18 times or 20 times or 100 times faster? Everything could be WebAssembly. WebGL, or maybe WebGPU, could be your front end, so you could effectively have 3D-accelerated front ends for all of your websites, with a back end that's all Rust. We could basically have real-time desktops on the web. It's back to the terminal server days, except it's all 3D and real time. I'm actually going to start exploring that later and see what it looks like.

With that much capacity, who knows what the web turns out to be. Or what happens when our servers can do all that while they're talking to our AI bots. I don't know exactly where this is going.

### Different

The point is, we're not going to work the same way we worked. It's just going to be different.

We're in a fun, weird spot right now. I'm not expecting things to stay the same. Things are different now than they were last December, and I think that's going to keep going.

I've [kind of been saying this](/2026/04/11/signal-through-the-noise/) for a while: if you're not using AI, you're behind. It's definitely not going away. The people who haven't been using AI this year are a year behind, in a field that's massively changing. We don't know where it's going, but the future is going to blow our minds. The people who get laid off are going to be the people who aren't adapting. That's not going to be me. I'm right there with all the people who reckon the future is going to be crazy.

This also makes me excited for the future. I don't think engineering or programming is going away as we get more capacity. Like I said back in May, [AI isn't reducing the number of hard problems](/2026/05/01/make-it-a-good-one/). It's all going to be different, but as we get more capacity, we're going to need people to build the things, or direct the agents, or whatever it turns into.

Anyway, it's not a rant. It's more just rambling. But the possibilities are just crazy right now.

See you, space cowboy.

[^eighteen]: The 18x is from Laravel's own benchmark: peak requests per second on one instance under overload, 1,774 against 97. At a steady 50 requests a second, the median response was 62 ms against 78 ms. The bigger difference was the box: 4.2% CPU against 52.4%, and 16 MB of memory against 134 MB. An outside rerun found about 5 to 6 times faster on reads and under 2 times on writes. So single pages don't get 18 times faster. The headroom does.

[^lines]: About 147,000 lines across 695 Rust files, or about 111,000 without blank lines and comments. At least a third of it sits in test files, and that's before counting the tests that live inside the source files. The first commit was April 10.
