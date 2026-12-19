# Khata-App

A lightweight, mobile-friendly Khata and Food Point management app for recording orders, customer balances, stock, and daily sales.

## Features

- Create paid orders or partially/fully unpaid orders
- Maintain customer balances (khata)
- Send WhatsApp balance reminders
- Track menu items and stock
- View today's sales and orders
- Print or share receipts
- Back up and restore data locally

## Run

Open `index.html` in a browser, or use the GitHub Pages workflow/configuration of your choice.

App data is stored in that browser on that device; it is not synced to an account. Use **Backup lo** regularly and keep the downloaded file safe.

## Build Android APK

The GitHub Actions workflow in `.github/workflows/build.yml` builds a debug APK using Capacitor. Run it from the **Actions** tab with **Run workflow**.

After the workflow completes, download the `FoodPoint-APK` artifact from the workflow run.
