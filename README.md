# PhotoMotion

**Print a photo. Scan it with a phone. The photo plays its video.**

PhotoMotion is a live WebAR platform at **[photomotion.in](https://photomotion.in)**. People upload a photo and a video, print the photo (wedding cards, posters, business cards, packaging), and anyone who scans the print with their phone camera sees the video play on top of it, with an animated 3D frame. It runs in the phone's browser, so there is no app to install.

I designed, built and run the whole product on my own: the website, the AR scanner, the backend, payments, emails and deployment.

<p align="center">
  <img src="screenshots/scan-demo.gif" alt="A phone scanning a printed wedding photo, and the video playing on it" width="640">
</p>

<p align="center">
  <img src="screenshots/home-desktop.png" alt="PhotoMotion home page on a laptop" width="640">
  &nbsp;
  <img src="screenshots/home-phone.png" alt="PhotoMotion home page on a phone" width="180">
</p>

## What it does

- **Create a card in about a minute:** upload a photo and a video, trim the video, pick an AR frame, and get a print-ready card with its own scan link and QR code.
- **Scan in the browser:** the phone camera finds the printed photo and plays the video locked onto it, with 3D frames (petals, birds, butterflies, occasion themes) around it.
- **Business card mode:** tappable 3D link icons (phone, WhatsApp, website, socials) float around the card when it is scanned.
- **Plans and payments:** paid card plans with expiry dates and automatic reminder emails before a card runs out.
- **Data by region:** files are stored in Asia, Europe or the USA based on the customer's country, with a UK GDPR privacy policy.

## Engineering highlights

- **Built for big events:** load-tested with k6 for a 10,000-student college event (25 scans per second with 0 errors). Each scan was cut to 4 requests, and file copies are served from the edge.
- **Two AR engines:** an 8th Wall image-tracking engine and TraceAR, compared side by side on real phones and chosen automatically per device.
- **Smooth on mid-range phones:** video and music keep playing through short tracking losses and stop together, so the experience doesn't flicker when a hand shakes.
- **Security:** Supabase Row Level Security on every table, rate limits and a spam budget in the Cloudflare Worker, a 6-second database timeout, and HTTPS-only redirects.
- **SEO:** separate landing pages per use case, a sitemap, structured FAQs and Search Console set up.

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, React Router |
| AR and 3D | 8th Wall engine, TraceAR SDK, three.js |
| Backend | Cloudflare Workers, Cloudflare R2 storage |
| Database and auth | Supabase (PostgreSQL, Auth, Row Level Security, SQL migrations) |
| Payments and email | Cashfree, Resend |
| Testing | k6 load tests, fake-camera scan tests on real phones |

## Links

- Live site: **[photomotion.in](https://photomotion.in)**
- Instagram: **[@photomotion.in](https://www.instagram.com/photomotion.in/)**

## About the code

PhotoMotion is a live, paid product, so its source code is kept private. I'm happy to walk through the code and architecture in an interview: **vijaysnehal1234@gmail.com**

Built by **[Vijay Snehal](https://github.com/TECH-SNEHAL)**.
