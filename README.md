# Venom Base Shopify Theme

A modern, scalable Shopify theme scaffold providing a solid foundation for building custom Shopify experiences.

## Theme Structure

### Directory Organization

```
├── layout/                    # Theme layouts
│   └── theme.liquid          # Main theme layout with HTML structure
├── templates/                # Template files for different page types
│   ├── index.liquid          # Home page
│   ├── product.liquid        # Product page
│   ├── collection.liquid     # Collection page
│   └── cart.liquid           # Cart page
├── sections/                 # Reusable theme sections
│   ├── header.liquid         # Header section
│   ├── footer.liquid         # Footer section
│   ├── head-scripts.liquid   # Head scripts section
│   └── body-scripts.liquid   # Body scripts section
├── snippets/                 # Reusable snippet files
│   ├── meta-tags.liquid      # Meta tags for SEO
│   ├── social-meta.liquid    # Social media meta tags
│   └── icons.liquid          # SVG icon library
├── assets/                   # CSS, JavaScript, and images
│   └── venom-base.css        # Main stylesheet with design tokens
├── config/                   # Theme configuration
│   ├── settings_schema.json  # Global theme settings
│   └── theme.json            # Theme metadata
└── locales/                  # Translation files
    └── en.json               # English translations
```

## Features

### Typography System

The theme includes a comprehensive typography scale:

- **Serif Font**: Playfair Display (for headings)
- **Sans-serif Font**: Helvetica Neue (for body text)

Font sizes range from `0.75rem` to `3.75rem`, with corresponding CSS variables:
- `--font-size-xs` through `--font-size-6xl`

### Color Tokens

Primary color scheme with CSS variables for consistent branding:

```css
--color-primary: #A52338           /* Brand primary red */
--color-primary-dark: #7D1A2B      /* Darker variant */
--color-primary-light: #C63E4F     /* Lighter variant */
--color-accent: #E8D5C4            /* Accent color */
--color-text: #1a1a1a              /* Text color */
--color-bg: #FFFFFF                /* Background */
--color-border: #E0E0E0            /* Border color */
```

### Spacing Scale

A modular spacing system based on 4px increments:

```css
--spacing-1: 0.25rem    /* 4px */
--spacing-2: 0.5rem     /* 8px */
--spacing-4: 1rem       /* 16px */
--spacing-6: 1.5rem     /* 24px */
--spacing-8: 2rem       /* 32px */
--spacing-12: 3rem      /* 48px */
--spacing-16: 4rem      /* 64px */
--spacing-20: 5rem      /* 80px */
--spacing-24: 6rem      /* 96px */
--spacing-32: 8rem      /* 128px */
```

### Responsive Breakpoints

Mobile-first responsive design with breakpoints at:

- **576px**: Small devices (landscape phones)
- **768px**: Medium devices (tablets)
- **1024px**: Large devices (desktops)
- **1200px**: Extra large devices (large desktops)

### Utility Classes

Quick styling with utility classes:

- **Spacing**: `.m-4`, `.mt-6`, `.p-8`, `.px-4`, `.py-6`
- **Display**: `.flex`, `.flex-center`, `.flex-between`, `.grid`, `.grid-3`
- **Text**: `.text-center`, `.text-lg`, `.text-muted`, `.font-bold`
- **Layout**: `.container`, `.main-content`, `.section-divider`

### Component Styles

Pre-styled components ready for use:

#### Buttons

```html
<button class="button">Primary Button</button>
<button class="button button-secondary">Secondary Button</button>
<button class="button button-outline">Outline Button</button>
<button class="button button-small">Small Button</button>
<button class="button button-large">Large Button</button>
```

#### Cards

```html
<div class="card">
  <h4>Card Title</h4>
  <p>Card content goes here</p>
</div>
```

#### Badges

```html
<span class="badge">Default</span>
<span class="badge badge-primary">Primary</span>
<span class="badge badge-success">Success</span>
```

#### Alerts

```html
<div class="alert alert-success">Success message</div>
<div class="alert alert-error">Error message</div>
<div class="alert alert-warning">Warning message</div>
```

### Global Settings

Theme settings accessible in the Shopify Admin under "Theme Settings":

#### Brand Settings
- Primary colors (main, dark, light variants)
- Accent color
- Text and background colors
- Border color
- Typography toggles
- Custom font loading

#### Spacing Settings
- Section padding (top, bottom, left, right)
- Spacing scale multiplier

#### Global Settings
- Breadcrumb visibility
- Animation toggles
- Container max width options

## Global Snippets and Scripts

### Meta Tags Snippet (`snippets/meta-tags.liquid`)

Provides Open Graph and Twitter Card meta tags for proper social media sharing. Automatically adjusts content based on page type (product, collection, etc.).

### Icons Snippet (`snippets/icons.liquid`)

SVG icon library loaded globally for use throughout sections:

Available icons:
- `#icon-search`
- `#icon-close`
- `#icon-menu`
- `#icon-chevron-right`, `#icon-chevron-left`, `#icon-chevron-down`
- `#icon-cart`
- `#icon-heart`
- `#icon-star`
- `#icon-account`
- `#icon-check`
- `#icon-arrow-right`
- `#icon-lock`
- `#icon-mail`
- `#icon-phone`

Usage in sections:
```html
<svg width="20" height="20" viewBox="0 0 24 24">
  <use href="#icon-search"></use>
</svg>
```

### Head Scripts Section (`sections/head-scripts.liquid`)

- Loads third-party tracking scripts
- Initializes theme configuration object
- Exposes global `window.theme` object with colors and spacing

### Body Scripts Section (`sections/body-scripts.liquid`)

- Applies dynamic CSS variables based on theme settings
- Initializes theme interactivity
- Applies animation class when enabled

## Development Guidelines

### Adding New Sections

1. Create a new file in `sections/` directory
2. Include a `{% schema %}` block at the end with section settings
3. Add styles in a `<style>` tag within the section
4. Use CSS variables for colors, fonts, and spacing

Example:
```liquid
<!-- sections/my-section.liquid -->
<div class="my-section">
  <h2>Section Title</h2>
</div>

<style>
  .my-section {
    padding: var(--spacing-12);
    background-color: var(--color-bg-secondary);
  }
</style>

{% schema %}
{
  "name": "My Section",
  "settings": [
    {
      "type": "text",
      "id": "title",
      "label": "Section Title"
    }
  ],
  "presets": [
    {
      "name": "My Section"
    }
  ]
}
{% endschema %}
```

### Styling Best Practices

1. Use CSS variables instead of hardcoded colors
2. Use spacing utility classes or CSS variables for margins/padding
3. Maintain responsive design with mobile-first approach
4. Follow BEM naming convention for custom classes
5. Prefer utility classes over custom CSS when possible

### Adding Global Snippets

Global snippets can be referenced in `layout/theme.liquid`:

```liquid
{% render 'your-snippet-name' %}
```

Create the file at `snippets/your-snippet-name.liquid`.

## Installation

1. Clone this repository
2. Install Shopify CLI: https://shopify.dev/api/admin-rest/2023-01/resources/theme
3. Link to your store: `shopify theme dev`
4. Open the development preview in your browser

## Theme Customization

### Updating Colors

Edit `config/settings_schema.json` to add new color settings, then reference them in CSS:

```liquid
{{ settings.your_color_setting }}
```

### Modifying Typography

Font families are defined in `assets/venom-base.css` as CSS variables:

```css
--font-serif: 'Playfair Display', serif;
--font-sans: 'Helvetica Neue', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

### Adding Sections

New sections should extend the base styles and follow the structure established in existing sections.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- IE 11 (limited support)

## Performance Considerations

- CSS is minified and delivered as a single bundle
- Icon SVGs are included inline to reduce HTTP requests
- Theme settings are loaded dynamically via JavaScript
- Lazy loading recommended for product images

## Troubleshooting

### Theme doesn't install
- Ensure all required directories exist
- Check that `layout/theme.liquid` is present
- Verify JSON files are valid

### Styles not applying
- Clear browser cache
- Check CSS class names match section markup
- Verify CSS variables are defined
- Check media queries for responsive breakpoints

### Settings not appearing in Admin
- Verify `config/settings_schema.json` is valid JSON
- Check setting IDs are unique
- Restart the development server

## License

This theme scaffold is provided as-is for use in Shopify store development.
