# Card Component

A flexible container component for grouping related content with consistent styling, elevation, and optional interactive states.

[@generate](../../../src/design-system/components/Card/Card.tsx)
[@test](../../../tests/components/Card.test.tsx)

## Basic Functionality

- It renders a card container with default styling
- It renders children content inside the card
- It applies consistent padding by default
- It includes subtle border by default [@test](../../../tests/components/Card.basic.test.tsx)

## Elevation / Shadow

- It renders flat card (no shadow) when elevation is "none"
- It renders subtle shadow when elevation is "low" (default)
- It renders medium shadow when elevation is "medium"
- It renders prominent shadow when elevation is "high" [@test](../../../tests/components/Card.elevation.test.tsx)

## Variants

- It renders outlined card with border and no shadow when variant is "outlined"
- It renders elevated card with shadow and no border when variant is "elevated" (default)
- It renders filled card with background color when variant is "filled" [@test](../../../tests/components/Card.variant.test.tsx)

## Interactive States

- It applies hover elevation increase when hoverable prop is true
- It changes cursor to pointer when clickable prop is true
- It applies active/pressed state when clicked
- It calls onClick handler when card is clicked
- It adds focus ring when focused (keyboard navigation) [@test](../../../tests/components/Card.interactive.test.tsx)

## Padding Options

- It renders with no padding when padding is "none"
- It renders with small padding (12px) when padding is "small"
- It renders with medium padding (16px) when padding is "medium" (default)
- It renders with large padding (24px) when padding is "large" [@test](../../../tests/components/Card.padding.test.tsx)

## Structured Content Areas

### Card Header
[@generate](../../../src/design-system/components/Card/CardHeader.tsx)

- It renders a header section with bottom border
- It displays title text prominently
- It displays optional subtitle below title
- It supports action elements on the right side (buttons, icons)
- It maintains consistent spacing [@test](../../../tests/components/Card.header.test.tsx)

### Card Body
[@generate](../../../src/design-system/components/Card/CardBody.tsx)

- It renders the main content area
- It applies appropriate padding
- It handles overflow content with scrolling when needed

### Card Footer
[@generate](../../../src/design-system/components/Card/CardFooter.tsx)

- It renders a footer section with top border
- It typically contains action buttons
- It supports left and right alignment of content
- It maintains consistent spacing [@test](../../../tests/components/Card.footer.test.tsx)

## Media Support

### Card Media
[@generate](../../../src/design-system/components/Card/CardMedia.tsx)

- It renders an image at full card width
- It maintains aspect ratio (16:9 default)
- It supports custom aspect ratios
- It handles image loading states
- It displays fallback on image error [@test](../../../tests/components/Card.media.test.tsx)

## Accessibility

- It uses semantic article element by default
- It supports custom semantic elements (section, div) via as prop
- It includes proper focus management when interactive
- It supports keyboard interaction (Enter/Space) when clickable
- It includes appropriate ARIA attributes for interactive cards [@test](../../../tests/components/Card.a11y.test.tsx)

## API

```typescript
interface CardProps {
  children: ReactNode;
  variant?: 'outlined' | 'elevated' | 'filled';
  elevation?: 'none' | 'low' | 'medium' | 'high';
  padding?: 'none' | 'small' | 'medium' | 'large';
  hoverable?: boolean;
  clickable?: boolean;
  onClick?: () => void;
  className?: string;
  as?: 'article' | 'section' | 'div';
}

interface CardHeaderProps {
  title: string;
  subtitle?: string;
  action?: ReactNode;
}

interface CardMediaProps {
  src: string;
  alt: string;
  aspectRatio?: string;
  onLoad?: () => void;
  onError?: () => void;
}

interface CardFooterProps {
  children: ReactNode;
  align?: 'left' | 'right' | 'space-between';
}
```

## Usage Example

```typescript
<Card hoverable clickable onClick={handleCardClick}>
  <CardMedia
    src="/product-image.jpg"
    alt="Product preview"
  />
  <CardHeader
    title="Product Name"
    subtitle="$29.99"
    action={<IconButton icon={<FavoriteIcon />} />}
  />
  <CardBody>
    <p>Product description goes here...</p>
  </CardBody>
  <CardFooter align="space-between">
    <Button variant="secondary">Details</Button>
    <Button variant="primary">Add to Cart</Button>
  </CardFooter>
</Card>
```

## Dependencies

### react
Component framework

### styled-components
For component styling and elevation effects
