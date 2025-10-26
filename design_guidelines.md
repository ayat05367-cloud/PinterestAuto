# Pinterest Auto-Poster Design Guidelines

## Design Approach

**System:** Material Design with Modern Web Aesthetics
**Rationale:** This is a utility-focused productivity tool requiring clarity, efficiency, and immediate usability. Material Design provides the structure while modern web patterns ensure a polished, contemporary feel.

**Core Principles:**
- Immediate clarity of purpose
- Streamlined workflow with minimal friction
- Clear visual feedback at each step
- Professional aesthetic that builds trust

---

## Typography

**Font Stack:**
- Primary: Inter (400, 500, 600) via Google Fonts
- Monospace: JetBrains Mono (for URLs/code) via Google Fonts

**Hierarchy:**
- H1 (Main Heading): 3xl (30px), font-semibold, tracking-tight
- H2 (Section Headers): 2xl (24px), font-semibold
- H3 (Card Titles): xl (20px), font-medium
- Body Text: base (16px), font-normal, leading-relaxed
- Labels: sm (14px), font-medium, uppercase tracking-wide
- Helper Text: sm (14px), font-normal
- URLs/Technical: base (16px), font-mono

---

## Layout System

**Spacing Primitives:** Tailwind units of 2, 4, 6, 8, 12, 16, 24
- Micro spacing (between related elements): 2, 4
- Component internal padding: 6, 8
- Section spacing: 12, 16, 24
- Page margins: 8, 12, 16

**Container Structure:**
- Maximum width: max-w-4xl (56rem) centered
- Page padding: px-6 sm:px-8 lg:px-12
- Responsive breakpoints: sm (640px), md (768px), lg (1024px)

---

## Component Library

### 1. Hero Section
**Layout:** Single viewport (90vh minimum), centered content
- Headline explaining the tool's purpose
- Subheadline with benefit statement
- Visual element showing the workflow (3-step illustration or diagram)
- Immediate CTA to scroll/start using

### 2. Main Tool Interface (Primary Section)

**URL Input Card:**
- Large, prominent card with shadow and rounded corners (rounded-2xl)
- Label: "Product URL" with icon (link icon from Heroicons)
- Input field: Full-width, h-14, rounded-lg, with focus ring
- Placeholder: "https://www.amazon.com/product/..."
- Submit button: Primary CTA, h-14, rounded-lg, "Extract Product Info"
- Helper text below: "Supports Amazon, AliExpress, eBay, Etsy, and more"

### 3. Extraction Status

**Loading State:**
- Centered spinner with pulse animation
- Text: "Extracting product information..."
- Progress indicator or animated icon

**Error State:**
- Warning icon with clear error message
- Suggestion text for resolution
- "Try Again" button

### 4. Product Preview Card

**Structure:** Two-column layout (md:grid-cols-2) with gap-8
- Left: Product image container (aspect-square, object-cover, rounded-xl)
- Right: Product details stack
  - Product title: text-2xl font-semibold
  - Description: text-base, line-clamp-4 with "Read more" expand
  - Metadata badges: Category, source site
  - Primary action: "Create Pinterest Pin" button (large, full-width on mobile)

### 5. Pinterest Integration Section
- Pin preview mockup showing how it will appear
- Editable fields for customization (optional title/description tweaks)
- Board selection (if implementing Pinterest API fully)
- Final "Post to Pinterest" CTA with Pinterest branding

### 6. Features Grid
**Layout:** 3-column grid (grid-cols-1 md:grid-cols-3) with gap-8
Each feature card includes:
- Icon (Heroicons - bolt, shield-check, clock, etc.)
- Feature title (text-lg font-semibold)
- Short description (2-3 lines)

**Featured capabilities:**
- Automatic metadata extraction
- One-click Pinterest posting
- Multi-platform support
- Fast extraction (under 5 seconds)
- Image quality optimization
- Privacy-focused (no data stored)

### 7. How It Works Section
**Layout:** Vertical timeline or numbered steps
- Step 1: Paste product URL
- Step 2: Auto-extract information
- Step 3: Post to Pinterest
Each with supporting icon and brief description

### 8. Footer
- Simple, single row layout
- Links: Privacy Policy, Terms, Contact
- Copyright notice
- Social proof element: "Trusted by X users" or similar

---

## Navigation

**Header (Sticky):**
- Logo/brand name (left)
- Navigation links (center): Features, How It Works, FAQ
- CTA button (right): "Get Started" or "Try Now"
- Mobile: Hamburger menu with slide-out drawer

---

## Interactive Elements

**Buttons:**
- Primary: Solid fill, h-12 md:h-14, rounded-lg, font-medium
- Secondary: Outline style, same sizing
- Icon buttons: Circular, p-3, with hover scale
- Disabled state: Reduced opacity, cursor-not-allowed

**Form Inputs:**
- Height: h-12 md:h-14
- Border: 2px solid with focus ring (4px)
- Rounded: rounded-lg
- Padding: px-4

**Cards:**
- Shadow: Layered shadows (shadow-lg on hover from shadow-md)
- Borders: Subtle 1px or none with shadow only
- Rounded: rounded-xl or rounded-2xl
- Padding: p-6 md:p-8

---

## Animations

Use sparingly and purposefully:
- Fade-in on scroll for sections (entrance animations)
- Button hover: Subtle scale (1.02) and shadow increase
- Loading states: Smooth pulse or spin
- Card hover: Shadow elevation change
- No parallax, no scroll-triggered animations beyond simple fades

---

## Images

### Hero Section Image
**Type:** Isometric illustration or screenshot mockup
**Content:** 3-panel workflow showing URL → Extraction → Pinterest pin
**Placement:** Right side on desktop (md:w-1/2), full-width above content on mobile
**Style:** Modern, clean illustration with subtle gradients or flat design

### Product Preview Images
**Source:** Extracted from user-provided URLs (dynamic)
**Fallback:** Placeholder with product icon if extraction fails
**Treatment:** Rounded corners, shadow, maintain aspect ratio

### Feature Icons
**Source:** Heroicons (outline style)
**Size:** w-10 h-10 md:w-12 h-12
**Placement:** Centered above feature titles in grid

### Optional Supporting Images
- Screenshots of successful extractions (social proof section)
- Logo wall of supported platforms (Amazon, AliExpress, eBay, Etsy)
- Comparison showing before/after manual vs. automated posting

---

## Accessibility

- All form inputs have visible labels
- Focus states clearly visible (4px ring offset)
- Sufficient contrast ratios (WCAG AA minimum)
- Alt text for all images
- Keyboard navigation fully supported
- Error messages associated with form fields
- Loading states announced to screen readers