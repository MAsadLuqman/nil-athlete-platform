# NIL Athlete Monetization & Fan Engagement Platform

> 🔒 **Client project.** The source code is private, so this repository is a showcase of the product and my role in building it.

**Role:** Full Stack Developer  
**Stack:** Laravel 12 · Vue 3 · Inertia.js · Stripe Connect · Laravel Reverb · Meilisearch · Mux

## Overview
A production platform where student athletes earn money from their name, image and likeness (NIL). Fans follow athletes through a social feed, chat with them in real time and pay for exclusive content.

## Key Features
- **Social feed:** athletes post updates and content for their fans
- **Real-time chat:** live messaging powered by Laravel Reverb (WebSockets)
- **Paid content:** fans pay to unlock exclusive posts and videos, with video handled by Mux
- **Fast search:** athletes and content are searchable through Meilisearch
- **Separate payment flows:** two Stripe Connect accounts keep commercial payouts fully apart from nonprofit donation funds
- **Safe payouts:** a fund reservation engine stops the donation pool from being overspent when many payout requests arrive at the same time

## What I Built
- The payment architecture with two separate Stripe Connect accounts
- The fund reservation engine that handles many payout requests at once safely
- Full stack features across the Laravel backend and the Vue 3 + Inertia.js frontend

## Screenshots
_Screenshots coming soon._

## Contact
[Portfolio](https://asad-luqman.vercel.app) · [LinkedIn](https://linkedin.com/in/asad-luqman-3aa78225b) · asadluqman414@gmail.com
