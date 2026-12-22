# RecallCare — Landing Page

Premium static landing page for **RecallCare — Brain & Memory Support Formula**.

## Structure
```
.
├── index.html                 # Entry point (served at /), CSS + JS inline
├── assets/
│   └── img/
│       ├── recallcare-product.png
│       ├── kits/{2,3,6}.png    # kit renders generated from the single bottle
│       ├── badge-{gmp,fda,usa,guarantee}.png
│       └── cards(-dark).webp   # payment method icons
├── videos/
│   ├── testimonial-1.mp4
│   └── testimonial-2.mp4
└── vercel.json
```

## Features
- Scroll-reveal animations (self-contained IntersectionObserver — no external JS dependency).
- Floating product PNG, running word marquee, hover micro-interactions.
- Looping muted testimonial videos (9:16) with mute/unmute buttons.
- Fully mobile-responsive.
- Fonts (Rubik) and icons (bootstrap-icons) load from CDN and degrade gracefully.

## Deploy (Vercel)
Static site — no build step. Import the repository on Vercel using the **Other** framework
preset (Build Command: empty, Output Directory: `./`). `index.html` is at the repository root,
so `/` resolves directly and does not 404.

## Local preview
```
python -m http.server 8080
```
