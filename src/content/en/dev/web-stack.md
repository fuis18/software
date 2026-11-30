---
title: Web Stack
subtitle: The pieces a frontend is built from
group: Frontend - Web
order: 2
summary: "Which base to choose for the frontend based on SEO, traffic, and data?"
---

## Meta-frameworks

| Framework    | Bundler   | Goal                                                    | Excels in                        |
| ------------ | --------- | ------------------------------------------------------- | -------------------------------- |
| **Astro**    | Vite      | Landing pages, blogs, docs, portfolio                   | Static sites                     |
| **React**    | Vite      | Internal SaaS, dashboards, MVPs                         | React ecosystem                  |
| **TanStack** | Vite      | Admin panels with complex tables and filters            | Data-intensive handling          |
| **Svelte**   | Vite      | Interactive tools, desktop apps                         | Performance                      |
| **Next.js**  | Turbopack | Online stores (e-commerce), sites with SSR/ISR          | Public / SEO                     |
| **Qwik**     | Vite      | High-traffic portals, government sites, press           | Instant loading                  |
| **Fresh**    | Deno      | Edge stores, dynamic blogs, BFF for a backend            | Edge, 0 JS by default            |
| **vinext**   | Vite      | Next.js apps deployed to Cloudflare/Vercel/Netlify      | Universal deploy, fast builds    |

## Client runtime

| Name               | Use                                                                                                |
| ------------------ | -------------------------------------------------------------------------------------------------- |
| **Web worker**     | Background: moves heavy computation off the main thread so it doesn't block the interface           |
| **Service worker** | Cache and offline: intercepts the network to serve cached responses and sync in the background      |
