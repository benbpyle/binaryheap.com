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

Green component tests and a clean bundle make me feel great for about five minutes. Then I remember they haven't told me whether a parent can sign in, grade an assignment, and see that grade on an actual phone. That's the question I care about before I hand a build to anybody, and I want the answer on both iOS and Android.

Right now I'm a solo developer on Homeschool Ace. No QA team, no second reviewer, nobody across the table who notices that Android does something different than iOS. If I don't check a build, nobody does. So I boiled the check down to a single command. In my piece on [sharing code between web and mobile with React Native](/posts/react-native-expo-share-code-web-mobile/), I said the native journeys sit at the top of the pyramid and I run fewer of them. This is what that top layer looks like, and what I'd do again.

## What the gate runs

From the mobile app's folder I run `release:verify` to check a candidate, or `release:build` to check it and then ask EAS for a build. The build command doesn't trust a previous verification. It does the whole thing again, because a pass on yesterday's commit tells me nothing about today's.

Here's the order, and any failure stops everything:

<figure style="width: min(100%, 30rem)">
  <img src="/images/release-gate/gate-stages.svg" width="480" height="490" loading="lazy" decoding="async" alt="A clean committed checkout runs through Jest, contract tests for the release scripts, TypeScript, native builds, iOS journeys, and Android journeys. Only after every stage passes does the run reach EAS Build." />
  <figcaption>The stages run in order. Any failure stops the run and writes a receipt.</figcaption>
</figure>

Both platforms always run. Ask for an iOS build and Android still gets tested. If either one fails, nothing goes to EAS and nothing goes anywhere near a store. Shipping is a separate step, and I take it on purpose.

## Making a run trustworthy

Writing the journeys wasn't the hard part. Getting a pass to mean something was.

Start with the checkout. The command won't run on uncommitted changes, and it checks that the commit hasn't moved between stages. Otherwise a build I verified on one commit could quietly turn into a build of another, and I'd never know.

Then there's Metro, the JavaScript bundler the app talks to during development. Reuse a running one after you've changed source and it can happily serve an older module without telling you. So the gate starts its own with a cleared cache and refuses to run if something is already sitting on the port.

The database gets the same treatment. Every run talks to an isolated copy of the API with its own database, which gets thrown away afterward, so no journey depends on what the last run left behind.

Every stage also leaves a receipt: what it did, which commit it ran on, and whether it passed. A build records the EAS build IDs, so when I'm ready to submit I can pick a specific build instead of grabbing "the latest" and hoping.

And skipped tests count as failures. A missing report, a missing screenshot, or a device that didn't clean up after itself all stop the run. A pass on iOS never counts toward Android. A gate you can pass by skipping things isn't much of a gate.

## Journeys that use the real UI

I use [Maestro](https://maestro.dev/) for the journeys. A flow is a short YAML file that describes what a person does and what they should see, and it drives the app on the simulator or emulator the way a person would.

What matters is what a journey gets to assume, and I let it assume nothing. The onboarding journey signs in through the real sign-in screen and creates a school and a child through the real forms. Nothing is seeded. When it finishes, the runner goes straight to the database and checks that there's exactly one school, one child, and one membership, with nothing extra. A screen that looks right doesn't prove the data is right, so I check both.

The handoff journey covers the most ground. A student signs in, writes a note, and turns in an assignment. A parent signs in on the same device and grades it. Then the student signs in again and sees the score, the feedback, and their original note, even after the app is closed and reopened. Last, the runner confirms that the student's login can't read a sibling's assignment. Nothing about the submission or the grade is seeded, so every step goes through the app.

## Breaking the network on purpose

This next piece is a little odd. It's a small test-only proxy that sits between the app and the API, and for a run it injects exactly one network fault. I use it two ways.

The first is the lost response. During onboarding, the proxy lets the request through and the API commits the new school. Then the proxy throws the reply away and hands the app a "temporary connection problem" error. You know what a person does when that happens, right? They tap the button again. So the journey does too, and afterward the runner checks that there's exactly one school and one child.

The second is the failed save. When a parent saves a grade, the proxy rejects the first attempt before it ever reaches the API. The journey retries, closes and reopens the app, and checks that the grade shows up exactly as it was entered.

<figure style="width: min(100%, 30rem)">
  <img src="/images/release-gate/fault-proxy.svg" width="480" height="300" loading="lazy" decoding="async" alt="Two faults the test proxy injects. In the lost response case, the API commits the school, the reply is dropped, and the retry leaves one school. In the failed save case, the first request is rejected, the retry sends the same draft, and the grade survives a relaunch." />
  <figcaption>One fault per run. The first case loses a reply after the API commits. The second rejects a save before it arrives.</figcaption>
</figure>

The proxy writes its own receipt, and the run fails if the receipt isn't what I expected. One fault, no more. Exactly two requests, the failed one and the retry. And the retry has to send the same draft as the first attempt, which tells me the app didn't lose what the user typed. None of this exists in the production app or API. It lives in the test harness only.

I would never think to test this by hand, and I sure wouldn't do it before every release. As a journey it runs every time, whether I remember or not.

## What it caught

The first real Android login in the journeys turned up a bug in a disabled button's validation. The component tests never saw it because the button was fine on its own. It took a real sign-in on a real emulator to expose it. The cheap tests still make up the base of the pyramid and I'm not giving them up, but that one was never going to show up there.

## What I'd do again

I'd keep treating the process as the product. The receipts, the clean-tree check, and the fresh state took more thought than any single journey, and they're the reason I trust a pass. I'd keep checking the database as well as the screen, because that's where the bugs that look fine on the surface turn up. I'd keep platform setup out of the journeys, so the same journey runs on both platforms and the outcome I'm asserting stays identical. And as a solo developer, I'd keep letting the machine be my second pair of eyes. It's the reviewer who never gets tired and never skips a step.

## What it doesn't cover

Now for what it doesn't do. The journeys take screenshots as evidence, but those aren't approved pixel baselines, and my visual comparison is a separate effort that isn't part of the gate. They use a dev account with real token validation, so Apple and Google sign-in and real email delivery aren't covered. Tablet layouts and a smoke test of the installed store build are separate checks too.

It also needs dedicated simulators and an emulator, since onboarding wipes their app state. For now that means my own Mac and not a shared CI runner. That's a fine trade for one developer. A team would want it in CI.

## From gate to release

Once the gate passes, EAS Build makes the binaries from that same commit, and the receipt records which builds came from which verification. I promote a tested build through internal testing instead of rebuilding it for release. For JavaScript-only fixes I can ship over the air with EAS Update, which I covered in the earlier article.

## How long it took

I started with a handful of Maestro flows in early October. The gate itself came together over about three days in mid-November, when most of the journeys, the runner, and the release command landed, and I've kept refining it since, with commits as recent as this month. Call it six weeks from a first flow to a gate I trust, with most of the building packed into a short burst.

Six weeks sounds like a lot until you picture shipping a broken build to a parent who just wants to enter a grade. It also lines up with what I wrote about [verification being the bottleneck](/posts/ai-assisted-coding-and-test-automation/). Code gets written faster now, so how quickly I can trust a change is the real question. For the phone app, one command answers it.
