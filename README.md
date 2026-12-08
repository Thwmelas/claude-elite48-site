# ELITE 48 — Personal Training Studio

Site χτισμένο με [Astro](https://astro.build), με τον ίδιο τρόπο που είναι στημένο το site του Νίκου. Χρειάζεται Node.js 22.12 ή νεότερο.

## Τοπική εκτέλεση

```sh
npm install      # μόνο την πρώτη φορά
npm run dev      # ανοίξτε http://localhost:4321 στον browser
```

Το `npm run build` φτιάχνει το τελικό site στον φάκελο `dist/` και το `npm run preview` το σερβίρει τοπικά.

## Αλλαγή κειμένων

Όλα τα κείμενα που αλλάζουν συχνά (πόλη, στοιχεία επικοινωνίας, υπηρεσίες, βήματα, πακέτα και τιμές,
πιστοποιήσεις, κριτικές, social) είναι στην αρχή του `src/pages/index.astro`.
Ό,τι είναι μέσα σε `[αγκύλες]` περιμένει τα πραγματικά στοιχεία.

Στις κριτικές μπαίνουν μόνο πραγματικές κριτικές πελατών, με την άδειά τους.

## Χρώματα

Στην αρχή του `src/styles/global.css`. Το `--accent` (χρυσό `#D4A84B`) αλλάζει το βασικό χρώμα σε όλο το site.

## Φωτογραφίες

Τα κουτιά με `[Φωτογραφία …]` είναι θέσεις για φωτογραφίες. Βάλτε την εικόνα στο `public/`
(π.χ. `public/coach.jpg`) και μέσα στο κουτί `<img src="/coach.jpg" alt="…">`.

## Δομή

```
src/
  layouts/Layout.astro    <head> και <body>, γραμματοσειρές
  pages/index.astro       η σελίδα (μενού, hero, υπηρεσίες, μέθοδος, πακέτα, coach, αποτελέσματα, φόρμα)
  styles/global.css       τα στυλ του site
public/                   favicon και apple-touch-icon
worker/index.js           σερβίρει το site στο Cloudflare και στέλνει τα email της φόρμας
```

## Φόρμα κράτησης

Η φόρμα «Κλείσε δωρεάν γνωριμία» στέλνει όνομα, τηλέφωνο και στόχο στο email του coach μέσω του
`worker/index.js` στο Cloudflare. Πριν το ανέβασμα:

1. Στο `worker/index.js` αλλάξτε τα `TO`, `FROM` και `DOMAIN` (τώρα `coach@example.com` / `elite48.gr`).
2. Στο `wrangler.jsonc` αλλάξτε το `destination_address` στο ίδιο email.
3. Ενεργοποιήστε το **Email Routing** στο domain και επιβεβαιώστε το email ως destination address.
4. Προαιρετικά: Cloudflare Turnstile κατά των bots. Βάλτε το site key στο `turnstileSiteKey`
   στο `src/pages/index.astro` και το secret `TURNSTILE_SECRET_KEY` στις ρυθμίσεις του Worker.

Για τοπική δοκιμή της φόρμας: `npm run build` και μετά `npx wrangler dev` στο http://localhost:8787.
