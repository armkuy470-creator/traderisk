# TRADERISK

Personal Trading Risk Manager — React + TypeScript + Vite PWA.

## Run locally
1. Install Node.js 20 or newer.
2. Run `npm install`
3. Run `npm run dev`
4. Open the local URL shown by Vite.

## Build
`npm run build`

## Deploy to Vercel
Import this project/repository into Vercel. Framework preset: Vite. Build command: `npm run build`; output directory: `dist`.

## Install on iPhone
Deploy over HTTPS, open the URL in Safari, tap Share → Add to Home Screen.

## Notes
- Journal data is stored in this browser's localStorage. It does not sync between devices and can be lost if site data is cleared. Export JSON backups regularly.
- Forex/XAUUSD sizing requires the user to enter broker-specific account-currency loss for 1.00 lot at the selected stop distance. This avoids assuming a universal pip/tick value.
- Options sizing uses premium entry-stop difference × contract multiplier, with fees per contract unit. Check actual contract specs and exercise/assignment risks.
- Estimates exclude slippage, gaps and other execution differences.
