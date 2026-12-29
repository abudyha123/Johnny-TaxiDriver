# Johnny Taxi Driver

A portfolio project by **Abudy Hamawy**

The website of **Johnny Taxi (ג׳וני טקסי)**, a wheelchair-accessible taxi service in Haifa and northern Israel that also runs trips to and from Ben Gurion Airport. It is a live business site in Hebrew, English and Arabic. Visitors can call, send a WhatsApp message or request a ride, on a phone or a computer.

**Live site:** https://johnny-taxidriver.vercel.app/

![The Johnny Taxi homepage on a desktop screen, in Hebrew](docs/screenshots/desktop-hero.jpg)

## The business need

Johnny Taxi carries regular passengers and passengers who use wheelchairs. Before booking, a wheelchair user or their family wants to see that the vehicle really is accessible. Johnny needs the details of each trip before he can confirm it: pickup, destination, date, time, number of passengers and whether a wheelchair is coming.

The site had to:

- show the real vehicle and its wheelchair ramp, with no stock photos or invented reviews
- open in Hebrew, with English and Arabic available, and lay out correctly both right to left and left to right
- put calling and WhatsApp one tap away, especially on phones
- collect a complete ride request, with wheelchair access as a required question
- run without a backend, a database or paid services, and store no customer data
- keep identifying details off the site: number plates are blurred and no licence number is published

## What the site does

- **Real photos and video.** Every image shows Johnny's own taxi. The "On our way to you" (בדרך אליכם) scene plays four real clips as the visitor scrolls: on the road, arriving, the manual wheelchair ramp and driving off. Visitors who have reduced motion turned on see still photos instead, and if a clip can't play, the scene switches to videos with a play button.
- **Three languages.** Hebrew by default, with English and Arabic in the language menu. The page direction switches between right to left and left to right with the language.
- **Ride requests through WhatsApp.** The form asks for name, phone, pickup, destination, date, time, passengers and wheelchair access, plus an optional email and notes. It checks the required fields, then opens WhatsApp with one ordered message for Johnny. The form states that a request is not yet a confirmed ride, and after sending it keeps a manual WhatsApp link on screen in case the chat didn't open.
- **Call and WhatsApp everywhere.** The buttons appear in the header, the first screen, the emergency section, the booking panel, the contact section and the footer. On phones, a bottom bar with Call, WhatsApp and Book appears after the first screen and hides while the booking form is visible.
- **Responsive layout.** The same page adapts from phone screens to wide desktops. The large photos are WebP files in several sizes. Screens up to 820 px wide load 960 px video clips, and larger screens load 1600 px clips.
- **No backend.** The site is static. The ride request is built in the visitor's browser and exists only in the WhatsApp chat they send.

### The WhatsApp message

With the site in English, a request arrives in this format (the Hebrew and Arabic versions follow the same order):

```text
New Booking Request

Name: <name>
Phone: <phone>
From: <pickup address>
Destination: <destination>
Date: <date>
Time: <time>
Passengers: <number>
Wheelchair access: Yes (Wheelchairs: <number>)
Email: <only if given>
Notes: <only if given>

Sending this request is not a booking confirmation. Your ride will be confirmed with Johnny.
```

## Screenshots

These were taken from the production site in December 2026. Phone screenshots use a 390 px-wide screen. The taxi's side number is blurred.

| Phone: first screen | Phone: the ramp scene and the quick-action bar | Phone: booking form |
|---|---|---|
| ![The first screen on a phone](docs/screenshots/mobile-hero.jpg) | ![The wheelchair ramp scene on a phone, with the Call, WhatsApp and Book bar](docs/screenshots/mobile-journey.jpg) | ![The ride request form on a phone](docs/screenshots/mobile-booking.png) |

**The wheelchair ramp scene on desktop**

![The scroll-driven scene showing the manual wheelchair ramp](docs/screenshots/desktop-journey.jpg)

**The ride request form on desktop**

![The booking form with the wheelchair access question and the WhatsApp button](docs/screenshots/desktop-booking.png)

**The English version, laid out left to right**

![The homepage in English](docs/screenshots/desktop-hero-en.jpg)

## Built with

| Area | Technology |
|---|---|
| Interface | React 18 and TypeScript |
| Build | Vite 5 |
| Styling | Tailwind CSS 3, PostCSS and Autoprefixer |
| Languages and text direction | i18next, react-i18next and i18next-browser-languagedetector |
| Icons | lucide-react |
| Fonts | Rubik, Assistant and IBM Plex Sans Arabic from Google Fonts |
| Code checks | ESLint with typescript-eslint |
| Hosting | Vercel, connected to this GitHub repository |

## How it was developed

1. **First version (May 2025).** A one-page React and TypeScript site in Hebrew and English, with stock images, deployed on Vercel from this repository.
2. **Real content (August 2026).** Added Arabic, replaced the stock images with photos of the taxi, reworked the services, service areas, booking and contact sections, and made the booking form send requests through WhatsApp.
3. **Redesign (November 2026).** A new dark design, the original photo in the first screen, the scroll-driven video scene and the phone quick-action bar. The booking form gained a required wheelchair-access question and a note that a request is not yet a confirmed ride. The redesign was built on a separate branch and reviewed on a Vercel preview.
4. **An option that was not adopted (November 2026).** A version that saved requests in Firebase was built and tested on the `feature/firebase-requests` branch. It had a request screen for Johnny, request tracking for customers, Firestore security rules with automated tests in GitHub Actions and Telegram alerts, and it ran only on Vercel previews. I decided to keep WhatsApp booking, so the site stores no customer data and needs no paid services.
5. **Release (December 2026).** The redesign, with WhatsApp booking, was released on `main` and went live.

## Deployment

The repository is connected to Vercel through its GitHub integration:

- Every push to `main` triggers a production build (`npm run build`) and publishes it to https://johnny-taxidriver.vercel.app/.
- Pushes to other branches get their own preview addresses, which are used to check changes before they are merged.
- The production site needs no server code and no secret keys.

## Run locally

Requires Node.js.

```bash
npm install
npm run dev       # development server
npm run build     # production build in dist/
npm run preview   # serve the production build locally
```

## Project structure

```
├── public/
│   ├── images/              # photos of the taxi (WebP in several sizes)
│   └── media/journey/       # the four video clips (960 px and 1600 px) and their poster images
├── src/
│   ├── components/          # page sections: Header, Hero, Journey, Features, ServiceAreas, BookingForm, Contact, Footer, MobileActionBar
│   │   └── three/           # an earlier 3D experiment, not used by the site
│   ├── constants/           # services and service areas
│   ├── i18n/                # i18next setup and the Hebrew, English and Arabic texts
│   ├── App.tsx
│   └── main.tsx
├── docs/screenshots/        # images used in this README
└── index.html
```

## About this project

Built by Abudy Hamawy for Johnny Taxi, with AI-assisted development tools, mainly Claude. I defined what the site needed to do, supplied the real photos and videos, chose the design and the WhatsApp booking approach, reviewed changes on Vercel previews and decided what went live.

## Author

**Abudy Hamawy**, BSc Information Systems student

[GitHub](https://github.com/abudyha123) | [LinkedIn](https://www.linkedin.com/in/abudy-hamawy-777283300/)
