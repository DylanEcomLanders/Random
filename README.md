# Venom Perfume Comparison Section

A responsive Shopify Liquid section for displaying a product comparison between Venom™ Pheromone Perfume Collection and Normal Perfume.

## Features

- **Responsive Design**: Fully responsive layout that adapts to desktop, tablet, and mobile screens
- **Two-Column Layout**: Side-by-side comparison cards on desktop, stacked on mobile
- **Customizable Content**: All text, colors, images, and icons can be customized through the Shopify theme editor
- **Professional Styling**: 
  - Dark gradient background for Venom card with accent color (#A52338)
  - Clean white card with border for Normal Perfume comparison
  - Custom typography using Awesome Serif and Helvetica Now Display fonts
- **Accessibility**: Semantic HTML, proper alt text for images, lazy loading for performance
- **Icons**: Support for custom icon uploads with fallback SVG check marks

## Schema Customization Options

The section includes the following customizable fields in the Shopify theme editor:

### Venom Card
- **Venom Title**: Main heading text
- **Venom Subtitle**: Supporting text describing Venom benefits
- **Venom Title Color**: Color picker for the title (default: #A52338)
- **Venom Product Image**: Image picker for product photo
- **Benefit 1-3 Text**: Three benefit items with custom text
- **Benefit 1-3 Icons**: Optional icon images for each benefit

### Normal Perfume Card
- **Normal Perfume Title**: Card heading (default: "Normal Perfume")
- **Drawback 1-5 Text**: Five drawback items with custom text

### Section Settings
- **Section Background Color**: Overall section background color

## Responsive Breakpoints

- **Desktop**: 1200px+ - Two-column grid layout
- **Tablet**: 768px - 1199px - Single column with adjusted typography
- **Mobile**: Below 768px - Full-width cards with optimized spacing

## File Structure

```
sections/
└── venom-perfume-comparison.liquid    # Main Liquid section with inline styles and schema
```

## Usage

1. Upload this section to your Shopify theme's `sections` folder
2. Add the section to a page through the Shopify theme editor
3. Customize the text, colors, and images using the theme editor schema

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- Lazy loading on images (`loading="lazy"`)
- Optimized SVG icons
- CSS Grid for efficient layout
- No external dependencies

## Accessibility

- Semantic HTML structure
- Proper alt text for all images
- High contrast ratios for text
- Keyboard navigation support
