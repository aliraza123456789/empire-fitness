# Empire Fitness

**A luxury dark-and-gold strength & conditioning club website built with Next.js 15, TypeScript, Tailwind CSS, Framer Motion, and Three.js.**

![Next.js](https://img.shields.io/badge/Next.js-15.5.25-000000?style=flat-square&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7.3-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-18.3.1-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4.17-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-0.171.0-000000?style=flat-square&logo=three.js&logoColor=white)

## Overview

**Empire Fitness** is a production-ready website for a premium strength and conditioning club, built with the Next.js 15 App Router, TypeScript, Tailwind CSS, Framer Motion, and Three.js. Its visual identity mirrors the club's fluted charcoal slat wall, brushed gold lettering, and concrete-and-graphite interior (`ink`, `slat`, `graphite`, `steel`, `gold`, and `bone` tokens in `tailwind.config.ts`). All site copy, pricing, hours, contact details, navigation, and image paths are centralized in a single file: `lib/content.ts`.

## Key Features

- **Full Landing Page Sections**: Modular sections for `Navbar`, `Hero`, `About`, `Facilities`, `Memberships`, `Trainers`, `Gallery`, `Testimonials`, `Contact`, `FinalCta`, and `Footer`.
- **Three.js Ambient Gold Dust Effect**: Custom `GoldDust.tsx` and `GoldDustLayer.tsx` components powered by `three` (transpiled cleanly via `transpilePackages: ['three']` in `next.config.mjs`).
- **Motion & Interactive UI Components**: Smooth animations and interactive details using Framer Motion (`Reveal.tsx`, `TiltCard.tsx`, `SectionHeading.tsx`, and `Lightbox.tsx`).
- **Single-Source Content Management**: All editable text, plan features, schedules, social links, and images live in `lib/content.ts`.
- **Contact API Route**: Includes a Next.js App Router API endpoint at `app/api/contact/route.ts`.
- **SEO & Legal Pages**: Built-in `app/sitemap.ts`, `app/robots.ts`, `app/privacy/page.tsx`, and `app/terms/page.tsx`.
- **Optimized Media**: Configured for `image/avif` and `image/webp` delivery with responsive `deviceSizes` and `poweredByHeader: false`.

## Tech Stack

| Category | Technology / Library | Version |
| :--- | :--- | :--- |
| Framework | Next.js (App Router) | `^15.5.25` |
| Language | TypeScript | `^5.7.3` |
| UI Library | React / React DOM | `^18.3.1` |
| Styling | Tailwind CSS / PostCSS / Autoprefixer | `^3.4.17` / `^8.4.49` / `^10.4.20` |
| Animations | Framer Motion | `^11.15.0` |
| 3D Graphics | Three.js (`three` / `@types/three`) | `^0.171.0` |
| Icons | Lucide React | `^0.468.0` |
| Linting | ESLint / `eslint-config-next` | `^8.57.1` / `^15.5.25` |
| Runtime | Node.js | `>=18.17` |

## Project Structure

```text
empire-fitness/
├── app/
│   ├── api/contact/route.ts     # Contact form API route
│   ├── privacy/page.tsx         # Privacy policy page
│   ├── terms/page.tsx           # Terms of service page
│   ├── layout.tsx               # Root layout
│   ├── page.tsx                 # Main club landing page
│   ├── robots.ts                # Dynamic robots.txt
│   └── sitemap.ts               # Dynamic sitemap.xml
├── components/
│   ├── sections/                # Hero, About, Facilities, Memberships, Trainers, Gallery, Testimonials, Contact, FinalCta, Navbar, Footer
│   ├── three/                   # GoldDust, GoldDustLayer
│   └── ui/                      # Lightbox, Reveal, SectionHeading, TiltCard
├── lib/
│   └── content.ts               # Centralized copy, pricing, hours & image config
├── next.config.mjs
├── package.json
├── postcss.config.mjs
├── tailwind.config.ts
└── tsconfig.json
```

## Getting Started

### Prerequisites

- **Node.js `18.17` or newer**
- **npm**

### Setup & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/aliraza123456789/empire-fitness.git
   cd empire-fitness
   ```
2. **Install dependencies**
   ```bash
   npm install
   ```
3. **Start the development server**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Next.js development server. |
| `npm run build` | Creates the production build. |
| `npm start` | Serves the production build. |
| `npm run lint` | Runs ESLint checks. |
| `npm run typecheck` | Runs TypeScript checking (`tsc --noEmit`). |

### Deployment Note

Before deploying (e.g., to Vercel), update `site.url` inside `lib/content.ts` to your live domain so canonical URLs, Open Graph metadata, `sitemap.xml`, and `robots.txt` point to the correct origin.

## Maintainer

Maintained by **[@aliraza123456789](https://github.com/aliraza123456789)**.

## License

Please refer to the repository or contact the maintainer **@aliraza123456789** regarding licensing and reuse terms.
