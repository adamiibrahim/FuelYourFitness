# 🏋️ Fuel Your Fitness

> **A modern, fully client-side e-commerce web application for gym supplements and fitness gear.**
> Built with React 19, TypeScript, Tailwind CSS v4, and Vite — submitted as CSCI390 Phase 2.

---

## 📋 Table of Contents

- [Project Description](#-project-description)
- [Live Demo](#-live-demo)
- [Screenshots](#-screenshots)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Setup Instructions](#-setup-instructions)
- [Deployment](#-deployment)
- [Team](#-team)

---

## 📖 Project Description

**Fuel Your Fitness (FYF)** is a fully client-side single-page application (SPA) for an online fitness store. The project was developed as part of **CSCI390 — Web Development, Phase 2**, and demonstrates real-world frontend engineering practices including:

- **Component-driven architecture** — the UI is built from small, reusable React components
- **Context API state management** — global cart, auth, and toast state shared across the app without prop drilling
- **TypeScript** — strict types on all components, data models, and service functions
- **Responsive design** — fully mobile-friendly layout using Tailwind CSS utility classes
- **localStorage persistence** — cart and login session survive page refreshes
- **Single-file deployment** — the entire app compiles into one `index.html` via `vite-plugin-singlefile`, requiring no server

The store sells 16 products across four categories: **Protein**, **Performance**, **Recovery**, and **Gear**. Users can browse products, add them to a cart, apply a first-time buyer discount code, and complete a checkout flow with four payment method options. Order confirmations can be sent by email via EmailJS.

---

## 🌐 Live Demo

> fuelyourfitness.netlify.app


---

## 📸 Screenshots

### Home Page — Hero Section
![Hero Section](public/images/hero.jpg)
*Full-screen hero with headline, CTA buttons, and live stats bar*

### Auto-Sliding Product Carousel
The homepage features an auto-advancing carousel that cycles through the first 6 products every 4 seconds. Users can add products to cart directly from the slide.

### Product Grid
![Product Grid](public/images/protein.jpg)
*Category sections on the home page showing product cards with ratings, prices, and add-to-cart*

### Products Page — Filter & Search
The `/products` page allows users to:
- Filter by category (All / Protein / Performance / Recovery / Gear)
- Search by product name or tagline
- Sort by featured / price low→high / price high→low / top rated

### Cart Page
The cart shows all added items with quantity controls, a first-time buyer promo code (`WELCOME10` for 10% off), real-time subtotal, tax (8%), and free shipping threshold ($50+).

### Checkout Page
A two-column checkout layout with:
- Shipping address form
- Four payment methods: Visa/Mastercard, PayPal, Whish, Cash on Delivery
- Order summary with discount breakdown
- EmailJS order confirmation email (when configured)

### Login / Register
A tab-based auth card with form validation — switching between Login and Register in the same view.

### About Page
Team section with photo/avatar cards and a vertical timeline of the company journey from 2020 to 2026.

---

## ✨ Features

| Feature | Details |
|---|---|
| 🛒 Shopping cart | Add, remove, change quantities, persistent via localStorage |
| 🔖 Promo code | `WELCOME10` gives first-time buyers 10% off |
| 💳 Checkout | 4 payment methods, shipping + tax calculation |
| 📧 Email confirmations | Order + newsletter emails via EmailJS |
| 🔐 Auth | Login / Register with localStorage session |
| 🔍 Search & filter | Category filter, text search, multi-sort on products page |
| 🖼️ Image fallbacks | SmartImage component tries multiple sources before showing placeholder |
| 🍞 Toast notifications | Auto-dismissing in-app notifications for cart actions |
| 📱 Responsive | Mobile-first layout, hamburger menu on small screens |
| 🎠 Hero carousel | Auto-sliding featured product showcase with progress bar |
| 🌑 Dark theme | Black/yellow brand palette, optimised for dark backgrounds |
| 📦 Single-file build | Entire app ships as one `index.html` — no server required |

---

## 🛠 Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| [React](https://react.dev) | 19.2.6 | UI library — components, hooks, context |
| [TypeScript](https://www.typescriptlang.org) | 5.9.3 | Static typing across all files |
| [Vite](https://vitejs.dev) | 7.3.2 | Dev server and production bundler |
| [Tailwind CSS](https://tailwindcss.com) | 4.1.17 | Utility-first styling |
| [React Router](https://reactrouter.com) | 7.15.1 | Client-side SPA routing (HashRouter) |
| [EmailJS](https://www.emailjs.com) | 4.4.1 | Email delivery without a backend |
| [clsx](https://github.com/lukeed/clsx) | 2.1.1 | Conditional className composition |
| [tailwind-merge](https://github.com/dcastil/tailwind-merge) | 3.4.0 | Safe Tailwind class merging |
| [vite-plugin-singlefile](https://github.com/richardtallent/vite-plugin-singlefile) | 2.3.0 | Bundle entire app into one HTML file |

---

## 📁 Project Structure

```
react-web-development-project/
├── public/
│   └── images/               # Product photos and hero image
├── src/
│   ├── components/
│   │   ├── Footer.tsx         # Footer with newsletter signup
│   │   ├── HeroCarousel.tsx   # Auto-sliding product showcase
│   │   ├── Navbar.tsx         # Sticky navigation with cart badge
│   │   ├── ProductCard.tsx    # Reusable product card component
│   │   ├── SmartImage.tsx     # Image with automatic fallback chain
│   │   └── Toast.tsx          # App-wide toast notification system
│   ├── context/
│   │   ├── AuthContext.tsx    # Login/logout state (localStorage)
│   │   └── CartContext.tsx    # Cart items, discount, order tracking
│   ├── data/
│   │   └── products.ts        # Product catalogue (TypeScript typed)
│   ├── pages/
│   │   ├── About.tsx          # Team and company story
│   │   ├── Cart.tsx           # Shopping cart with order summary
│   │   ├── Checkout.tsx       # Multi-step checkout + EmailJS
│   │   ├── Contact.tsx        # Validated contact form
│   │   ├── Home.tsx           # Landing page with carousel + categories
│   │   ├── Login.tsx          # Login / register with validation
│   │   └── Products.tsx       # Full catalogue with filter/search/sort
│   ├── services/
│   │   └── emailService.ts    # EmailJS order + newsletter functions
│   ├── utils/
│   │   └── cn.ts              # clsx + tailwind-merge helper
│   ├── App.tsx                # Root component — providers + routing
│   ├── index.css              # Tailwind imports + global styles
│   └── main.tsx               # React DOM entry point
├── index.html                 # HTML shell
├── package.json
├── tsconfig.json
└── vite.config.ts             # Vite config (React, Tailwind, singlefile)
```

---

## 🚀 Setup Instructions

### Prerequisites

Make sure you have the following installed before proceeding:

- **Node.js** v18 or higher — [Download here](https://nodejs.org)
- **npm** v9 or higher (comes with Node.js)
- **Git** — [Download here](https://git-scm.com)

You can check your versions with:

```bash
node --version   # should be v18+
npm --version    # should be v9+
git --version
```

---

### 1. Clone the repository

```bash
git clone https://github.com/your-username/react-web-development-project.git
cd react-web-development-project
```

---

### 2. Install dependencies

```bash
npm install
```

This installs all packages listed in `package.json` into the `node_modules/` folder.

---

### 3. Start the development server

```bash
npm run dev
```

Vite will start a local server. Open your browser and go to:

```
http://localhost:5173
```

The app will hot-reload automatically when you save any file.

---

### 4. (Optional) Configure EmailJS for real emails

By default, the checkout falls back to opening your mail client. To enable real automatic emails:

1. Sign up at [emailjs.com](https://www.emailjs.com) (free — 200 emails/month)
2. Create an Email Service (connect your Gmail or Outlook)
3. Create two Email Templates:
   - **Order Confirmation** — use variables: `{{order_number}}`, `{{customer_name}}`, `{{items_list}}`, `{{total}}`
   - **Newsletter Welcome** — use variable: `{{to_email}}`
4. Open `src/services/emailService.ts` and fill in your credentials:

```ts
export const EMAILJS_CONFIG = {
  PUBLIC_KEY:           "your_public_key",
  SERVICE_ID:           "your_service_id",
  TEMPLATE_ORDER:       "your_order_template_id",
  TEMPLATE_NEWSLETTER:  "your_newsletter_template_id",
};
```

---

### 5. Build for production

```bash
npm run build
```

This generates a `dist/` folder containing a single `index.html` file — the entire app, self-contained with no dependencies.

---

### 6. Preview the production build locally

```bash
npm run preview
```

Opens the production build at `http://localhost:4173` so you can verify it before deploying.

---

## 🌍 Deployment

### Option A — GitHub Pages (recommended for this project)

Because the build output is a single `index.html`, GitHub Pages works perfectly.

**Step 1** — Push your code to GitHub:

```bash
git add .
git commit -m "Initial commit"
git push origin main
```

**Step 2** — Build the project:

```bash
npm run build
```

**Step 3** — Deploy the `dist/` folder to GitHub Pages using the `gh-pages` package:

```bash
npm install --save-dev gh-pages
```

Add this to your `package.json` scripts:

```json
"scripts": {
  "deploy": "gh-pages -d dist"
}
```

Then run:

```bash
npm run deploy
```

**Step 4** — In your GitHub repository go to **Settings → Pages** and make sure the source is set to the `gh-pages` branch.

Your site will be live at: `https://your-username.github.io/react-web-development-project`

---

### Option B — Vercel (one-click)

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **Add New Project** and import your repository
3. Vercel auto-detects Vite — no configuration needed
4. Click **Deploy**

Your site will be live in ~30 seconds at a `vercel.app` URL.

---

### Option C — Netlify (drag and drop)

1. Run `npm run build` to generate the `dist/` folder
2. Go to [app.netlify.com](https://app.netlify.com)
3. Drag and drop the `dist/` folder onto the Netlify dashboard
4. Your site is live instantly at a `netlify.app` URL

---

## 👥 Team

| Name | Role |
|---|---|
| ALI.B | Founder & CEO / Lead Developer |
| ADAM.B | Founder & CEO / Lead Developer |
| ALI.K | Lead Coach / UI Designer |

---

## 📄 License

This project was created for educational purposes as part of CSCI390 at university. All product images are used for demonstration only.

---

<div align="center">
  <strong>Built for CSCI390 — Web Development · Phase 2 · May 2026</strong><br/>
  <em>Fuel Your Fitness · Premium Gym Supplements & Gear</em>
</div>
