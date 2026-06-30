# TULY Website

Conscious Artisan Luxury — Guatemala  
Static website deployable to GitHub Pages, Vercel, or Netlify.

---

## File structure

```
tuly-website/
├── index.html          ← the complete website
├── images/             ← put your product photos here
│   ├── tejido-grande.jpg
│   ├── tejido-mini.jpg
│   ├── cargador.jpg
│   ├── amuleto.jpg
│   ├── lampara.jpg
│   ├── cesto-bicicleta.jpg
│   ├── instalacion.jpg
│   └── accesorio-bespoke.jpg
└── README.md
```

---

## How to edit products & prices

Open `index.html` and find the section marked:

```
/* PRODUCTS CONFIG */
const PRODUCTS = [ ... ]
```

Each product looks like this:

```js
{
  id: "tejido-grande",
  category: "fashion",        // fashion | home | bespoke
  name: "Tejido Bag — Grande",
  nameEs: "Bolso Tejido — Grande",
  material: "Banana Fiber · Natural Dye",
  price: 380,                 // ← change price here (0 = "Bespoke Inquiry")
  badge: "New",               // ← or "" for no badge
  image: "images/tejido-grande.jpg"  // ← your photo filename
}
```

---

## How to add photos

1. Name your photo file (no spaces, e.g. `my-bag-photo.jpg`)
2. Upload it to the `images/` folder in your GitHub repo
3. In `index.html` → PRODUCTS CONFIG, set `image: "images/my-bag-photo.jpg"`
4. Commit — the site updates automatically on Vercel

---

## Contact form setup (Formspree — free)

1. Create free account at [formspree.io](https://formspree.io)
2. Click "New Form" → copy your Form ID (looks like `xpwzabcd`)
3. In `index.html`, find:
   ```
   action="https://formspree.io/f/YOUR_FORM_ID"
   ```
4. Replace `YOUR_FORM_ID` with your actual ID
5. All bespoke inquiries will arrive in your email

---

## Social links

In `index.html`, find and replace:
```html
href="https://instagram.com/YOURHANDLE"
href="https://pinterest.com/YOURHANDLE"
href="mailto:hello@tuly.com"
```

---

## Deploy to Vercel (recommended)

1. Push this repo to GitHub (see below)
2. Go to [vercel.com](https://vercel.com) → Sign up with GitHub (free)
3. Click **Add New Project** → Import your `tuly-website` repo
4. Leave all settings as default (no build command needed)
5. Click **Deploy**
6. Your site is live at `tuly-website.vercel.app`
7. To add a custom domain: Vercel Dashboard → Domains → Add

Every time you push to GitHub, Vercel re-deploys automatically.

---

## Deploy to GitHub Pages (alternative, also free)

1. In your repo: **Settings** → **Pages**
2. Source: **Deploy from a branch** → Branch: `main` → Folder: `/ (root)`
3. Click **Save**
4. Your site is live at `yourusername.github.io/tuly-website`

---

## Edit prices directly on GitHub (no download needed)

1. Go to your repo on github.com
2. Click `index.html`
3. Click the **pencil icon** (top right) to edit
4. Change price, save → Commit changes
5. Vercel redeploys automatically within ~30 seconds
