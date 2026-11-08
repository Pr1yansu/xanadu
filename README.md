<div align="center">

# Xanadu

**Corporate website for a real-estate developer, with rich scroll animation, search and investor relations.**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React 19](https://img.shields.io/badge/React%2019-149ECA?style=flat-square&logo=react&logoColor=white) ![GSAP](https://img.shields.io/badge/GSAP-0AE448?style=flat-square&logo=greensock&logoColor=white) ![Redux Toolkit](https://img.shields.io/badge/Redux%20Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

</div>

> [!NOTE]
> **Showcase repository.** This is client work built at Runtime Solutions, and its source code is private. This page documents the product, my role and the engineering behind it.

## Overview

A large marketing and investor site for a real-estate developer: projects and case studies, news and PR, careers, investor relations, and site-wide search, all driven by a CMS API and built around scroll-led storytelling.

## My role

**Frontend developer**: about 140 commits, focused on the animation system, search and the case-study and investor sections.

## Tech stack

| Layer | Technologies |
|---|---|
| Framework | Next.js 16 (Pages Router), React 19 |
| State & data | Redux Toolkit with SSR hydration (next-redux-wrapper), adapters over the CMS API |
| Motion & UI | GSAP + ScrollTrigger, Framer Motion, Swiper, Tailwind CSS |
| Other | React Leaflet maps, Video.js, Zod, DOMPurify |

## What I built

- **A reusable scroll-animation system**: a `ScrollAnimation` component with clip-path reveals, batch processing, custom wrappers and transform origins, used across the site.
- **Signature sections**: GSAP stacking cards, infinite marquees, typing text, expandable panes and vertical step navigation.
- **Search**: a search modal and dedicated results pages with server-side data fetching through Redux, categorized results and sanitized input.
- **Content pages**: Our Work listing and detail pages, case-study sections, and investor-relations banners, metrics and achievements, all wired to the API through adapters.
- **Responsive layouts** with mobile-specific panes, menus and portal-based modals.

---

<div align="center">

**Priyansu Chowdhury**: Backend-leaning full-stack developer (Java / Spring Boot · Next.js / TypeScript)

[LinkedIn](https://linkedin.com/in/priyansu-chowdhury) · [GitHub](https://github.com/Pr1yansu)

</div>
