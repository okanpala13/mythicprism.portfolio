# Mythic Prism Portfolio

A modern, responsive HTML/CSS/JavaScript portfolio website showcasing creative work.

## 🎨 Features

✨ **Responsive Design** - Mobile-first approach that works on all devices  
🎨 **Modern Aesthetics** - Clean, professional look with gradient accents  
⚡ **Smooth Animations** - Engaging transitions and scroll effects  
🖼️ **Gallery Section** - Showcase your best projects  
📱 **Mobile Optimized** - Perfect navigation on smartphones and tablets  

## 📁 Project Structure

```
mythicprism.portfolio/
├── index.html          # Main HTML file
├── styles.css          # Styling and animations
├── script.js           # Interactive features
├── README.md           # This file
├── .gitignore          # Git ignore rules
└── images/             # Portfolio images folder
    ├── image-01.jpg
    ├── image-02.jpg
    ├── ... (up to 20 images)
    └── image-20.jpg
```

## 🚀 Quick Start

### Local Setup
1. Clone the repository
2. Add your images to the `images/` folder (name them `image-01.jpg` through `image-20.jpg`)
3. Open `index.html` in your browser to preview

### Customization
1. **Update your information** in `index.html`:
   - Portfolio project titles and descriptions
   - "About Me" section
   - Email in the contact section
   - Social media links

2. **Customize colors** in `styles.css`:
   ```css
   :root {
       --primary-color: #6B46C1;      /* Change this */
       --secondary-color: #EC4899;    /* And this */
   }
   ```

## 📤 Deploy on GitHub Pages

1. Create a repository named `mythicprism.portfolio`
2. Push your files to GitHub
3. Go to Settings → Pages
4. Select "Deploy from a branch"
5. Choose `main` branch
6. Your site will be live at: `https://yourusername.github.io/mythicprism.portfolio`

### Alternative Hosting
- **Netlify** - Drag & drop deployment
- **Vercel** - Optimized for static sites
- **Firebase Hosting** - Google's hosting solution

## 🎯 Git Commands

```bash
# Create local repository
mkdir mythicprism.portfolio && cd mythicprism.portfolio
git init
git branch -m main

# Add files
git add .

# Create initial commit
git commit -m "Mythic Prism v1.0 — All portfolio files"

# Push to GitHub (replace with your username)
git remote add origin https://github.com/YOUR_USERNAME/mythicprism.portfolio.git
git push -u origin main
```

## ✏️ Adding More Gallery Items

Edit `index.html` and duplicate this block:
```html
<div class="gallery-item">
    <img src="images/image-XX.jpg" alt="Portfolio Image">
    <h3>Your Project Title</h3>
</div>
```

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📋 Checklist Before Publishing

- [ ] Add all portfolio images to `images/` folder
- [ ] Update project titles in gallery items
- [ ] Update "About Me" section with your bio
- [ ] Update email in contact section
- [ ] Update social media links in footer
- [ ] Test on mobile devices
- [ ] Deploy to GitHub Pages

## 🎨 Color Customization Guide

Popular color combinations:

**Modern Purple**
```css
--primary-color: #6B46C1;
--secondary-color: #EC4899;
```

**Tech Blue**
```css
--primary-color: #0EA5E9;
--secondary-color: #06B6D4;
```

**Creative Orange**
```css
--primary-color: #F97316;
--secondary-color: #FB923C;
```

## 📞 Support

For issues or questions:
- Check the HTML structure in `index.html`
- Review CSS in `styles.css`
- Check browser console for JavaScript errors

## 📝 Version History

**v1.0** - Initial release
- Responsive design
- 10-20 image gallery capacity
- Smooth animations
- Mobile optimized

---

Made with ❤️ by **Mythic Prism**
