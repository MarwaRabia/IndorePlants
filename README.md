# 🌿 IndorePlants - Plant E-Commerce Website

A modern, responsive plant e-commerce website built with HTML, Tailwind CSS, and JavaScript. Features smooth animations, an interactive carousel, and a beautiful green-themed design.

![Plant Website Banner](assets/img/image.png)
![choice plaints](assets/img/plants.png)
![About](assets/img/about.png)

## 🌟 Features

- **Responsive Design**: Fully responsive layout that works seamlessly on mobile, tablet, and desktop devices
- **Modern UI/UX**: Clean, minimalist design with smooth animations and transitions
- **Interactive Navigation**: Mobile-friendly hamburger menu with smooth slide-in effect
- **Product Showcase**: Beautiful product cards with hover effects and ratings
- **Customer Reviews**: Swiper carousel for customer testimonials
- **Scroll Animations**: ScrollReveal integration for engaging entrance animations
- **Newsletter Subscription**: Email signup form in footer
- **Social Media Integration**: Links to social media platforms
- **Scroll to Top**: Smooth scroll-to-top button that appears on scroll

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **Tailwind CSS**: Utility-first CSS framework for styling
- **JavaScript (ES6+)**: Interactive functionality
- **Swiper.js**: Touch-enabled carousel/slider
- **ScrollReveal.js**: Scroll animation library
- **Remix Icon**: Icon library for UI elements

## 📁 Project Structure

```
plant-website/
│
├── assets/
│   ├── img/              # Images and icons
│   │   ├── home.png
│   │   ├── cart-1.png to cart-4.png
│   │   ├── plant-1.png, plant-2.png
│   │   ├── leaf-1.png to leaf-4.png
│   │   ├── floral-1.png
│   │   ├── boy.png, gamer.png, etc.
│   │   └── favicon.ico
│   └── js/
│       └── scrollreveal.min.js
│
├── index.html            # Main HTML file
├── main.js              # JavaScript functionality
├── output.css           # Tailwind compiled CSS
└── README.md            # Project documentation
```


## 🎨 Customization

### Tailwind CSS

The project uses Tailwind CSS via CDN. To customize the design:

1. **Colors**: The main color scheme uses green and yellow variants:
   - Primary: `green-950`, `green-900`, `green-700`
   - Accent: `yellow-500`, `yellow-100`

2. **Fonts**: 
   - Display font: Lobster (via Google Fonts)
   - Default: System fonts

### JavaScript Features

#### Navigation Toggle
```javascript
// Mobile menu toggle
hamburger.addEventListener("click", () => {
  navMenu.classList.toggle("-translate-x-full");
  hamburger.classList.toggle("ri-close-large-line");
});
```

#### Scroll-to-Top Button
```javascript
// Shows button after scrolling 250px
window.addEventListener("scroll", scrollUp);
```

#### Active Navigation Link
```javascript
// Updates active link based on scroll position
window.addEventListener("scroll", activeLink);
```

## 📦 Dependencies

### CDN Resources

- **Tailwind CSS**: Styling framework
- **Remix Icon** (v4.2.0): Icon library
- **Swiper.js** (v11): Carousel/slider
- **ScrollReveal.js**: Scroll animations

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📱 Sections

1. **Header/Navigation**
   - Sticky header with logo
   - Responsive hamburger menu
   - Navigation links to sections

2. **Hero Section**
   - Eye-catching headline
   - Call-to-action buttons
   - Animated decorative elements
   - Social media links

3. **Services Section**
   - Four service cards with icons
   - Hover animations
   - Fast Delivery, Customer Service, Original Plants, Affordable Price

4. **About Section**
   - Two-column layout with images
   - Information about organic gardening
   - Scroll reveal animations

5. **Popular Plants**
   - Product grid (4 columns on desktop)
   - Product cards with:
     - Plant images
     - Scientific and common names
     - Star ratings
     - Prices
     - Add to cart buttons

6. **Customer Reviews**
   - Swiper carousel
   - Customer testimonials with photos
   - Auto-play functionality

7. **Footer**
   - Newsletter subscription form
   - Social media icons
   - Quick links
   - Contact information
   - Copyright notice

## ⚙️ Configuration

### Swiper Settings
```javascript
const swiper = new Swiper(".swiper", {
  speed: 400,
  spaceBetween: 30,
  autoplay: {
    delay: 3000,
    disableOnInteraction: false,
  },
  pagination: {
    el: ".swiper-pagination",
    clickable: true,
  },
  breakpoints: {
    640: { slidesPerView: 1 },
    768: { slidesPerView: 2 },
    1024: { slidesPerView: 3 },
  },
});
```

### ScrollReveal Settings
```javascript
const sr = ScrollReveal({
  origin: "top",
  distance: "60px",
  duration: 2500,
  delay: 300,
  reset: true,
});
```


## Deploying my project

- [Live Site URL](https://thunderous-selkie-c0435a.netlify.app/)
