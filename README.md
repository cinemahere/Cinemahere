# Cinema Here — Website starter

A responsive cinematic photography enquiry website built with React + Vite.

## Run on your MacBook

1. Install Node.js LTS from https://nodejs.org/
2. Unzip this folder.
3. Open Terminal and move into the project folder:
   ```bash
   cd cinema-here-website
   ```
4. Install dependencies:
   ```bash
   npm install
   ```
5. Start the local website:
   ```bash
   npm run dev
   ```
6. Open the local URL shown in Terminal (usually http://localhost:5173).

To create a production build:
```bash
npm run build
```

## Included

- Dark cinematic responsive layout
- Selectable Haldi, Sangeet and Wedding functions
- Live estimate calculation
- Enquiry form with WhatsApp handoff
- Admin price editor
- Enquiries stored in the current browser

## Initial prices

- Haldi: ₹15,000
- Sangeet: ₹25,000
- Wedding: ₹50,000

## Demo admin access

Scroll to the bottom and click **Admin**.
Demo PIN: `2468`

**Important security and storage note:** This is a ready-to-run frontend starter. Admin prices and enquiries are stored in that browser's `localStorage`; they do not sync across devices and can be cleared by the browser. The demo PIN is visible in the source and is not secure authentication. Before accepting real customer bookings or publishing publicly, connect a database (e.g. Supabase), add server-side admin authentication and save enquiries securely. WhatsApp opens a prefilled message; it does not send it automatically. Replace the Unsplash sample photos with your own licensed portfolio images and add your actual WhatsApp business number to the `wa.me` link in `src/main.jsx`.
