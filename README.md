# Muhammad Ghous — AI Engineer Portfolio

## 📁 Your Portfolio Files

```
portfolio/
├── index.html                    ← Main portfolio file
├── vercel.json                   ← Vercel deployment config
├── MUHAMMAD_GHOUS_Resume_AI.pdf  ← Your CV (add this!)
├── profile.jpg                   ← Your profile photo (add this!)
└── certificates/
    ├── cert-google-automation.jpg
    ├── cert-google-analytics.jpg
    ├── cert-datacamp.jpg
    └── cert-prompting.jpg
```

---

## 🚀 How to Deploy on Vercel (Free)

### Step 1 — Set up your files locally
1. Create a folder on your computer, e.g. `my-portfolio/`
2. Place `index.html` and `vercel.json` inside it
3. Add your **CV PDF** named: `MUHAMMAD_GHOUS_Resume_AI.pdf`
4. Add your **profile photo** named: `profile.jpg`
5. Add your **certificate images** (see below)

### Step 2 — Push to GitHub
1. Go to [github.com](https://github.com) → New Repository → name it `my-portfolio`
2. In your folder, run:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git remote add origin https://github.com/YOUR_USERNAME/my-portfolio.git
   git push -u origin main
   ```

### Step 3 — Deploy on Vercel
1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **"Add New Project"**
3. Import your `my-portfolio` repository
4. Click **Deploy** — done! 🎉

Your site will be live at: `https://my-portfolio.vercel.app`

---

## 🖼️ Adding Your Profile Photo

1. Name your photo `profile.jpg` (or `.png`)
2. Place it in the same folder as `index.html`
3. Open `index.html` and find this comment in the hero section:
   ```html
   <!-- <img class="avatar-img" src="profile.jpg" alt="Muhammad Ghous" /> -->
   ```
4. Uncomment that line (remove `<!--` and `-->`)
5. Delete the lines with `<svg>` and `<p>Add profile.jpg...</p>` inside `avatar-placeholder`

---

## 📜 Adding Certificate Images

1. Save each certificate as a JPG or PNG image
2. Place them in your portfolio folder
3. Open `index.html` and find the `courses` array near the bottom (inside `<script>`)
4. Update each `cert` field with the filename, e.g.:

```javascript
const courses = [
  {
    name: "Google IT Automation with Python",
    issuer: "Google · Coursera",
    cert: "cert-google-automation.jpg"   // ← add filename here
  },
  {
    name: "Google Data Analytics",
    issuer: "Google · Coursera",
    cert: "cert-google-analytics.jpg"
  },
  ...
];
```

---

## 🔗 Adding Your GitHub Links

Find the `projects` array in `index.html` and update each `github` field:

```javascript
{
  name: "Hate Speech Detection",
  ...
  github: "https://github.com/YOUR_USERNAME/hate-speech-detection"
}
```

---

## 🎨 Customization Tips

| What to change | Where to find it |
|---|---|
| GitHub profile link | Find `id="githubContactLink"` in contact section |
| Colors/theme | `:root` CSS variables at the top |
| Add more projects | `projects` array in the script |
| Add more certifications | `courses` array in the script |

---

## ✅ Checklist Before Going Live

- [ ] Profile photo added and uncommented
- [ ] CV PDF placed in the folder
- [ ] All GitHub project links updated
- [ ] Certificate images added and filenames set in `courses` array
- [ ] GitHub contact link updated with your username
- [ ] Pushed to GitHub
- [ ] Deployed on Vercel
