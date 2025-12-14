# Typography Guide for Figma Implementation

## Recommended Font Pairings

### 1. Poppins + Open Sans (Modern & Friendly)
- **Headings**: Poppins (Geometric, modern feel)
- **Body Text**: Open Sans (Highly readable, neutral)
- **Best for**: Consumer apps, social platforms, modern interfaces

### 2. Montserrat + Source Sans Pro (Professional & Clean)
- **Headings**: Montserrat (Elegant, professional)
- **Body Text**: Source Sans Pro (Designed for UI, excellent legibility)
- **Best for**: Business apps, productivity tools, professional platforms

### 3. Inter + Lato (Balanced & Versatile)
- **Headings**: Inter (Optimized for screens, modern)
- **Body Text**: Lato (Humanist, warm and friendly)
- **Best for**: General purpose apps, e-commerce, content platforms

## Typography Scale

| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| H1 - Main Heading | 32px | 600 | 1.2 |
| H2 - Section Title | 24px | 500 | 1.3 |
| H3 - Subsection | 20px | 500 | 1.4 |
| Body Text | 16px | 400 | 1.6 |
| Caption | 14px | 400 | 1.5 |
| Button Text | 16px | 500 | 1.2 |

## Figma Implementation Steps

### 1. Install Google Fonts Plugin
- Go to Plugins → Browse all plugins
- Search for "Google Fonts"
- Install and enable the plugin

### 2. Create Text Styles
1. **Create a new frame** for your typography system
2. **Add text elements** for each hierarchy level
3. **Apply fonts** using the Google Fonts plugin:
   - Select your chosen heading font (Poppins/Montserrat/Inter)
   - Select your chosen body font (Open Sans/Source Sans Pro/Lato)

### 3. Define Text Styles in Figma
1. Select each text element
2. Click the "Text" icon in the right panel
3. Click the four dots next to the font settings
4. Choose "Create style"
5. Name your styles:
   - `Heading/H1`
   - `Heading/H2`
   - `Heading/H3`
   - `Body/Regular`
   - `Body/Caption`

### 4. Color Palette for Typography
- **Primary Text**: #2C3E50 (Dark blue-gray)
- **Secondary Text**: #34495E (Medium gray)
- **Body Text**: #555555 (Dark gray)
- **Caption Text**: #7F8C8D (Light gray)
- **Accent Text**: #3498DB (Blue for links/highlights)

## Best Practices

### Readability Guidelines
- **Minimum font size**: 14px for body text
- **Line height**: 1.4-1.6 for body text, 1.2-1.3 for headings
- **Contrast ratio**: Minimum 4.5:1 for normal text, 3:1 for large text
- **Line length**: 45-75 characters for optimal readability

### Consistency Rules
1. **Limit font families**: Use maximum 2 fonts (heading + body)
2. **Consistent spacing**: Use 8px grid system for text spacing
3. **Weight hierarchy**: Use font weights to create visual hierarchy
4. **Responsive scaling**: Reduce font sizes by 10-20% on mobile

### Mobile Considerations
- **H1**: 24-28px on mobile
- **H2**: 20-22px on mobile
- **Body**: 16px minimum (never smaller)
- **Touch targets**: 44px minimum for interactive text elements

## Implementation Checklist

- [ ] Choose one font pairing from the three options
- [ ] Install Google Fonts plugin in Figma
- [ ] Create text styles for all hierarchy levels
- [ ] Apply consistent color palette
- [ ] Test readability on different screen sizes
- [ ] Ensure accessibility compliance (contrast ratios)
- [ ] Document your typography system for team use

## Export for Development

When ready to hand off to developers:
1. **Export text styles** from Figma
2. **Provide Google Fonts links** for web implementation
3. **Document font weights** and sizes used
4. **Include color codes** for all text colors
5. **Specify line heights** and letter spacing values