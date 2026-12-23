# FITVibes Physiotherapy Clinic – Website

Website for **FITVibes Physiotherapy Clinic**, Ulwe, Navi Mumbai.
Dr. Swati Sangolkar Tayde (PT) · B.P.Th · Reg. No. PT/006671

## What's here

```
index.html            The website (single page, works on mobile and desktop)
assets/
  fitvibes-logo.svg            Full-colour logo
  fitvibes-emblem.svg          Round spine emblem (header/footer)
  fitvibes-wordmark-light.svg  "FITVibes" wordmark for dark backgrounds
  favicon.ico, favicon-32.png, favicon-192.png, apple-touch-icon.png
```

## Features

- "Where does it hurt?" interactive body map, plus specialised rehab
  (diastasis recti, stroke, Parkinson's)
- Appointment **request** form: patient picks service, day and Morning/Evening;
  the clinic confirms the exact time by call/WhatsApp (avoids clashing appointments)
- Home-visit requests with address
- Live "Open now / Closed now" badge (Mon–Sat, 10 AM–1 PM and 5 PM–9 PM)
- Patient reviews, Instagram and Facebook links, mobile Call/Book bar

## Preview locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8080
```

## Deploy

Static site: works on Netlify, Vercel, GitHub Pages or any web host.
Publish directory: the repository root. No build step.

## Status / to do

- [x] Send request emails to the clinic (fitvibesphysiotherapy@gmail.com via FormSubmit; first request needs the activation email confirmed)
- [ ] Copy of the request to the patient
- [ ] Google rating/count: add `GOOGLE_PLACES_API_KEY` secret so `.github/workflows/google-reviews.yml` can refresh `reviews.json` daily
- [x] Dr. Swati's photo (About section and booking note)
- [ ] Clinic photos
- [ ] Confirm Sunday closed, home-visit areas and charges
- [ ] Connect the clinic's own domain
