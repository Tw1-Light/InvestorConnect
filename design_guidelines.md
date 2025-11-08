# Design Guidelines: Startup-Investor Matching Platform

## Design Approach

**System Selected**: Material Design principles adapted for B2B enterprise application  
**Rationale**: Information-dense platform requiring clear data hierarchy, professional credibility, and efficient workflows for three distinct user types.

---

## Typography System

**Font Family**: Inter (via Google Fonts)

**Hierarchy**:
- Hero Headlines: 48px / font-bold (landing pages)
- Page Titles: 32px / font-bold
- Section Headers: 24px / font-semibold
- Card Titles: 18px / font-semibold
- Body Text: 16px / font-normal
- Metadata/Labels: 14px / font-medium
- Captions: 12px / font-normal

**Line Heights**: Use default Tailwind (tight for headings, relaxed for body)

---

## Layout & Spacing System

**Container Widths**:
- Main content: `max-w-7xl mx-auto`
- Forms: `max-w-2xl mx-auto`
- Modals: `max-w-4xl`

**Primary Spacing Units**: Consistent use of `4, 6, 8, 12, 16, 24` for padding/margins
- Component padding: `p-6` standard, `p-8` for emphasis
- Section spacing: `py-12` mobile, `py-16` desktop
- Card spacing: `p-6` internal
- Form field gaps: `gap-6`

**Grid System**:
- Discovery page cards: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`
- Dashboard widgets: `grid-cols-1 lg:grid-cols-2 gap-8`
- Document grid: `grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4`

---

## Component Library

### Navigation
**Primary Navbar**:
- Fixed top, full width, height `h-16`
- Logo left (max-h-8), navigation center, user dropdown right
- Mobile: Hamburger menu, slide-out drawer
- Shadow: `shadow-md` for depth

**Admin Sidebar**:
- Fixed left, width `w-64`, full height
- Collapsible on mobile
- Navigation items with icons (24px) + labels
- Active state with subtle background treatment

### Cards & Containers

**Startup Card** (Discovery):
- Border with rounded corners `rounded-lg border`
- Hover elevation: `hover:shadow-xl transition-shadow`
- Structure: Logo area (h-48) → Title → Score badge → Description (3 lines truncated) → View CTA
- Padding: `p-6`

**Dashboard Widget**:
- Clean borders `border rounded-lg`
- Header with title + action button
- Content area with appropriate padding
- Minimum height for visual balance

**Score Display Card**:
- Large centered score (96px font-size, font-bold)
- Circular progress indicator around score (consider using Chart.js or similar)
- Breakdown button below score
- Status badge positioned top-right

### Forms

**Multi-Step Form Container**:
- Progress indicator at top (horizontal stepper with 5 steps)
- Step numbers in circles, connecting lines
- Form content: `max-w-2xl mx-auto p-8`
- Actions fixed at bottom: Back + Next/Submit buttons

**Form Fields**:
- Label above input, 14px font-medium
- Input height: `h-12`
- Spacing between fields: `gap-6`
- Required indicator: asterisk in label
- Help text below: 12px
- Error states: border emphasis + error text

**Document Upload Zones**:
- Categorized sections: Mandatory / Recommended / Nice to Have
- Each zone: Dashed border `border-2 border-dashed rounded-lg`
- Height: `h-32` for drag-drop area
- Icon (48px) + upload text centered
- After upload: Preview thumbnail + filename + delete icon
- Progress bar during upload: `h-2 rounded-full` beneath zone

### Data Display

**Table Layout** (Admin panel):
- Striped rows for readability
- Column headers: `font-semibold text-sm uppercase tracking-wide`
- Row height: `h-16` for comfortable scanning
- Actions column: Icon buttons (edit, view, delete)
- Pagination at bottom-right

**Stats/Metrics Cards**:
- Large number display (48px)
- Label below (14px)
- Optional trend indicator (arrow + percentage)
- Arranged in grid: `grid-cols-2 lg:grid-cols-4 gap-6`

**Score Breakdown Modal**:
- Component scores as horizontal bars
- Label left (flex-1), score right (fixed width)
- Bar background with filled overlay showing percentage
- Height: `h-8` per bar, gap-4 between items

### Badges & Tags

**Score Badges**:
- Pill shape: `rounded-full px-4 py-1`
- Font: 14px / font-bold
- Positioned top-right on cards or inline with titles

**Status Badges**:
- Small pills: `rounded-full px-3 py-1 text-xs font-semibold`
- Use for: Pending / Approved / Rejected / Under Review

**Category Tags**:
- Rectangular: `rounded px-2 py-1 text-xs font-medium`
- Multiple tags: flex-wrap with gap-2

### Buttons

**Primary CTA**:
- Height: `h-12`, padding: `px-8`
- Rounded: `rounded-lg`
- Font: 16px / font-semibold
- Full width on mobile, auto on desktop

**Secondary**:
- Outlined style with border
- Same dimensions as primary

**Icon Buttons**:
- Square: `w-10 h-10`
- Rounded: `rounded-lg`
- Icon size: 20px

**Button Groups**:
- Actions in forms: flex justify-between
- Multiple CTAs: gap-4

### Modals & Overlays

**Modal Container**:
- Fixed overlay with backdrop blur
- Modal box: `rounded-xl` with shadow
- Max-width: `max-w-2xl` standard, `max-w-4xl` for content-heavy
- Padding: `p-8`
- Close button: top-right, `w-8 h-8`

**Toast Notifications**:
- Fixed bottom-right
- Width: `w-96`
- Slide-in animation from right
- Auto-dismiss after 4s
- Icon left, message center, close button right

---

## Page-Specific Layouts

### Startup Discovery Page (Investor)
- **Layout**: Sidebar filters (w-72) + Main content area
- **Filters**: Sticky position, rounded container with sections
- **Card Grid**: 3 columns desktop, 2 tablet, 1 mobile with gap-6
- **Pagination**: Centered at bottom with page numbers

### Startup Profile Page
- **Hero Section**: Full-width, py-16
  - Company name (32px), score badge, category tag
  - Connect button prominent (if investor viewing)
  - Breadcrumb navigation above
- **Tabs Navigation**: Horizontal scroll on mobile, fixed on desktop
  - Tab height: h-12, underline active indicator
- **Tab Content**: max-w-4xl mx-auto with consistent padding

### Multi-Step Registration
- **Container**: Centered, max-w-3xl
- **Progress Stepper**: mb-12, horizontal with connecting lines
- **Step Content**: Minimum height to prevent layout shift
- **Navigation**: Sticky bottom with Back/Next, full-width buttons on mobile

### Admin Dashboard
- **Layout**: Sidebar (w-64) + Main content
- **Header**: Breadcrumb + page actions
- **Content**: Tables with filters above, analytics cards in grid

### Startup Dashboard
- **Header Card**: Full-width, score prominently displayed, gradient background treatment acceptable
- **Grid Layout**: 2 columns for widgets (lg:), single column mobile
- **Connection Requests**: List with cards, each h-auto with padding p-4

---

## Responsive Breakpoints

- **Mobile**: base (< 640px) - Single column, stacked layouts, full-width buttons
- **Tablet**: md (768px) - 2-column grids, sidebar toggles
- **Desktop**: lg (1024px) - 3-column grids, persistent sidebars
- **Large**: xl (1280px) - Maximum content width enforced

---

## Interactions & States

**Hover States**: Elevation changes (shadow-lg → shadow-xl), subtle scale transforms (scale-105)
**Active States**: Reduced scale (scale-95), deeper shadows
**Loading States**: Skeleton screens with shimmer animation for cards/tables
**Empty States**: Centered icon (96px) + message + optional CTA

---

## Images

**Hero Section**: Not applicable for this B2B dashboard application  
**Startup Logos**: Square placeholders (w-16 h-16) in cards, (w-24 h-24) on profile pages  
**Document Previews**: Thumbnail previews (w-20 h-20) with file type icons  
**Empty State Graphics**: Simple line illustrations for "no startups found," "no connections yet"  
**Icons**: Use Heroicons (24x24 default, 20x20 for compact areas)

---

## Accessibility

- All interactive elements minimum touch target: 44x44px
- Form labels properly associated with inputs
- Focus indicators: outline ring with offset
- ARIA labels for icon-only buttons
- Keyboard navigation support for modals and dropdowns
- Sufficient contrast ratios maintained in implementation