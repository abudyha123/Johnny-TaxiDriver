# Johnny Taxi (ג׳וני טקסי)

Website for Johnny Taxi, a wheelchair-accessible taxi service in Haifa and northern Israel, including trips to and from Ben Gurion Airport.

**Live site:** https://johnny-taxidriver.vercel.app/

## Features

- One-page site in Hebrew, English and Arabic, with a language switcher in the header.
- Real photos and a scroll-driven video section ("בדרך אליכם") built from four real clips, with a static version for reduced-motion settings and a play-button fallback if a clip cannot load.
- Ride-request form with pickup, destination, date, time, passengers and a required wheelchair-access question. Sending it opens WhatsApp with the request filled in, and the form notes that a request is not yet a confirmed ride.
- Call and WhatsApp buttons throughout the page, plus a quick-action bar on phones.
- Sections for services, service areas and contact details.
- No backend: the site does not store customer details.

## Built with

React 18, TypeScript, Vite, Tailwind CSS, i18next with react-i18next, and lucide-react icons. Hosted on Vercel, which deploys the `main` branch.

## Run locally

```bash
npm install
npm run dev      # development server
npm run build    # production build in dist/
```

## About the project

Personal project by Abudy Hamawy. Built with AI-assisted development tools, mainly Claude: I set the direction, made the decisions and reviewed the results.
