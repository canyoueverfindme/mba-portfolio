# Sachin Kumar Pal - MBA Portfolio

A professional portfolio website built with Quarto showcasing MBA coursework, professional experience, and career goals in Executive Administration and Project Management.

## 🚀 Features

- **Multi-page Structure**: 7 comprehensive pages covering all aspects of professional background
- **Professional Design**: Clean, modern interface with responsive design
- **SEO Optimized**: Meta tags, structured data, and social media integration
- **Accessibility**: WCAG compliant with proper heading structure and alt text
- **Contact Form**: Interactive contact form with validation
- **GitHub Pages Ready**: Configured for easy deployment

## 📋 Pages

1. **Home/About** (`index.qmd`) - Professional introduction and career overview
2. **Resume/CV** (`resume.qmd`) - Detailed work experience and qualifications
3. **Projects/Case Studies** (`projects.qmd`) - MBA projects and professional case studies
4. **Skills & Certifications** (`skills.qmd`) - Technical and professional competencies
5. **Contact** (`contact.qmd`) - Contact information and form
6. **Reflection** (`reflection.qmd`) - Development process insights
7. **Appendix** (`appendix.qmd`) - Original drafts and revision documentation

## 🛠️ Technical Stack

- **Quarto**: Modern scientific and technical publishing system
- **HTML/CSS**: Custom styling with professional design
- **JavaScript**: Form validation and interactive features
- **Bootstrap**: Responsive framework for mobile compatibility
- **Font Awesome**: Professional icons and visual elements

## 📦 Installation & Setup

### Prerequisites

1. **Install Quarto**: Download from [quarto.org](https://quarto.org/docs/get-started/)
2. **Git**: For version control and deployment
3. **GitHub Account**: For hosting the portfolio

### Local Development

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/mba-portfolio.git
   cd mba-portfolio
   ```

2. **Install dependencies** (if using R):
   ```r
   install.packages("quarto")
   ```

3. **Render the site locally**:
   ```bash
   quarto render
   ```

4. **Preview the site**:
   ```bash
   quarto preview
   ```

### Customization

1. **Update personal information**:
   - Edit `_quarto.yml` for site metadata
   - Modify content in individual `.qmd` files
   - Update contact information in `contact.qmd`

2. **Add assets**:
   - Place images in `assets/` directory
   - Add resume PDF as `assets/resume-sachin-pal.pdf`
   - Include professional photo as `assets/profile-photo.jpg`

3. **Customize styling**:
   - Modify `styles.css` for design changes
   - Update color scheme in CSS variables
   - Adjust typography and layout

## 🌐 Deployment

### GitHub Pages

1. **Create GitHub repository**:
   - Name: `mba-portfolio`
   - Make it public

2. **Push code to GitHub**:
   ```bash
   git add .
   git commit -m "Initial portfolio setup"
   git push origin main
   ```

3. **Enable GitHub Pages**:
   - Go to repository Settings > Pages
   - Source: Deploy from a branch
   - Branch: `main` > `/docs` or `/` (root)
   - Save

4. **Build and deploy**:
   ```bash
   quarto render
   git add _site/
   git commit -m "Build site"
   git push origin main
   ```

### Alternative Deployment

- **Netlify**: Connect repository for automatic deployment
- **Vercel**: Deploy with custom domain support
- **AWS S3**: Static website hosting with CloudFront

## 📁 Project Structure

```
mba-portfolio/
├── _quarto.yml              # Quarto configuration
├── index.qmd                # Home page
├── resume.qmd               # Resume/CV page
├── projects.qmd             # Projects and case studies
├── skills.qmd               # Skills and certifications
├── contact.qmd              # Contact information
├── reflection.qmd           # Development reflection
├── appendix.qmd             # Process documentation
├── styles.css               # Custom CSS styling
├── header.html              # Header includes
├── footer.html              # Footer and scripts
├── assets/                  # Static assets
│   ├── README.md           # Assets documentation
│   ├── profile-photo.jpg   # Professional photo
│   ├── resume-sachin-pal.pdf # Downloadable resume
│   └── favicon.ico         # Site favicon
├── _site/                   # Generated site (after build)
└── README.md               # This file
```

## 🎨 Customization Guide

### Colors and Theme

Edit `styles.css` to customize the color scheme:

```css
:root {
  --primary-color: #2c3e50;    /* Main brand color */
  --secondary-color: #3498db;  /* Accent color */
  --accent-color: #e74c3c;     /* Highlight color */
  --text-color: #2c3e50;       /* Text color */
  --light-gray: #ecf0f1;       /* Background color */
}
```

### Content Updates

1. **Professional Information**: Update all `.qmd` files with current information
2. **Projects**: Add new case studies and projects to `projects.qmd`
3. **Skills**: Update skills and certifications in `skills.qmd`
4. **Contact**: Modify contact details in `contact.qmd` and `footer.html`

### Adding New Pages

1. Create new `.qmd` file
2. Add to `_quarto.yml` chapters list
3. Update navigation if needed
4. Add to site structure documentation

## 🔧 Maintenance

### Regular Updates

- **Content**: Update projects, skills, and experience quarterly
- **Links**: Verify all external links work properly
- **Performance**: Optimize images and check loading speed
- **Security**: Keep dependencies updated

### Analytics

- **Google Analytics**: Add tracking code to `header.html`
- **Search Console**: Submit sitemap for SEO monitoring
- **Performance**: Monitor Core Web Vitals

## 📞 Support

For questions or issues:

- **Email**: thesachinpal039@gmail.com
- **LinkedIn**: [linkedin.com/in/sachin-kumar-pal](https://linkedin.com/in/sachin-kumar-pal)
- **Documentation**: [Quarto Documentation](https://quarto.org/docs/)

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Built with ❤️ using Quarto**
