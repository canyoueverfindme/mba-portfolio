# 🚀 Deployment Guide - MBA Portfolio

This guide provides step-by-step instructions to deploy your MBA portfolio website to GitHub Pages.

## ✅ Pre-Deployment Checklist

- [ ] Quarto is installed and working (`quarto --version`)
- [ ] All files are created and the site renders locally (`quarto render`)
- [ ] GitHub account is set up
- [ ] Git is installed and configured

## 📋 Step-by-Step Deployment

### 1. Create GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Repository name: `mba-portfolio`
5. Make it **Public** (required for free GitHub Pages)
6. Don't initialize with README (we already have one)
7. Click "Create repository"

### 2. Initialize Git and Push to GitHub

```bash
# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial portfolio setup"

# Add GitHub as remote origin (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/mba-portfolio.git

# Push to GitHub
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings" tab
3. Scroll down to "Pages" section (in left sidebar)
4. Under "Source", select "Deploy from a branch"
5. Branch: `main`
6. Folder: `/ (root)`
7. Click "Save"

### 4. Configure GitHub Actions (Automatic Deployment)

The repository includes a GitHub Actions workflow that will automatically build and deploy your site when you push changes.

1. Go to your repository on GitHub
2. Click "Actions" tab
3. You should see the workflow running automatically
4. Wait for it to complete (green checkmark)

### 5. Access Your Live Site

Your portfolio will be available at:
```
https://YOUR_USERNAME.github.io/mba-portfolio/
```

## 🔧 Customization Before Deployment

### Update Personal Information

1. **Contact Details**: Edit `contact.qmd` and `footer.html`
2. **LinkedIn URL**: Update the placeholder in `contact.qmd`
3. **GitHub URL**: Update `header.html` with your actual GitHub username
4. **Resume PDF**: Add your actual resume as `assets/resume-sachin-pal.pdf`

### Add Professional Assets

1. **Profile Photo**: Add as `assets/profile-photo.jpg` (400x400px recommended)
2. **Favicon**: Create and add favicon files to `assets/` directory
3. **Project Screenshots**: Add to `assets/project-screenshots/`
4. **Certificates**: Add to `assets/certificates/`

### Customize Styling

1. **Colors**: Edit CSS variables in `styles.css`
2. **Fonts**: Modify typography settings
3. **Layout**: Adjust spacing and layout as needed

## 🌐 Domain Customization (Optional)

### Custom Domain Setup

1. Purchase a domain (e.g., `sachinpal.com`)
2. In GitHub repository Settings > Pages:
   - Add custom domain
   - Enable HTTPS
3. Configure DNS with your domain provider:
   - Add CNAME record pointing to `YOUR_USERNAME.github.io`

### SEO Optimization

1. **Google Analytics**: Add tracking code to `header.html`
2. **Search Console**: Submit sitemap to Google Search Console
3. **Meta Tags**: Update Open Graph tags in `header.html`

## 📱 Testing Your Deployment

### Local Testing

```bash
# Build the site
quarto render

# Preview locally
quarto preview
```

### Live Site Testing

1. **Navigation**: Test all internal links
2. **Contact Form**: Verify form functionality
3. **Mobile Responsiveness**: Test on different devices
4. **Loading Speed**: Check performance with Google PageSpeed Insights
5. **Cross-browser**: Test in Chrome, Firefox, Safari, Edge

## 🔄 Updating Your Portfolio

### Regular Updates

```bash
# Make changes to your .qmd files
# Then commit and push

git add .
git commit -m "Update portfolio content"
git push origin main
```

### Adding New Pages

1. Create new `.qmd` file
2. Add to `_quarto.yml` chapters list
3. Commit and push changes

## 🛠️ Troubleshooting

### Common Issues

**Site not building:**
- Check GitHub Actions logs
- Verify Quarto syntax in `.qmd` files
- Ensure all dependencies are properly configured

**Styling issues:**
- Check browser console for CSS errors
- Verify `styles.css` is properly linked
- Test with different browsers

**Contact form not working:**
- Set up Formspree account
- Update form action URL in `contact.qmd`
- Test form submission

### Getting Help

- **Quarto Documentation**: [quarto.org/docs](https://quarto.org/docs/)
- **GitHub Pages Help**: [docs.github.com/pages](https://docs.github.com/pages)
- **Email Support**: thesachinpal039@gmail.com

## 📊 Analytics and Monitoring

### Google Analytics Setup

1. Create Google Analytics account
2. Add tracking code to `header.html`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Performance Monitoring

- **Google PageSpeed Insights**: Monitor Core Web Vitals
- **Google Search Console**: Track search performance
- **GitHub Pages Analytics**: View site traffic

## 🎉 Success!

Once deployed, your portfolio will be:
- ✅ Professional and modern
- ✅ Mobile-responsive
- ✅ SEO-optimized
- ✅ Accessible
- ✅ Easy to update and maintain

**Your portfolio URL**: `https://YOUR_USERNAME.github.io/mba-portfolio/`

---

*Need help? Contact: thesachinpal039@gmail.com*
