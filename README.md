# RecallCare — Landing Page

Static landing page for **RecallCare — Brain & Memory Support Formula**.

## Structure
```
.
├── index.html          # Entry point (served at /)
├── assets/
│   └── recallcare-product.png
├── videos/
│   ├── testimonial-1.mp4
│   └── testimonial-2.mp4
└── vercel.json
```

## Deploy (Vercel)
Static site — no build step. Import the repository on Vercel using the **Other** framework
preset (Build Command: empty, Output Directory: `./`). `index.html` lives at the repository
root, so `/` resolves directly and does not 404.

## Local preview
Open `index.html` in a browser, or run any static server from this folder, e.g.:
```
python -m http.server 8080
```
