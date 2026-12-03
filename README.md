<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/logo-wite.png" />
  <img src="public/logo%20b.png" alt="Brandraize" width="260" />
</picture>

# Brandraize — Agency Website

**Web, apps & digital marketing agency in Saudi Arabia**
Bilingual (Arabic / English) company website with a built-in admin panel, lead capture and an AI assistant.

[![Live Site](https://img.shields.io/badge/Live-brandraize.com-d4a017?style=for-the-badge)](https://brandraize.com/)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

🌐 **[brandraize.com](https://brandraize.com/)**

</div>

---

## 📸 Screenshots

### Home

| English | Arabic (RTL) |
| :---: | :---: |
| ![Home – English](screenshots/home-en.png) | ![Home – Arabic](screenshots/home-ar.png) |

### Pages

| Services | Service Detail |
| :---: | :---: |
| ![Services](screenshots/services.png) | ![Service detail](screenshots/service-detail.png) |

| Projects | About |
| :---: | :---: |
| ![Projects](screenshots/projects.png) | ![About](screenshots/about.png) |

| Contact |
| :---: |
| <img src="screenshots/contact.png" alt="Contact" width="70%" /> |

### Mobile

| English | Arabic |
| :---: | :---: |
| <img src="screenshots/mobile-en.png" alt="Mobile – English" width="280" /> | <img src="screenshots/mobile-ar.png" alt="Mobile – Arabic" width="280" /> |

---

## ✨ Features

- **Bilingual, RTL-first** — Arabic and English on every page via `next-intl`. Arabic is the default locale (`/ar`) and the `hreflang` x-default.
- **Services catalogue** — Build / Grow / Run groups with a detail page per service (web development, mobile apps, e-commerce, ERP, construction and property management systems, digital marketing, UI/UX, motion graphics, IT solutions).
- **Portfolio** — project listing and project detail pages, client logos and testimonials.
- **Lead capture** — free-consultation form delivered by email (Resend) and/or webhook, with a WhatsApp fallback.
- **AI assistant** — a chat robot backed by the Claude API and trained on the agency's own service knowledge; it falls back to WhatsApp when no API key is set.
- **Admin panel (`/admin`)** — installable PWA to manage services, projects and collections and to review incoming leads, with web-push alerts for new requests.
- **Firebase CMS** — content and images stored in Firestore, with on-demand revalidation of pages.
- **SEO** — per-page metadata, generated Open Graph images, `sitemap.xml`, `robots.txt` and Search Console verification.
- **Analytics & ads** — optional Google Tag Manager, Google Ads conversion tracking and Meta Pixel, each loaded only when configured.

---

## 🛠 Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS 4 |
| i18n | next-intl |
| Data / CMS | Firebase (Firestore) |
| AI | Anthropic Claude API (`@anthropic-ai/sdk`) |
| Notifications | Web Push (VAPID) |
| Icons | lucide-react, react-icons |
| Hosting | Vercel |

---

## 📁 Project Structure

```
src/
├── app/
│   ├── [locale]/          # Public pages: home, about, service, projects, contact, privacy, terms
│   ├── admin/             # Admin panel
│   ├── api/               # chat, lead, img, defaults, revalidate
│   ├── sitemap.ts
│   └── robots.ts
├── components/            # UI sections (Hero, Work, Testimonials, LeadForm, AiAgent, …)
│   └── admin/             # Admin panels (Leads, Services, Collections)
├── i18n/                  # next-intl request config
├── locales/               # en / ar translation files
├── lib/                   # Site config, services, SEO, Firebase, push, CMS helpers
└── proxy.ts               # Locale routing
public/                    # Logos, images, hero video, admin PWA manifest
screenshots/               # README screenshots
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 20+
- A Firebase project (Firestore)

### Installation

```bash
git clone https://github.com/brandraize/brandraize-update.git
cd brandraize-update
npm install
```

### Environment variables

Copy the example file and fill in the keys you need:

```bash
cp .env.example .env.local
```

| Variable | Purpose |
| --- | --- |
| `RESEND_API_KEY`, `LEAD_FROM_EMAIL`, `LEAD_TO_EMAIL` | Email delivery for the lead form |
| `LEAD_WEBHOOK_URL` | Optional webhook for leads (Zapier, Make, CRM…) |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | Admin push notifications (`npx web-push generate-vapid-keys`) |
| `NEXT_PUBLIC_GOOGLE_SITE_VERIFICATION` | Google Search Console verification |
| `NEXT_PUBLIC_GTM_ID`, `NEXT_PUBLIC_GOOGLE_TAG_IDS`, `NEXT_PUBLIC_GOOGLE_ADS_LEAD_LABEL` | Google tags and Ads conversions |
| `NEXT_PUBLIC_META_PIXEL_ID` | Meta Pixel |
| `ANTHROPIC_API_KEY`, `CHAT_MODEL` | AI assistant |

### Run

```bash
npm run dev      # development server at http://localhost:3000
npm run build    # production build
npm run start    # serve the production build
npm run lint     # lint
```

---

## ☁️ Deployment

The site deploys on [Vercel](https://vercel.com/). Add the same environment variables under **Project → Settings → Environment Variables**.

---

## 📬 Contact

**Brandraize** — Jeddah, Saudi Arabia

- 🌐 Website: [brandraize.com](https://brandraize.com/)
- ✉️ Email: [info@brandraize.com](mailto:info@brandraize.com)
- 📞 Phone / WhatsApp: [+966 55 198 1751](https://wa.me/966551981751)
- [LinkedIn](https://www.linkedin.com/company/brandraize/) · [X](https://x.com/brandraize/) · [TikTok](https://www.tiktok.com/@brandraize) · [Snapchat](https://www.snapchat.com/@brandraize) · [Facebook](https://www.facebook.com/brandraize2/)

---

<div align="center">

© Brandraize. All rights reserved.

</div>
