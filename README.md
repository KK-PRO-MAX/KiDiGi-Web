# K-Space Official Website

Modern enterprise website built with Vue 3 + Vite

## Tech Stack

- **Vue 3** - Progressive JavaScript Framework
- **Vue Router** - Official Router Manager
- **Pinia** - State Management
- **Vite** - Next Generation Build Tool

## Features

- ✨ Modern UI Design
- 🎨 Smooth Animations
- 📱 Fully Responsive Layout
- 🚀 Fast Page Loading
- 🎯 SEO Friendly
- ♿ Accessibility Support

## Quick Start

### Install Dependencies

```bash
npm install
```

### Development Mode

```bash
npm run dev
```

Visit http://localhost:3000

### Production Build

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
├── src/
│   ├── components/     # Reusable Components
│   │   ├── Header.vue
│   │   ├── Footer.vue
│   │   ├── Carousel.vue
│   │   ├── ProductCard.vue
│   │   ├── Stats.vue
│   │   ├── Testimonials.vue
│   │   ├── NewsSection.vue
│   │   └── ...
│   ├── views/          # Page Components
│   │   ├── Home.vue
│   │   ├── Products.vue
│   │   ├── ProductDetail.vue
│   │   ├── About.vue
│   │   └── Contact.vue
│   ├── router/         # Router Configuration
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── public/
│   └── images/         # Image Assets
├── index.html
├── vite.config.js
└── package.json
```

## Pages Overview

- **Home** - Showcase company advantages and featured products
- **Products** - Complete product catalog with filtering
- **Product Detail** - Detailed product information and specifications
- **About** - Company introduction and values
- **Contact** - Contact information and inquiry form

## Customization

### Modify Theme Colors

Edit CSS variables in `src/style.css`:

```css
:root {
  --primary-color: #0066cc;
  --secondary-color: #00a8e8;
}
```

### Add New Pages

1. Create new Vue component in `src/views/`
2. Add route configuration in `src/router/index.js`
3. Add navigation link in menu

### Add Product Images

Place your product images in `public/images/` directory and update the image paths in components.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Design Inspiration

This website design is inspired by modern electronic product company websites, featuring:
- Clean and professional layout
- Smooth animations and transitions
- Comprehensive product showcase
- Mobile-first responsive design

## License

Copyright © 2024 K-Space
