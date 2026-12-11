<p align="center">
  <img src="img/banner.png" alt="HobbyMap: the operating system of the informal fitness market" width="100%">
</p>

<p align="center">
  <a href="https://hobbymap.com.br"><img src="https://img.shields.io/badge/live-hobbymap.com.br-b829e3?style=for-the-badge" alt="Live site"></a>
  <img src="https://img.shields.io/badge/status-private%20beta-7c3aed?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/commits-1100%2B-1d1330?style=for-the-badge" alt="Commits">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native">
  <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/PostgreSQL%20%2B%20PostGIS-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL + PostGIS">
  <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
</p>

> **This is a showcase.** The source code is private. This page explains what the product does, how it is built and what it looks like.

## The problem

Independent instructors and neighborhood gyms still run on notebooks, spreadsheets and WhatsApp: attendance is counted by hand, classes are scheduled in chat and free spots are filled by word of mouth. People who want to practice something new have no simple way to find what exists near them.

**HobbyMap** brings the three sides together in one product: the people who **practice**, the people who **teach** and the places that **host** the activity.

## What it does

| For practitioners | For instructors | For gyms and studios |
|---|---|---|
| Discover activities, instructors and places on a map, with filters by location, time and price | Connect with students and share workout routines | Management area for the space |
| Search, favorites and a personal agenda | Exercise library with videos and PDFs | Team and agenda overview |
| Log self-guided workouts with a timer, streaks and saved sessions | Schedule private sessions, check-in and attendance count | Public profile for the place |
|  | Materials and payment tracking (Pix) |  |

Across the product: push notifications, Google Calendar integration, reviews, an audit log and **3 languages** (Portuguese, English and German). An internal admin panel manages users, providers, activities, categories and the exercise library.

## Screenshots

<table>
  <tr>
    <td width="66%"><img src="img/explore.png" alt="Map of activities in Rio de Janeiro"><br><sub><b>Explore:</b> activities and places on the map</sub></td>
    <td width="34%" rowspan="2"><img src="img/mobile-explore.png" alt="Map on mobile"><br><sub><b>Mobile:</b> the same map in your pocket</sub></td>
  </tr>
  <tr>
    <td><img src="img/home.png" alt="Home with recommendations and featured instructors"><br><sub><b>Home:</b> recommendations and featured instructors</sub></td>
  </tr>
</table>

## Architecture

One backend owns the product rules. A shared TypeScript core is consumed by every client, and the interfaces only render.

```mermaid
flowchart LR
  subgraph Clients["Clients (render only)"]
    W["Web<br/>Next.js 16"]
    M["Mobile<br/>Expo · React Native"]
    A["Admin<br/>React · Vite"]
  end
  S["shared-core<br/>services · types · hooks · strings · design tokens"]
  B["Backend API<br/>Django 5 · DRF · JWT"]
  D[("PostgreSQL + PostGIS")]
  X["Firebase push · Google Calendar · Media storage"]
  W --> S
  M --> S
  A --> S
  S --> B
  B --> D
  B --> X
```

- **Monorepo** with Yarn workspaces: `backend`, `packages/shared-core`, `web`, `mobile` and the admin app.
- **Backend is the source of truth:** business rules, permissions and data live in the API; the clients never duplicate them.
- **Geospatial search** with PostGIS for "near me" queries.
- **Internationalization** in the shared core, so web and mobile speak the same three languages.

## In numbers

| | |
|---|---|
| **1,100+** | commits |
| **22** | Django apps in the backend |
| **90** | web pages (Next.js) |
| **100+** | mobile screens and routes |
| **21** | admin modules |
| **3** | languages |

## Status

Live at **[hobbymap.com.br](https://hobbymap.com.br)** and moving into a private beta with instructors. Next on the roadmap: team roles for gyms, payment plans and room scheduling.

## Author

Designed and built by **Felipe Vilela Freire**.

[LinkedIn](https://www.linkedin.com/in/felipevilelafreire786721336) · [Portfolio](https://felipefreire-cv.vercel.app) · Happy to walk through the code in an interview.
