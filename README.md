# Kabir Construction — Official Website & Lead Intake Platform

**Live Site:** [https://kabir-construction.com](https://kabir-construction.com)  
**Service Areas:** Brooklyn & Queens, New York  
**Experience:** 20+ Years Residential & Commercial General Contracting  

---

## Overview

This repository hosts the responsive single-page web application (`index.html`) for **Kabir Construction**, a Brooklyn- and Queens-based general contracting business specializing in interior renovations and exterior masonry. 

Designed as a low-maintenance, mobile-first static frontend backed by serverless edge endpoints, the platform enables homeowners to explore services, inspect before-and-after transformations, prepare project scopes with photo/video uploads, and schedule free in-person walkthroughs directly with Kabir.

---

## Key Features

### 1. Customer-Facing Features
* **Complete Interior & Exterior Trade Catalog (18 Specialties):**
  * **Interior:** Kitchen Renovations, Bathroom Renovations, Basement Renovations, Interior Painting, Plastering, Drywall & Taping, Tiling & Flooring, and Plumbing.
  * **Exterior:** Brickwork & Stoops, Masonry & Pointing, Stucco & Facades, Sidewalks & Driveways, Waterproofing, Roofing & Leak Repair, Exterior Steam Cleaning, and Windows & Framing.
* **Interactive Before & After Comparison Slider:** Touch- and mouse-friendly split-screen slider showcasing exterior brick stoop, iron/chrome gate, and second-floor bow window renovations.
* **Filterable Photo & Video Gallery with Lightbox:** Categorized project showcase (`All Work`, `Exterior & Masonry`, `Interior Renovations`, `Job Videos`) with full-screen image and HTML5 video playback.
* **Smart AI Project Scope & Walkthrough Planner:**
  * Accepts project category, specific street address, work description, and up to 4 photo/video attachments.
  * Connects to a secure Cloudflare Worker proxy (`kabir-ai-proxy`) running **Gemini 2.5 Flash-Lite** (with multimodal image inspection) and includes a built-in rule-based NYC trade engine fallback if offline or rate-limited.
  * Automatically syncs the customer's street address, scope checklist, and hosted media links into the main walkthrough booking form.
* **Interactive Customer Chat Assistant with In-Chat Booking:**
  * Floating chat widget supporting trade Q&A, direct photo/video uploads, and an embedded **Quick Walkthrough Booking** form so mobile visitors do not have to scroll to book.
* **In-Person Walkthrough Scheduler & Spam-Protected Lead Form:**
  * Captures specific property street addresses (required for on-site estimates), preferred walkthrough dates, and arrival time windows (`Morning`, `Midday`, `Afternoon`, `Saturday`).
  * Protected by honeypot bot-filtering and duplicate-submission locks.
* **One-Click Native Contact Card (`.vcf` vCard) & Direct SMS:**
  * Serves a native vCard (`First Name: Kabir`, `Last Name: Construction`, `Company: Kabir Construction`, `(347) 400-0909`, `[https://kabir-construction.com](https://kabir-construction.com)`) via the Cloudflare Worker `/contact.vcf` endpoint so iPhone and Android users can save Kabir's contact info in one tap.
  * Includes pre-filled `sms:` links for mobile visitors to text job photos directly.

### 2. Owner & Admin Features
* **Hidden Owner Media Manager (`?admin=1`):**
  * Appending `?admin=1` to the live URL (`[https://kabir-construction.com/?admin=1](https://kabir-construction.com/?admin=1)`) unlocks an iPad-friendly admin panel directly above the gallery.
  * Supports uploading new photos/videos to Cloudinary and updating `GALLERY_ITEMS` or `BEFORE_AFTER_CONFIG` (`BA_BEFORE` / `BA_AFTER`) with one-click JSON code generation for pasting into `index.html`.
* **Automated Customer Confirmation Receipts:**
  * Sends branded HTML confirmation emails to homeowners who provide an email address during booking via **Resend** through the Cloudflare Worker.

---

## Architecture & Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | HTML5, Vanilla JavaScript, Tailwind CSS (CDN) | Static SPA hosted via GitHub + Cloudflare |
| **Hosting & DNS** | Cloudflare Workers / Pages & Cloudflare Registrar | Custom domain (`kabir-construction.com`), automatic SSL, and Git auto-deploy |
| **Serverless Proxy** | Cloudflare Worker (`kabir-ai-proxy`) | Keeps API keys hidden server-side; routes Gemini AI, Resend emails, and `.vcf` vCards |
| **AI & Vision** | Google Gemini API (`gemini-2.5-flash-lite`) | Analyzes project descriptions and uploaded job photos to generate walkthrough checklists |
| **Form Delivery** | Web3Forms API | Delivers walkthrough requests and media links to Kabir's email inbox with spam filtering |
| **Media Hosting** | Cloudinary (Unsigned Upload Preset) | Hosts customer-uploaded photos/videos and gallery assets on a global CDN |
| **Autoresponder** | Resend API | Sends instant walkthrough confirmation emails to homeowners |
| **Local SEO** | Schema.org `GeneralContractor` JSON-LD | Structured metadata for Brooklyn & Queens local search visibility |

---

## Configuration & Environment Setup

### 1. Frontend Constants (`index.html`)
To keep public repository code safe, no private API keys are stored in `index.html`. Configure the four public identifiers inside the `<script>` block of `index.html`:

```javascript
const WEB3FORMS_ACCESS_KEY = "your-web3forms-access-key";
const CLOUDFLARE_WORKER_URL = "https://kabir-ai-proxy.kabir-builds.workers.dev";
const CLOUDINARY_CLOUD_NAME = "ly8pmgkd";
const CLOUDINARY_UPLOAD_PRESET = "your-unsigned-preset-name";
```

* **Web3Forms Security:** Restrict the access key to `kabir-construction.com` under **Settings → Allowed Domains** in the Web3Forms dashboard.
* **Cloudinary Setup:** Create an **Unsigned** upload preset restricted to image and video formats (`jpg, png, webp, heic, mp4, mov`).

### 2. Serverless Proxy (`kabir-ai-proxy` Cloudflare Worker)
The Cloudflare Worker handles three endpoints without exposing secrets to the browser:
* `GET /contact.vcf` — Returns a properly formatted `text/vcard` attachment for iOS and Android Contacts.
* `POST /send-confirmation` — Dispatches a confirmation email to the homeowner via Resend.
* `POST /` — Proxies multimodal requests to the Google Gemini API.

#### Required Cloudflare Worker Secrets
In the Cloudflare Dashboard (**Workers & Pages → `kabir-ai-proxy` → Settings → Variables and Secrets**), configure the following encrypted secrets:
* `GEMINI_API_KEY` — Google AI Studio API key (restricted to Generative Language API).
* `RESEND_API_KEY` — Resend API key authorized to send from `estimates@kabir-construction.com`.

---

## Content & Media Management Workflow (iPad / Desktop)

1. Navigate to `[https://kabir-construction.com/?admin=1](https://kabir-construction.com/?admin=1)` (or tap **Owner Media Admin** in the footer).
2. Enter a job title, select the target slot (`Gallery: Exterior & Masonry`, `Gallery: Interior Renovations`, `Gallery: Job Video`, `Slider: Set as BEFORE Photo`, or `Slider: Set as AFTER Photo`), and choose a photo or video from your device.
3. Tap **Apply & Preview Media** to upload to Cloudinary and preview the change live.
4. Tap **Copy Updated Media Code**, open `index.html` in this repository, replace the `BEFORE_AFTER_CONFIG` and `GALLERY_ITEMS` blocks, and commit the change. Cloudflare deploys the updated site automatically within ~30 seconds.

---

## SEO & Local Search Optimization

* **Structured Data (`application/ld+json`):** Embedded `@type: "GeneralContractor"` schema defining business name, phone (`+1-347-400-0909`), operating hours (`Mon–Sat, 08:00–18:00`), service boroughs (`Brooklyn`, `Queens`), and Google Business Profile link.
* **Canonical & Meta Tags:** Configured with `<link rel="canonical" href="[https://kabir-construction.com/](https://kabir-construction.com/)" />` and NYC trade-specific keywords (`brick pointing NYC`, `stoop repair Brooklyn`, `stucco contractor Queens`, `sidewalk repair NYC`, `basement renovation Brooklyn`).
* **Custom Favicon:** Inline SVG `KC` badge configured for browser tabs and Apple Touch Icons.
