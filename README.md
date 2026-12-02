# Racecar · Palindrome Tip Calculator

Created: 2026-12-02 · Written for: Opus 5.5 · Replaces: none

A phone-first tip calculator for restaurants. You type the pre-tax amount and the tax, then pick a minimum tip percent. Racecar finds totals whose cents read the same forwards and backwards, like **$49.94 → 4994**. If the total on your card statement doesn't read that way later, you know someone changed the tip.

- The tip is figured on the pre-tax amount and never drops below the percent you pick.
- It shows the closest palindrome total plus two higher options.
- One button splits the bill evenly. If the total doesn't divide evenly, it tells you who pays the extra cent.
- After you open it once with signal, it works offline. Add it to your home screen to use it like an app.

Everything runs in the browser. Nothing you type is stored or sent anywhere.

Styling and the car come from the [Pit Wall Focus Room](https://github.com/daynwj/pit-wall-focus-room).

**To rename it:** change `APP_NAME` in `index.html`, plus the names in `manifest.webmanifest`.
**After changing any file:** bump `VERSION` in `sw.js` so phones load the new copy.
