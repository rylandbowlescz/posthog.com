---
date: "2026-07-31"
title: "Replay Vision watches the session replays you never will"
featuredImage: https://res.cloudinary.com/dmukukwp6/image/upload/Frame_144166_1_661eb2706f.png
author:
  - sara-miteva
rootPage: /blog
sidebar: Blog
showTitle: true
hideAnchor: true
category: PostHog news
tags:
  - Product updates
  - AI
  - Session replay
---

Somewhere in your session recordings is the moment a user rageclicked a dead button and walked out. There was no error thrown. And, if you don't watch all sessions one by one, you'll probably never find out when and where this happened.

Replay Vision, live today, is the detective who will actually find this for you. It's our AI layer over [session replay](https://posthog.com/session-replay) that reads your recordings, so the struggles buried in them stop going unsolved.

## Point a scanner at your sessions

Replay Vision is pretty easy to use. You set up a scanner, aim it at the sessions you care about, and it works one job on each, on demand, or on a schedule:

-   **Monitor** – answer a yes/no question, like "did this user hit the paywall and bounce?"
-   **Scorer** – rank sessions by frustration, so you watch the 10 that matter, not the 10,000 that don't.
-   **Classifier** – tag what each user was trying to do.
-   **Summarizer** – write up what happened in plain English.

## Or just ask

You can also ask your agents to set up your scanners or tell you what your users are doing, from Slack, [PostHog Desktop](https://posthog.com/desktop), or your editor via the [PostHog MCP](https://posthog.com/docs/replay-vision/mcp):

Set one up and see what it'll cost:

```
Set up a scanner that flags mobile users who abandon checkout, and estimate what it'll cost me per month.
```

Run one on a recording you're already looking at:

```
Run a frustration score on this recording and tell me where it dropped.
```

Read back what a scanner has already found:

```
Show me the sessions my dead-ends scanner flagged on the pricing page this week.
```

Spin up a classifier on a flow you care about:

```
Create a scanner that tags what each new signup was trying to do.
```

Behind each one, the agent calls the Replay Vision MCP tools, drafts or runs the scanner, and reads the findings back.

Here are two cases it cracked in our own product. Same MO both times: the user saw no error, the logs pointed at the wrong suspect, and the only honest witness was the recording.

## Case one: the button that only looked clickable

![Case one: the button that only looked clickable](https://res.cloudinary.com/dmukukwp6/image/upload/replay_pr_case1_64bacc8249.png)

On the Web Analytics installation health tab, a line reading "Complete the PostHog installation to start seeing events" looked like the thing to click. It was plain text. The real button sat next to it under a different label and opened docs in the same tab, which unloaded the app and ended the recording, so the whole page basically played dead.

This is not an obscure corner. 35,088 people viewed that tab over 60 days, on the exact surface you land on when your events aren't showing up. A scanner reading those sessions flagged the dead click. Following the trail, it also caught the page firing a throttled refresh on every load, throwing 24,740 rate-limit errors in 30 days without ever returning fresher data, so the one thing our error tracking had plenty of was the symptom nobody was actually hitting.

The fix relabeled the button, opened docs in a new tab, and stopped the refresh storm. Merged: [posthog#67643](https://github.com/PostHog/posthog/pull/67643).

## Case two: the search that swore the event didn't exist

![Case two: the search that swore the event didn't exist](https://res.cloudinary.com/dmukukwp6/image/upload/replay_pr_case2_0143ff4da2.png)

The taxonomic filter is the picker you use to choose events and properties across insights, dashboards, and experiments. Search it for an event you know exists, and every so often it insisted: "No results." Broaden the search and the event strolled right back in, like it had somewhere to be. Two recordings about 16 hours apart caught users typing an exact event name, getting nothing, and second-guessing themselves.

The event was there the whole time. A 60-second cache had pinned one transient empty result and kept serving the blank, while the "No results" state showed before the real answer had landed. The fix stops caching empty results and holds the loading state until the fresh answer arrives. Merged: [posthog#67499](https://github.com/PostHog/posthog/pull/67499).

## Neither case was cracked by a human

Both PRs above reached us the same way:

1.  A scanner spotted the struggle in a recording.
2.  That finding became a signal in our [Inbox](https://us.posthog.com/project/2/inbox).
3.  A background agent investigated it and opened a pull request.
4.  It landed in our inbox for review. We read both, and merged them.

That's the [self-driving loop](https://posthog.com/self-driving), and Replay Vision is what plugs session replays into it: the witness that used to need a human watching is now something the loop can act on.

[Open Replay Vision](https://app.posthog.com/replay) and put a scanner on a flow you care about. It'll watch the footage you were never going to.
