---
title: Stack Web
subtitle: Las piezas con las que se arma un frontend
group: Frontend - Web
order: 2
summary: "¿Qué base elegir para el frontend según SEO, tráfico y datos?"
---

## Meta-frameworks

| Framework    | Bundler   | Objetivo                                               | Destaca en                       |
| ------------ | --------- | ------------------------------------------------------ | -------------------------------- |
| **Astro**    | Vite      | Landing pages, blogs, docs, portfolio                  | Sitios estáticos                 |
| **React**    | Vite      | SaaS internos, dashboards, MVPs                        | Ecosistema React                 |
| **TanStack** | Vite      | Paneles admin con tablas y filtros complejos           | Manejo intensivo de datos        |
| **Svelte**   | Vite      | Herramientas interactivas, apps de escritorios         | Rendimiento                      |
| **Next.js**  | Turbopack | Tiendas online (e-commerce), sites con SSR/ISR         | Público / SEO                    |
| **Qwik**     | Vite      | Portales de alto tráfico, sites de gobierno, prensa    | Carga instantánea                |
| **Fresh**    | Deno      | Tiendas en el Edge, blogs dinámicos, BFF de un backend | Edge, 0 JS por defecto           |
| **vinext**   | Vite      | Apps Next.js con deploy a Cloudflare/Vercel/Netlify    | Deploy universal, builds rápidos |

## Runtime del cliente

| Nombre             | Uso                                                                                                |
| ------------------ | -------------------------------------------------------------------------------------------------- |
| **Web worker**     | Segundo plano: mueve cálculo pesado fuera del hilo principal para no bloquear la interfaz          |
| **Service worker** | Caché y offline: intercepta la red para servir respuestas cacheadas y sincronizar en segundo plano |
