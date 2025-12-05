# RunningMind - Next.js App

This is a Next.js application converted from the original Vite React app, using the App Router and Tailwind CSS.

## Features

- ✅ Next.js 15 with App Router
- ✅ Tailwind CSS configured
- ✅ shadcn/ui components
- ✅ TypeScript support
- ✅ Landing page layout from original index.html

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
runningmind/
├── app/
│   ├── layout.tsx      # Root layout with metadata
│   ├── page.tsx        # Home page (landing page)
│   └── globals.css     # Global styles with Tailwind
├── components/
│   ├── ui/             # shadcn/ui components
│   └── providers.tsx   # Client-side providers
├── hooks/              # React hooks
├── lib/
│   └── utils.ts        # Utility functions
└── public/
    └── assets/         # Static assets (logo, images)
```

## Build

To create a production build:

```bash
npm run build
npm start
```

## Notes

- All components are configured for Next.js App Router
- Client components are marked with "use client" directive
- Assets are served from the `/public` folder
- Metadata from the original index.html is included in the root layout

