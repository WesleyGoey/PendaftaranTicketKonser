<div align="center">

# 🎫 Concert Ticket Registration

**A small Laravel app for booking concert tickets with Supabase for accounts, data, and live seat counts, and Purelymail for confirmation emails.**

![Laravel](https://img.shields.io/badge/laravel-%23FF2D20.svg?style=flat&logo=laravel&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white)
![Vue.js](https://img.shields.io/badge/vuejs-%2335495e.svg?style=flat&logo=vuedotjs&logoColor=%234FC08D)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=flat&logo=tailwind-css&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=flat&logo=githubactions&logoColor=white)

</div>

> Personal project · Oct – Dec 2026

## Overview

Visitors sign up, pick a seat type and quantity for a demo concert, *Bruno Mars Live in Surabaya*, and receive a confirmation email with a booking code. The remaining ticket count updates live for everyone viewing the page. The project's main purpose was to try sending real email through [Purelymail](https://purelymail.com/) SMTP from a Laravel app, with Supabase as the backend and automated tests and deployment around it.

## Features

- **Accounts with Supabase Auth**: sign up, log in, and log out, with a custom confirmation email template. Laravel keeps no user passwords
- **Instant login when possible**: if email confirmation is off, or the mail server is down and a secret key is set, new users are logged in right after sign-up
- **Booking**: phone number, seat type, and quantity; booking requires login
- **Seat types**: Regular (Rp1,000,000), Premium (Rp2,000,000), VIP (Rp3,000,000), and Diamond (Rp4,000,000); the total is price × quantity
- **No overselling**: a `book_tickets` database function locks the concert row, checks the stock, and creates the booking with an 8-character confirmation code in one transaction
- **My Tickets**: each user sees only their own bookings, enforced by row-level security
- **Live ticket count**: Laravel subscribes to Supabase Realtime and forwards changes to the browser with Server-Sent Events
- **Confirmation email** sent through Purelymail SMTP; if sending fails, the booking is still saved in My Tickets
- **Short status messages** that can be closed and disappear after five seconds
- **Feature tests** with a faked Supabase for auth, booking, page navigation, and realtime
- **CI/CD**: every push to `main` runs the tests and builds the assets on GitHub Actions, then deploys to the server over SSH

## Tech Stack

| | |
| --- | --- |
| Backend | Laravel 13 (PHP 8.3+), Supabase REST and Auth APIs |
| Database | Supabase PostgreSQL with row-level security and a booking function |
| Frontend | Blade pages, Vue 3 and Inertia.js for login and sign-up, Tailwind CSS 4 |
| Realtime | Supabase Realtime, Server-Sent Events |
| Email | Purelymail SMTP |
| CI/CD | GitHub Actions (tests, build, SCP and SSH deploy) |

## Getting Started

Requires PHP 8.3+, Composer, Node.js, and a Supabase project.

**1. Set up Supabase.** In the SQL Editor, run `supabase/schema.sql`. It creates the `concerts` and `ticket_purchases` tables, their security policies, the `book_tickets` function, and the demo concert, and turns on realtime for `concerts`. Optionally paste `supabase/email-templates/confirm-signup.html` into **Authentication → Emails → Confirm signup**.

**2. Install and configure:**

```bash
git clone https://github.com/WesleyGoey/PendaftaranTicketKonser.git
cd PendaftaranTicketKonser
composer install
npm install
cp .env.example .env
php artisan key:generate
```

In `.env`, add your Supabase project and, to send real emails, your Purelymail mailbox:

```env
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_KEY=<publishable or anon key, not the secret key>
# Optional, server only: lets people sign up while the mail server is down
SUPABASE_SECRET_KEY=<secret key>

MAIL_USERNAME=you@your-domain.com
MAIL_PASSWORD=your-mailbox-password
MAIL_FROM_ADDRESS="you@your-domain.com"
```

**3. Run:**

```bash
npm run build
php artisan serve
```

Open `http://localhost:8000`. Run the tests with `php artisan test`.

## Project Structure

```text
app/Http/Controllers/
├── AuthController.php          # Sign up, log in, log out through Supabase Auth
├── ConcertController.php       # Home and concert pages
├── RegistrationController.php  # Booking, My Tickets, confirmation email
└── EventsController.php        # Server-Sent Events stream from Supabase Realtime
app/Services/                   # Supabase client, auth, and ticket store
app/Auth/SupabaseGuard.php      # Laravel guard backed by Supabase sessions
resources/views/                # Blade pages and the email template
resources/js/                   # Vue login and sign-up pages, realtime listener
supabase/                       # schema.sql and the sign-up email template
tests/Feature/                  # Auth, booking, navigation, and realtime tests
.github/workflows/deploy.yaml   # CI/CD pipeline
```
