# VisionBoard — Your Goals Where You Can't Ignore Them

> You open a new tab 40 times a day. Most of that is reflex.
> VisionBoard makes it intentional.

## The Problem

Vision boards work — behavioral research on implementation intentions shows
that visual goal cues increase follow-through. But they require effort to
maintain and are easy to forget. Goal-tracking apps compete with every other
notification for attention.

The new tab page is different. It's opened by reflex, not by intent. That's
the leverage point.

## The Solution

A Chrome extension that replaces the default new tab page with a personal
vision board: a grid of image tiles, each with a title and description of a
goal. Firebase backs the data, so it syncs across devices.

## Product Decisions & Tradeoffs

**Firebase over local storage** — Local storage would have been simpler, but
goals live across devices. The value of seeing your vision board on your work
laptop AND your home computer justified the Firebase dependency.

**Image upload over URL embedding** — URL-based images break when the source
changes. Upload-and-store is more reliable. Goals shouldn't disappear because
a website updated its CDN.

**No reminders or notifications** — Deliberately excluded push notifications.
The whole point is passive ambient exposure, not another notification to dismiss.
Adding alerts would undermine the design intent.

**Tile size as a user setting** — Different people have different numbers of
goals. Forcing a single grid size would be wrong. Small/medium/large per-row
options let users curate density without sacrificing simplicity.

## Traction & What the Data Is Telling Me

**176 installs** since submitting to the Chrome Web Store. But the uninstall
rate is high.

Unlike BreatheBeforeYouBuy where I have a strong hypothesis about the trigger
mechanism, here the drop-off reason is less clear. I've connected Google
Analytics to the extension to instrument the user journey — specifically trying
to understand where people fall off: Is it the onboarding (adding their first
tile)? The blank-state experience before any goals are set? A performance issue
on first load?

The hypothesis I'm most focused on: the empty state. A new tab replacement with
no content is just a blank, slightly broken-looking page. Users who don't
immediately add a tile may churn before seeing the value. If the analytics confirm
this, the fix is an onboarding flow that gets users to their first tile in under
60 seconds.

## What I Learned

New tab replacements have a high bar for first-load performance. If the extension
takes >300ms to render, users see a flash of the blank default tab — which breaks
the experience. I learned to prioritize loading the tile grid structure before
images, so the layout is immediately visible even on slow connections.

Instrumentation is a product discipline, not just an engineering task. I shipped
without analytics first, which meant 176 installs gave me no signal. Adding
Google Analytics retroactively is the right call — but building measurement in
from the start would have been better.

## Status

Published · 176 installs · Chrome Web Store · Google Analytics instrumented

**Stack**: Vanilla JS · Firebase (Firestore + Storage) · Chrome MV3 · Google Analytics

---

🔒 PRIVACY & SECURITY:

• No personal data collection

• Anonymous user authentication

• Secure cloud storage

• Open source code available

Transform every new tab into a moment of inspiration. Start manifesting your goals today!

---

Made with ❤️ for dreamers, goal-setters, and manifestors worldwide.
