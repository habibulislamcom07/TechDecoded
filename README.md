# TechDecoded

> **Tech explained in simple language.**

TechDecoded is a tech blogging website that explains complex tech topics in a simple, practical, and easy-to-understand way — for example: **"Why was WhatsApp banned?"**, **"Top 3 video editing tools"**, AI tools, gadgets, apps, and how-to guides.

---

## Table of Contents

- [About](#about)
- [Features](#features-mvp)
- [Tech Stack](#suggested-tech-stack)
- [Project Structure](#project-structure-production-ready)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Production Environment](#production-environment)
- [Deployment](#deployment)
- [Writing a New Post](#writing-a-new-post)
- [SEO Checklist](#seo-checklist)
- [Performance & Security](#performance--security)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## About

TechDecoded aims to make tech news and tutorials understandable for everyone — whether you are a beginner or a pro.

**Content focus:**
- Tech explainers: "Why WhatsApp banned?", "How does VPN work?"
- Tool reviews & comparisons: Video editing, AI, productivity tools
- Top lists: "Top 3 video editing tools", "Best free AI tools"
- How-to guides & tutorials
- Tech news simplified

---

## Features (MVP)

- [ ] Responsive blog layout (mobile-first)
- [ ] Homepage with featured posts
- [ ] Categories & tags
- [ ] Search functionality
- [ ] Single post page with Table of Contents
- [ ] Reading time
- [ ] Related posts
- [ ] Dark mode
- [ ] SEO meta tags + Open Graph
- [ ] Sitemap + robots.txt
- [ ] RSS feed
- [ ] Newsletter signup
- [ ] Admin/CMS for writing posts
- [ ] Comments (optional)

---

## Suggested Tech Stack

> The stack can be changed before finalizing.

- **Framework:** Next.js (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Content:** MDX / Markdown or Headless CMS
- **Deployment:** Vercel
- **Analytics:** Google Analytics / Plausible
- **Newsletter:** Buttondown / Mailchimp / Resend
- **Package Manager:** pnpm (recommended) or npm

---

## Project Structure (Production Ready)

```txt
techdecoded/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── globals.css
│   ├── blog/
│   │   ├── page.tsx
│   │   └── [slug]/
│   │       └── page.tsx
│   ├── category/
│   │   └── [category]/
│   │       └── page.tsx
│   ├── tag/
│   │   └── [tag]/
│   │       └── page.tsx
│   ├── search/
│   │   └── page.tsx
│   ├── about/
│   │   └── page.tsx
│   ├── contact/
│   │   └── page.tsx
│   ├── privacy-policy/
│   │   └── page.tsx
│   ├── terms/
│   │   └── page.tsx
│   ├── sitemap.ts
│   ├── robots.ts
│   ├── rss.xml/
│   │   └── route.ts
│   └── api/
│       ├── newsletter/
│       │   └── route.ts
│       └── search/
│           └── route.ts
├── components/
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   └── ThemeToggle.tsx
│   ├── blog/
│   │   ├── PostCard.tsx
│   │   ├── PostContent.tsx
│   │   ├── TableOfContents.tsx
│   │   ├── RelatedPosts.tsx
│   │   └── ReadingTime.tsx
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── Badge.tsx
│   │   ├── Card.tsx
│   │   └── Input.tsx
│   └── seo/
│       └── MetaTags.tsx
├── content/
│   └── posts/
│       ├── why-whatsapp-banned.mdx
│       └── top-3-video-editing-tools.mdx
├── lib/
│   ├── posts.ts
│   ├── seo.ts
│   ├── utils.ts
│   └── constants.ts
├── public/
│   ├── images/
│   │   ├── og/
│   │   └── posts/
│   ├── favicon.ico
│   └── logo.svg
├── styles/
│   └── mdx.css
├── types/
│   └── post.ts
├── .env.example
├── .env.local
├── .gitignore
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── package.json
├── pnpm-lock.yaml
├── README.md
└── LICENSE
