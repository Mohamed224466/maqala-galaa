# Maqala Galaa — Full-Stack Platform (Laravel 12 + React)

Full-stack web architecture for **Al-Galaa** combining a **Laravel 12 + Sanctum** REST API backend, a **MySQL** relational schema, and a **React + Vite** SPA frontend.

## Structure

- `galaa-backend/` — Laravel 12 REST API with Sanctum cookie/CSRF authentication, Admin auth middleware, Categories & Products CRUD controllers.
- `galaa-frontend/` — React + Vite client connecting via Axios with credentialed Sanctum sessions.
- `sql/maqala_galaa_db.sql` — Relational MySQL database dump.

## Live Production Website

The live production website for Al-Galaa Foundation is running at **[algalaa.com](https://algalaa.com)**.

## Quick Start

```bash
# Backend (Laravel 12)
cd galaa-backend
composer install
cp .env.example .env
php artisan key:generate
php artisan serve

# Frontend (React + Vite)
cd ../galaa-frontend
npm install
npm run dev
```

---

Developed by **Mohamed Ibrahem** ([@Mohamed224466](https://github.com/Mohamed224466))
