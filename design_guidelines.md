# Personal Resume Website Design Guidelines

## Design Approach
**Reference-Based Approach**: Drawing inspiration from portfolio websites like Behance and Dribbble profiles, combined with the elegance of editorial layouts. The design prioritizes visual sophistication with a formal-yet-chic aesthetic.

## Core Design Principles
1. **Elegant Professionalism**: Formal structure with refined visual details
2. **Visual-Text Harmony**: Balanced integration of imagery and content
3. **Sophisticated Simplicity**: Clean layouts with luxurious touches
4. **Hierarchical Clarity**: Clear content organization with visual breathing room

## Color Palette

### Primary Colors
- **Beige Background**: 30 25% 92% (soft, warm neutral)
- **Deep Burgundy**: 350 45% 35% (rich, sophisticated accent)
- **Soft Burgundy**: 350 35% 55% (lighter accent for hover states)

### Supporting Colors
- **Cream White**: 40 30% 98% (card backgrounds)
- **Warm Gray**: 30 10% 45% (body text)
- **Dark Charcoal**: 0 0% 20% (headings)

All section backgrounds alternate between beige and cream for subtle visual separation.

## Typography
- **Primary Font**: 'Playfair Display' (serif) - for headings and profile name (elegant, formal)
- **Secondary Font**: 'Inter' (sans-serif) - for body text and UI elements (modern, readable)
- **Heading Scale**: 
  - Profile Name: text-5xl/text-6xl, font-bold
  - Section Titles: text-3xl/text-4xl, font-semibold
  - Subsection Titles: text-xl, font-medium
- **Body Text**: text-base/text-lg, leading-relaxed, font-light

## Layout System
**Spacing Units**: Consistent use of Tailwind units 4, 6, 8, 12, 16, 20, 24 for predictable rhythm
- Section Padding: py-16 md:py-24 (generous vertical spacing)
- Container: max-w-6xl mx-auto px-6
- Content Columns: Two-column grid (60/40 split for text/image or 50/50)

## Component Design

### Profile Header
- Circular profile image: w-48 h-48 md:w-56 md:h-56, centered with subtle shadow
- Name directly below in Playfair Display
- Professional tagline in lighter weight
- Decorative burgundy accent line beneath

### Content Sections (Introduction, Education, Interests, Achievements)
- **Layout Pattern**: Alternating image placement (left/right)
- **Card Style**: Subtle shadow, rounded corners (rounded-xl), cream background
- **Image Treatment**: Rounded corners, aspect-ratio-square or 4:3, object-cover with soft shadow
- **Text Container**: Adequate padding (p-8), balanced with image
- **Section Titles**: Burgundy color with decorative element (subtle border-l-4)

### Contact Section
- Clean form layout or contact card design
- Burgundy accent buttons with hover states (bg-burgundy hover:bg-soft-burgundy)
- Icons for contact methods (email, LinkedIn, phone) in burgundy

## Images

### Profile Image
Large hero-style profile photo at the top, circular frame with elegant border treatment

### Section Images
1. **Introduction**: Professional workplace or lifestyle image (right side)
2. **Education**: Campus, graduation, or study-related image (left side)
3. **Interests**: Activity or hobby-related imagery (right side)
4. **Achievements**: Trophy, certificate, or accomplishment visual (left side)
5. **Contact**: Subtle background pattern or workspace image

All images should have consistent aspect ratios and rounded corners to maintain visual cohesion.

## Interactions & Animations
- Minimal, sophisticated hover effects on cards (subtle scale or shadow increase)
- Smooth scroll behavior between sections
- Button hover: transition from deep to soft burgundy
- No distracting animations - focus on elegant transitions (duration-300)

## Accessibility & Responsiveness
- Mobile: Single column stack, profile image scales down proportionally
- Tablet: Maintain two-column where appropriate
- Desktop: Full layout with optimal text width and image sizing
- Dark mode NOT required - light, warm aesthetic throughout
- WCAG AA contrast compliance with burgundy on beige

## Visual Hierarchy
1. Profile photo and name (primary focus)
2. Section titles with burgundy accents (secondary focus)
3. Content with balanced text/image presentation
4. Contact information (call-to-action)

This design creates a sophisticated, memorable first impression while maintaining professional credibility throughout the resume presentation.