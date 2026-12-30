# بودجەم — Budjem

**بەڕێوەبردنی زیرەکی دارایی** · Smart personal finance, in Sorani Kurdish.

Budjem is an offline-first personal-finance PWA built for Sorani Kurdish speakers. Everything is recorded through a local smart brain: type or say a sentence like «قاوە 5,000 و تاکسی 10,000» or "coffee 5,000 and taxi 10,000" and Budjem understands it, shows a preview, and records it — no forms, no plus buttons.

🔗 **Live app:** https://stupendous-pastelito-3d1d39.netlify.app/

## Features

- 🧠 **Local smart brain (offline)** — free-text entry in Kurdish, Arabic and English; number words («ملیۆن و نیو» = 1,500,000), relative dates, split expenses («نیوەی لەسەر ئەوە»), fractions, discounts and tips
- 🎓 **Learns from you** — corrections train category/merchant memory and a personal dictionary
- 💬 **Conversational editing** — «ئەوەی دوێنێ بسڕەوە», «کرێکە بکە بە 350,000»
- 📊 Dashboard, analytics, category budgets, debts, savings goals, bills and recurring items
- 🔮 Cashflow forecast with safe-to-spend per day until payday
- 🔁 Subscription and price-increase detection
- 🎯 Debt/goal optimizer (avalanche vs snowball, what-if savings)
- 💱 IQD/USD with comma thousand separators everywhere (100,000 = سەد هەزار)
- 🌐 Kurdish (Sorani), English and Arabic UI with first-run onboarding
- 📱 Installable PWA — full-screen, no zoom, works offline; data stays on your device
- 🤖 Optional Google Gemini advisor with your own free API key (explicit taps only, anonymized summary, key stored on-device)
- 🔒 PIN lock, hide-amounts mode, JSON backup/export, CSV export

## Run it

Open `index.html` in a browser, or serve the folder with any static host:

```bash
npx serve .
```

On iPhone: open the live link in Safari → Share → **Add to Home Screen**.

## Tech

Single-file HTML/CSS/JS app (`index.html`), PWA manifest + service worker for offline use, `localStorage` persistence. No build step, no dependencies.

## Data & privacy

All financial data lives in your browser on your device. Nothing is sent anywhere unless you add your own Gemini API key and explicitly tap an AI button — and even then only an anonymized aggregate summary is sent, shown to you before sending.
