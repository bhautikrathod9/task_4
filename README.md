# Responsive App Layout

A simple, mobile-friendly HTML/CSS application layout with header, navigation, sidebar, main content, and footer. Perfect for building web applications or admin dashboards.

## 🎯 Features

- **Responsive Design** - Adapts to desktop, tablet, and mobile screens
- **Modern Layout** - Header with nav, sidebar menu, main content area, and footer
- **Clean Styling** - Professional look with cards and proper spacing
- **No JavaScript** - Pure HTML/CSS implementation
- **Easy to Customize** - Well-organized CSS with clear sections

## 📱 Responsive Breakpoints

| Screen Size | Layout |
|-------------|---------|
| **Desktop (>768px)** | Horizontal nav, sidebar left, content right |
| **Tablet (≤768px)** | Vertical nav, sidebar and content stacked |
| **Mobile (≤480px)** | Compact header, smaller text, mobile-friendly |

## 🚀 Getting Started

### Quick Setup

1. **Create project folder**
   ```bash
   mkdir my-app-layout
   cd my-app-layout
   ```

2. **Create the files**
   - Create `index.html` and paste the HTML code
   - Create `styles.css` and paste the CSS code

3. **Open in browser**
   - Double-click `index.html` or
   - Use Live Server in VS Code for auto-refresh

### File Structure
```
my-app-layout/
├── index.html
└── styles.css
```

## 🎨 Customization

### Change Colors
In `styles.css`, update these CSS variables:

```css
/* Header & Footer Background */
background: #2c3e50;  /* Change to your brand color */

/* Sidebar Background */
background: #ecf0f1;  /* Change to your preferred shade */

/* Card Background */
background: #fff;     /* Keep white or use light gray */
```

### Modify Layout
- **Sidebar width**: Change `.sidebar { width: 25%; }`
- **Card spacing**: Adjust `.card { margin-bottom: 15px; }`
- **Container padding**: Update `.container { padding: 20px; }`

### Add More Navigation Items
In `index.html`, add items to either:
- **Header nav**: `<nav class="navbar"><ul>...</ul></nav>`
- **Sidebar menu**: `<aside class="sidebar"><ul>...</ul></aside>`

## 📋 Component Overview

### Header
- Logo/brand name on the left
- Horizontal navigation menu on the right
- Dark background (#2c3e50)

### Main Container
- **Sidebar** (25% width) - Vertical menu with light background
- **Content Area** (75% width) - Main content with cards

### Cards
- White background with subtle shadow
- Perfect for widgets, stats, or content blocks
- Easy to add more by copying the `.card` div

### Footer
- Centered copyright text
- Matches header styling

## 📱 Mobile Experience

The layout automatically adapts:
- Navigation becomes vertical
- Sidebar stacks above content
- Header elements stack on very small screens
- Font size reduces for better mobile readability
