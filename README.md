# temur-dev.github.io
# 💼 Personal Portfolio Website

A modern, responsive portfolio website built with pure HTML, CSS, and JavaScript. Features a beautiful dark theme with light mode toggle, smooth animations, and mobile-friendly design.

## ✨ Features

- **Modern Dark Theme** with light mode toggle
- **Fully Responsive** design that works on all devices
- **Smooth Animations** and transitions
- **Interactive Navigation** with active link highlighting
- **Project Showcase** with hover effects
- **Experience Timeline** with detailed work history
- **Contact Form** with mailto functionality
- **SEO Optimized** with proper meta tags
- **Fast Loading** with optimized performance
- **Accessible** following web accessibility standards

## 🚀 Quick Start

### Option 1: GitHub Pages (Recommended)

1. **Fork this repository** or **create a new repository**
2. **Upload all files** to your repository:
   - `index.html`
   - `style.css`
   - `script.js`
   - `README.md`

3. **Enable GitHub Pages**:
   - Go to your repository **Settings**
   - Scroll down to **Pages** section
   - Under **Source**, select **main** branch
   - Click **Save**
   - Your site will be published at `https://yourusername.github.io/repository-name/`

### Option 2: Local Development

1. **Clone or download** this repository
2. **Open `index.html`** in your web browser
3. That's it! No build process required.

## 🎨 Customization Guide

### 1. Personal Information

Edit the following in `index.html`:

**Hero Section** (lines 50-65):
```html
<h1 class="hero-title">
    Hi, I'm <span class="gradient-text">Your Name</span>
</h1>
<p class="hero-subtitle">Your Role</p>
<p class="hero-description">
    Your description here...
</p>
```

**About Section** (lines 75-95):
- Update your bio
- Change skills in the skills grid
- Replace the SVG placeholder with your photo

**Projects Section** (lines 100-300):
- Update project titles, descriptions
- Change GitHub and demo links
- Modify tech stack tags

**Experience Section** (lines 310-380):
- Update company names, roles, dates
- Modify task descriptions

**Contact Section** (lines 390-420):
- Change email address
- Update social media links

### 2. Colors & Theme

Edit CSS variables in `style.css` (lines 10-30):

```css
:root {
    --bg-primary: #0d1117;        /* Main background */
    --bg-secondary: #161b22;      /* Card background */
    --text-primary: #e6edf3;      /* Main text */
    --accent-primary: #58a6ff;    /* Primary accent */
    --accent-secondary: #3fb950;  /* Secondary accent */
}
```

### 3. Fonts

Current fonts used:
- **Inter** - Main font
- **Fira Code** - Monospace font for code

To change fonts, edit the Google Fonts link in `index.html` (line 15):
```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@300;400;700&display=swap" rel="stylesheet">
```

Then update CSS (line 25):
```css
--font-primary: 'YourFont', sans-serif;
```

### 4. Adding Your Photo

Replace the SVG placeholder in the About section with:

```html
<div class="about-image">
    <img src="path/to/your-photo.jpg" alt="Your Name" class="profile-photo">
</div>
```

Add this CSS:
```css
.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 12px;
}
```

### 5. Contact Form

The contact form uses `mailto:` protocol. Update your email in:

**HTML** (`index.html` line 410):
```html
<a href="mailto:your.email@example.com">your.email@example.com</a>
```

**JavaScript** (`script.js` line 120):
```javascript
const mailtoLink = `mailto:your.email@example.com?subject=${subject}&body=${body}`;
```

### 6. Social Links

Update social media URLs in `index.html` (lines 415-440):
- GitHub: `https://github.com/yourusername`
- LinkedIn: `https://linkedin.com/in/yourusername`
- Twitter: `https://twitter.com/yourusername`

## 📁 Project Structure

```
portfolio/
│
├── index.html          # Main HTML file
├── style.css           # All styles and responsive design
├── script.js           # Interactive functionality
├── README.md           # Documentation
│
└── assets/            # (Create these folders as needed)
    ├── images/        # Your images
    └── fonts/         # Custom fonts (if any)
```

## 🎯 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)

## 📱 Responsive Breakpoints

- **Desktop**: 1200px+
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

## ⚡ Performance Tips

1. **Optimize Images**: Use WebP format and compress images
2. **Minify Files**: Minify CSS and JS for production
3. **Use CDN**: Consider using a CDN for external resources
4. **Lazy Loading**: Images load only when needed
5. **Caching**: GitHub Pages automatically handles caching

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with Grid & Flexbox
- **Vanilla JavaScript** - No frameworks required
- **Google Fonts** - Inter & Fira Code

## 📝 Customization Checklist

Before deploying, make sure to update:

- [ ] Your name in hero section
- [ ] Your role/title
- [ ] About section bio
- [ ] Skills list
- [ ] All project information
- [ ] Work experience
- [ ] Email address (3 places)
- [ ] Social media links
- [ ] GitHub repository link
- [ ] Profile photo
- [ ] Page title and meta description
- [ ] Favicon (optional)

## 🤝 Contributing

Found a bug or have a suggestion? Feel free to:
1. Fork the project
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 💬 Support

If you have any questions or need help with customization:
- Open an issue on GitHub
- Contact: your.email@example.com

## 🌟 Show Your Support

If you found this helpful, please give it a ⭐️!

---

**Made with ❤️ by Temur**

Last Updated: November 2025