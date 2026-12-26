# Indemnity

Indemnity, my graduation project which is a mobile-responsive full-stack web platform for forest fire compensation claims in Algeria. It moves a paper-based process into one trackable digital flow: a citizen files a claim with photos, a location on the map, and an amount in DZD; staff review, resolve, or refuse it with a reason; every action is recorded in the claim timeline and the audit log; and every claim code can be verified publicly without exposing private citizen data.

The interface is minimal and themeable: pure white background, pure black text, and fire orange accents by default, with a persisted dark theme toggle. It uses English, French, and Arabic with full RTL support, native scrolling with GSAP motion, and clean JavaScript and JSX.

## Preview

![Landing](preview/landing.png)

![Nouvelle](preview/nouvelle.png)

![Demandes](preview/demandes.png)

![Tableau De Bord](preview/tableaudebord.png)

## Stack

- Client: React 19, Vite, React Router, Mantine UI, GSAP with ScrollTrigger, MapLibre GL JS with OpenFreeMap tiles, Recharts, i18next, Firebase Web SDK, Google Sans Flex, Google Sans Code, and IBM Plex Sans Arabic.
- Data and identity: Firebase Auth, Firestore, and Cloud Storage, with local Firebase Emulators for development.
- Input protection: built-in image captcha generated and verified server-side, with one-time tokens and expiry.
- Server: Node.js ESM, Express, Zod validation, Helmet, CORS, express-rate-limit, multer, sharp, Firebase Admin SDK.

## Features

- French, English and Arabic support with RTL
- Notification system
- Admin dashboard
- Captcha code verification
- GSAP animations
- Mobile responsiveness
- Realtime database
- Dark mode
# And much more
