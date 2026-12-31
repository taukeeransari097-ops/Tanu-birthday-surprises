# A Birthday Surprise

A private, mobile-first birthday experience built with React + Vite, Framer Motion and GSAP.

## 1. Personalize it first

Open `src/config/siteConfig.js` and edit:
- `girlfriendName`, `senderName`
- `birthdayDate` (ISO format: `YYYY-MM-DD`)
- `pin` (four digits; this is a playful client-side gate, not security)
- birthday message, letter, appreciation notes and memory captions
- music track title and audio path

Nine supplied illustrated portraits of Tanu are already included in `public/images/` and wired into the hero, timeline, gallery, letter, gift and finale. You can replace them or rearrange them in `src/config/photos.js`.
Put optional music and voice recordings in `public/audio/`. Missing optional audio is handled gracefully.

Suggested photo filenames are listed in `src/config/photos.js`. Use your own images; this project does not upload them to a third party.

## 2. Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## 3. Production build

```bash
npm run build
npm run preview
```

## 4. Deploy to Vercel

Import the project into Vercel. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.

## Notes
- The PIN is visible in client-side source after build. It is only a fun surprise gate.
- Add real dates and captions in the configuration; sample memories are clearly marked for editing.
- The cake includes a lightweight CSS fallback and does not require WebGL.
- Respectful reduced-motion settings are built in.
