# Long Neck Dinosaur Books — Netlify Deployment Guide

## What's included
- `index.html` — the full website (20 sauropod books, buy/sold flow, cover uploads)
- `netlify/functions/purchase.js` — serverless function that emails jenn@jemco.com.au on purchase
- `netlify.toml` — Netlify configuration

---

## Deploy to Netlify (step by step)

### 1. Upload to GitHub
Create a new GitHub repo and push this entire folder to it.

### 2. Connect to Netlify
1. Go to [netlify.com](https://netlify.com) and log in
2. Click **Add new site → Import an existing project**
3. Connect to GitHub and select your repo
4. Build settings: leave blank (no build command needed)
5. Publish directory: `.` (dot — the root)
6. Click **Deploy site**

### 3. Set up email notifications (SendGrid)
The site uses SendGrid to send email to jenn@jemco.com.au when a book is purchased.

1. Create a free account at [sendgrid.com](https://sendgrid.com)
2. Generate an API key (Settings → API Keys → Create API Key → Full Access)
3. In Netlify: go to **Site settings → Environment variables**
4. Add variable: `SENDGRID_API_KEY` = your key from step 2
5. Also verify a sender email in SendGrid — update `noreply@longneckbooks.com.au` in `purchase.js` to a domain you own, or use your own email

> **Note:** Without the SendGrid key set, the buy flow still works (books mark as sold, thank you message shows) — the email just won't send.

---

## Managing the site

### Upload book covers
Each book card has an **📷 Upload cover** button. Click it, select an image from your computer. Covers are saved in the browser's local storage on that device.

> For persistent covers across devices, consider hosting images in a service like Cloudinary and pasting the URL directly into the `cover` field in the `books` array in `index.html`.

### Mark books as sold manually
In `index.html`, find the `books` array and set `sold: true` for any book.

### Edit book details
All 20 books are in the `books` array near the bottom of `index.html`. Each entry has:
- `title` — the book name
- `price` — display price (e.g. `"$24.99"`)
- `desc` — the short description shown on the card
- `sold` — `false` or `true`

---

## Custom domain
In Netlify: **Domain settings → Add custom domain** and follow the DNS instructions.
