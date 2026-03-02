# EXTRACTION LODE RUNNER — GDD Website

🎮 **Premium Game Design Document showcase website**

## 📁 Structure

```
docs/
├── index.html              # Main landing page
├── pages/
│   ├── world.html          # World & Story
│   ├── gameplay.html       # Core Gameplay
│   ├── weapons.html        # Weapons & Gadgets
│   ├── enemies.html        # Enemies & Bosses
│   └── progression.html    # Progression System
├── assets/
│   ├── css/
│   │   └── style.css       # Main stylesheet
│   └── js/
│       └── main.js         # JavaScript functionality
└── downloads/
    ├── EXTRACTION_LODE_RUNNER_GDD.md
    ├── EXTRACTION_LODE_RUNNER_RESEARCH.md
    └── EXTRACTION_LODE_RUNNER_CONCEPT.md
```

## 🚀 Deploy to GitHub Pages

### Step 1: Create Repository

```bash
# In docs/ folder
git init
git add .
git commit -m "Initial GDD website"
```

### Step 2: Create GitHub Repository

1. Go to https://github.com/new
2. Name: `extraction-lode-runner-gdd` (or any name)
3. Make it **Public** (required for free GitHub Pages)
4. Don't initialize with README (we already have files)
5. Click "Create repository"

### Step 3: Push to GitHub

```bash
git remote add origin https://github.com/YOUR_USERNAME/extraction-lode-runner-gdd.git
git branch -M main
git push -u origin main
```

### Step 4: Enable GitHub Pages

1. Go to repository **Settings**
2. Scroll to **Pages** section
3. Source: **Deploy from a branch**
4. Branch: **main** / **(root)**
5. Click **Save**

### Step 5: Access Your Site

Your site will be live at:
```
https://YOUR_USERNAME.github.io/extraction-lode-runner-gdd/
```

First deployment takes 1-2 minutes.

## 🔒 Password Protection

Downloads are protected with password: `xtldrnr`

To change the password, edit the `correctPassword` variable in `assets/js/main.js`.

## ✨ Features

- 🎨 Cyberpunk/military sci-fi aesthetic
- 🌟 Particle effects and animations
- 📱 Fully responsive design
- 🔒 Password-protected downloads
- 🎯 Organized GDD sections
- 💫 Smooth transitions and hover effects

## 🎨 Adding Images

When you have concept art:

1. Create `assets/images/` folder
2. Add your images
3. Reference in HTML:
   ```html
   <img src="../assets/images/your-image.jpg" alt="Description">
   ```

For backgrounds, edit the CSS:
```css
.hero {
    background-image: url('../assets/images/hero-bg.jpg');
    background-size: cover;
    background-position: center;
}
```

## 📝 Content Updates

To update GDD content:

1. Edit HTML files in `pages/` folder
2. Update `downloads/*.md` files
3. Commit and push:
   ```bash
   git add .
   git commit -m "Update content"
   git push
   ```

GitHub Pages will automatically rebuild.

## 🛠️ Local Testing

To test locally before pushing:

```bash
# Python 3
python -m http.server 8000

# Or Node.js
npx http-server
```

Then open http://localhost:8000

---

**Created by:** Roman Morozov + Kryuk AI  
**Date:** March 2, 2026  
**Version:** 1.0
