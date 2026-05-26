# Radharapu Ramcharan Yadav - Portfolio Website

## 📋 Overview

A modern, responsive, and interactive portfolio website showcasing your professional profile, skills, projects, education, and certifications. Built with HTML, CSS, and JavaScript without external dependencies.

## ✨ Features

- **Responsive Design**: Fully optimized for mobile, tablet, and desktop devices
- **Modern UI**: Clean and professional design with smooth animations
- **Navigation Bar**: Fixed navigation with smooth scrolling
- **Hero Section**: Eye-catching landing area with call-to-action buttons
- **About Section**: Personal introduction with contact information
- **Skills Section**: Organized display of technical and soft skills
- **Projects Section**: Showcase of your IoT, web development, and web application projects
- **Education Timeline**: Display of academic qualifications and certifications
- **Contact Form**: Functional contact form for inquiries
- **Social Links**: Quick access to email, phone, and social profiles
- **Scroll Animations**: Smooth animations as elements come into view
- **Mobile Menu**: Hamburger menu for mobile navigation

## 📁 Project Structure

```
portfolio/
├── index.html           # Main HTML file
├── styles.css          # Styling and responsive design
├── script.js           # JavaScript for interactivity
├── assets/
│   └── images/         # Placeholder for images
└── README.md           # This file
```

## 🚀 Getting Started

1. **Open the portfolio**: Open `index.html` in your web browser
2. **No dependencies**: The portfolio works completely offline - no external libraries needed
3. **Customize**: Edit the HTML, CSS, and JavaScript files to personalize

## 📝 Customization Guide

### 1. Personal Information
Edit `index.html` to update:
- Your name and contact details in the hero section
- Email address and phone number
- Social media links (LinkedIn, GitHub, etc.)

### 2. Profile Colors
Edit the `:root` CSS variables in `styles.css`:
```css
:root {
    --primary-color: #667eea;      /* Change primary color */
    --secondary-color: #764ba2;    /* Change secondary color */
    /* ... other variables ... */
}
```

### 3. Add Your Profile Photo
- Place your profile image in the `assets/images/` folder
- Add it to the About section in `index.html`

### 4. Update Projects
Edit the projects section in `index.html`:
```html
<div class="project-card">
    <div class="project-header">
        <i class="fas fa-satellite"></i>  <!-- Change icon -->
    </div>
    <h3>Project Name</h3>
    <p>Project description...</p>
    <div class="project-tags">
        <span class="tag">Technology</span>
    </div>
</div>
```

### 5. Customize Skills
Update the skills grid in `index.html` to match your expertise:
```html
<div class="skill-category">
    <h3><i class="fas fa-code"></i> Category Name</h3>
    <div class="skill-list">
        <span class="skill-tag">Skill Name</span>
    </div>
</div>
```

## 🎨 Design Elements

### Color Scheme
- **Primary**: `#667eea` (Purple-blue)
- **Secondary**: `#764ba2` (Dark purple)
- **Text Dark**: `#2d3748`
- **Text Light**: `#718096`

### Typography
- Font Family: Segoe UI, Tahoma, Geneva, Verdana, sans-serif
- Headings: Bold (700 weight)
- Body: Regular (400 weight)

### Icons
The portfolio uses Font Awesome icons. Icons are loaded from CDN in `index.html`.

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px
- **Small Mobile**: Below 480px

## 🔧 JavaScript Functionality

The `script.js` file includes:
- Smooth navigation scrolling
- Mobile menu toggle
- Navbar scroll effects
- Form validation and submission
- Scroll animations with Intersection Observer
- Counter animations for statistics
- Scroll-to-top button
- Responsive menu adjustments

## 📧 Contact Form

The contact form is functional for local testing. To make it work with email submissions, you need to:

1. **Server-side integration**: Set up a backend to handle form submissions
2. **Email service**: Use a service like Formspree, EmailJS, or SendGrid
3. **Update JavaScript**: Modify `script.js` to send data to your backend

Example with Formspree:
```javascript
// Replace the form submission code with:
fetch('https://formspree.io/f/YOUR_FORM_ID', {
    method: 'POST',
    body: new FormData(contactForm),
    headers: { 'Accept': 'application/json' }
}).then(response => {
    if (response.ok) {
        // Show success message
    }
});
```

## 🎯 Performance Tips

1. **Images**: Optimize and compress images before adding them
2. **Caching**: Configure browser caching headers if hosting online
3. **Minification**: Minify CSS and JavaScript for production
4. **Lazy Loading**: Images have lazy loading support

## 📊 SEO Optimization

To improve search engine visibility:

1. Update the `<title>` tag with your name and profession
2. Add meta description in `<head>`:
```html
<meta name="description" content="Your portfolio description">
```

3. Add meta keywords:
```html
<meta name="keywords" content="developer, designer, web developer">
```

## 🌐 Hosting Options

- **GitHub Pages**: Free hosting with Git
- **Netlify**: Simple drag-and-drop deployment
- **Vercel**: Fast and easy deployment
- **Shared Hosting**: Traditional web hosting services
- **AWS S3**: Cloud-based static hosting

## 📄 Browser Support

- Chrome/Edge: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- Mobile browsers: iOS Safari, Chrome Mobile

## 🐛 Troubleshooting

**Mobile menu not closing?**
- Ensure JavaScript is enabled in your browser
- Check browser console for JavaScript errors

**Icons not showing?**
- Check internet connection (Font Awesome loads from CDN)
- Clear browser cache

**Styling issues?**
- Hard refresh the page (Ctrl+Shift+R or Cmd+Shift+R)
- Check if CSS file is properly linked

## 📚 Additional Resources

- [Font Awesome Icons](https://fontawesome.com/icons)
- [CSS Gradients](https://cssgradient.io/)
- [Formspree](https://formspree.io/) - Form backend service
- [Netlify](https://www.netlify.com/) - Easy deployment

## 📝 License

Feel free to use this template for your portfolio. Customize it as needed!

## 💡 Tips

1. **Keep it Updated**: Regularly update your projects and skills
2. **Optimize Content**: Keep descriptions concise and impactful
3. **Mobile First**: Always test on mobile devices
4. **Backup**: Keep a version control (Git) backup of your portfolio
5. **Analytics**: Add Google Analytics to track visitor statistics

---

**Last Updated**: May 25, 2026

For questions or improvements, feel free to customize and deploy!
