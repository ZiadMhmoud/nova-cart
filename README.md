<div align="center">
  <h1>NovaCart — AI-Enhanced E-Commerce Platform</h1>
  <p><strong>Full-Stack E-Commerce Storefront & Admin Analytics Dashboard built with Next.js 16, MongoDB, Stripe & Gemini AI</strong></p>

  <p>
    <a href="https://nova-cart-lake.vercel.app" target="_blank">
      <img src="https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
    <img src="https://img.shields.io/badge/Stripe-Payments-635BFF?style=flat-square&logo=stripe&logoColor=white" alt="Stripe" />
    <img src="https://img.shields.io/badge/Gemini_AI-Integrated-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini AI" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  </p>
</div>

---

## Overview

**NovaCart** is a modern full-stack e-commerce platform built with Next.js (App Router) and MongoDB. It combines a responsive shopping storefront, Stripe + Cash on Delivery checkout, an analytics-driven admin dashboard, email notifications, and Google Gemini AI integration.

- **Live Demo:** [nova-cart-lake.vercel.app](https://nova-cart-lake.vercel.app)

---

## Key Features

- **User Authentication**: Custom JWT-based login & registration (`jose` / `jsonwebtoken` + `bcryptjs`).
- **Admin Analytics Dashboard**: Manage users, products, orders, and store settings with interactive `recharts` visualizations.
- **Order Lifecycle Management**: End-to-end order tracking and status updates with SMTP email notifications (`nodemailer`).
- **Flexible Checkout**: Online card payments via **Stripe** (including webhook handling) plus **Cash on Delivery (COD)**.
- **AI Integration**: Powered by `@google/generative-ai` (Gemini) for smart store capabilities.
- **Smooth UI & Responsive Design**: Built with Tailwind CSS v4, Framer Motion animations, and Lucide icons.
- **SEO Ready**: Dynamic metadata and OpenGraph support built into App Router pages.

---

## Tech Stack

- **Frontend**: Next.js 16, React 19, Tailwind CSS v4, Framer Motion, Recharts, Lucide React
- **Backend & Database**: Next.js Route Handlers, MongoDB, Mongoose
- **Payments & Services**: Stripe SDK, Google Generative AI (`@google/generative-ai`), Nodemailer

---

## Getting Started

### Requirements
- Node.js 20+
- MongoDB (local or MongoDB Atlas)

### Installation & Setup

1. **Clone & install dependencies:**
   ```bash
   git clone https://github.com/ZIADMMX/nova-cart.git
   cd nova-cart
   npm install
   ```

2. **Environment Configuration:**
   Create `.env.local` and configure your credentials:
   ```env
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   NEXT_PUBLIC_URL=http://localhost:3000
   STRIPE_SECRET_KEY=your_stripe_secret
   NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
   STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
   EMAIL_USER=your_smtp_email
   EMAIL_PASS=your_smtp_password
   ```

3. **Seed sample data (optional):**
   ```bash
   npm run seed
   ```

4. **Run development server:**
   ```bash
   npm run dev
   ```

5. **Production build:**
   ```bash
   npm run build
   npm start
   ```

---

## Production Deployment Notes

Before deploying to Vercel or a VPS:
- Match `NEXT_PUBLIC_URL` to your production domain.
- Use a strong `JWT_SECRET`.
- Configure the Stripe webhook endpoint in your Stripe Dashboard.
- Allow your server/Vercel IP access in MongoDB Atlas.
