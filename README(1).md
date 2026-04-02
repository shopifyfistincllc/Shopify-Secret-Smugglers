# The Secret Smugglers - Static Version

A **pure HTML/CSS/JS** version of The Secret Smugglers website that works **without any server** - just open the files in your browser!

## 📱 Perfect for Android!

This version is specifically designed to work on Android phones **without Termux, Node.js, or any server setup**.

---

## 🚀 Quick Start (Android)

### Method 1: Direct File Opening (Easiest)

1. **Extract** the `secret_smugglers_static.tar.gz` file
2. **Open** `index.html` in Chrome or any browser
3. **Done!** The site works immediately

### Method 2: Using a File Manager

1. Install **Solid Explorer** or **FX File Explorer** from Play Store
2. Extract the archive
3. Tap on `index.html` → Open with Chrome

### Method 3: Using Termux (If You Want)

If you already have Termux set up:

```bash
# Navigate to the folder
cd /storage/emulated/0/Download/secret_smugglers_static

# Start a simple Python server (optional)
python3 -m http.server 8080

# Then open http://localhost:8080 in Chrome
```

---

## 📁 File Structure

```
secret_smugglers_static/
├── index.html          # Home page
├── shop.html           # Shop/Products page
├── about.html          # About page
├── contact.html        # Contact page
├── css/
│   └── style.css       # All styles (dark theme)
├── js/
│   └── main.js         # Interactions & animations
└── README.md           # This file
```

---

## ✨ Features

- ✅ **No server required** - Works directly in browser
- ✅ **Fully responsive** - Looks great on phones
- ✅ **Dark theme** - Easy on the eyes
- ✅ **Smooth animations** - Scroll effects and transitions
- ✅ **Mobile menu** - Hamburger navigation
- ✅ **Working forms** - Newsletter & contact (frontend only)
- ✅ **Fast loading** - Single CSS file, no external dependencies (except fonts)

---

## 🎨 Pages Included

| Page | Description |
|------|-------------|
| **Home** | Hero, features, operation briefing, newsletter |
| **Shop** | 3 product cards with pricing |
| **About** | Company story, stats, values |
| **Contact** | Contact form + info cards |

---

## 🔧 Editing on Android

### Option 1: Acode (Recommended)
1. Install **Acode** from Play Store
2. Open the folder in Acode
3. Edit any HTML/CSS/JS file
4. Save and refresh in browser

### Option 2: QuickEdit
1. Install **QuickEdit** from Play Store
2. Open individual files
3. Edit and save

### Option 3: Termux + Nano
```bash
pkg install nano
nano index.html
```

---

## 🌐 Converting to a Real Website

To make this live on the internet:

### Free Options:
1. **GitHub Pages** - Upload to GitHub, enable Pages
2. **Netlify Drop** - Drag & drop folder to netlify.com
3. **Vercel** - Connect GitHub repo
4. **Surge.sh** - Command line deployment

### Paid Options:
- Any web hosting (Bluehost, Hostinger, etc.)
- AWS S3 + CloudFront
- Google Cloud Storage

---

## 📝 Customization Guide

### Change Colors
Edit `css/style.css`:
```css
:root {
    --color-bg: #0a0a0a;        /* Background */
    --color-amber: #f59e0b;     /* Accent color */
    --color-text: #ffffff;      /* Text color */
}
```

### Change Text
Edit the HTML files directly:
```html
<h1>Your New Title</h1>
<p>Your new description</p>
```

### Add Products
Edit `shop.html` and copy/paste a product card:
```html
<div class="product-card">
    <!-- Product content -->
</div>
```

---

## 🔌 Making Forms Work (Backend)

Currently, forms show a success message but don't actually send data. To make them work:

### Option 1: Formspree (Easiest)
1. Go to formspree.io
2. Create a form
3. Replace form action:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### Option 2: Netlify Forms
Add `netlify` attribute to forms:
```html
<form name="contact" netlify>
```

### Option 3: EmailJS
Use EmailJS for email sending without backend.

---

## 📱 PWA Support

This site can be installed as an app on Android:
1. Open in Chrome
2. Tap menu (⋮) → "Add to Home screen"
3. The site becomes a standalone app!

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| "Cannot open file" | Use a file manager app first |
| Styles not loading | Make sure `css/style.css` exists |
| Images not showing | Check file paths are correct |
| Forms not submitting | Expected - needs backend setup |

---

## 📄 License

Free to use for personal or commercial projects.

---

## 💬 Questions?

This is a static HTML version of the original Hydrogen storefront. For the full Shopify-integrated version, see the `secret_smugglers_hydrogen` archive.
