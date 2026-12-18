---
layout: post
title: "There's Always Been Slop"
tags: [ai, opinion, agile, flux]
summary: "Everybody calls everything AI slop now. But there was never some magical time before AI with no slop in it. I've been reading human slop, and writing it, for twenty years. The code was never the job."
---

In May I wrote that [if your AI output is slop, the problem isn't AI](/2026/05/01/think-mcfly-think/). Slop comes from a lack of taste. In October I said it again in [Everything in Main](/2026/10/02/everything-in-main/): nobody in the pro-build camp is saying do slop. I still agree with both. But the term "AI slop" gets thrown around constantly now, and I want to come back to it.

My take: there's always been slop.

### Human slop

At my first job after moving to Vegas, a mobile app instead of games, [I had to fix bugs in our SOAP API](/2026/04/11/syntax-is-the-least-of-our-skills/). SOAP is basically the XML version of REST calls. I'd never worked on an app before. I didn't know what SOAP was, or REST. But I looked at the code and could tell it was bad.

Somebody was hand-writing the XML as strings, for literally every API call in the app. And it was bad for exactly the reason you'd expect: you can make a typo. There were typos.

So I built a class that did it for you. It's the only time I ever used SOAP, and it was years ago, but it was probably the equivalent of your CRUD operations: you'd pass in the data you wanted to create or update, and the class built the XML and the headers. It seems obvious as I explain it. But I could tell right away that hand-written strings weren't what you should do, and I fixed it while barely knowing what SOAP was.

That's slop. Nobody called it slop back then. People just said bad code.

At another old job, I saw production code where somebody was too afraid to delete an if/else. They decided the else should always run. The if had hundreds of lines of code, the else had hundreds more, and the condition was `if (someCondition && false)`. Hard-coded false, so it always went to the else. That style showed up in multiple spots, probably from the same author, because I also found the opposite: `if (someCondition || true)`, forcing it to always be true.

That was slop. Human slop. Nobody said so.

I've seen apps where nobody lined up the text boxes. Android gives you a `dimens.xml` file for sizes. iOS didn't have the same thing built in, but people wouldn't even hard-code their own constants. One screen had padding of 10 on the edges, another had 16. It was just random. That's smaller, but I call that slop too.

And I saw one app that called the API every time you did some action on a screen. Then the guy added pull to refresh. Pull to refresh did not refetch anything. It showed a spinner on a five-second timer, then dismissed it.

That's slop.

### Is Flux slop?

This is interesting coming right after [Letting It Crank](/2026/12/18/letting-it-crank/). AI can absolutely do bad stuff. I didn't like the Flux code, and I didn't think it was architected well.

But I guess that's what this post is really about: the automatic hate. Calling something slop because AI made it.

If Flux does what it needs to do, even if the code isn't pretty, and there are no bugs and plenty of tests, is it slop? I don't think so.

I didn't like the workflow either, and that workflow was bad. Is that slop? Sure. Is it my fault? Yes. Which is why I fixed it.

### The manifesto

The thing that prompted this post is the [Slop Manifesto](https://www.slopmanifesto.com/). It's titled "No AI Slop," it's written by the speakers and attendees of the AIE Code Summit, and it's modeled on the Agile Manifesto. It values:

> **Outcomes** over output<br>
> **Understanding** over speed<br>
> **Our own thinking** over a model's first draft<br>
> **Better work** over easier work<br>
> **Improving the system** over patching the output

I'm a big fan of the [Agile Manifesto](/2026/05/05/bad-advice-agile-is-right-you-are-wrong/), and I'm not throwing shade on this one. It isn't about hating AI. It even says that using AI doesn't by itself make something slop, which is pretty much what I've been saying. Better work over easier work? Sure.

I'm only pointing at it because it's a recent example of how much the term "AI slop" gets thrown around, mostly online. That's where I see it.

And it's the same thing I said in May. If you have AI slop, the problem isn't AI. That's exactly what happened with the workflow I wrote about in Letting It Crank.

### Before AI

There's a lot of hate for AI, and for AI-generated stuff, as if there used to be some magical time before AI with no slop at all.

No. A lot of the code I've run into over my 20 years of programming has been slop. I wrote a lot of it.

The biggest benefit I got from being a teacher was that I rewrote my own game engine every year, as I got better. I still ran into new problems, but I wasn't always solving new problems under a super tight deadline, which, to be fair, is how a lot of slop gets written. I was rewriting something I already knew how to build, because I wanted it better.

The second benefit: I spent seven years of my life reading freshman and sophomore code. So I could tell, "Oh, this is not good. This is a bad pattern. Here's what I'd do instead." And I had to explain it well. I had to explain why it was worse than X, Y, or Z.

That doesn't make me the best programmer in the world. I've still written slop. I've written poor code under tight deadlines that I wish I'd done better. Sometimes that's the hard problem in front of me, and I don't know a more elegant way to solve it right now. There are reasons for it.

But before AI, we didn't live in some peaceful world where all the code was elegant. A large portion of the code I see, I don't think is great. I'm sure every engineer feels that way. And a lot of the code other people see that happens to be mine probably isn't great either. First drafts that still get shipped usually aren't. It would be great if we had the time to do it all more elegantly.

### The job was never programming

So there's always been badly written code. That's a fact. And of course people hated badly written code before AI too. The difference now is that they hate on AI.

Lots of people have said it, and I said it in some form [earlier this year](/2026/04/11/syntax-is-the-least-of-our-skills/): the job was never programming. The job was never about lines of code. The job was making something: an app, a website, a terminal. It has always been the product. So it doesn't matter that AI is doing the typing for us. Our job is to control this new tool.

I've also argued that [there are two products](/2026/08/14/tip-the-kitchen/): the actual product, and the code. The code product mattered because of the cost of changing it. Six years ago, ten years ago, spaghetti code was bad because poorly architected code was very expensive to change. We never cared about beautiful code for beautiful code's sake. We cared because humans had to read it, edit it, and update it every time we wanted a new feature in the actual product. The actual product is what mattered.

So the question is: do we still care about the code if humans don't read it?

There's a big asterisk next to that "if." Right now humans still read it. Will they in five years? I don't know. In two years? I don't know.

And even while we still read it, the cost of changing it is very small now. Even in Letting It Crank, where my workflow was bad, the slow part was hours of AI code reviews. (I still don't know everything that was happening there.) The actual code changes were still fast, and still faster than a human rewrite. So the cost of bad code is much smaller now, because fewer people read it and AI is the one fixing it.

That being said, I'm still fixing my architecture. I don't know if it's needed. Maybe I'm literally doing it for clean code's sake. I think there will be some benefit. Maybe it's just so I can wrap my head around it. Understanding is definitely the hardest part. But I don't even know if we need to understand the code. I don't know if assembly code is elegant either, and I [never look at it](/2026/05/01/make-it-a-good-one/).

If the models get good enough (also a big if), maybe we think about security differently. We'll certainly think about reliability differently, because we can easily write a million unit tests and a million end-to-end tests. We have acceptance criteria. We write end-to-end tests for them, including the security criteria, and they run before every deployment. Do we care about the code at that point? As long as the tests aren't lying to us, do we care about the code?

What if we get there?

### The system can't be slop

What matters is that the system you build isn't slop. Call it the workflow, call it the harness, call it whatever. Building systems that give you speed, reliability, and trust in the output your AI gives you: that's the real engineering right now. That's the piece that can't be slop.

And like [Uncle Bob says](/2026/08/02/nobody-points-at-the-blade/), the time you'd have spent writing code, you can now spend testing the product. The product can't be slop. The product can't crash. That's always been the case. Now we can write more tests.

Is the code slop? Well, AI probably isn't writing a fake five-second pull-to-refresh spinner. It probably isn't forcing an else branch instead of just deleting the if. It's still not good at architecting around the boundaries I like. Me, as an individual programmer, I may prefer that stuff. AI might get better at it. It might not, because it might not matter. I don't know.

And I'm not arguing we should never care about anything. What I let happen in Letting It Crank was bad. I absolutely agree.

### More slop, more ideas

The difference now is that it looks like there's more slop, because we can get things out faster. That's definitely true. But I think that's a benefit.

My game engine took me years, and it still isn't great. I built [LiquidMetal2D](https://github.com/mattCasanova/LiquidMetal2D) in 2020, and it didn't even have all the cool features I wanted. Is it slop? No. I think it's really good code. Is it a groundbreaking, super creative project? Not if you count the number of users, which is basically one: me. I wrote this massively nice bit of code, but I don't make games, I make game engines, so it's effectively unused. (Yes, I said [I'm making a game](/2026/09/30/rip-off/). I haven't touched it in a while. Goes to show you how much I like making games.)

So it's not slop, but it's not used anywhere. I don't know if that's better.

At least now we can get more ideas out there. Take Flux. There are lots of other terminals, and that's fine. Warp came out and I really liked it. [We can't use it at work](/2026/04/10/building-a-gpu-terminal-in-rust/) because it sends too much telemetry, and a lot of other people don't like it for the same reason. Maybe there are already other Warp competitors out there. That's fine. I don't care. I'm doing it.

AI lets me build the thing I want to build. Maybe it only has one user, at least for now. Is it creative? I don't know, since I'm copying what I like about another tool and leaving the stuff I don't like on the floor. But I am creating.

AI allows people to create. That's the goal. I don't know if we care whether the code is  "slop". I'm still fixing mine.

But the slop is still your fault.

See you, space cowboy.
