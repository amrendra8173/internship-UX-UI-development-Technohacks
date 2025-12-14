# Typography Guide for Figma Implementation

## Selected Font Pairing

### Primary Pairing: Playfair Display + Inter
- **Headings**: Playfair Display (Elegant serif for visual impact)
- **Body Text**: Inter (Highly readable sans-serif)

## Font Specifications for Figma

### Playfair Display (Headings)
```
Font Family: Playfair Display
Weights Available: 400, 500, 600, 700
Usage: H1, H2, H3, Card Titles, Section Headers
```

### Inter (Body Text)
```
Font Family: Inter
Weights Available: 300, 400, 500, 600, 700
Usage: Body text, Buttons, Captions, UI Elements
```

## Typography Scale

### Heading Hierarchy
| Element | Font | Size | Weight | Line Height |
|---------|------|------|--------|-------------|
| H1 | Playfair Display | 40px | Bold (700) | 48px (1.2) |
| H2 | Playfair Display | 32px | Semibold (600) | 38px (1.2) |
| H3 | Playfair Display | 24px | Medium (500) | 36px (1.5) |

### Body Text Hierarchy
| Element | Font | Size | Weight | Line Height |
|---------|------|------|--------|-------------|
| Large Body | Inter | 18px | Regular (400) | 29px (1.6) |
| Regular Body | Inter | 16px | Regular (400) | 24px (1.5) |
| Small Body | Inter | 14px | Regular (400) | 21px (1.5) |
| Caption | Inter | 12px | Regular (400) | 18px (1.5) |

## Color Palette for Typography

### Primary Colors
- **Primary Text**: #2c3e50 (Dark blue-gray)
- **Secondary Text**: #7f8c8d (Medium gray)
- **Accent**: #3498db (Blue)

### Usage Guidelines
- Use Primary Text for headings and important content
- Use Secondary Text for body text and descriptions
- Use Accent for links, buttons, and highlights

## Figma Implementation Steps

### 1. Install Fonts
1. Go to Google Fonts
2. Search for "Playfair Display" and "Inter"
3. Download both font families
4. Install on your system
5. Restart Figma to access fonts

### 2. Create Text Styles in Figma
1. Open your Figma project
2. Go to Assets panel → Text Styles
3. Create the following text styles:

#### Heading Styles
- **H1/Display**: Playfair Display, 40px, Bold, #2c3e50
- **H2/Title**: Playfair Display, 32px, Semibold, #2c3e50
- **H3/Subtitle**: Playfair Display, 24px, Medium, #2c3e50

#### Body Styles
- **Body Large**: Inter, 18px, Regular, #2c3e50
- **Body Regular**: Inter, 16px, Regular, #7f8c8d
- **Body Small**: Inter, 14px, Regular, #7f8c8d
- **Caption**: Inter, 12px, Regular, #7f8c8d

#### UI Styles
- **Button Text**: Inter, 16px, Medium, #ffffff
- **Link Text**: Inter, 16px, Regular, #3498db

### 3. Apply Consistent Spacing
- **Heading Margins**: 24px bottom for H1, 20px for H2, 16px for H3
- **Paragraph Spacing**: 16px between paragraphs
- **Section Spacing**: 48px between major sections

### 4. Create Components
Create reusable components for:
- Card with title and description
- Article header with title and subtitle
- Button with proper typography
- Navigation items

## Alternative Font Pairings

### Option 2: Modern & Clean
- **Headings**: Montserrat (Geometric sans-serif)
- **Body**: Source Sans Pro (Readable sans-serif)

### Option 3: Professional
- **Headings**: Roboto Slab (Modern slab serif)
- **Body**: Open Sans (Friendly sans-serif)

### Option 4: Creative
- **Headings**: Poppins (Rounded sans-serif)
- **Body**: Lato (Humanist sans-serif)

## Best Practices

### Readability
- Maintain 16px minimum for body text
- Use sufficient contrast (4.5:1 minimum)
- Keep line length between 45-75 characters
- Use appropriate line spacing (1.4-1.6 for body text)

### Hierarchy
- Limit to 3-4 heading levels
- Create clear size distinctions between levels
- Use consistent spacing patterns
- Maintain visual rhythm throughout design

### Consistency
- Apply text styles consistently across all screens
- Use the same fonts for similar content types
- Maintain consistent spacing and alignment
- Create a style guide for team reference

## Testing Checklist

- [ ] All text is readable at different screen sizes
- [ ] Font pairing creates good contrast and hierarchy
- [ ] Typography works well with brand identity
- [ ] Text styles are consistently applied
- [ ] Accessibility guidelines are met
- [ ] Typography enhances user engagement