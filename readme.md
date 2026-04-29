# Awesome b10cks Vue & Nuxt [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

> A curated ecosystem of Vue & Nuxt packages powering production-grade web experiences — handpicked from real-world projects built with **[@b10cks/nuxt](https://github.com/b10cks/sdk)** and **[@b10cks/vue](https://github.com/b10cks/sdk)**.

<br>

<p align="center">
  <img src="https://img.shields.io/badge/Vue-3.x-42b883?style=flat-square&logo=vuedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Nuxt-4.x-00DC82?style=flat-square&logo=nuxt.js&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind-4.x-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" />
</p>

<br>

## Contents

- [b10cks Ecosystem](#-b10cks-ecosystem)
- [Framework Core](#-framework-core)
- [UI & Components](#-ui--components)
- [Internationalization](#-internationalization)
- [Images & Icons](#️-images--icons)
- [Styling & Layout](#-styling--layout)
- [Maps & Geolocation](#️-maps--geolocation)
- [Dates & Utilities](#-dates--utilities)
- [Forms & Email](#️-forms--email)
- [Auth & Validation](#-auth--validation)
- [SEO & Schema](#-seo--schema)
- [Animation & 3D](#-animation--3d)
- [Testing & Quality](#-testing--quality)
- [Developer Tooling](#️-developer-tooling)

---

## b10cks Ecosystem

The foundation of content-driven Nuxt applications with a flexible block-based architecture.

- **[@b10cks/nuxt](https://github.com/b10cks/sdk)** `^2.x` — Drop-in Nuxt module for block-based page composition. Powers stammdesign, rockhouse and more. Pairs seamlessly with b10cks headless CMS.
- **[@b10cks/vue](https://github.com/b10cks/sdk)** — The Vue-only counterpart for standalone apps that don't need the full Nuxt stack. Brings the same composable block architecture to any Vue 3 project.

> 💡 Both packages share the same design philosophy: **composable, headless, and CMS-agnostic.** Drop your content in, let b10cks handle the rendering.

## Framework Core

The backbone of every project in this stack.

- **[nuxt](https://nuxt.com)** `^4.x` — The intuitive Vue framework. File-based routing, SSR, SSG, and hybrid rendering out of the box.
- **[vue](https://vuejs.org)** `^3.5` — Progressive JavaScript framework. Composition API, `<script setup>`, and reactivity at its finest.
- **[vue-router](https://router.vuejs.org)** `^5.x` — Official router for Vue 3 with typed routes and navigation guards.
- **[rolldown-vite](https://rolldown.rs)** — Rust-powered Vite replacement for dramatically faster production builds. Used as a `vite` override across multiple projects.

## UI & Components

Accessible, unstyled, and composable primitives for building design systems.

- **[reka-ui](https://reka-ui.com)** `^2.x` — Headless, accessible component primitives for Vue 3. The spiritual successor to Radix Vue. Used in gertdamberger and rockhouse.
- **[shadcn-nuxt](https://www.shadcn-vue.com)** `2.x` — Beautiful, copy-paste components built on Reka UI + Tailwind. Rapid UI scaffolding without vendor lock-in.
- **[@headlessui/vue](https://headlessui.com)** `^1.7` — Completely unstyled, fully accessible UI components from the Tailwind Labs team.
- **[class-variance-authority](https://cva.style)** `^0.7` — Type-safe component variant management. The missing piece for building robust design systems in Vue.
- **[clsx](https://github.com/lukeed/clsx)** — Tiny utility for constructing class strings conditionally.

## Internationalization

Multi-language support, done right.

- **[@nuxtjs/i18n](https://i18n.nuxtjs.org)** `^10.x` — First-class i18n for Nuxt. Route-based locales, lazy-loading translations, and SEO-friendly URL strategies.
- **[vue-i18n](https://vue-i18n.intlify.dev)** `^8–9` — The standard i18n solution for Vue applications.

## Images & Icons

Performance-optimized media with a great DX.

- **[@nuxt/image](https://image.nuxt.com)** `2.x` — Automatic image optimization, lazy loading, and provider-agnostic transforms (Cloudinary, Imgix, IPX, and more).
- **[@nuxt/icon](https://github.com/nuxt/icon)** `2.x` — 200,000+ icons via Iconify, rendered as SVG or CSS. Zero-config, tree-shaken.
- **[@iconify-json/lucide](https://lucide.dev)** — Clean, consistent Lucide icons. The modern open-source alternative to Feather.
- **[@iconify-json/ph](https://phosphoricons.com)** — Phosphor Icons — a flexible icon family for interfaces, diagrams, and the web.
- **[vite-svg-loader](https://github.com/jpkleemans/vite-svg-loader)** `^5.1` — Import SVGs as Vue components with full TypeScript support. Inline SVGs without the boilerplate.
- **[flag-icons](https://flagicons.lipis.dev)** — CSS flag icons for all countries. Used in globalized UIs across multiple projects.

## Styling & Layout

Modern CSS tooling that scales from prototype to production.

- **[tailwindcss](https://tailwindcss.com)** `^4.x` — Utility-first CSS framework. Version 4 brings a blazing-fast Rust engine and native CSS cascade layers.
- **[@tailwindcss/vite](https://tailwindcss.com/docs/installation/using-vite)** — The official Vite plugin for Tailwind CSS v4. Zero-config, PostCSS-free.
- **[@tailwindcss/typography](https://tailwindcss.com/docs/typography-plugin)** — Beautiful typographic defaults for HTML content rendered from Markdown or a CMS.
- **[tw-animate-css](https://github.com/Wombosvideo/tw-animate-css)** — Tailwind-compatible animation utilities. Framer Motion vibes, zero JavaScript.
- **[sass](https://sass-lang.com)** — The mature, stable CSS pre-processor. Still the go-to for complex variable systems and legacy design tokens.
- **[marked](https://marked.js.org)** `^16–18` — A blazing-fast Markdown parser and compiler for the browser and Node.js.

## Maps & Geolocation

Rich mapping experiences in Vue and Nuxt.

- **[leaflet](https://leafletjs.com)** `^1.9` — The leading open-source JavaScript library for mobile-friendly interactive maps.
- **[leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster)** — Marker clustering plugin for Leaflet. Essential when rendering hundreds of map pins.
- **[@googlemaps/js-api-loader](https://github.com/googlemaps/js-api-loader)** — Official Google Maps JavaScript API loader with a modern Promise-based API.
- **[@googlemaps/places](https://github.com/googlemaps/google-maps-js-api-loader)** — Type-safe bindings for the Google Places API.

## Dates & Utilities

Battle-tested utilities that show up in every project.

- **[dayjs](https://day.js.org)** `^1.11` — Immutable, 2KB date library with a Moment.js-compatible API. Used across 4+ projects.
- **[date-fns](https://date-fns.org)** `^4.x` — Modular date utility library. Tree-shakeable and TypeScript-first.
- **[@vueuse/core](https://vueuse.org)** `^13–14` — Collection of 200+ essential Vue composition utilities. The most downloaded Vue utility library.
- **[@vueuse/nuxt](https://vueuse.org/nuxt/README.html)** — Auto-imports for VueUse in Nuxt. Zero-configuration SSR-safe composables.
- **[lodash-es](https://lodash.com)** — ESM-compatible build of Lodash. Tree-shakeable utility functions for data manipulation.
- **[defu](https://github.com/unjs/defu)** — Deep object defaults merging. Small but powerful UnJS utility.
- **[slug](https://github.com/troxler/slug)** — Slugify strings for URLs and IDs with Unicode support.
- **[zod](https://zod.dev)** `^4.x` — TypeScript-first schema validation. Runtime type safety for API responses, forms, and configs.

## Forms & Email

End-to-end form handling from UI to delivery.

- **[@vue-email/components](https://vue-email.com)** — Build responsive HTML emails with Vue components. Finally, email templates with a real DX.
- **[nodemailer](https://nodemailer.com)** `^8` — The standard Node.js email sending library.
- **[nuxt-nodemailer](https://github.com/nuxt-community/nodemailer-module)** — Nuxt server-side email sending with zero boilerplate.
- **[@mailchimp/mailchimp_marketing](https://mailchimp.com/developer)** — Official Mailchimp Marketing API client.

## Auth & Validation

Security primitives for production applications.

- **[zod](https://zod.dev)** — TypeScript-first schema validation used for both form input and API contract enforcement.
- **[jwt-decode](https://github.com/auth0/jwt-decode)** — Lightweight JWT decoding (no validation) for reading token payloads client-side.
- **[js-cookie](https://github.com/js-cookie/js-cookie)** — Simple, lightweight cookie API for browser-side session management.
- **[cookie-es](https://github.com/unjs/cookie-es)** — Universal cookie parsing and serialization from the UnJS ecosystem. SSR-safe.
- **[phone](https://github.com/gothinkster/realworld)** `^3.x` — Phone number validation and E.164 formatting for 240+ countries.
- **[zxcvbn](https://github.com/dropbox/zxcvbn)** — Realistic password strength estimation from Dropbox. No regex, real-world scoring.
- **[@sentry/vue](https://sentry.io)** `^8` — Error monitoring and performance tracking for Vue and Nuxt applications.

## SEO & Schema

Make your apps discoverable and semantically rich.

- **[@nuxtjs/seo](https://nuxtseo.com)** `^5.x` — All-in-one SEO toolkit for Nuxt: meta tags, OG images, sitemaps, and robots.txt.
- **[nuxt-schema-org](https://schema.nuxt.com)** `^5–6` — Effortless JSON-LD structured data for Nuxt. Powers rich search results.
- **[@nuxtjs/sitemap](https://sitemap.nuxtjs.org)** — Automatic sitemap generation with dynamic routes and i18n support.
- **[@nuxtjs/robots](https://robots.nuxtjs.org)** — `robots.txt` management as a Nuxt module.
- **[nuxt-api-party](https://nuxt-api-party.byjohann.dev)** — Type-safe API proxy for Nuxt. Securely call third-party APIs without exposing credentials.

## Animation & 3D

Push Vue beyond the flatlands.

- **[animejs](https://animejs.com)** `^4.x` — Lightweight JavaScript animation engine with a delightful API. CSS, SVG, DOM attributes, and JS objects.
- **[gsap](https://gsap.com)** `^3.12` — The industry-standard JavaScript animation library. From simple tweens to complex timelines.
- **[@tresjs/nuxt](https://tresjs.org)** `^5.x` — Three.js for Nuxt with Vue components. Declarative 3D scenes in your Nuxt app.
- **[@tresjs/cientos](https://cientos.tresjs.org)** — Ready-made helpers, abstractions, and components for TresJS scenes.
- **[three](https://threejs.org)** `^0.184` — The de facto standard for WebGL-powered 3D in the browser.
- **[@lottiefiles/lottie-player](https://lottiefiles.com)** — Web component for Lottie animations. Drop in After Effects animations with a single tag.

## Testing & Quality

Ship with confidence.

- **[vitest](https://vitest.dev)** `^2.x` — Vite-native unit testing framework. Blazing fast, Jest-compatible.
- **[@nuxt/test-utils](https://nuxt.com/docs/getting-started/testing)** — Official testing utilities for Nuxt components and composables.
- **[@vue/test-utils](https://test-utils.vuejs.org)** — The official test utility library for Vue 3.
- **[vue-tsc](https://github.com/vuejs/language-tools)** `^3.x` — TypeScript type checking for Vue SFCs. Run `vue-tsc --noEmit` in CI.
- **[typescript](https://www.typescriptlang.org)** `^5–6` — JavaScript with syntax for types. Every project in this stack runs TypeScript.

## Developer Tooling

Productivity multipliers for the modern Vue developer.

- **[@nuxt/eslint](https://eslint.nuxt.com)** `^1.x` — Flat-config ESLint setup for Nuxt with opinionated defaults and auto-imports awareness.
- **[eslint](https://eslint.org)** `^9.x` — The pluggable linting utility for JavaScript and TypeScript.
- **[eslint-plugin-vuejs-accessibility](https://github.com/vue-a11y/eslint-plugin-vuejs-accessibility)** — Lint rules to catch accessibility issues in Vue templates before they ship.
- **[oxlint](https://oxc.rs/docs/guide/usage/linter)** — Rust-based linter that's 50–100× faster than ESLint. Used in stammdesign and rockhouse.
- **[oxfmt](https://oxc.rs)** — Rust-based formatter to pair with oxlint. Format your entire codebase in milliseconds.
- **[husky](https://typicode.github.io/husky)** `^9.x` — Git hooks made easy. Pre-commit and pre-push hooks without shell scripts.
- **[lint-staged](https://github.com/lint-staged/lint-staged)** `^15–16` — Run linters and formatters only against staged files. Fast and surgical.
- **[@nuxt/devtools](https://devtools.nuxt.com)** — Visual devtools for Nuxt. Component inspector, route explorer, and module management in the browser.
- **[nuxt-delay-hydration](https://github.com/harlan-zw/nuxt-delay-hydration)** — Delay Vue hydration to improve Lighthouse scores on content-heavy pages.
- **[nuxt-schema-org](https://schema.nuxt.com)** — Structured data as a first-class Nuxt citizen. Automatic JSON-LD injection.
- **[vite-plugin-mkcert](https://github.com/liuweiGL/vite-plugin-mkcert)** — Automatically generate locally trusted HTTPS certificates for Vite dev servers.

## Contribute

Contributions welcome! If you've shipped a project with `@b10cks/nuxt` or `@b10cks/vue` and found a package worth adding, open a PR.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

To the extent possible under law, [Coder's Cantina](https://coderscantina.com) has waived all copyright and related rights to this work.