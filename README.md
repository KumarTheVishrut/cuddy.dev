# Cuddy Waitlist

Single-page early-access site for [getcuddy.dev](https://getcuddy.dev), built with Astro and Tailwind CSS.

## Run locally

```sh
npm install
npm run dev
```

Build the production output with:

```sh
npm run build
```

## Structure

```text
src/
├── components/
│   ├── Hero.astro
│   ├── Problem.astro
│   ├── Features.astro
│   ├── WhyNow.astro
│   ├── FAQ.astro
│   ├── FinalCTA.astro
│   ├── WaitlistButton.astro
│   ├── HubSpotModal.astro
│   └── Footer.astro
├── layouts/Layout.astro
├── pages/index.astro
└── styles/global.css
```

## Before launch

- Replace `public/og-placeholder.svg` with the final 1200×630 social image and update its path in `src/layouts/Layout.astro` if needed.
- Replace or refine `public/favicon.svg` when the final brand mark is ready.

## HubSpot

Every “Join the Waiting List” button opens an accessible modal containing the HubSpot form for portal `246902664` and form `4086ff56-676d-4c5c-9c9a-4b15c9187cf0`. The embed configuration lives in `src/components/HubSpotModal.astro`.

## Firebase later

The site now builds as fully static output, including the client-side HubSpot embed. It can be served directly through Firebase Hosting without a Cloud Function for waitlist submissions.
