# PRITHVIWASI – Prithviwasi Seva Aur Sudhar Sangathan

Official web portal for **Prithviwasi Seva Aur Sudhar Sangathan** (`https://prithviwasi.org/`), a public charitable trust in Ranchi, Jharkhand (Reg. No. 19317/2344).

## Structure

- `index.html`, `assets/` — Static HTML, CSS, JS, and optimized images (ready for direct hosting on Hostinger `public_html/`).
- `api/` — PHP endpoints for environmental pledge registration (`pledge-register.php`), PDF certificate generation (`certificate.php`), 80G donation receipts (`donation-receipt.php`), and email dispatch (`pledge-mailer.php`).
- `.htaccess` — Apache SPA routing, API rewrites, compression, browser caching, and access restrictions for `.env` / `.json` / `.log`.
- `router.php` — Localhost router for PHP's built-in server.

*(The original React/Vite source is preserved on the `react-source` git branch.)*

## Local Development

Run locally with PHP:

```bash
php -S 127.0.0.1:8000 router.php
```

Then open `http://127.0.0.1:8000/` in your browser.
