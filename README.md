<<<<<<< HEAD

=======
# ICPC Tanta Community Website

A Vite + React project for the ICPC Tanta community, built with TypeScript and client-side routing.

## Features

- Vite-powered React app
- Hash-based routing with `react-router-dom`
- Pages for Home, About, Team, Events, Training, and Roadmaps
- Animated and accessible UI using `framer-motion` and `lucide-react`

## Project Structure

- `App.tsx` — app entry component with router setup
- `index.tsx` — React mount point
- `components/` — shared layout and UI components
- `pages/` — route page components
- `public/` — static assets and images
- `src/` — Vite environment declarations

## Prerequisites

- Node.js 18+ recommended
- npm package manager

## Setup

1. Install dependencies

```bash
npm install
```

1. Run the app locally

```bash
npm run dev
```

1. Open the local preview URL shown in the terminal (usually `http://localhost:5173`)

## Build

Build the production bundle:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

## Notes

- The app uses `HashRouter` for route handling, so deployed URLs are compatible with static hosting.
- No backend is required for the current site; it is a static client-side application.

## License

This project is currently private and not licensed for public distribution.
>>>>>>> 96bdea5 (Add workspace configuration and new assets)
