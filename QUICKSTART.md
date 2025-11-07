# Venom Base Theme - Quick Start Guide

## Installation & Setup

### Prerequisites
- [Shopify CLI](https://shopify.dev/api/admin-rest/2023-01/resources/theme) installed
- Node.js 14+ (recommended)
- Git
- Connected Shopify store

### Step 1: Install Dependencies
```bash
npm install
```

### Step 2: Start Development Server
```bash
npm run dev
```

Or directly with Shopify CLI:
```bash
shopify theme dev
```

### Step 3: Access Theme Preview
The Shopify CLI will provide a preview URL. Open it in your browser to see the theme in action.

## Theme Customization

### Changing Brand Colors

1. Go to **Admin > Online Store > Themes > Customize**
2. In the **Theme Settings** panel, click **Brand Settings**
3. Adjust:
   - Primary Color (affects buttons, links, accents)
   - Primary Color - Dark (hover states)
   - Primary Color - Light (lighter variations)
   - Accent Color
   - Text, Background, and Border colors

All changes apply instantly in the preview.

### Adjusting Section Padding

1. Go to **Theme Settings > Spacing Settings**
2. Adjust individual padding values:
   - Section Padding - Top
   - Section Padding - Bottom
   - Section Padding - Left
   - Section Padding - Right
3. Use the Spacing Multiplier to scale all spacing uniformly

### Enabling/Disabling Features

In **Theme Settings > Global Settings**, toggle:
- **Show Breadcrumbs** - Display breadcrumb navigation
- **Enable Animations** - Transition effects throughout the theme
- **Container Max Width** - Choose layout width (Small/Medium/Large/Extra Large)

## File Organization

### Key Files to Edit

**Add Custom Styles:**
- `assets/venom-base.css` - Main stylesheet

**Modify HTML Structure:**
- `layout/theme.liquid` - Main layout wrapper
- `templates/*.liquid` - Page-specific templates

**Add Sections:**
- `sections/` - Create new `.liquid` files here
- Must include `{% schema %}` block for editor integration

**Create Reusable Parts:**
- `snippets/` - Reusable Liquid components
- Use `{% render 'snippet-name' %}` to include

**Update Settings:**
- `config/settings_schema.json` - Add new theme settings
- Settings become available in the Theme Editor

**Translations:**
- `locales/en.json` - English text strings
- Add more languages by creating `locales/[lang].json`

## Common Tasks

### Add a New Section

Create `sections/my-new-section.liquid`:

```liquid
<!-- My New Section -->
<section class="my-new-section" style="background-color: {{ section.settings.bg_color }}">
  <div class="container">
    <h2>{{ section.settings.title }}</h2>
    <p>{{ section.settings.description }}</p>
  </div>
</section>

{% schema %}
{
  "name": "My New Section",
  "settings": [
    {
      "type": "text",
      "id": "title",
      "label": "Section Title",
      "default": "My New Section"
    },
    {
      "type": "richtext",
      "id": "description",
      "label": "Description"
    },
    {
      "type": "color",
      "id": "bg_color",
      "label": "Background Color",
      "default": "#FFFFFF"
    }
  ],
  "presets": [
    {
      "name": "My New Section"
    }
  ]
}
{% endschema %}
```

### Style with CSS Variables

Use global design tokens in `assets/venom-base.css`:

```css
.my-component {
  background-color: var(--color-primary);
  color: var(--color-text);
  padding: var(--spacing-6);
  border-radius: var(--border-radius-lg);
  font-size: var(--font-size-lg);
  font-family: var(--font-serif);
}
```

### Add Form Elements

Use standard form HTML; styles are included in the base CSS:

```html
<div class="form-group">
  <label for="name">Your Name</label>
  <input type="text" id="name" name="name" placeholder="John Doe">
</div>

<button type="submit" class="button">Submit</button>
```

### Use Utility Classes

Apply quick styles without writing CSS:

```html
<!-- Spacing -->
<div class="m-4 p-6">Margin and padding</div>

<!-- Layout -->
<div class="flex flex-center gap-4">
  <div>Item 1</div>
  <div>Item 2</div>
</div>

<!-- Text -->
<p class="text-lg text-muted font-bold">Large, muted, bold text</p>

<!-- Responsive Grid -->
<div class="grid-3">
  <div>Column 1</div>
  <div>Column 2</div>
  <div>Column 3</div>
</div>
```

### Reference Theme Settings

Access global settings in Liquid:

```liquid
<style>
  :root {
    --my-color: {{ settings.color_primary }};
    --my-padding: {{ settings.section_padding_top }}px;
  }
</style>
```

Or in JavaScript:

```javascript
const primaryColor = window.theme.colors.primary;
const sectionPadding = window.theme.spacing.sectionPaddingTop;
```

## Responsive Design

### Mobile-First Approach

Styles are written for mobile first, then enhanced at breakpoints:

```css
.my-element {
  /* Mobile (< 576px) */
  width: 100%;
  font-size: 14px;
}

@media (min-width: 768px) {
  /* Tablet */
  width: 50%;
  font-size: 16px;
}

@media (min-width: 1024px) {
  /* Desktop */
  width: 33%;
  font-size: 18px;
}
```

### Responsive Utilities

Use built-in responsive helpers:

```html
<!-- Show on desktop only -->
<div class="hidden-md">Desktop content</div>

<!-- Grid that adapts -->
<div class="grid-3">
  <!-- 1 column on mobile, 2 on tablet, 3 on desktop -->
</div>
```

## Color System

### Primary Color (#A52338)

Used for:
- Primary buttons
- Links
- Important text
- Accent borders

Variants automatically created:
- `--color-primary-dark`: #7D1A2B (hover, active states)
- `--color-primary-light`: #C63E4F (light backgrounds)

### Text Colors

- `--color-text`: #1a1a1a (primary text)
- `--color-text-light`: #666666 (secondary text)
- `--color-text-lighter`: #999999 (tertiary text)
- `--color-text-muted`: #CCCCCC (disabled, placeholder text)

### Status Colors

- Success: #27AE60 (positive actions)
- Warning: #F39C12 (caution)
- Error: #E74C3C (negative, errors)

## Typography

### Font Stack

**Headings (h1-h6):**
- Playfair Display (serif) - elegant, decorative

**Body Text:**
- Helvetica Neue / System fonts - clean, readable

### Font Sizes

```
h1: 3.75rem (60px)
h2: 3rem (48px)
h3: 2.25rem (36px)
h4: 1.875rem (30px)
h5: 1.5rem (24px)
h6: 1.25rem (20px)
p: 1rem (16px)
small: 0.875rem (14px)
```

## Spacing Scale

All spacing uses 4px base unit:

```
--spacing-1:  0.25rem (4px)
--spacing-2:  0.5rem (8px)
--spacing-3:  0.75rem (12px)
--spacing-4:  1rem (16px)
--spacing-6:  1.5rem (24px)
--spacing-8:  2rem (32px)
--spacing-12: 3rem (48px)
--spacing-16: 4rem (64px)
```

## Components

### Button

```html
<button class="button">Primary</button>
<button class="button button-secondary">Secondary</button>
<button class="button button-outline">Outline</button>
<button class="button button-small">Small</button>
<button class="button button-large">Large</button>
<button class="button" disabled>Disabled</button>
```

### Card

```html
<div class="card">
  <img src="image.jpg" alt="">
  <h4>Card Title</h4>
  <p>Card description</p>
</div>
```

### Badge

```html
<span class="badge">Default</span>
<span class="badge badge-primary">Primary</span>
<span class="badge badge-success">Success</span>
<span class="badge badge-error">Error</span>
```

### Alert

```html
<div class="alert alert-success">Success message</div>
<div class="alert alert-warning">Warning message</div>
<div class="alert alert-error">Error message</div>
```

## Icons

SVG icons are included in `snippets/icons.liquid`. Use them with:

```html
<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor">
  <use href="#icon-cart"></use>
</svg>
```

**Available icons:**
- Functional: search, close, menu, lock, mail, phone
- Navigation: chevron-right, chevron-left, chevron-down, arrow-right
- Commerce: cart, heart, star, check
- Account: account

## Deployment

### Build Theme
```bash
npm run build
```

### Deploy to Store
```bash
npm run deploy
```

Or with Shopify CLI:
```bash
shopify theme publish
```

## Troubleshooting

### Changes not appearing
1. Clear browser cache (Cmd+Shift+R / Ctrl+Shift+R)
2. Restart development server
3. Check console for errors (F12)

### CSS variables not working
1. Verify variables are defined in `:root` in `venom-base.css`
2. Check syntax: `var(--variable-name)`
3. Ensure no typos in variable names

### Fonts not loading
1. Check Google Fonts connection
2. Verify font weights in stylesheet link
3. Check font family names in CSS variables
4. Look for network errors in DevTools

### Settings not appearing in Theme Editor
1. Verify `config/settings_schema.json` is valid JSON
2. Check setting IDs are unique
3. Restart development server
4. Refresh Theme Editor

### Section not showing
1. Verify section has `{% schema %}` block
2. Check section name in Theme Editor
3. Verify file name matches section reference
4. Clear browser cache

## Support

For more information, see:
- [README.md](./README.md) - Detailed documentation
- [THEME_SETUP.md](./THEME_SETUP.md) - Setup verification
- [Shopify Theme Development](https://shopify.dev/themes)
- [Liquid Documentation](https://shopify.dev/docs/themes/liquid)

## License

MIT
