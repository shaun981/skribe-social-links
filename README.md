# Skribë · Social Links (Vercel)

Static one-page app. Tabs for Scriptr / PepTribe / Klabo with social links, a password gate (unlock word: Mingka), and a brand folder per tab.

## Deploy

```
cd skribe-social-links
vercel --prod --yes --scope scriptr
```

## To finish
- Folder icons: set each brand folder's link (Google Drive share URL) in `index.html` (search `data-folder=`).
- Passwords: type them into each account row once deployed (saved in the browser only).
