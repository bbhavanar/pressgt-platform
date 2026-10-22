> 🔒 **Source code is private.** PressGT is a live production service with real writers and real earnings, so this repo documents what it does and how it's built. See it running at [pressgt.com](https://pressgt.com). Happy to walk through the code on a call.

# PressGT — News & Article Publishing Platform

A live news publishing platform where writers publish articles and **earn revenue based on per-country CPM rates**. Built full-stack and deployed on a self-configured Linux VPS.

🔗 **Live:** [pressgt.com](https://pressgt.com)

---

## What it does

Writers apply to become publishers, write articles in a guided editor, and earn money based on the views their articles generate — with earnings tied to country-specific CPM rates set by admins. Readers browse news by category and can comment after logging in.

## Key Features

- **Real-time writing assistant** — content, plagiarism, and SEO scoring shown live as writers work
- **Article approval workflow** — admins/sub-admins review submissions with quality scorecards
- **Four user roles** — reader, publisher (writer), sub-admin (granular permissions), and admin
- **Per-country CPM earnings** — writers earn based on where their readers are
- **Reader engagement** — login-based commenting, category layouts, news-style theme
- **Security** — reCAPTCHA on login/registration/support, plus detection of bot and invalid traffic to protect ad integrity
- **Admin panel** — full control over CPM rates, payments, design, and site settings
- **Publisher dashboard** — views, earnings, payout requests, and support tickets

## Tech Stack

- **Backend:** PHP, MySQL
- **Frontend:** HTML, CSS, JavaScript, AJAX
- **Infrastructure:** Deployed on a **Linux VPS I provisioned and configured myself** — web server, database, deployment, and domain setup, maintained in production

## My Role

I designed and built the platform (using AI coding tools as an assistant to accelerate development), and — importantly — I set up the entire production environment on my own VPS: installing and configuring the web server and database, deploying the application, and keeping it running live with early active users.

---

*Source code kept private. Visit the live site to see the platform in action.*
