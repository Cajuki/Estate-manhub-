# Estate Management System - Design Guidelines

## Design Approach
**Hybrid Approach**: Property listings take inspiration from Airbnb's visual card system, while the admin dashboard follows Linear's clean, data-focused interface. This balances visual appeal for property browsing with functional efficiency for management tasks.

## Typography
- **Primary Font**: Inter (Google Fonts) - excellent for dashboards and data-heavy interfaces
- **Accent Font**: Poppins (Google Fonts) - for headings and emphasis
- **Hierarchy**:
  - Page titles: Poppins Bold, 2.5rem (text-4xl)
  - Section headings: Poppins SemiBold, 1.875rem (text-3xl)
  - Card titles: Inter SemiBold, 1.25rem (text-xl)
  - Body text: Inter Regular, 1rem (text-base)
  - Captions/meta: Inter Regular, 0.875rem (text-sm)

## Layout System
**Spacing Primitives**: Use Tailwind units of 4, 6, 8, and 12 for consistency
- Component padding: p-6 or p-8
- Section spacing: py-12 on mobile, py-16 on desktop
- Card gaps: gap-6 for grids, gap-4 for lists
- Container max-width: max-w-7xl for dashboard, max-w-6xl for property listings

## Core Components

### Navigation
- **Sidebar Navigation** (Desktop): Fixed left sidebar, w-64, with icon + label navigation items for Dashboard, Properties, Tenants, Payments, Maintenance, Documents, Analytics
- **Top Bar**: Company logo/name, search bar (w-96 centered), user profile dropdown (right-aligned)
- **Mobile**: Hamburger menu triggering slide-in sidebar

### Property Listings Grid
- **Desktop**: 3-column grid (grid-cols-3 gap-6)
- **Tablet**: 2-column grid (grid-cols-2)
- **Mobile**: Single column
- **Card Structure**:
  - Image carousel (aspect-ratio-4/3, rounded-t-lg)
  - Property type badge (absolute top-4 right-4, rounded-full px-3 py-1)
  - Content area (p-4):
    - Price (text-2xl font-bold)
    - Address (text-sm)
    - Key metrics row (beds, baths, sqft) with icons
    - Status indicator (Available/Occupied/Maintenance)
  - Action buttons row (View Details, Edit)

### Dashboard Cards
- **Stats Cards**: Grid layout (grid-cols-1 md:grid-cols-2 lg:grid-cols-4)
  - Icon (top-left, w-12 h-12)
  - Metric value (text-3xl font-bold)
  - Label (text-sm)
  - Change indicator (+/- percentage, text-xs)

### Tables
- **Structure**: Sticky header, alternating row treatment, hover state on rows
- **Columns**: Align numbers right, text left, actions right
- **Row actions**: Icon buttons (view, edit, delete) appear on row hover
- **Pagination**: Bottom-aligned, showing "1-10 of 245 results"

### Forms
- **Layout**: Single column, max-w-2xl
- **Field spacing**: space-y-6
- **Labels**: Above inputs, font-medium, text-sm
- **Inputs**: Full width, rounded-lg, border, px-4 py-3
- **Multi-step forms**: Progress indicator at top, Back/Next buttons at bottom
- **File uploads**: Drag-and-drop zone with preview thumbnails

### Filters & Search
- **Filter Panel**: Toggle sidebar (right-side) or inline section above listings
- **Filter Groups**: Property type, status, price range (slider), location (dropdown)
- **Active Filters**: Chip display above results with clear-all option
- **Search**: Prominent search bar with autocomplete suggestions

### Maintenance Request Cards
- **List View**: Full-width cards with:
  - Priority indicator (left border: 4px, colored)
  - Property address (bold)
  - Issue description
  - Submitted date and tenant name
  - Status badge
  - Assigned to field
  - Action buttons (View, Update Status)

### Document Management
- **File Grid**: 4-column grid (grid-cols-4) for thumbnails
- **List View Option**: Table-style with file name, type, size, upload date, actions
- **Folder structure**: Left sidebar tree navigation
- **Upload area**: Prominent drop-zone at top of section

### Analytics Dashboard
- **Chart Cards**: Grid layout (grid-cols-1 lg:grid-cols-2)
- **Chart types**: Line charts (revenue trends), bar charts (property comparisons), donut charts (occupancy rates)
- **Date range selector**: Top-right of analytics section
- **Export button**: CSV/PDF download options

## Icons
**Library**: Heroicons (via CDN) - comprehensive set perfect for dashboard interfaces
- Property: HomeIcon
- Tenants: UsersIcon
- Payments: CreditCardIcon
- Maintenance: WrenchIcon
- Documents: DocumentIcon
- Analytics: ChartBarIcon

## Images
### Hero Section (Marketing/Login Page)
- **Placement**: Full-width hero on login/welcome page
- **Content**: Modern apartment building or luxury property exterior, professional photography
- **Treatment**: Subtle overlay gradient (bottom to top) for text readability
- **Size**: min-h-[500px] on desktop

### Property Listings
- **Required**: High-quality property photos for each listing (exterior, interior shots)
- **Carousel**: 3-5 images per property, navigation dots, arrow controls
- **Placeholder**: If no images, use property type icon in centered empty state

### Dashboard
- **Empty States**: Illustrated icons for "No properties yet", "No maintenance requests"
- **User Avatars**: Circular thumbnails (w-10 h-10) for tenants and team members

## Responsive Behavior
- **Breakpoints**: Mobile-first approach, md:768px, lg:1024px, xl:1280px
- **Sidebar**: Collapse to icons-only on tablet, hidden on mobile
- **Tables**: Horizontal scroll on mobile with sticky first column
- **Cards**: Stack to single column on mobile, maintain grid on larger screens

## Accessibility
- Form inputs with proper labels and aria-attributes
- Keyboard navigation for all interactive elements
- Focus indicators on all clickable items (ring-2 ring-offset-2)
- Color contrast minimum WCAG AA standard
- Screen reader text for icon-only buttons

## Interactions
- **Hover states**: Subtle scale (scale-105) on cards, opacity change on buttons
- **Loading states**: Skeleton loaders for tables and cards during data fetch
- **Transitions**: transition-all duration-200 for smooth state changes
- **Animations**: Minimal - slide-in for modals, fade for toasts only