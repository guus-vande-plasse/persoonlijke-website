# Personal Website - Guus van de Plasse

A modern, responsive personal portfolio website built with HTML, CSS, and JavaScript featuring a dark orange color scheme.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Dark Orange Theme**: Modern dark background with vibrant orange accents
- **Smooth Scrolling**: Elegant navigation with smooth scroll animations
- **Accessibility**: Semantic HTML and proper ARIA labels
- **Fast Loading**: No frameworks or dependencies, pure vanilla JavaScript
- **Easy to Customize**: CSS variables make it simple to adjust colors and styles

## Project Structure

```
personal-website/
├── index.html          # Main HTML file
├── styles.css          # Styling with dark orange theme
├── script.js           # Interactive elements and smooth scrolling
├── images/             # Profile photo and other images
│   └── README.txt     # Instructions for adding images
└── README.md          # This file
```

## Getting Started

### Local Development

1. **Open the website locally**:
   - Simply double-click `index.html` to open it in your default browser
   - Or right-click and choose "Open with" to select a specific browser

2. **View in VSCode Live Server** (optional):
   - Install the "Live Server" extension in VSCode
   - Right-click on `index.html` and select "Open with Live Server"
   - Your site will open with auto-reload on changes

### Customization

#### 1. Update Your Information

Edit `index.html` to add your personal information:
- Replace placeholder bio text with your actual biography
- Update skills list with your real skills and expertise
- Add your social media links (LinkedIn, GitHub, email, etc.)
- Modify the hero subtitle to match your tagline

#### 2. Add Your Profile Photo

- Add your photo to the `images/` folder as `profile.jpg`
- Or update the image reference in `index.html` if using a different filename
- See `images/README.txt` for more details

#### 3. Customize Colors (Optional)

The color scheme can be easily customized by editing CSS variables in `styles.css`:

```css
:root {
    --primary-color: #FF6B35;      /* Main orange color */
    --primary-dark: #E85A28;       /* Darker orange for hovers */
    --bg-dark: #1a1a1a;            /* Dark background */
    --bg-darker: #0f0f0f;          /* Darker background */
    --bg-light: #2a2a2a;           /* Lighter dark background */
    --text-light: #f0f0f0;         /* Light text */
    --text-gray: #b0b0b0;          /* Gray text */
}
```

#### 4. Add More Sections (Optional)

To add additional sections like Projects or Contact Form:
1. Add the HTML structure in `index.html`
2. Style it in `styles.css` following the existing patterns
3. Add a navigation link in the navbar

## Deployment

### Option 1: GitHub Pages (Recommended)

1. **Create a GitHub repository**:
   ```bash
   cd personal-website
   git init
   git add .
   git commit -m "Initial commit: Personal website"
   ```

2. **Push to GitHub**:
   ```bash
   git remote add origin https://github.com/yourusername/personal-website.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to your repository settings
   - Navigate to "Pages" section
   - Select "main" branch as source
   - Your site will be live at: `https://yourusername.github.io/personal-website/`

### Option 2: Netlify

1. **Sign up** at [netlify.com](https://www.netlify.com/)
2. **Drag and drop** your `personal-website` folder to Netlify
3. Your site is live instantly with a random URL
4. Optional: Configure a custom domain in Netlify settings

### Option 3: Vercel

1. **Sign up** at [vercel.com](https://vercel.com/)
2. **Import your GitHub repository** (or drag and drop the folder)
3. Vercel automatically detects it's a static site
4. Your site is deployed instantly

### Custom Domain (Optional)

All hosting platforms above support custom domains:
- Purchase a domain from providers like Namecheap, Google Domains, or GoDaddy
- Follow your hosting platform's instructions to connect your domain
- Usually involves updating DNS records (CNAME or A records)

## Browser Compatibility

This website is compatible with all modern browsers:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- **No Build Tools Required**: Works directly in browser
- **Lightweight**: Minimal CSS and JavaScript
- **Fast Loading**: No external dependencies
- **Optimized**: Compressed and efficient code

## SEO Best Practices

The website includes:
- Semantic HTML5 elements
- Meta descriptions and proper titles
- Proper heading hierarchy (H1, H2, H3)
- Alt text for images (add your own for profile photo)

To further improve SEO:
- Add more descriptive meta tags
- Create a sitemap.xml
- Add Open Graph tags for social sharing
- Submit your site to Google Search Console

## Testing Checklist

Before deploying, test the following:

- [ ] Website opens correctly in multiple browsers
- [ ] All navigation links work and scroll smoothly
- [ ] Responsive design works on mobile/tablet (use browser dev tools)
- [ ] Profile image displays correctly
- [ ] Social media links work and open in new tabs
- [ ] No console errors in browser developer tools
- [ ] Text is readable with good contrast
- [ ] All placeholder content is replaced with your real information

## Support and Issues

If you encounter any issues or have questions:
- Check browser console for JavaScript errors
- Validate HTML at [validator.w3.org](https://validator.w3.org/)
- Ensure all file paths are correct (case-sensitive on some systems)

## Future Enhancements

Consider adding:
- Contact form with backend (using services like Formspree or Netlify Forms)
- Projects/Portfolio section with your work
- Blog section for writing articles
- Dark/Light mode toggle
- Animations and transitions
- Google Analytics for tracking visitors

## License

This project is free to use and modify for your personal website.

---

**Built with ❤️ using HTML, CSS, and JavaScript**
