# Hi, I'm TimboMakes

I build 3D web apps, browser games, and full-stack tools, and I ship them fast. Most projects here started as a quick experiment and grew into live demos with custom Blender and MagicaVoxel Draco `.glb` assets, procedural Web Audio, and real backends on Supabase, Cloudflare Pages, or GitHub Pages.

I care about tight iteration loops, strict TypeScript, clear performance budgets, accessible motion, and automated CI checks. Every repo below links to a live demo and source code.

Full portfolio: [timboslicedmg.github.io](https://timboslicedmg.github.io/)

## Stack and workflow

- Frontend, motion, and 3D: React 19, TypeScript (Strict, `@total-typescript/ts-reset`), Vite, Tailwind CSS v4, GSAP, Three.js, React Three Fiber (`@react-three/fiber`, `@react-three/drei`, `@react-three/postprocessing`), Web Audio API, Blender and MagicaVoxel (Draco/Meshopt `.glb`, ORM PBR)
- State, validation, and backend: Zustand, React Hook Form + Zod, TanStack Query, Supabase (Postgres, Auth, RLS, Edge Functions, `pg_cron`), SQLite, Cloudflare Pages, GitHub Pages
- Quality, a11y, and workflow: Vitest, React Testing Library, Playwright + `@axe-core/playwright`, GitHub Actions (Branch -> PR -> CI squash-merge), React `ErrorBoundary`, automated media and 3D inspection pipelines

## Featured projects

| Project | What it does | Links |
| :--- | :--- | :--- |
| CoreSync Logistics - Inventory & Client Portal | Public B2B warehouse portal demo with instant Admin and Client role switching, a check-in/out shipment ledger, lazy-loaded 6-tab Excel and PDF exports (initial JS cut from 425 kB to 214 kB gzipped), and QR scanning. | [Live Demo](https://timboslicedmg.github.io/inventory-portal-demo/) · [Source](https://github.com/TimboSliceDMG/inventory-portal-demo) |
| Dragon Trap V3 | Isometric 3D puzzle-action game at 60fps with zero per-frame React re-renders, custom Blender `.glb` models, real-time BFS territory trapping, a 4-Relic skill tree, and a 7-track Web Audio synthwave OST. | [Play Live](https://timboslicedmg.github.io/dragon-trap-v3/) · [Source](https://github.com/TimboSliceDMG/dragon-trap-v3) |
| Bethlehem Wing Tracker V2 | Community wing guide PWA backed by Supabase Postgres and Row-Level Security, with a dark-mode Leaflet map, weighted 3-category scoring, Rankings Podium, Wing Passport, and local SQLite seed scripts. | [Launch PWA](https://timboslicedmg.github.io/bethlehem-wing-tracker-v2/) · [Source](https://github.com/TimboSliceDMG/bethlehem-wing-tracker-v2) |
| Kaizen Garden V2 | 3D Kyoto Zen courtyard habit tracker with a 7-stage procedural Bonsai, dynamic raked sand, 8 unlockable relics, GSAP camera moves, and a Web Audio sound engine. | [Launch 3D App](https://timboslicedmg.github.io/kaizen-garden-v2/) · [Source](https://github.com/TimboSliceDMG/kaizen-garden-v2) |
| R3F GLB Studio (v1.2) | Custom React Three Fiber inspector for `.glb` files and asset packs. Supports drag-and-drop models or folders, URL pack deep-links, lazy `.zip` packs, custom pedestals, camera presets, PNG snapshots, live mesh telemetry, and selective HDR bloom. | [Launch 3D Viewer](https://timboslicedmg.github.io/r3f-glb-studio/) |
| Low-Poly Forest Pack V3 | Six low-poly forest props modeled in Blender 5.1 and Draco-compressed via headless CLI (391 KB down to 154 KB total), live inside R3F GLB Studio with pack switching and Forest IBL lighting. | [Inspect 6-Prop Pack](https://timboslicedmg.github.io/r3f-glb-studio/?pack=low-poly-forest) |
