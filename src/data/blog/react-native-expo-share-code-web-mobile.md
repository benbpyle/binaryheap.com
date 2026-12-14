---
title: "React Native in 2026: Why Sharing Code with Web Still Wins"
author: "Benjamen Pyle"
description: "Why I still choose React Native and Expo: a shared TypeScript core keeps web and mobile in sync, with OTA updates, push notifications, and Maestro tests."
pubDatetime: 2026-12-14T15:00:00Z
ogImage: https://binaryheap.com/images/react-native/og.png
tags:
  - react native
  - expo
  - mobile
  - typescript
  - architecture
  - monorepo
draft: false
---

Every year or so someone tells me React Native is on its way out. Flutter is the future, or Kotlin Multiplatform is, or you should just go native and stop pretending. I've listened to each of those arguments, and I'm still building mobile apps in React Native.

My reason isn't that it's the fastest framework or the prettiest. It's that I almost never build a mobile app by itself. Homeschool Ace has a web app, and a parent checking an assignment on a phone expects to see what they'd see on a laptop. If those two clients are built from different languages and different ideas about what "graded" means, I'm writing the same rules twice and waiting for them to disagree.

## What I'm comparing it to

I'd rather say what I'm weighing it against than argue in the abstract.

**Fully native, Swift and Kotlin.** You get the best platform fidelity and first access to new OS features. You also get three codebases once the web app is counted, and each one needs its own implementation of every rule. For a small team, that cost shows up on every feature.

**Flutter.** It's a good framework with a rendering model I respect. It's also Dart, so none of it carries over to a TypeScript web app. You can share a design, but you can't share a function.

**Kotlin Multiplatform.** Sharing business logic across platforms is a real strength, and the goal is the same one I have. The catch is the web side. If the web app is React and TypeScript, I'd be sharing logic with iOS and Android while the browser stays a separate world.

**A PWA or a responsive site.** This is the cheapest option, and it works for plenty of products. I still want push notifications, background behavior, and the feel of an app people keep on their home screen. A wrapper over a website tends to disappoint on the things users notice first.

React Native sits in a spot none of those cover. It's a native UI, and the language is the same one my web app uses.

## When two apps disagree

Before I consolidated, the web app and the mobile app each worked out the same questions for themselves. Is this assignment done? Does it still need a grade? What badge goes on it? Each answer was close to the other's, and each had slightly different rules. Close is the dangerous kind of wrong. Nothing crashes. A parent sees "Done" on one screen and "Needs grade" on the other and has to decide which one to believe.

That kind of drift isn't anyone's mistake. It's what happens when two codebases implement one idea, and the cost is that every bug report starts with "which app were you looking at?"

## Share the parts that aren't UI

I don't try to share components between the web and the phone. A dense gradebook table and a phone screen are different layouts, and forcing one component to serve both gives you a worse version of each. I let the screens differ.

What I share is everything that decides what the screens say and do. In Homeschool Ace that's a framework-free TypeScript package in a monorepo, and both the web app and the Expo app depend on it.

```text
frontend/         # React, browser
mobile/           # React Native, Expo
packages/
  core/           # pure TypeScript: no DOM, no React Native
```

<figure style="width: min(100%, 30rem)">
  <img src="/images/react-native/shared-core.svg" width="480" height="360" loading="lazy" decoding="async" alt="The Go API supplies the authoritative status to a shared TypeScript core, which feeds both the web app and the Expo mobile app." />
  <figcaption>The backend decides the status. The shared core turns it into state, labels, and rules. Each app handles its own presentation.</figcaption>
</figure>

"Framework-free" is the rule that makes it work. Nothing in that package knows about a browser, a phone, or a UI library. It takes plain values in and returns plain values out.

### State and transitions

The clearest example is an assignment. It can be unscheduled, scheduled, in progress, overdue, submitted, completed, or graded, and a few more besides. Some moves between those states make sense and some don't. An unscheduled assignment can't be graded.

My backend decides the authoritative workflow status. The shared package takes that status, along with a few facts like whether the item can be graded, whether it has a grade, and when it was due, and resolves it into one answer for display. It tells you the state, whether it needs a grade, whether it was late, and the label and tone for its badge.

Here's the shape of it, simplified:

```ts
type ItemStatus = "unscheduled" | "scheduled" | "overdue" | "submitted" | "graded";

function describeItem(input: ItemInput): ItemView {
  const status = resolveStatus(input); // one place that knows the rules
  return {
    status,
    needsGrade: status === "submitted" && input.isGradeable,
    isLate: wasTurnedInAfter(input.dueDate, input.submittedAt),
    badge: { label: labelFor(status), tone: toneFor(status) },
  };
}
```

What it deliberately doesn't return is a color or a CSS class. Each app maps the badge's tone to its own look, Tailwind on the web and style tokens on the phone. The state and the words are shared, and the pixels aren't.

<figure style="width: min(100%, 30rem)">
  <img src="/images/react-native/assignment-states.svg" width="480" height="430" loading="lazy" decoding="async" alt="An assignment moves from Unscheduled to Scheduled to Submitted, shown as Needs grade, and then Graded." />
  <figcaption>A simplified path for an assignment. The real list has more states, like overdue and skipped.</figcaption>
</figure>

This is where sharing paid off most. When I defined the path from unscheduled to graded, along with the label for every step, in one place, I got parity without chasing it. A parent sees the same words on the web and on the phone, and they get the same options for what happens next. Changing a rule, or adding a state, is a change in one package. I never have to remember to make it a second time.

### Rules for work, grades, and dates

The same package holds the rest of the logic I don't want to write twice, like grading calculations, date handling, and how a lesson counts toward course progress. Date handling is a good one. Is something due today "overdue"? It's a small question, and a mobile app and a web app will happily answer it differently across time zones if each one gets to decide.

## Expo is the way to go

I use Expo, and I'd start every new React Native project there. It handles most of what used to make React Native painful, and a few pieces of it matter most to how I ship.

**EAS Build** produces the iOS and Android binaries in the cloud. I don't need a particular machine set up with the right Xcode and Android tooling, and a build is something I can trigger from CI like any other pipeline step.

**EAS Update** ships over-the-air. When a change only touches JavaScript and assets, I can publish it and installed apps pick it up without a trip through app store review. That pairs well with a shared package. A fix to a rule in `core` can reach the web and the phone on the same day, rather than the web getting it now and the phone getting it whenever a review finishes.

There are limits. OTA covers JavaScript and assets, not native code, so a change that adds a native module or bumps the SDK still needs a new build and a store release. Store policies also expect updates to stay within what the app already does. I use Expo's fingerprint runtime version policy, so an update only goes to builds whose native layer matches. I treat OTA as the fast path for fixes and ordinary feature work, and I plan on a real release for anything native.

## Push notifications with expo-notifications

Push is one of the reasons I didn't settle for a wrapped website, and `expo-notifications` makes it manageable. The library handles asking for permission, getting a push token for the device, and deciding what happens when a notification arrives or a user taps one. Expo's push service delivers the message through Apple's and Google's services, so I'm not integrating with each one separately.

My backend is in Go, so the code that sends a notification doesn't share TypeScript with the apps. What it shares is a contract. A notification carries a type, like a grade being posted, and the app maps that type to a screen when the user taps it. I load `expo-notifications` lazily, because I've seen it crash an app when it initializes before the native bridge is ready.

A couple of practical notes. Push needs a real device, and remote push on Android needs a development build rather than Expo Go, which is one more reason to get comfortable with EAS Build early. I'd also keep the payload small and have the app fetch current data when it opens, so a stale notification never shows stale data.

## Shared code makes testing cheaper

I wrote recently about how [AI-assisted coding moves the bottleneck to verification](/posts/ai-assisted-coding-and-test-automation/). Shared logic is one of the best things I've done for that problem.

Because the package is pure, its tests are the cheap kind that sit at the base of the pyramid. I give it an assignment that's submitted and past due, and I check that it needs a grade, that it's late, and that the badge says what I expect. No device, no browser, no database. They run in milliseconds, so I can run them on every change.

Those tests count twice. A rule I verify once in `core` is verified for the web and the phone together. If I'd written the logic in each app, I'd need to test it in both, or, more likely, I'd test it in one and hope. On top of that I have component tests in each app that check what the screen does with the shared answer.

<figure style="width: min(100%, 30rem)">
  <img src="/images/react-native/test-layers.svg" width="480" height="340" loading="lazy" decoding="async" alt="A test pyramid with shared core and component tests at the base, API and contract tests in the middle, and Playwright and Maestro journeys at the top." />
  <figcaption>The same pyramid, with shared code at the base. Journeys at the top cover the web and the native apps.</figcaption>
</figure>

At the top are the journeys. Playwright covers the web. On mobile I use [Maestro](https://maestro.dev/), which drives the app on an iOS simulator and an Android emulator the way a person would. Mine cover things like a parent grading a submission, a parent editing a grade, and a student submitting work and seeing the result. They're slow and they need real devices, so they sit at the top of the pyramid and I run fewer of them. I run them as a gate before I ask EAS for a release build, so a broken journey stops the release before it reaches a store.

Each layer checks something different. The slowest ones are the ones I need to run the least, and they only have to prove that the pieces work together. The rules underneath have already been checked.

Maestro flows are also easy for an agent to work with. They're short YAML descriptions of what a person does and sees, so an agent can read one, run it, and tell me what it found. That's the same loop I described in the [verification article](/posts/ai-assisted-coding-and-test-automation/), applied to a phone.

## Shared code makes AI help easier to trust

I came to AI slowly, and I wrote about that in [John Henry at the Keyboard](/posts/john-henry-at-the-keyboard/). What I've learned since is that a coding agent is only as useful as the checks around it.

A small, pure package with fast tests is close to the ideal place to point one. The task is narrow, such as "a returned assignment should read differently from a new one." The change goes in one place. The agent can run the same tests I run, and I know exactly where to look when I review the result. Contrast that with a rule that lives in two apps. The agent needs to find both copies, change both, and keep them in sync, and I need to verify both.

I'd still read the expected values in any test an agent writes. If the code and the test agree and both get the rule wrong, it will pass anyway. But shared logic shrinks the surface I have to check, and with agents writing code faster than I can review it, that surface is what matters.

## What this costs

None of this is free, and I'd rather say so.

Sharing means your package can't assume a browser or a phone. No `window`, no `localStorage`, no platform imports in the shared code. Storage, navigation, and notifications stay in each app. That discipline takes some effort up front, and it keeps the logic honest.

You also take on the monorepo itself. Dependency versions, build tooling, and CI all get more involved. I think it pays off, but a single developer on a throwaway app might reasonably skip it.

And React Native has its own edges. You'll sometimes reach into native code for a library that doesn't exist yet or a platform behavior the abstraction hides. That used to be a bigger tax. The New Architecture became the default in React Native 0.76 and is always on as of 0.82, and Expo has become the recommended way to start a project, which removes a lot of the setup pain I remember from earlier years.

## When I'd choose something else

If your product is a single graphics-heavy mobile app with no web counterpart, the math may come out differently. The same goes for an app built around deep platform APIs, or a team with strong Swift and Kotlin skills and no web app to share with. I'd happily pick something else in those cases.

## Where I land

I wouldn't choose React Native because it's the best at any one thing. I'd choose it because it's good enough at the native part, unusually good at sharing with a web app I'm already building, and Expo makes building, shipping, and notifying users far less work than it used to be. Most of the bugs I worry about live in the rules, not the buttons. When the rules live in one place, I get to fix a bug once, verify it once, and get it in front of users on both platforms quickly.

For the products I build, with a web app and a phone app that need to agree, I'm still choosing React Native.
