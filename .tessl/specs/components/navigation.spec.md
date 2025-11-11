# Navigation Components

A collection of navigation components including header, sidebar, breadcrumbs, and pagination for consistent navigation patterns.

[@generate](../../../src/design-system/components/Navigation/index.ts)

## Header / App Bar

[@generate](../../../src/design-system/components/Navigation/Header.tsx)
[@test](../../../tests/components/Navigation/Header.test.tsx)

### Basic Functionality
- It renders a header bar at the top of the page
- It displays logo or brand name on the left
- It renders navigation links in the center
- It displays user actions on the right (profile, notifications)
- It remains visible when scrolling by default

### Variants
- It renders elevated header with shadow (default)
- It renders flat header without shadow when variant is "flat"
- It renders transparent header when variant is "transparent"

### Responsive Behavior
- It collapses navigation to hamburger menu on mobile
- It opens mobile menu drawer when hamburger is clicked
- It closes menu when clicking outside or on a link [@test](../../../tests/components/Navigation/Header.responsive.test.tsx)

### Sticky Behavior
- It stays at top when scrolling when sticky prop is true
- It hides on scroll down and shows on scroll up when autoHide is true
- It shrinks height when scrolled past threshold [@test](../../../tests/components/Navigation/Header.sticky.test.tsx)

## Sidebar

[@generate](../../../src/design-system/components/Navigation/Sidebar.tsx)
[@test](../../../tests/components/Navigation/Sidebar.test.tsx)

### Basic Functionality
- It renders a vertical navigation sidebar
- It displays navigation items with icons and labels
- It highlights the active navigation item
- It supports nested navigation items with expand/collapse

### Variants
- It renders permanent sidebar (always visible)
- It renders collapsible sidebar that can be toggled
- It renders temporary sidebar that overlays content on mobile [@test](../../../tests/components/Navigation/Sidebar.variants.test.tsx)

### Collapsed State
- It shows only icons when collapsed
- It expands to full width on hover when collapsed
- It persists expanded state when item is clicked
- It displays tooltip on hover when collapsed [@test](../../../tests/components/Navigation/Sidebar.collapsed.test.tsx)

### Navigation Items
- It renders navigation item with icon and label
- It indicates active state with background highlight
- It shows badge/count when badge prop is provided
- It expands nested items when parent is clicked
- It supports disabled state [@test](../../../tests/components/Navigation/Sidebar.items.test.tsx)

## Breadcrumbs

[@generate](../../../src/design-system/components/Navigation/Breadcrumbs.tsx)
[@test](../../../tests/components/Navigation/Breadcrumbs.test.tsx)

### Basic Functionality
- It renders a breadcrumb trail of navigation links
- It separates items with chevron or custom separator
- It displays current page as text (not a link)
- It truncates middle items when too many (shows first, last, and "...")

### Interaction
- It navigates to parent pages when breadcrumb is clicked
- It supports custom onClick handlers for each item [@test](../../../tests/components/Navigation/Breadcrumbs.interaction.test.tsx)

### Accessibility
- It uses nav element with aria-label="breadcrumb"
- It uses ordered list for semantic structure
- It marks current page with aria-current="page" [@test](../../../tests/components/Navigation/Breadcrumbs.a11y.test.tsx)

## Pagination

[@generate](../../../src/design-system/components/Navigation/Pagination.tsx)
[@test](../../../tests/components/Navigation/Pagination.test.tsx)

### Basic Functionality
- It displays page numbers with current page highlighted
- It shows previous and next buttons
- It shows first and last page buttons
- It displays total number of pages
- It calls onChange with new page number when page is clicked

### Page Display
- It shows all pages when total pages <= 7
- It shows truncated pages with ellipsis when total pages > 7
- It always shows first and last page
- It shows 2 pages before and after current page [@test](../../../tests/components/Navigation/Pagination.display.test.tsx)

### Navigation
- It disables previous button on first page
- It disables next button on last page
- It supports jump to first page
- It supports jump to last page
- It supports keyboard navigation (Arrow keys) [@test](../../../tests/components/Navigation/Pagination.navigation.test.tsx)

### Variants
- It renders outlined pagination buttons (default)
- It renders text-only pagination buttons
- It renders compact pagination with just prev/next and page info

### Items Per Page
- It displays items per page selector
- It shows total count (e.g., "1-10 of 100")
- It updates items per page when selector changes
- It resets to page 1 when items per page changes [@test](../../../tests/components/Navigation/Pagination.itemsPerPage.test.tsx)

## Tabs

[@generate](../../../src/design-system/components/Navigation/Tabs.tsx)
[@test](../../../tests/components/Navigation/Tabs.test.tsx)

### Basic Functionality
- It renders horizontal tabs
- It highlights active tab
- It calls onChange when tab is clicked
- It displays tab panels with content

### Variants
- It renders tabs with underline indicator (default)
- It renders tabs with filled background
- It renders tabs with outlined borders [@test](../../../tests/components/Navigation/Tabs.variants.test.tsx)

### Orientation
- It renders horizontal tabs by default
- It renders vertical tabs when orientation is "vertical"

### Scroll Behavior
- It allows scrolling when tabs exceed container width
- It shows scroll buttons on overflow
- It auto-scrolls to bring active tab into view [@test](../../../tests/components/Navigation/Tabs.scroll.test.tsx)

### Accessibility
- It uses role="tablist" on container
- It uses role="tab" on each tab
- It uses role="tabpanel" on content
- It manages focus with arrow keys
- It supports Home/End keys to jump to first/last tab [@test](../../../tests/components/Navigation/Tabs.a11y.test.tsx)

## API

```typescript
interface HeaderProps {
  logo?: ReactNode;
  children?: ReactNode;
  actions?: ReactNode;
  variant?: 'elevated' | 'flat' | 'transparent';
  sticky?: boolean;
  autoHide?: boolean;
}

interface SidebarProps {
  items: SidebarItem[];
  activeItem: string;
  onItemClick: (itemId: string) => void;
  variant?: 'permanent' | 'collapsible' | 'temporary';
  collapsed?: boolean;
  onCollapsedChange?: (collapsed: boolean) => void;
}

interface SidebarItem {
  id: string;
  label: string;
  icon?: ReactNode;
  href?: string;
  badge?: string | number;
  disabled?: boolean;
  children?: SidebarItem[];
}

interface BreadcrumbsProps {
  items: Array<{ label: string; href?: string }>;
  separator?: ReactNode;
  maxItems?: number;
}

interface PaginationProps {
  page: number;
  totalPages: number;
  onChange: (page: number) => void;
  variant?: 'outlined' | 'text' | 'compact';
  showFirstLast?: boolean;
  itemsPerPage?: number;
  itemsPerPageOptions?: number[];
  onItemsPerPageChange?: (itemsPerPage: number) => void;
  totalItems?: number;
}

interface TabsProps {
  value: string;
  onChange: (value: string) => void;
  children: ReactElement<TabProps>[];
  variant?: 'underline' | 'filled' | 'outlined';
  orientation?: 'horizontal' | 'vertical';
}

interface TabProps {
  value: string;
  label: string;
  icon?: ReactNode;
  disabled?: boolean;
  children?: ReactNode;
}
```

## Dependencies

### react
Component framework

### react-router-dom
Optional integration for routing functionality

### styled-components
For component styling
