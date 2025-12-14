# Typography Guide for Figma Implementation

## Selected Font Pairing

### Primary Pairing: Playfair Display + Inter
- **Headings**: Playfair Display (Serif)
- **Body Text**: Inter (Sans-serif)

**Why this pairing works:**
- High contrast between serif and sans-serif creates visual hierarchy
- Playfair Display adds elegance and personality to headings
- Inter provides excellent readability for body text
- Both fonts have extensive weight options
- Optimized for digital screens

## Typography Scale

### Headings (Playfair Display)
| Element | Size | Weight | Line Height | Use Case |
|---------|------|--------|-------------|----------|
| H1 | 48px | Bold (700) | 1.2 | Main titles, hero headings |
| H2 | 36px | Semibold (600) | 1.2 | Section headings |
| H3 | 24px | Medium (500) | 1.2 | Subsection headings |

### Body Text (Inter)
| Element | Size | Weight | Line Height | Use Case |
|---------|------|--------|-------------|----------|
| Large | 18px | Regular (400) | 1.6 | Introductions, important content |
| Regular | 16px | Regular (400) | 1.5 | General body text |
| Small | 14px | Regular (400) | 1.5 | Captions, labels, metadata |

## Figma Implementation Steps

### 1. Install Google Fonts in Figma
1. Open Figma and go to your design file
2. Select text tool and click on font dropdown
3. Search for "Playfair Display" and "Inter"
4. If not available, install from Google Fonts plugin

### 2. Create Text Styles
Create the following text styles in Figma:

#### Heading Styles
- **H1/Display**: Playfair Display, 48px, Bold, 1.2 line height
- **H2/Heading**: Playfair Display, 36px, Semibold, 1.2 line height  
- **H3/Subheading**: Playfair Display, 24px, Medium, 1.2 line height

#### Body Styles
- **Body/Large**: Inter, 18px, Regular, 1.6 line height
- **Body/Regular**: Inter, 16px, Regular, 1.5 line height
- **Body/Small**: Inter, 14px, Regular, 1.5 line height

### 3. Color Palette
- **Primary Text**: #1a1a1a (90% black)
- **Secondary Text**: #666666 (60% black)
- **Accent**: #2563eb (Blue)

### 4. Consistency Guidelines

#### Spacing
- Maintain consistent spacing between text elements
- Use 8px grid system for text spacing
- Ensure adequate white space around text blocks

#### Hierarchy
- Use size, weight, and color to create clear hierarchy
- Limit to 3 heading levels per page
- Maintain consistent spacing ratios

#### Readability
- Minimum 16px for body text
- Maximum 75 characters per line
- Sufficient contrast ratios (4.5:1 minimum)

## Alternative Font Pairings

### Option 2: Merriweather + Source Sans Pro
- **Headings**: Merriweather (Serif)
- **Body**: Source Sans Pro (Sans-serif)
- **Character**: Traditional, academic, trustworthy

### Option 3: Montserrat + Open Sans
- **Headings**: Montserrat (Sans-serif)
- **Body**: Open Sans (Sans-serif)
- **Character**: Modern, clean, geometric

### Option 4: Lora + Nunito Sans
- **Headings**: Lora (Serif)
- **Body**: Nunito Sans (Sans-serif)
- **Character**: Friendly, approachable, warm

## Mobile Considerations

### Responsive Scaling
- H1: 40px on mobile (down from 48px)
- H2: 32px on mobile (down from 36px)
- H3: 20px on mobile (down from 24px)
- Maintain body text sizes for readability

### Touch Targets
- Ensure clickable text meets 44px minimum touch target
- Increase line height on mobile for better readability
- Consider larger font sizes for accessibility

## Implementation Checklist

- [ ] Install Google Fonts in Figma
- [ ] Create text styles for all typography levels
- [ ] Apply consistent color palette
- [ ] Test readability across different screen sizes
- [ ] Ensure accessibility compliance
- [ ] Document usage guidelines for team
- [ ] Create component library with text styles
- [ ] Test with actual content, not lorem ipsum