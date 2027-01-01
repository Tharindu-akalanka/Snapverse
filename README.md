# SnapVerse

SnapVerse is a photography studio website and client workflow for browsing
photo galleries, enquiring about sessions, and booking photography packages.
It also includes an optional client photo-selection portal and a Lightroom
Classic handoff for photographers.

## Features

- Studio landing page with services, testimonials, and contact form
- Portfolio albums with category filters, album detail pages, and galleries
- Multi-step booking flow for session category, date, package, and requirements
- Admin area for creating albums, uploading images, and controlling visibility
- Google Drive and Facebook image import options in the album admin workflow
- Optional client proofing at `/select`, with photo selections and notes
- Optional Lightroom Classic plug-in and Windows bridge for importing client
  selections into a catalog

## Tech stack

- Next.js 16 App Router, React 19, and TypeScript
- Tailwind CSS 4 and Framer Motion
- Firebase Authentication, Cloud Firestore, and Cloud Storage
- Firebase Admin SDK and Google Drive/Gmail integrations for server-side
  proofing workflows
- Node.js for the optional Windows Lightroom bridge

## Run locally

1. Install Node.js 22 or later.
2. Install the project dependencies:

   ```sh
   npm ci
   ```
3. Configure the Firebase web app settings required by `lib/firebase.ts` in
   `.env.local`. For the optional proofing and Google integrations, configure
   the server-only variables in `.env.proofing.example` and follow
   [photo-selection setup](docs/PHOTO-SELECTION-SETUP.md). Do not expose server
   credentials as `NEXT_PUBLIC_` variables or commit populated environment
   files.
4. Start the development server:

   ```sh
   npm run dev
   ```

   Open the local URL printed by Next.js (usually `http://localhost:3000`).

Run the available checks with:

```sh
npm run lint
npm run build
npm run test:proofing
```

The proofing integrations require configured Firebase and Google credentials;
the public portfolio can be developed separately from the optional
Drive/Gmail/Lightroom workflow.

## Project map

- `app/`: website pages and API routes
- `components/`: shared layout, UI, gallery, and booking components
- `data/`: portfolio albums and booking packages
- `lib/`: Firebase access, authentication, and proofing services
- `docs/`: photo-selection setup and test notes
- `desktop/snappers-select/`: Lightroom Classic plug-in and Windows bridge
