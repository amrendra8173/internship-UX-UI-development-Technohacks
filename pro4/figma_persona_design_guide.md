# Figma Persona Design Guide

## Design Layout Structure

### Frame Setup
- **Canvas Size:** 1920x1080 (Desktop presentation format)
- **Persona Cards:** 500x700 each
- **Layout:** 3 cards in a row with 100px spacing

### Visual Hierarchy

#### 1. Header Section (per persona)
- **Photo Placeholder:** 120x120 circle
- **Name:** 32px Bold, Primary color
- **Age & Occupation:** 18px Regular, Secondary color
- **Location:** 16px Regular, Tertiary color

#### 2. Demographics Section
- **Section Title:** 24px Semi-bold
- **Content:** 16px Regular, bullet points
- **Background:** Light gray (#F8F9FA)
- **Padding:** 20px

#### 3. Goals Section
- **Icon:** Target/Goal icon (24x24)
- **Title:** 20px Semi-bold, Green (#28A745)
- **List Items:** 14px Regular with checkmark icons

#### 4. Challenges Section
- **Icon:** Warning/Challenge icon (24x24)
- **Title:** 20px Semi-bold, Orange (#FD7E14)
- **List Items:** 14px Regular with X icons

#### 5. Motivations Section
- **Icon:** Heart/Star icon (24x24)
- **Title:** 20px Semi-bold, Blue (#007BFF)
- **List Items:** 14px Regular with arrow icons

## Color Palette

### Primary Colors
- **Primary Blue:** #007BFF
- **Success Green:** #28A745
- **Warning Orange:** #FD7E14
- **Danger Red:** #DC3545

### Neutral Colors
- **Dark Gray:** #343A40
- **Medium Gray:** #6C757D
- **Light Gray:** #F8F9FA
- **White:** #FFFFFF

### Persona-Specific Accent Colors
- **Sarah (Professional):** #6F42C1 (Purple)
- **Mike (Enthusiast):** #20C997 (Teal)
- **Emma (Beginner):** #E83E8C (Pink)

## Typography
- **Primary Font:** Inter or Roboto
- **Headings:** Semi-bold to Bold weights
- **Body Text:** Regular weight
- **Captions:** Light weight

## Figma Components to Create

### 1. Persona Card Component
```
Master Component Structure:
├── Background Rectangle (rounded corners: 12px)
├── Header Group
│   ├── Photo Circle
│   ├── Name Text
│   ├── Demographics Text
├── Content Sections
│   ├── Demographics Box
│   ├── Goals Section
│   ├── Challenges Section
│   ├── Motivations Section
└── Footer (optional usage patterns)
```

### 2. Icon Set
- Profile placeholder icons
- Goal/target icons
- Challenge/warning icons
- Motivation/heart icons
- Usage pattern icons

### 3. Section Headers
- Reusable section title components
- Consistent spacing and typography

## Step-by-Step Figma Instructions

### Step 1: Setup
1. Create new Figma file
2. Set up artboard (1920x1080)
3. Import or create color styles
4. Set up text styles

### Step 2: Create Master Components
1. Design persona card template
2. Create icon components
3. Set up auto-layout for responsive design

### Step 3: Populate Content
1. Duplicate master component 3 times
2. Replace placeholder content with persona data
3. Adjust colors for each persona theme

### Step 4: Final Layout
1. Arrange cards with proper spacing
2. Add presentation title
3. Include key insights section
4. Export for presentation

## Persona Data Content

### Sarah Chen - The Professional
- **Age:** 32, UX Designer
- **Location:** San Francisco, CA
- **Demographics:** Masters in Design, 8 years experience, Tech industry
- **Goals:**
  - Streamline design workflow
  - Collaborate effectively with developers
  - Stay updated with design trends
- **Challenges:**
  - Tight project deadlines
  - Managing multiple stakeholders
  - Tool integration issues
- **Motivations:**
  - Career advancement
  - Creating impactful designs
  - Work-life balance

### Mike Rodriguez - The Enthusiast
- **Age:** 28, Freelance Designer
- **Location:** Austin, TX
- **Demographics:** Self-taught, 5 years experience, Multiple industries
- **Goals:**
  - Build diverse portfolio
  - Increase client base
  - Master new design tools
- **Challenges:**
  - Inconsistent income
  - Client communication
  - Time management
- **Motivations:**
  - Creative freedom
  - Skill development
  - Financial stability

### Emma Thompson - The Beginner
- **Age:** 24, Junior Designer
- **Location:** New York, NY
- **Demographics:** Recent graduate, 1 year experience, Startup environment
- **Goals:**
  - Learn industry best practices
  - Build professional network
  - Gain confidence in design decisions
- **Challenges:**
  - Steep learning curve
  - Imposter syndrome
  - Limited resources
- **Motivations:**
  - Skill mastery
  - Mentorship
  - Career growth

## Component Specifications

### Persona Card Dimensions
- **Card Size:** 500x700px
- **Corner Radius:** 12px
- **Shadow:** Drop shadow (0, 4, 16, rgba(0,0,0,0.1))
- **Border:** 1px solid #E9ECEF

### Spacing System
- **Large:** 32px (between sections)
- **Medium:** 20px (section padding)
- **Small:** 12px (between list items)
- **Micro:** 8px (icon to text spacing)

### Auto-Layout Settings
- **Direction:** Vertical
- **Spacing:** 20px
- **Padding:** 24px all sides
- **Alignment:** Left aligned

## Implementation Checklist

### Phase 1: Foundation
- [ ] Create color palette as Figma styles
- [ ] Set up typography scale as text styles
- [ ] Create icon library components
- [ ] Design master persona card component

### Phase 2: Content
- [ ] Create photo placeholders or use stock images
- [ ] Input all persona data
- [ ] Apply persona-specific color themes
- [ ] Test component variations

### Phase 3: Layout
- [ ] Create main presentation frame
- [ ] Position three persona cards
- [ ] Add presentation header
- [ ] Include methodology notes

### Phase 4: Finalization
- [ ] Review for consistency
- [ ] Test responsive behavior
- [ ] Create presentation variants
- [ ] Prepare export assets

## Export Settings
- **Format:** PNG or PDF
- **Resolution:** 2x for high-quality presentation
- **Background:** Include or transparent based on usage
- **Naming:** persona_cards_[version]_[date]

## Usage Guidelines
- Use consistent spacing throughout
- Maintain visual hierarchy with typography
- Keep content concise and scannable
- Ensure accessibility with sufficient color contrast
- Test readability at presentation size