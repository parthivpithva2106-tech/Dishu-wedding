# Suraj ❤ Divya — Wedding Invitation

React + Vite + Tailwind CSS v4 + GSAP (ScrollTrigger) + Lenis smooth scroll digital wedding card.

## Run

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in dist/ (deploy to Netlify / Vercel)
```

## Edit content

Everything (names, ceremonies, timings, addresses, map search text, contacts, photos)
lives in **`src/data/wedding.js`**. Photos are in `src/assets/photos/`.

- **Venue address**: set from the family's Google Maps link (`venue.mapLink`, `venue.coords`).
- **Calendar**: one "Save the Date" section — Google / Apple / Outlook buttons for the wedding
  (Hasta Melap), plus "Save all ceremonies" which downloads one .ics with all 9 (2-hour reminders).
- **Location**: each place has Directions / Open Map buttons, an embedded map, a copy button
  and a QR code that guests can scan from a laptop or printed card.

## Sections

Gate (door-opening seal) → Hero → Countdown → Our Story (short) → Gallery (pinned horizontal
scroll on desktop, swipe on mobile, lightbox) → Ceremonies → Invitation card → Venue & QR →
Save the Date calendar → Contacts.
