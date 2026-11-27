# Wild Water Creek — React Website

A mobile-first React + Vite website for two properties:
- Wild Water Creek Bhikiyasain
- Wild Water Creek Pancheshwar

## Run locally
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## Before client launch
1. Add the property's WhatsApp number in `src/main.jsx` at `WA_NUMBER`, using international format with digits only (for example `919876543210`). Until set, WhatsApp opens a chat-start flow without a preselected business recipient.
2. Confirm all property-specific claims, amenities, rates, availability, exact directions and experience inclusions with the client.
3. Replace the two remaining remote placeholder images for trekking and birding if the client provides approved photographs.
4. Replace the sample contact email in the footer and add official social links.
5. Review sample blog content and publication dates before publishing.

## Photo organization
- `public/images/bhikiyasain-*` — Bhikiyasain property images
- `public/images/pancheshwar-*` — Pancheshwar property images
- `public/images/golden-mahseer-*` — Golden Mahseer fishing photos
- `public/images/goonch-expedition-*` — Goonch expedition photos
- `public/images/home-*` — supplied homepage hero and river feature images

## Routes
- `/` — Home
- `/bhikiyasain` — Bhikiyasain property
- `/pancheshwar` — Pancheshwar property
- `/experiences` — Fishing, expeditions, trekking and birding
- `/journal` — Blog listing
- `/journal/:slug` — Blog article

Bookings are enquiry-based through WhatsApp. This project does not include live availability, payment processing or a booking management dashboard.
