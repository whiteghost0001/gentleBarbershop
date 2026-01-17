# The Gentleman's Cut - Barbershop Website

A professional, responsive one-page website for a barbershop built with HTML, CSS, and JavaScript.

## 📁 Files

- `index.html` - Main website file with all content and JavaScript
- `style.css` - All styling and responsive design
- `README.md` - This file

## 🚀 Getting Started

### View the Website
Simply open `index.html` in any web browser:
```bash
# On Linux
xdg-open index.html

# On macOS
open index.html

# On Windows
start index.html
```

## 📱 Features

- Fully responsive (mobile-first design)
- Clean, modern professional look
- Hero section with WhatsApp booking
- Services section with pricing
- Dynamic Google Drive gallery
- Contact section with location and hours
- Floating WhatsApp button
- Smooth scrolling navigation
- Hover effects and animations

## ⚙️ Customization

### 1. Update WhatsApp Number
In `index.html`, find and replace all instances of:
- `2349056111688` with your WhatsApp number (without leading +)

### 2. Update Business Address
In `index.html`, find the Contact section and update:
```html
<p>Karji</p>
<p>Kaduna</p>
```

### 3. Update Prices
In `index.html`, find the Services section and update prices:
```html
<p class="service-price">₦3,500</p>
```

### 4. Google Drive Gallery Setup

#### Option A: Automatic Loading (Requires API Key)
1. Get a Google Drive API key from [Google Cloud Console](https://console.cloud.google.com/)
2. Replace `YOUR_API_KEY` in the JavaScript code
3. The gallery will auto-load all images from your folder

#### Option B: Manual Configuration (Recommended)
1. Go to your Google Drive folder:
   https://drive.google.com/drive/folders/1Ff7RYve9NTBn5SuZCHUah4lRRVLAO_vi
2. Upload your images
3. Make images public (Right-click > Share > Anyone with link)
4. Get file ID from image URL: `drive.google.com/file/d/[FILE_ID]/view`
5. Add file IDs to the `googleDriveImageIds` array in the JavaScript:

```javascript
const googleDriveImageIds = [
    'YOUR_IMAGE_FILE_ID_1',
    'YOUR_IMAGE_FILE_ID_2',
    'YOUR_IMAGE_FILE_ID_3',
    'YOUR_IMAGE_FILE_ID_4',
];
```

### 5. Update Business Name
In `index.html`, find and replace:
- Logo: `<a href="#" class="logo">The Gentleman's Cut</a>`
- Hero title: `<h1 class="hero-title">The Gentleman's Cut</h1>`
- Footer: `<p>&copy; 2024 The Gentleman's Cut...</p>`

### 6. Update Working Hours
In `index.html`, find the Contact section and update:
```html
<p>Mon - Fri: 9:00 AM - 8:00 PM</p>
<p>Saturday: 10:00 AM - 6:00 PM</p>
<p>Sunday: Closed</p>
```

### 7. Update Service Descriptions
In `index.html`, find the Services section and modify the descriptions:
```html
<p class="service-description">Your description here...</p>
```

## 🎨 Colors

The website uses a neutral color palette. To change colors, edit `style.css`:
```css
:root {
    --color-black: #1a1a1a;
    --color-dark-gray: #2d2d2d;
    --color-medium-gray: #666666;
    --color-light-gray: #f5f5f5;
    --color-white: #ffffff;
    --color-accent: #c9a962; /* Gold accent */
}
```

## 📱 Responsive Breakpoints

- **Small screens (phones):** max-width: 576px
- **Medium screens (tablets):** max-width: 768px
- **Large screens (desktops):** min-width: 992px

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📄 License

This website is created for The Gentleman's Cut barbershop.

## 📞 Contact

For questions or support, contact the developer.

---

**Note:** No backend required. This is a static website that can be hosted on any web hosting service, GitHub Pages, or Netlify.

