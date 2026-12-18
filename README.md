# Lumière Beauty Studio — Premium Salon Website

A complete, responsive, single-page website for a premium beauty salon. Built with **pure HTML, CSS and vanilla JavaScript** — no frameworks, no build step, no dependencies. Every image is a self-contained SVG, so the site works offline.

> **Note:** All business details (name, address, phone, WhatsApp number, email, hours, socials, prices) are **sample data**. Replace them with your own before going live.

---

## 1. Files in this project

```
beauty-salon-website/
├── index.html          # Page structure & content
├── css/
│   └── styles.css      # All styling, animations and responsive rules
├── js/
│   └── main.js         # Business config, services/prices, gallery, form logic
├── assets/
│   ├── favicon.svg
│   ├── hero.svg        # Hero illustration
│   ├── about.svg       # About section illustration
│   └── gallery-1.svg … gallery-6.svg
├── README.md           # This file
└── GITHUB_SETUP.md     # Step-by-step GitHub + GitHub Pages setup
```

---

## 2. Open / run locally

No server or installation is needed.

1. Download or clone this folder.
2. Double-click **`index.html`** to open it in any modern browser (Chrome, Edge, Safari, Firefox).
3. That's it — everything (styles, scripts, images) loads from local files.

Optional: if you prefer a local server (useful for testing on your phone):

```bash
# From inside the beauty-salon-website folder
python3 -m http.server 8080
# then open http://localhost:8080
```

> The site loads Google Fonts (Cormorant Garamond + Jost) when online. Offline, it automatically falls back to elegant system serif/sans fonts, so nothing breaks.

---

## 3. Where to edit things

### A. Business information (name, phone, WhatsApp, address, hours, socials)

Open **`js/main.js`** and edit the **`BUSINESS_CONFIG`** object at the very top of the file:

```js
const BUSINESS_CONFIG = {
  name: "Lumière Beauty Studio",      // Full name (browser title, footer)
  shortName: "Lumière",               // Logo wordmark
  tagline: "Beauty Studio",           // Small line under the logo
  phone: "+91 98765 43210",           // Shown on the page
  phoneDial: "+919876543210",         // Used for click-to-call (no spaces)
  whatsapp: "919876543210",           // wa.me number: country code + number, digits only, no "+"
  email: "hello@lumierebeauty.example",
  address: "24 Rosewood Lane, Bandra West, Mumbai 400050",
  hours: [
    { label: "Mon — Fri", time: "10:00 — 20:00", days: [1, 2, 3, 4, 5] },
    { label: "Saturday", time: "09:00 — 21:00", days: [6] },
    { label: "Sunday", time: "10:00 — 18:00", days: [0] }
  ],
  currencySymbol: "₹",
  currencyCode: "INR",
  locale: "en-IN",
  socials: {
    instagram: "https://instagram.com/your-handle",
    facebook: "https://facebook.com/your-page",
    pinterest: "https://pinterest.com/your-handle"
  },
  whatsappDefaultMessage: "Hello Lumière Beauty Studio, I'd like to book an appointment."
};
```

Save the file and refresh the page. The header logo, hero "Open today" pill, contact card, footer, `tel:`/`mailto:` links, social links and every WhatsApp button (including the floating one) update automatically.

- `days` uses JavaScript day numbers: `0 = Sunday`, `1 = Monday`, …, `6 = Saturday`.
- For WhatsApp, use the full international number with **no `+`, spaces or dashes** (e.g. `919876543210`).

> `index.html` also contains the same sample details as static fallback text. If you change your details in `BUSINESS_CONFIG`, JavaScript overwrites them on load. You only need to edit `index.html` if you want the pre-JavaScript fallback to match too.

### B. Services and prices

In **`js/main.js`**, edit the **`SERVICES`** array (right below `BUSINESS_CONFIG`). Each service is one object:

```js
{
  name: "Signature Haircut & Finish",
  description: "A consultation-led cut shaped to your face, hair texture and lifestyle…",
  price: 1200,              // number — formatted with your currency automatically
  duration: "60 min",
  icon: "scissors",         // scissors | palette | sparkle | wave | face | droplet | nail | hand | crown
  tag: "Popular"            // optional ribbon label; remove the line for no ribbon
}
```

- **To change a price**, edit the `price` number. Prices display as `₹1,200` using `currencyCode` / `locale` from `BUSINESS_CONFIG`.
- **To show text instead of a number** (e.g. "From ₹1,200" or "On consultation"), add `priceLabel: "From ₹1,200"` — it overrides `price`.
- **To add a service**, copy an existing object, paste it into the array and edit it.
- **To remove a service**, delete its object from the array.
- The service dropdown in the appointment form and the "Book" buttons are generated from this array automatically.

### C. Gallery images

In **`js/main.js`**, edit the **`GALLERY`** array:

```js
{ src: "assets/gallery-1.svg", title: "Soft Balayage", category: "Hair", alt: "Description for screen readers" }
```

- **Use your own photos:** drop image files into `assets/` (e.g. `assets/my-photo.jpg`) and change `src` to `"assets/my-photo.jpg"`. JPG, PNG, WebP and SVG all work.
- Update `title`, `category` and `alt` to match the photo.
- The grid is designed for **6 items** (the first spans a larger tile). If you add more, they flow into the grid automatically; if you use fewer, remove items from the array.
- To change the hero or about illustrations, replace `assets/hero.svg` / `assets/about.svg` (or change the `src` in `index.html`).

### D. Colours, fonts and text

- **Colours / spacing / fonts:** CSS variables at the top of `css/styles.css` (`:root { --cream: …; --bronze: …; }`).
- **Headings and paragraphs:** edit the text directly in `index.html`.

---

## 4. Features included

- Sticky, blur-backed header with active-section link highlighting
- Mobile hamburger menu with slide-in drawer, overlay, `Esc` to close and focus handling
- Hero with arched illustration, animated counters, floating info cards and a scrolling service marquee
- About section with feature highlights
- Services grid rendered from the editable `SERVICES` array (name, description, duration, price, optional tag)
- Gallery with hover captions and a keyboard-accessible lightbox (arrows, `Esc`, click-outside)
- Appointment enquiry form: name, phone, email, service, date, time, message — with inline client-side validation, past-date blocking, friendly success message and a prefilled WhatsApp fallback
- Floating WhatsApp button (prefilled message) on every screen
- Contact card with address, click-to-call, email, hours and social links
- Scroll-reveal animations, hover transitions and full `prefers-reduced-motion` support
- Fully responsive from small phones to large desktops
- Works offline: no external images, no build tools, no libraries

### How the form works

This is a static site, so the form does **not** send data to a server. On a valid submission it shows a confirmation summary and builds a prefilled WhatsApp message you can send to confirm the booking. The **"Send via WhatsApp"** button works at any time and includes whatever details have been filled in. To collect submissions by email instead, connect the form to a service like Formspree, Getform or Netlify Forms (replace the `submit` handler in `initBookingForm()` in `js/main.js`).

---

## 5. Deploy to GitHub Pages

1. Push the project to a GitHub repository (see **`GITHUB_SETUP.md`** for exact commands).
2. On GitHub, open the repository → **Settings** → **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Wait 1–2 minutes. Your site will be live at:

   `https://<your-username>.github.io/<repository-name>/`

Because all paths in the project are relative (`css/styles.css`, `js/main.js`, `assets/…`), it works from a repository subpath with no changes.

### Other hosting options

- **Netlify / Vercel:** drag and drop the `beauty-salon-website` folder into their dashboard — no configuration needed.
- **Any shared hosting / cPanel:** upload the folder contents to `public_html`.
- **Custom domain:** add it under Settings → Pages → Custom domain after the first deploy.

---

## 6. Browser support

Modern versions of Chrome, Edge, Firefox and Safari (desktop and mobile). The site degrades gracefully if JavaScript is disabled: the page content and sample details remain readable, though the service cards, gallery and form validation require JavaScript.

---

## 7. License / usage

This template is provided for your salon business. Replace all sample data (business name, contact details, prices, social links) before publishing.
