---
title: "iRunning 1.2.7: Your Training Plan in Apple's Workout App"
description: "What's new in iRunning 1.2.7: turn on one switch and the next seven days of your training plan appear in the Workout app on Apple Watch and in Fitness on iPhone, intervals and targets included. Plus fixes for Add to Apple Watch."
categories: [releases]
date: 2026-12-07 09:00:00
image:
  path: /assets/images/blog/v127-hero.jpg
  width: 1024
  height: 687
---

iRunning 1.2.7 is on the App Store. It's a small update with one new option, and it's for anyone who follows a training plan and likes Apple's own Workout app on the watch. Your plan's next seven days can now sit in that app, under iRunning's name, ready to start with a tap.

Here's what it does, how to turn it on, and what's different when you run a session from there.

<figure class="post-figure photo">
  <img src="{{ '/assets/images/blog/v127-hero.jpg' | relative_url }}" width="1024" height="687" loading="lazy"
       alt="A runner on a quiet waterfront path at dawn glancing at a smartwatch before starting a run">
</figure>

## Your plan in the Workout app

Until now there were two ways to run a plan session on Apple Watch: open the iRunning watch app, or use **Add to Apple Watch** on a single session to send it to the Workout app as a custom workout. The second worked well, but one session at a time.

In 1.2.7 there's a third way. Turn on **Show upcoming sessions** and iRunning puts the **next 7 days of your plan** in Apple's Workout app:

- **On Apple Watch**, they appear in the Workout app's list of upcoming workouts from other apps.
- **On iPhone**, they appear in the Fitness app's Workout tab.
- **Every interval and target comes with them**: warm-up, repeats, recoveries, cool-down, pace ranges and heart rate ranges from your own zones. A *6 × 1 km at 5K effort* session arrives as six reps with their recoveries, not as one long run.

The list keeps up with you. Move a session to Saturday, skip one, restart a week, and the Workout app follows. If you leave a plan, its sessions are removed. Sessions you've already done keep their tick.

## It still counts toward your plan

This is the part that makes it more than a shortcut. Start a session from the Workout app, finish it, and the run comes back to iRunning through **Apple Health** and completes **that exact session** in your plan. Not the nearest one, not a guess: each scheduled workout carries the session's identity, and iRunning reads it back when the run is imported.

That builds on 1.2.6, which made your plan [count every run]({% post_url 2026-11-09-irunning-1-2-6-plan-counts-every-run-5-new-plans %}) you record elsewhere. With the Workout app, there's no matching by day and volume at all. The run knows which session it was.

One condition: **Auto-import from Health** has to be on (Settings › Devices). If it's off, the setting tells you so, because runs from the Workout app would have no way back to your plan.

## What's different when you start there

You get Apple's workout screens and Apple's alerts, not iRunning's. In practice:

| | iRunning watch app | Apple's Workout app |
|---|---|---|
| Intervals and targets | ✓ | ✓ |
| Haptics at each step | ✓ | ✓ |
| iRunning's voice coaching | ✓ | — |
| Counts toward your plan | right away | after the run reaches Apple Health |
| Works without opening iRunning | — | ✓ |

If you like the watch faces and voice cues in iRunning, nothing changes: run from the iRunning app as before. If you're used to Apple's Workout app, or you'd like your plan on the watch without opening another app, this is for you.

## How to turn it on

1. Open your plan from **Home**.
2. Tap **Manage plan**, then **Apple Workout app**.
3. Turn on **Show upcoming sessions** and allow access when iOS asks.

It's **off by default**. It works with any plan you follow, including the free *From Walk to Run*. You need iOS 18 or later. If you later disconnect iRunning inside the Workout app, the setting turns off; you can reconnect it from the Workout settings in the Watch app on your iPhone.

## Add to Apple Watch, fixed

The single-session export got three fixes:

- **Heart rate targets show the right bpm** on the watch. Before, a session with a heart rate target could show 0 bpm.
- **Adding the same workout again replaces the earlier copy**, instead of leaving two of them in the Workout app.
- **Walks are exported as walks.** Walking sessions used to arrive on the watch as runs.

If you've never tried exporting a workout, [Interval Running on Apple Watch]({% post_url 2026-11-17-interval-running-apple-watch %}) walks through all three ways to run intervals on the watch, including this one.

## Get the update

iRunning 1.2.7 is a free update on the App Store for iPhone and Apple Watch. Training plans other than *From Walk to Run* are part of iRunning Premium; the Workout app option itself has no extra cost.

*Feature details from iRunning 1.2.7. The Workout app list and Fitness tab are Apple's; how they look may change with watchOS and iOS updates.*
