---
title: "A One-Command React Native Release Gate with Maestro and EAS"
author: "Benjamen Pyle"
description: "How I verify a React Native app on iOS and Android with one command before EAS Build: Maestro journeys, disposable databases, fault injection, and receipts."
pubDatetime: 2026-12-16T15:00:00Z
ogImage: https://binaryheap.com/images/release-gate/og.png
tags:
  - react native
  - expo
  - maestro
  - testing
  - mobile
draft: false
---

A green bundle and passing component tests don't tell you that a phone app works. They tell you the code compiles and the pieces behave in isolation. What I want to know before I hand a build to anyone is whether a parent can sign in, grade an assignment, and see the result, on a real iOS simulator and a real Android emulator.

I'm a solo developer on Homeschool Ace right now. There's no QA team, no second reviewer, and no one else to notice that Android behaves differently from iOS. If I don't verify a build, nobody does. So I got that check down to one command. This is how it works and what I'd do again. It follows from my piece on [sharing code between web and mobile with React Native](/posts/react-native-expo-share-code-web-mobile/), where I said the native journeys sit at the top of the pyramid and I run fewer of them. Here's what that top layer looks like.

## What the gate runs

From the mobile app's folder I run `release:verify` to check a candidate, or `release:build` to check it and then ask EAS for a build. The build command does the same full verification first. It doesn't trust a previous run, because evidence from an earlier commit isn't evidence about this one.

The stages run in order, and any failure stops the process:

<figure style="width: min(100%, 30rem)">
  <img src="/images/release-gate/gate-stages.svg" width="480" height="490" loading="lazy" decoding="async" alt="A clean committed checkout runs through Jest, contract tests for the release scripts, TypeScript, native builds, iOS journeys, and Android journeys. Only after every stage passes does the run reach EAS Build." />
  <figcaption>The stages run in order. Any failure stops the run and writes a receipt.</figcaption>
</figure>

Both platforms always run. Asking for an iOS build doesn't skip Android. If either platform fails, nothing goes to EAS, and nothing goes to a store. That's a separate step I take on purpose.

## Making a run trustworthy

Most of the effort wasn't writing journeys. It was making a pass mean something.

**A clean, committed checkout.** The command refuses to run on uncommitted changes, and it checks that the commit hasn't changed between stages. A build I verified on one commit can't quietly become a build of another.

**A fresh Metro every time.** Metro is the JavaScript bundler the app talks to during development. Reusing a running one after source changes can serve an older module without telling you. The gate starts its own with a cleared cache and refuses to run if something is already on the port.

**A disposable database.** The journeys run against an isolated copy of the API with its own database, which gets thrown away afterward. No journey depends on what a previous run left behind.

**Receipts.** Every stage writes down what it did, which commit it ran on, and whether it passed. A build records the EAS build IDs, so I can submit a specific build later instead of grabbing "the latest" and hoping.

**No quiet passes.** Skipped tests count as failures. A missing report, a missing screenshot, or a device that didn't clean up properly stops the run. A pass on iOS never counts as evidence for Android.

## Journeys that use the real UI

I use [Maestro](https://maestro.dev/) for the journeys. A flow is a short YAML file describing what a person does and what they should see, and it drives the app on the simulator or emulator the way a person would.

The important choice is what a journey is allowed to assume. The onboarding journey signs in through the real sign-in screen and creates a school and a child through the real forms. Nothing is seeded. Afterward, the runner checks the database directly. There should be exactly one school, one child, and one membership, with nothing extra created along the way. A screen that looks right doesn't prove the data is right, so I check both.

The most useful journey is a handoff. A student signs in, writes a note, and turns in an assignment. A parent signs in on the same device and grades it. The student signs in again and sees the score and feedback, and the original note, even after relaunching the app. Then the runner checks that the student's login can't read a sibling's assignment. Nothing about the submission or the grade is seeded, so every step happens through the app.

## Breaking the network on purpose

The piece I'd least have thought to build is a small test-only proxy that sits between the app and the API. For a run it injects exactly one network fault, and I use it two ways.

**The lost response.** During onboarding, the proxy lets the request reach the API, which commits the new school. Then it throws away the reply and hands the app a "temporary connection problem" error. That's the scenario that makes a person tap the button again. The journey retries the way a user would, and afterward the runner checks the database for exactly one school and one child.

**The failed save.** When a parent saves a grade, the proxy rejects the first attempt before it reaches the API. The journey retries, then closes and relaunches the app, and checks that the grade shows up exactly as entered.

<figure style="width: min(100%, 30rem)">
  <img src="/images/release-gate/fault-proxy.svg" width="480" height="300" loading="lazy" decoding="async" alt="Two faults the test proxy injects. In the lost response case, the API commits the school, the reply is dropped, and the retry leaves one school. In the failed save case, the first request is rejected, the retry sends the same draft, and the grade survives a relaunch." />
  <figcaption>One fault per run. The first case loses a reply after the API commits. The second rejects a save before it arrives.</figcaption>
</figure>

The proxy also writes a receipt, and the run fails if the receipt isn't what I expected. Exactly one fault has to happen. There have to be exactly two requests, one failed attempt and one retry. The retry has to send the same draft as the first attempt, so I know the app didn't lose what the user typed. The proxy only lives in the test harness, and there are no switches for it in the production app or API.

I wouldn't have thought to test this by hand, and I wouldn't do it every release if I had to. Writing it down as a journey is the only way it gets tested every time.

## What it caught

The first real Android login in the journeys exposed a bug in a disabled button's validation. Component tests didn't see it, because the button was fine in isolation. It only showed up when a real sign-in ran on a real emulator.

That's the argument for this layer in one example. The cheap tests are still the base of the pyramid, and I wouldn't give them up. But they can't tell me what the whole app does on a device.

## What I'd do again

- **Let the machine be the second pair of eyes.** On my own, the gate is the reviewer who never gets tired and never skips a step.
- **Make the process the product.** The gate's receipts, clean-tree check, and fresh state took more thought than any single journey, and they're why I trust a pass.
- **Check the database, not just the screen.** A journey that asserts on both catches the bugs that look fine on the surface.
- **Keep platform setup out of the journeys.** The same journey runs on both platforms, with platform-specific setup kept separate. The product outcome I'm asserting stays identical.
- **Treat skips as failures.** A gate you can pass by skipping things isn't a gate.

## What it doesn't cover

I'd rather be clear about the limits.

- **Visuals.** The journeys take screenshots as evidence, but they aren't approved pixel baselines. My visual comparison is a separate effort and not part of the gate.
- **Hosted sign-in and email.** The journeys use a dev account and real token validation, not Apple or Google sign-in and not real email delivery.
- **Tablets and store artifacts.** Tablet layouts and a smoke test of the installed store build are separate checks.
- **Where it runs.** It needs dedicated simulators and an emulator, because onboarding wipes their app state. For now that means my own Mac, and not a shared CI runner. That's a fair trade for one developer. A team would want to move it to CI.

## From gate to release

Once the gate passes, EAS Build makes the binaries from the same commit, and the receipt records which builds came from which verification. I promote a tested build through internal testing rather than rebuilding it for release. For JavaScript-only fixes, I can ship over the air with EAS Update, which I covered in the earlier article.

## How long it took

I started with a handful of Maestro flows in early October. The gate itself came together over about three days in mid-November, when most of the journeys, the runner, and the release command landed. After that I kept refining it, with commits as recently as this month. So it took roughly six weeks from a first flow to a gate I trust, with most of the build in a short burst.

That's a modest investment next to the cost of shipping a build that doesn't work. It also fits what I wrote about [verification being the bottleneck](/posts/ai-assisted-coding-and-test-automation/). When changes can be written quickly, the question is how fast I can trust one. With this gate, I can answer for a phone app with one command.
