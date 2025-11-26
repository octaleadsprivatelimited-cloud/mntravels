# CorporateRide - Corporate Transportation Website

A modern, stunning travel website for providing cab services to MNC companies for employee pick and drop. Inspired by Uber's clean and professional design.

## Features

- **Modern Hero Section** - Eye-catching gradient background with compelling call-to-action
- **Services Section** - Detailed showcase of employee pickup, drop, round trip, and custom route services
- **Client Portfolio** - Display area for MNC company logos (currently using placeholders - replace with actual logos)
- **About Section** - Highlights key features and benefits
- **Contact Form** - Professional inquiry form for corporate clients
- **Responsive Design** - Fully responsive across all devices (mobile, tablet, desktop)
- **Smooth Animations** - Modern scroll animations and transitions
- **Uber-Inspired UI** - Clean, minimalist design with professional aesthetics

## Project Structure

```
tours and travels website/
├── index.html      # Main HTML file
├── styles.css      # All styling and responsive design
├── script.js       # Interactive features and animations
└── README.md       # This file
```

## Getting Started

1. Open `index.html` in your web browser
2. The website is fully functional and ready to use
3. No build process or dependencies required

## Customization

### Adding Client Logos

Replace the placeholder logos in the portfolio section (around line 200 in `index.html`):

```html
<div class="portfolio-item">
    <img src="path/to/company-logo.png" alt="Company Name">
</div>
```

### Updating Colors

Modify the CSS variables in `styles.css` (lines 7-18) to match your brand:

```css
:root {
    --primary-color: #000000;
    --accent-color: #0066ff;
    /* ... other colors */
}
```

### Contact Form

The contact form currently logs data to the console. To make it functional:
1. Add a backend endpoint
2. Update the form submission handler in `script.js` (around line 100)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Design Highlights

- **Gradient Hero Background** - Modern purple gradient with grid pattern overlay
- **Card-based Layout** - Clean service cards with hover effects
- **Smooth Scrolling** - Native smooth scroll with custom animations
- **Mobile-First** - Responsive navigation with hamburger menu
- **Professional Typography** - Inter font family for modern look

## Future Enhancements

- Add real client company logos
- Integrate booking system
- Add live tracking features
- Implement admin dashboard
- Add testimonials section
- Include pricing calculator

---

Built with ❤️ for corporate transportation solutions

