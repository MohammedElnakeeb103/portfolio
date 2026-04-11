# 🚀 Portfolio Website - Mohammed ELNakib

Modern, dark-themed portfolio showcasing Full Stack .NET development, Cybersecurity, and Machine Learning projects.

## 📂 Project Structure

```
portfolio/
├── index.html              # Main HTML file
├── css/
│   └── style.css          # Main stylesheet
├── js/
│   └── main.js            # JavaScript animations & interactivity
├── assets/
│   ├── images/
│   │   └── profile.jpg    # Your profile picture (ADD THIS!)
│   └── cv.pdf             # Your CV (ADD THIS!)
└── README.md
```

## ✅ What's Included So Far

### ✨ Sections Completed:
- [x] **Navigation** - Fixed navbar with smooth scroll
- [x] **Hero Section** - Animated introduction with typing effect
- [x] **About Me** - Professional bio with highlights
- [x] **Skills** - Animated skill bars (Programming, Cybersecurity, AI/ML)

### 🔜 Next Steps:
- [ ] Projects Section (المشاريع الـ 3 بتوعك)
- [ ] Certifications Section
- [ ] Contact Form with ASP.NET Core API
- [ ] Footer

## 🎨 Features

- 🌙 **Dark Cybersecurity Theme**
- ⚡ **Smooth Animations** (Typing effect, skill bars, fade-ins)
- 📱 **Fully Responsive** (Mobile, Tablet, Desktop)
- 🎯 **Matrix Rain Effect** in hero background
- 🔄 **Interactive Navigation** with active states
- ✨ **Cursor Glow Effect**

## 🛠️ How to Use

### 1. Add Your Content

**Profile Image:**
- Add your professional photo to `assets/images/profile.jpg`
- Recommended size: 400x400px or larger (square)

**CV:**
- Add your CV PDF to `assets/cv.pdf`

**Personal Links:**
Update these in `index.html` (around line 54):
```html
<a href="https://github.com/YOUR-USERNAME" target="_blank">
<a href="https://linkedin.com/in/YOUR-USERNAME" target="_blank">
<a href="mailto:YOUR-EMAIL@example.com">
```

### 2. Customize Colors (Optional)

Edit CSS variables in `css/style.css` (lines 6-13):
```css
--accent-primary: #00ff88;    /* Main green color */
--accent-secondary: #0099ff;  /* Blue accent */
--accent-danger: #ff0055;     /* Red accent */
```

### 3. Test Locally

Simply open `index.html` in your browser!

Or use a local server:
```bash
# Python
python -m http.server 8000

# Node.js
npx serve

# VS Code
# Use Live Server extension
```

## 📋 TODO Before Publishing

- [ ] Replace placeholder profile image
- [ ] Add your actual CV
- [ ] Update GitHub/LinkedIn/Email links
- [ ] Add your 3 ML projects (next step!)
- [ ] Add certifications
- [ ] Create Contact Form backend (ASP.NET Core)
- [ ] Test on mobile devices
- [ ] Optimize images
- [ ] Add meta tags for SEO

## 🚀 Deployment Options

### GitHub Pages (Free)
1. Push to GitHub repo
2. Settings → Pages → Select branch
3. Done! Your site will be at `username.github.io/repo-name`

### Vercel (Free)
1. `npm i -g vercel`
2. `vercel` in project folder
3. Done!

### Netlify (Free)
1. Drag & drop folder to netlify.com
2. Done!

## 📱 Responsive Breakpoints

- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: < 768px

## 🎯 Next Session

We'll add:
1. **Projects Section** - Showcase your 3 ML projects
2. **Project Cards** with:
   - Screenshots
   - Tech stack badges
   - Live demo links
   - GitHub repo links
   - Security considerations

---

**Built with 💚 by Mohammed ELNakib**
