# Rugby match-day tracker

A mobile-first rugby union analytics tracker for the sideline. Log events live during a match, show the squad a halftime snapshot, and copy a post-match summary for WhatsApp, Messenger or email.

- **Live tracker:** scoreboard and 22m entries, territory in four zones (red, orange, yellow, green) with possession, set piece, discipline, breakdown, defence, and exits and kicking. Big tap buttons, match clock, 1st/2nd half toggle, Undo.
- **Choose sections:** record everything, or only the sections you want (for example just score and territory).
- **Halftime snapshot:** three auto-generated alerts, comparison cards, and boxes for halftime adjustments and opposition weaknesses.
- **Post-match report:** 1st-half v 2nd-half table, opposition tendency tags and notes, and a Copy team summary button.
- **Load demo match** to try it; **Start new match** to clear it for game day.

## Install on your phone

Open the GitHub Pages link for this repository once on your phone, then:

- **iPhone (Safari):** Share → **Add to Home Screen**
- **Android (Chrome):** ⋮ menu → **Install app** (or **Add to Home screen**)

It then opens full screen from its icon and works with no signal at the ground.

When you open the link, the app offers this itself: an **Install app** button on Android, or a short Share → Add to Home Screen guide on iPhone. It is also in ☰ → **Add app to home screen**.

## Your data

Matches are saved on the device you use, in that browser. Nothing is sent anywhere. Back up after each match with ☰ → **Export JSON** (copy the text or save a `.json` file), and use **Import JSON** to restore it or move it to another device.

## Files

| File | What it is |
|---|---|
| `index.html` | The app, with everything built in (no internet needed) |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Let phones install the app and run it offline |
| `rugby-match-tracker-offline.html` | The same app as a single file to download and open directly (computers and Android) |
| `source/app-source.html` | Editable source (React + Tailwind, loads its libraries from the internet) |
