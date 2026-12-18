# ♻️ EcoFashion — Circular Fashion Platform

**EcoFashion** is a web platform that helps people give their clothes a second life through **exchange**, **donation** and **recycling**, to reduce textile waste and support a circular economy.

## ✨ Features

- 👕 **Marketplace** — browse pre-loved items and view the details of each article
- ➕ **Add an item** — publish clothes to exchange or donate
- 🤝 **Associations** — discover partner charities and donate to them
- ♻️ **Recycling** — find out how to dispose of textiles that can no longer be worn
- 🏆 **EcoRewards** — earn points for every sustainable action
- 📊 **User dashboard** and 🛠️ **admin panel**
- 🔐 **Sign up / sign in** pages
- 📱 **Responsive design**, light and dark themes

## 🗺️ Pages

| Route | Page |
|---|---|
| `/` | Home |
| `/articles`, `/articles/[id]` | Marketplace and item details |
| `/ajouter-article` | Add an item |
| `/associations`, `/associations/[id]` | Partner associations |
| `/recyclage` | Recycling |
| `/comment-ca-marche` | How it works |
| `/tableau-de-bord` | User dashboard |
| `/admin` | Admin panel |
| `/connexion`, `/inscription` | Sign in, sign up |

## 🛠️ Tech stack

Next.js 15 (App Router) · React 19 · TypeScript · Tailwind CSS · shadcn/ui (Radix UI) · React Hook Form · Zod

## 🚀 Getting started

```bash
git clone https://github.com/zainab463/ecofashion-circular-platform.git
cd ecofashion-circular-platform
npm install
npm run dev
```

Then open http://localhost:3000.

> The interface is in French. This is a front-end prototype: data is mocked and no backend is connected.
