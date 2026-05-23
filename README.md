# NOTED — Interactive Shotlist

Static, mobile-first shotlist for the NOTED shoot. Tap a card to check off a shot. State persists in `localStorage` per device.

Lives at https://noted.dariondanjou.com.

## Local preview

Any static server works, e.g.:

```bash
npx serve .
```

## Deploy

```bash
vercel deploy --prod
```

## Updating storyboards

Replace files in `./images/` (named `001.png` through `086.png`) and redeploy. To change the shot count, update `TOTAL_SHOTS` in `app.js`.
