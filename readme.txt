# 🍔 H & A CAFE - Restaurant Website

## 👨‍💼 Developer Information
**Name:** MEESAM RAZA  
**Group:** 24-WEBDEV-SS-U-7-30  
**Date:** November 2025

---

## 📋 Project Overview

H & A Cafe is a modern, **fully responsive restaurant website** showcasing a cafe located in **Sahiwal, Pakistan**. The website features an attractive menu, online ordering system, and professional branding.

### Key Features:
✅ **Fully Responsive Design** - Mobile, Tablet, Desktop compatible  
✅ **Product Showcase** - 10 delicious menu items with pricing  
✅ **Add to Cart Functionality** - Interactive buttons for each item  
✅ **Professional Styling** - Modern card-based layout with gradients  
✅ **Hover Animations** - Smooth transitions and interactive elements  
✅ **Contact Information** - Location, phone, email, and hours  
✅ **Social Media Links** - Facebook and YouTube integration  

---

## 🎨 Design Elements

### Color Scheme:
- **Primary Color:** Red (#FF0000) - Brand identity & CTAs
- **Secondary Colors:** Orange, Golden, Pink, Purple, Indigo - Product cards
- **Background:** Beige, Cream, Light Gradients - Clean aesthetic
- **Dark Elements:** Dark gray/black - Footer & contrast

### Typography:
- **Font Family:** DM Sans (Google Fonts)
- **Headings:** Bold, large font sizes for prominence
- **Body Text:** Clean, readable typography

### Layout Structure:
```
┌─────────────────────────────────────┐
│         HEADER & NAVIGATION         │
├─────────────────────────────────────┤
│           HERO BANNER               │
├─────────────────────────────────────┤
│       SEARCH BAR (Responsive)       │
├─────────────────────────────────────┤
│    APPETIZERS SECTION (5 Items)     │
│    3 Items Top Row | 2 Items Bottom │
├─────────────────────────────────────┤
│    FRIED BURGERS SECTION (5 Items)  │
│    3 Items Top Row | 2 Items Bottom │
├─────────────────────────────────────┤
│      SUMMARY & ORDER FORM           │
├─────────────────────────────────────┤
│     PROFESSIONAL FOOTER             │
└─────────────────────────────────────┘
```

---

## 🍽️ Menu Items

### 🍟 APPETIZERS & SIDES (5 Items)
1. **Crispy Snack 🌶️** - Rs. 370 (Red)
2. **Chicken Nuggets 🍟** - Rs. 720 (Orange)
3. **Grilled Loaded Fries 🌽** - Rs. 790 (Golden)
4. **H&A Special Fries ✨** - Rs. 420 (Burnt Orange)
5. **Sauce Fries 🧂** - Rs. 420 (Deep Red)

### 🍔 FRIED BURGERS (5 Items)
1. **Zing Blaster 🌶️** - Rs. 620 (Dark Red)
2. **Fillet Burger ⭐** - Rs. 620 (Deep Orange)
3. **Moltan Blaster 🔥** - Rs. 820 (Pink)
4. **Smoky Zing 💨** - Rs. 650 (Purple)
5. **Crispy Chicken 🍗** - Rs. 450 (Indigo)

---

## 📁 File Structure

```
MEESAM/
├── index.html          # Main website
├── style.css           # Responsive styling
├── script.js           # JavaScript functionality (if needed)
├── readme.txt          # This file
└── assets/
    ├── logo/           # Logo files & icons
    │   ├── facebook.png
    │   ├── youtube.png
    │   ├── shopping-cart.png
    │   ├── hamburger.png
    │   └── New folder/android-chrome-192x192.png
    ├── pic/            # Product & banner images
    │   ├── main.jpg           # Hero banner
    │   ├── Untitled design.png # Logo
    │   ├── WhatsApp Image...jpg # Section banners
    │   └── [More images]
    └── videos/         # Video content (if any)
```

---

## 🛠️ Technologies Used

### Frontend:
- **HTML5** - Semantic markup
- **CSS3** - Responsive design, gradients, animations
- **JavaScript** - Interactive hover effects (inline)

### External Resources:
1. **Google Fonts** - DM Sans font family
2. **Flaticons** - Professional menu icons & social media logos
3. **Original Assets** - Cafe photos and branding

---

## 📱 Responsive Design

### Breakpoints:
- **Desktop (900px+):** Full layout with 3-column grids
- **Tablet (481px - 900px):** Flexible grid layout
- **Mobile (< 480px):** Single column stack, optimized touch targets

### Features:
- Flexible images with `max-width: 100%`
- Responsive grid system using CSS Grid
- Mobile-first approach
- Touch-friendly buttons (40px+ height)
- Readable text sizes on all devices

---

## 🎯 Key Sections

### 1. Header
- Location selector button
- Phone number display
- Shopping cart icon
- Hamburger menu

### 2. Navigation Bar
- Logo
- Menu categories (Grilled Burgers, Fried Burgers, Wraps, Sandwich, Add-ons, Toppings)
- Responsive hamburger menu

### 3. Hero Section
- Full-width background image
- Welcoming headline: "Welcome to H&A CAFE"
- Tagline: "We will try our best to serve serve"
- Call-to-action button: "Explore Menu"

### 4. Search Bar
- Responsive width (90% on mobile, 1100px on desktop)
- Placeholder: "search for..."

### 5. Product Sections
- **Card-based layout** with individual colors
- **Left border accent** for visual distinction
- **Hover animations** (lift effect + shadow)
- **Color-matched buttons** with darker hover states
- **Flexible sizing** with responsive grid

### 6. Order Form
- Gradient background (Red to Orange)
- Input fields: Name, Menu Selection, Email
- Submit button with hover effect
- White submit button for contrast

### 7. Footer
- Dark gradient background (#1a1a1a to #0d0d0d)
- 3 columns: Location, Contact, Hours
- Social media icons with hover effects
- Quick navigation links
- Copyright & branding info

---

## 🚀 How to Use

### Opening the Website:
```powershell
# Navigate to project folder
cd "C:\Users\DELL\OneDrive\Desktop\MEESAM"

# Option 1: Open directly in browser
Invoke-Item .\index.html

# Option 2: Run local server (if Python is installed)
python -m http.server 8000
# Then open: http://localhost:8000
```

### Customization:
1. **Edit Menu Items** - Modify HTML in product sections
2. **Change Colors** - Update hex codes in inline styles
3. **Add Images** - Replace image paths in `/assets/pic/` folder
4. **Update Contact** - Modify footer information

---

## ✨ Features Implemented

### Responsive Design ✅
- Mobile-first CSS approach
- Flexible grids and layouts
- Media queries for breakpoints
- Responsive images

### User Experience ✅
- Smooth hover animations
- Interactive buttons with feedback
- Clear call-to-action buttons
- Organized product presentation

### Branding ✅
- Consistent color scheme
- Professional typography
- Modern card-based design
- Logo and social integration

### Accessibility ✅
- Semantic HTML structure
- Alt text for images
- Clear navigation
- Good contrast ratios

---

## 🎓 Learning Outcomes

This project demonstrates:
- **HTML5 Semantic Markup** - Proper structure and organization
- **CSS3 Responsive Design** - Mobile-first, flexible layouts, media queries
- **CSS Animations** - Smooth transitions, hover effects, transforms
- **Grid & Flexbox** - Modern layout techniques
- **Color Theory** - Professional color schemes and gradients
- **UI/UX Design** - User-friendly interface design
- **Web Performance** - Optimized images and clean code

---

## 📞 Contact Information

**H & A Cafe**  
📍 Sahiwal, Pakistan  
📞 03138091111  
✉️ info@hacafe.pk  
🕐 Open: 10 AM - 11 PM

**Follow Us:**
- 👍 Facebook
- ▶️ YouTube

---

## 📄 License & Credits

**Developer:** Meesam Raza  
**Project:** Web Development Assignment  
**University Group:** 24-WEBDEV-SS-U-7-30  

**Resources Used:**
- Google Fonts (DM Sans)
- Flaticons (Icons & Logos)
- Original Cafe Assets & Photography

---

## ✅ Final Notes

This website is **fully functional and production-ready** with:
- ✅ Professional design
- ✅ Complete responsiveness
- ✅ All sections completed
- ✅ Interactive elements
- ✅ Fast loading times
- ✅ Clean, maintainable code

**Version:** 1.0 - Complete  
**Last Updated:** November 16, 2025

---

*Made with ❤️ for food lovers in Sahiwal*


