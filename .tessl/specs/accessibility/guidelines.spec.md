# Accessibility Guidelines

Comprehensive accessibility standards and best practices for creating inclusive user interfaces that comply with WCAG 2.1 Level AA.

[@generate](../../../src/design-system/accessibility/index.ts)

## Color Contrast

[@generate](../../../src/design-system/accessibility/contrast.ts)
[@test](../../../tests/accessibility/contrast.test.ts)

### Text Contrast
- It ensures normal text (< 18px) has minimum 4.5:1 contrast ratio
- It ensures large text (>= 18px or >= 14px bold) has minimum 3:1 contrast ratio
- It validates text against background colors
- It provides contrast checker utility function
- It throws warnings in development when contrast is insufficient [@test](../../../tests/accessibility/contrast.text.test.ts)

### Interactive Elements
- It ensures interactive elements have minimum 3:1 contrast against adjacent colors
- It validates button borders against backgrounds
- It validates focus indicators against backgrounds
- It validates icon colors against backgrounds [@test](../../../tests/accessibility/contrast.interactive.test.ts)

### Color Independence
- It never uses color as the only means of conveying information
- It provides text labels or icons alongside color indicators
- It uses patterns or shapes in addition to color for charts
- It provides alternative text descriptions [@test](../../../tests/accessibility/contrast.independence.test.ts)

## Keyboard Navigation

[@generate](../../../src/design-system/accessibility/keyboard.ts)
[@test](../../../tests/accessibility/keyboard.test.ts)

### Focus Management
- It ensures all interactive elements are keyboard accessible
- It provides visible focus indicators for all focusable elements
- It maintains logical focus order following DOM structure
- It traps focus within modals and dialogs
- It returns focus to trigger element when closing overlays [@test](../../../tests/accessibility/keyboard.focus.test.ts)

### Keyboard Shortcuts
- It supports Tab to move forward through focusable elements
- It supports Shift+Tab to move backward through focusable elements
- It supports Enter to activate buttons and links
- It supports Space to activate buttons and toggle checkboxes
- It supports Arrow keys for navigation in lists, tabs, and menus
- It supports Escape to close modals, dropdowns, and overlays
- It supports Home/End to jump to first/last item in lists [@test](../../../tests/accessibility/keyboard.shortcuts.test.ts)

### Skip Links
- It provides "Skip to main content" link at page top
- It allows keyboard users to bypass repetitive navigation
- It becomes visible on focus [@test](../../../tests/accessibility/keyboard.skip.test.ts)

## Screen Reader Support

[@generate](../../../src/design-system/accessibility/screenReader.ts)
[@test](../../../tests/accessibility/screenReader.test.ts)

### Semantic HTML
- It uses semantic HTML elements (header, nav, main, footer, article)
- It uses heading hierarchy properly (h1, h2, h3, etc.)
- It uses button elements for actions, not div or span
- It uses anchor elements for navigation
- It uses list elements (ul, ol) for lists [@test](../../../tests/accessibility/screenReader.semantic.test.ts)

### ARIA Attributes
- It uses aria-label for icon-only buttons
- It uses aria-labelledby to associate labels with controls
- It uses aria-describedby for additional descriptions
- It uses aria-expanded for collapsible sections
- It uses aria-selected for selectable items
- It uses aria-current for current page/step indicators
- It uses aria-live for dynamic content updates
- It uses aria-hidden to hide decorative elements [@test](../../../tests/accessibility/screenReader.aria.test.ts)

### Live Regions
- It announces loading states with aria-live="polite"
- It announces errors immediately with aria-live="assertive"
- It announces form validation errors
- It announces success messages after actions [@test](../../../tests/accessibility/screenReader.live.test.ts)

### Alternative Text
- It provides alt text for all informative images
- It uses empty alt="" for decorative images
- It describes chart data in text for screen readers
- It provides captions or transcripts for video/audio content [@test](../../../tests/accessibility/screenReader.alt.test.ts)

## Forms and Input

[@generate](../../../src/design-system/accessibility/forms.ts)
[@test](../../../tests/accessibility/forms.test.ts)

### Labels
- It associates every input with a visible label
- It uses label element with for attribute
- It uses aria-label when visible label is not possible
- It marks required fields clearly (not just with color) [@test](../../../tests/accessibility/forms.labels.test.ts)

### Error Handling
- It validates forms accessibly
- It announces errors to screen readers
- It provides clear, specific error messages
- It indicates which field has an error
- It moves focus to first error on submission [@test](../../../tests/accessibility/forms.errors.test.ts)

### Input Instructions
- It provides input format examples (e.g., "MM/DD/YYYY")
- It explains validation requirements upfront
- It uses aria-describedby for additional instructions
- It shows character count for limited inputs [@test](../../../tests/accessibility/forms.instructions.test.ts)

### Autocomplete
- It uses autocomplete attribute for common inputs
- It supports autofill for name, email, address, phone, etc.
- It improves efficiency for users with cognitive disabilities [@test](../../../tests/accessibility/forms.autocomplete.test.ts)

## Motion and Animation

[@generate](../../../src/design-system/accessibility/motion.ts)
[@test](../../../tests/accessibility/motion.test.ts)

### Reduced Motion
- It respects prefers-reduced-motion media query
- It disables animations when user prefers reduced motion
- It provides instant transitions instead of animations
- It removes parallax scrolling effects [@test](../../../tests/accessibility/motion.reduced.test.ts)

### Animation Guidelines
- It keeps animations under 5 seconds
- It avoids flashing content faster than 3 times per second
- It provides pause controls for auto-playing content
- It allows users to disable animations [@test](../../../tests/accessibility/motion.guidelines.test.ts)

## Touch Targets

[@generate](../../../src/design-system/accessibility/touch.ts)
[@test](../../../tests/accessibility/touch.test.ts)

### Target Size
- It ensures interactive elements are at least 44x44px
- It provides adequate spacing between touch targets (8px minimum)
- It increases target size on mobile devices
- It uses larger targets for primary actions [@test](../../../tests/accessibility/touch.size.test.ts)

## Responsive and Zoom

[@test](../../../tests/accessibility/zoom.test.ts)

### Zoom Support
- It supports browser zoom up to 200% without content loss
- It uses relative units (rem, em) instead of fixed pixels
- It ensures text remains readable when zoomed
- It prevents horizontal scrolling when zoomed
- It maintains functionality at different zoom levels

### Text Resize
- It allows text to be resized up to 200%
- It maintains layout when text size increases
- It doesn't clip or overlap content when text grows

## Testing Utilities

[@generate](../../../src/design-system/accessibility/testing.ts)
[@test](../../../tests/accessibility/testing.test.ts)

- It provides automated accessibility testing with axe-core
- It checks for common accessibility violations
- It validates ARIA usage
- It tests keyboard navigation paths
- It validates color contrast programmatically
- It generates accessibility reports [@test](../../../tests/accessibility/testing.automated.test.ts)

## Documentation Templates

[@generate](../../../src/design-system/accessibility/docs.ts)

- It provides accessibility documentation template for each component
- It includes keyboard shortcuts reference
- It lists ARIA attributes used
- It documents screen reader behavior
- It provides testing checklist

## API

```typescript
interface ContrastChecker {
  check(foreground: string, background: string): {
    ratio: number;
    AA: boolean;
    AAA: boolean;
  };
  getAccessibleColor(
    color: string,
    background: string,
    level: 'AA' | 'AAA'
  ): string;
}

interface KeyboardHandler {
  onKeyDown(event: KeyboardEvent): void;
  onKeyUp(event: KeyboardEvent): void;
  trapFocus(container: HTMLElement): () => void;
  manageFocus(element: HTMLElement): void;
}

interface A11yTest {
  runTests(component: ReactElement): Promise<A11yViolation[]>;
  checkContrast(element: HTMLElement): ContrastResult[];
  checkKeyboard(element: HTMLElement): KeyboardResult[];
  generateReport(): string;
}
```

## Usage Example

```typescript
import { ContrastChecker, KeyboardHandler } from './accessibility';

// Check contrast
const checker = new ContrastChecker();
const result = checker.check('#666666', '#FFFFFF');
if (!result.AA) {
  console.warn('Insufficient contrast ratio');
}

// Manage keyboard navigation
const handler = new KeyboardHandler();
handler.trapFocus(modalRef.current);
```

## Compliance Checklist

### WCAG 2.1 Level AA Requirements
- [ ] All images have appropriate alt text
- [ ] Color contrast meets 4.5:1 ratio (normal text) or 3:1 (large text)
- [ ] All functionality is keyboard accessible
- [ ] Focus indicators are visible
- [ ] Forms have associated labels
- [ ] Error messages are clear and accessible
- [ ] Headings are used in correct order
- [ ] Links have descriptive text
- [ ] Content is responsive and works at 200% zoom
- [ ] No content flashes more than 3 times per second
- [ ] Motion respects prefers-reduced-motion
- [ ] Interactive elements are at least 44x44px

## Dependencies

### axe-core
Automated accessibility testing engine

### @testing-library/react
Accessibility-focused testing utilities

### react
For React-specific accessibility features
