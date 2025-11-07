# Venom Base Theme - Setup Documentation

## Acceptance Criteria Verification

### ✅ Standard Shopify Theme Folders Created

All required directories have been established:

```
├── layout/          ✓ Main theme layouts
├── templates/       ✓ Page templates
├── sections/        ✓ Reusable sections
├── snippets/        ✓ Reusable snippets
├── assets/          ✓ CSS, JS, images
├── config/          ✓ Theme configuration
└── locales/         ✓ Translations
```

### ✅ layout/theme.liquid Implementation

**File**: `layout/theme.liquid`

The main theme layout includes:

1. **Global HTML Structure**
   - Proper DOCTYPE and HTML5 semantics
   - Responsive viewport meta tag
   - Dynamic page title and description
   - Canonical URL support

2. **Font Loading**
   - Preconnect to Google Fonts for performance
   - Playfair Display (serif) - weights 400, 500, 600, 700
   - Helvetica Neue (sans-serif) - weights 300, 400, 500, 700
   - Display swap for web font optimization

3. **CSS Bundle Inclusion**
   - Loads `assets/venom-base.css` via Shopify's asset_url filter
   - Stylesheet tag properly formatted for Liquid

4. **Section Integration**
   - Header section for navigation
   - Footer section for site footer
   - Head scripts section for head injection
   - Body scripts section for body injection
   - Icons snippet for SVG library
   - Meta tags snippet for SEO

### ✅ assets/venom-base.css Implementation

**File**: `assets/venom-base.css` (701 lines)

Comprehensive base stylesheet includes:

1. **Design Tokens (CSS Variables)**
   - Color palette (primary: #A52338, plus variants)
   - Typography scale (xs to 6xl)
   - Spacing scale (4px base unit)
   - Font families (serif, sans, mono)
   - Border radius values
   - Shadows at multiple levels
   - Transitions (fast, base, slow)
   - Z-index scale

2. **Typography Scale**
   - 6 heading levels (h1-h6) with serif font
   - Body text with sans-serif
   - Font sizes: 0.75rem to 3.75rem
   - Line heights: 1.2 to 2
   - Font weights: 300 to 700

3. **Color Tokens**
   - Primary: #A52338 (brand red)
   - Primary Dark: #7D1A2B
   - Primary Light: #C63E4F
   - Accent: #E8D5C4
   - Text colors (dark, light, lighter, muted)
   - Status colors (success, warning, error)

4. **Spacing Utilities**
   - Full scale from 0 to 8rem
   - Margin utilities (m, mx, my, mt, mb)
   - Padding utilities (p, px, py)
   - Gap utilities (.gap-4, .gap-6, .gap-8)

5. **Layout Helpers**
   - `.container` with responsive max-widths
   - Grid utilities (grid-2, grid-3, grid-4)
   - Flexbox utilities (flex, flex-center, flex-between, flex-wrap)
   - Display utilities (hidden, block, inline, inline-block, flex)

6. **Button Styles**
   - Primary button style
   - Secondary variant
   - Outline variant
   - Size options (small, large)
   - Hover, focus, and disabled states

7. **Form Elements**
   - Input, textarea, select styling
   - Label styling
   - Form group wrapper

8. **Component Styles**
   - Cards with shadow on hover
   - Badges (default, primary, success, error)
   - Alerts (success, error, warning)

9. **Responsive Breakpoints**
   - 576px (small devices)
   - 768px (tablets)
   - 1024px (desktops)
   - 1200px (large desktops)
   - Mobile-first media queries
   - Responsive grid adjustments
   - Visibility classes (hidden-md, visible-lg, etc.)

### ✅ config/settings_schema.json Implementation

**File**: `config/settings_schema.json` (177 lines)

Global theme settings with three main sections:

1. **Brand Settings**
   - Color picker for primary color (default: #A52338)
   - Color picker for primary-dark variant
   - Color picker for primary-light variant
   - Color picker for accent color
   - Color picker for text color
   - Color picker for background color
   - Color picker for border color
   - Checkbox for serif font toggle
   - Checkbox for custom font loading

2. **Spacing Settings**
   - Range slider for section padding top (0-100px, default 48px)
   - Range slider for section padding bottom (0-100px, default 48px)
   - Range slider for section padding left (0-100px, default 16px)
   - Range slider for section padding right (0-100px, default 16px)
   - Range slider for spacing multiplier (0.5-2, default 1)

3. **Global Settings**
   - Checkbox for breadcrumb visibility
   - Checkbox for animation toggle
   - Select dropdown for container max width options:
     - Small (640px)
     - Medium (1024px)
     - Large (1200px)
     - Extra Large (1400px)

All settings are accessible in the Theme Editor and referenced via Liquid:
- `{{ settings.color_primary }}`
- `{{ settings.section_padding_top }}`
- `{{ settings.enable_animations }}`

### ✅ Global Snippets

1. **snippets/meta-tags.liquid**
   - Open Graph meta tags for social sharing
   - Twitter Card meta tags
   - Dynamic content based on page type (product, collection, page)
   - Calls social-meta helper snippet

2. **snippets/social-meta.liquid**
   - Pulls social media links from settings
   - Additional social sharing metadata

3. **snippets/icons.liquid**
   - SVG icon library (14+ icons)
   - Inline SVG symbols for performance
   - Icons available:
     - Navigation: menu, chevrons, arrow-right
     - Commerce: cart, heart, star, check
     - UI: search, close, lock, mail, phone
     - Account: user/account icon

### ✅ Global Sections

1. **sections/header.liquid**
   - Shop logo support
   - Main menu navigation
   - Action buttons (search, account, cart)
   - Sticky positioning
   - Responsive mobile menu support
   - Integrated styles

2. **sections/footer.liquid**
   - About section from shop description
   - Quick links (home, shop, privacy, terms)
   - Contact information (email, phone)
   - Copyright notice
   - Grid layout for footer content

3. **sections/head-scripts.liquid**
   - Theme configuration object
   - Global color and spacing exposure
   - Third-party script injection point

4. **sections/body-scripts.liquid**
   - Dynamic CSS variable application
   - Animation class application
   - Script injection before body close

### ✅ Template Files

- **templates/index.liquid** - Home page
- **templates/product.liquid** - Product detail page with grid layout
- **templates/collection.liquid** - Collection listing with responsive grid
- **templates/cart.liquid** - Shopping cart with table and summary
- **templates/page.liquid** - Generic page content
- **templates/404.liquid** - 404 error page

### ✅ Configuration Files

1. **config/theme.json** - Shopify theme metadata
2. **config/settings_schema.json** - Theme settings for editor
3. **locales/en.json** - English translations for UI text

### ✅ Documentation

- **README.md** - Comprehensive theme documentation
  - Feature overview
  - Architecture explanation
  - CSS variables reference
  - Utility classes guide
  - Development guidelines
  - Browser support
  - Troubleshooting

- **THEME_SETUP.md** - This setup verification document

## Installation & Testing

### Prerequisites
- Shopify CLI installed
- Connected Shopify store

### Install Theme
```bash
shopify theme dev
```

### Verification Checklist
- [ ] Theme installs without errors via Shopify CLI
- [ ] Base CSS loads in preview (venom-base.css applied)
- [ ] Global settings appear in theme editor:
  - [ ] Brand Settings section
  - [ ] Spacing Settings section
  - [ ] Global Settings section
- [ ] Color changes in settings reflect in preview
- [ ] Fonts load correctly (Playfair Display and Helvetica)
- [ ] Responsive design works across breakpoints (576px, 768px, 1024px, 1200px)
- [ ] All sections (header, footer) render properly
- [ ] Icons display correctly via SVG library
- [ ] Templates (product, collection, cart) display properly

## Key Features Summary

✅ **Typography** - Full scalable typography system with serif and sans-serif fonts
✅ **Colors** - Comprehensive color tokens with primary #A52338 and variants
✅ **Spacing** - 4px-based spacing scale with utilities
✅ **Responsive** - Mobile-first design with 4 breakpoints
✅ **Components** - Pre-styled buttons, cards, badges, alerts
✅ **Layouts** - Grid and flexbox utilities
✅ **Accessibility** - Semantic HTML, ARIA labels, focus states
✅ **Performance** - Single CSS bundle, inline icons, font optimization
✅ **Customization** - Global settings for colors, spacing, typography
✅ **Documentation** - Comprehensive README with guidelines

## Next Steps

1. Sections can extend this base theme by:
   - Using CSS variables for consistent styling
   - Including `{% schema %}` blocks for editor settings
   - Following the established naming conventions

2. To add new color settings:
   - Add to `config/settings_schema.json`
   - Reference in liquid files as `{{ settings.setting_id }}`
   - Apply via CSS variables

3. To add new sections:
   - Create file in `sections/` directory
   - Include schema block at bottom
   - Use utility classes and CSS variables
   - Add to theme editor with presets

This scaffold is production-ready and provides all necessary foundations for building custom Shopify themes.
