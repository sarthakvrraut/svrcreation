# NEXUS - Creative Tech Solutions

A fully responsive, multi-page website with advanced animations, dark/light/system theme switching, and modern UI design. Built with pure HTML, CSS, and JavaScript.

## 🌟 Features

### Core Features
- **Fully Responsive Design** - Mobile-first approach with breakpoints for all devices (375px to 4K+)
- **Dark/Light/System Theme Toggle** - Three theme modes with smooth transitions and localStorage persistence
- **Multi-Page Navigation** - 5 main pages with smooth scrolling and active link highlighting
- **Advanced Animations** - Canvas-based animated backgrounds, floating shapes, and scroll effects
- **Typing Effect** - Animated hero title with typing animation and cursor blink
- **Loading Screen** - Professional loading animation with progress bar (2.5s duration)
- **Form Validation** - Contact forms with proper validation across all pages
- **Accessibility** - Semantic HTML, ARIA labels, keyboard navigation support

### Pages

#### 1. **Home Page** (`index.html`)
- Hero section with typing animation and animated blur background
- Canvas-based particle effects and flowing lines
- Website design templates showcase (6 templates)
- Contact form for custom website requests
- Footer with navigation links

#### 2. **Advertising Page** (`advertisement.html`)
- Information about advertising platforms (Google Ads, Facebook/Instagram, AdSense, AdMob)
- Benefits grid showing ROI optimization, targeted reach, etc.
- Advertising inquiry form with budget and platform selection
- Platform-specific information cards

#### 3. **Software Page** (`software.html`)
- Showcase of AI-powered software solutions
- DockSense AI - Container management and monitoring
- DynaMate AI - Dynamic resource allocation engine
- Detailed feature descriptions and infrastructure selection form
- Links to external documentation

#### 4. **Automation Page** (`automation.html`)
- Benefits of automation with 6 benefit cards
- 6 problem categories (Data Processing, System Integration, Business Logic, APIs, ML, Reports)
- Detailed problem submission form with:
  - Problem categorization
  - Pain points selection (6 checkboxes)
  - Problem description and desired outcome
  - Timeline and budget estimation

#### 5. **Portfolio Showcase** (mentioned in navigation)
- Link to pre-designed portfolio examples
- Integrated within the website building section

## 🎨 Design System

### Color Palette
- **Primary**: `#00d4ff` (Cyan) - Used for gradients and accents
- **Accent**: `#ff006e` (Hot Pink) - Used for secondary accents
- **Dark Background**: `#0a0e27` - Deep navy for dark mode
- **Light Background**: `#ffffff` - Pure white for light mode
- **Success**: `#00ff88` - Green for positive actions

### Typography
- **Font Family**: System fonts (San Francisco, Segoe UI, Roboto fallback)
- **Monospace**: Courier New for code/technical content
- **Font Sizes**: 0.875rem (sm) to 3rem (3xl)
- **Line Heights**: 1.4-1.6 for optimal readability

### Spacing System
- xs: 0.25rem | sm: 0.5rem | md: 1rem | lg: 1.5rem | xl: 2rem | 2xl: 3rem

## 🎬 Animations & Effects

### Loading Screen
- Logo drawing animation (SVG stroke animation)
- Animated progress bar
- Fade out after 2.5 seconds

### Hero Section
- Canvas-based animated background with:
  - Particle system with opacity and blur
  - Flowing animated lines
  - Concentric circles
- Floating shape animations
- Typing effect on main title
- Scroll indicator bounce animation
- Blur overlay for content focus

### Interactive Elements
- Smooth scroll behavior
- Button hover effects with transform and glow
- Link underline animations
- Smooth transitions on theme change
- Form input focus states with glow effect

### Scroll Effects
- Parallax background movement
- Staggered card animations on page load
- Smooth scroll-to-section functionality

## 📱 Responsive Breakpoints

```css
Mobile (< 768px):
- Single column layouts
- Hamburger menu navigation
- Stacked form fields
- Adjusted font sizes
- Touch-optimized button sizes (min 44px)

Tablet (768px - 1024px):
- 2-column grids
- Horizontal navigation
- Optimized spacing

Desktop (> 1024px):
- Full multi-column layouts
- 3-4 column grids
- Maximum width container (1400px)
- Full navigation bar
```

## 🌓 Theme System

### How It Works
1. **System Detection**: On first load, detects `prefers-color-scheme`
2. **User Preference**: Uses localStorage to remember user's choice
3. **Manual Toggle**: Theme toggle button in header (top right corner)
4. **Three Modes**:
   - `light-mode`: Forces light theme
   - `dark-mode`: Forces dark theme
   - `system`: Follows OS preference (default)

### CSS Variables
All theme colors use CSS custom properties:
```css
--primary: #00d4ff
--accent: #ff006e
--bg: (adaptive)
--surface: (adaptive)
--text: (adaptive)
--text-secondary: (adaptive)
--border: (adaptive)
```

## 🛠️ File Structure

```
/public/
├── index.html              # Home page
├── advertisement.html      # Advertising services
├── software.html           # Software products
├── automation.html         # Automation & problem solving
├── styles.css              # All styling (900+ lines)
├── script.js               # All JavaScript (450+ lines)
└── README.md               # This file
```

## 💻 JavaScript Features

### Theme Management
- `initializeTheme()` - Initialize theme on page load
- `setTheme(theme)` - Set specific theme
- `toggleTheme()` - Cycle through themes

### Navigation
- `updateActiveNav()` - Highlight current navigation link
- Hamburger menu toggle on mobile
- Close menu on link click

### Canvas Animation
- `Particle` class for animated particles
- `animateCanvas()` - Main animation loop
- Particle system with blur effects
- Animated lines and circles

### Form Handling
- `populateTemplates()` - Populate website templates grid
- `handleFormSubmit()` - Handle form submissions with success message
- `scrollToSection()` - Smooth scroll to page sections
- `initializeAdvertisementPage()` - Ad platform data
- `initializeSoftwarePage()` - Fetch software info
- `initializeAutomationPage()` - Initialize automation forms

## 🚀 Getting Started

### Local Development
1. Open `index.html` in a modern browser (Chrome, Firefox, Safari, Edge)
2. All files are self-contained - no build process needed
3. Changes reflect immediately without reload

### Deployment
1. Upload all files to your web server
2. Ensure .html, .css, and .js files are in the same directory
3. Set `index.html` as the default document for the root path

## 📊 Performance Optimizations

- **CSS Variables**: For efficient theme switching without repainting
- **CSS Animations**: Hardware-accelerated transforms for smooth 60fps
- **Debounced Events**: Resize and scroll events optimized
- **Canvas Rendering**: Efficient particle system with requestAnimationFrame
- **Lazy Loading**: Images only load when needed
- **Minimal Dependencies**: Pure HTML/CSS/JS, no external libraries

## ♿ Accessibility Features

- Semantic HTML5 elements (`<header>`, `<main>`, `<footer>`, etc.)
- ARIA labels on interactive elements
- Color contrast ratios WCAG AA compliant
- Keyboard navigation support
- Focus states on all interactive elements
- Screen reader friendly
- Support for `prefers-reduced-motion` (disables animations)

## 🔒 Copyright & Licensing

- **Logo**: Custom original design (lines and graphics only, no background)
- **Colors**: Original color palette
- **Animations**: Custom implementations
- **No external assets**: All code is original and copyright-free for your use

## 📝 Form Sections

### Website Building Contact Form
- Name, Email, Project Description
- Displays success message on submission

### Advertising Inquiry Form
- Name, Email, Business Type, Preferred Platforms, Budget, Goals
- Multiple platform selection (Google Ads, Facebook/Instagram, AdSense, AdMob)
- Budget range selection

### Software Demo Request
- Name, Email, Company
- Product selection (DockSense AI, DynaMate AI)
- Infrastructure type selection
- Use case description

### Automation Problem Form
- Name, Email, Organization
- Problem category (8 options)
- Pain points (6 checkboxes)
- Detailed problem description
- Desired outcome
- Timeline and budget estimation

## 🎯 Usage Tips

### Customizing Colors
1. Update CSS variables in `styles.css` (around line 15)
2. Change `--primary`, `--accent`, and other color values
3. Theme will automatically update across the entire site

### Adding New Pages
1. Create new `.html` file with same header/footer structure
2. Copy navigation from existing pages
3. Update links in other pages to point to new page
4. Include same `script.js` and `styles.css`

### Modifying Content
1. Edit text directly in HTML files
2. Update form fields as needed
3. Modify card content in the various sections

### Customizing Animations
1. Canvas animation: Modify `animateCanvas()` function in `script.js`
2. CSS animations: Update keyframes in `styles.css`
3. Transitions: Adjust `--transition-*` variables

## 🌐 Browser Support

- **Chrome**: Full support (v90+)
- **Firefox**: Full support (v88+)
- **Safari**: Full support (v14+)
- **Edge**: Full support (v90+)
- **Mobile Browsers**: Full support on iOS Safari and Chrome Mobile

## 📞 Support

For customizations or questions:
1. Check the inline code comments
2. Review CSS custom properties
3. Inspect JavaScript functions for behavior modifications
4. All code is well-documented and easy to modify

---

**NEXUS** © 2025. Built with passion and pure code.
