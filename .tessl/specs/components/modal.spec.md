# Modal Component

An accessible modal dialog component with backdrop, focus management, keyboard navigation, and animation support.

[@generate](../../../src/design-system/components/Modal/Modal.tsx)
[@test](../../../tests/components/Modal.test.tsx)

## Basic Functionality

- It renders modal content when open prop is true
- It hides modal when open prop is false
- It calls onClose callback when close is requested
- It renders modal content in a portal at document body level
- It displays a semi-transparent backdrop behind the modal [@test](../../../tests/components/Modal.basic.test.tsx)

## Content Structure

- It renders a header with title when title prop is provided
- It renders a close button in the header by default
- It hides close button when showCloseButton is false
- It renders children content in the modal body
- It renders footer with action buttons when footer prop is provided [@test](../../../tests/components/Modal.content.test.tsx)

## Sizes

- It renders small modal (400px width)
- It renders medium modal (600px width) as default
- It renders large modal (800px width)
- It renders full-screen modal when fullScreen prop is true
- It adjusts to mobile viewport (full width) on small screens [@test](../../../tests/components/Modal.sizes.test.tsx)

## Closing Behavior

- It closes when clicking the backdrop (outside modal content)
- It prevents closing on backdrop click when closeOnBackdropClick is false
- It closes when pressing Escape key
- It prevents closing on Escape when closeOnEscape is false
- It closes when clicking the close button
- It prevents closing when loading prop is true [@test](../../../tests/components/Modal.closing.test.tsx)

## Focus Management

- It moves focus to modal when opened
- It focuses first focusable element inside modal by default
- It focuses element specified by initialFocus prop when provided
- It traps focus within modal (cannot tab outside)
- It returns focus to trigger element when closed
- It cycles focus from last to first element on Tab
- It cycles focus from first to last element on Shift+Tab [@test](../../../tests/components/Modal.focus.test.tsx)

## Scroll Behavior

- It locks body scroll when modal is open
- It allows modal content to scroll when content exceeds height
- It keeps header and footer fixed while scrolling body
- It restores body scroll when modal closes [@test](../../../tests/components/Modal.scroll.test.tsx)

## Animations

- It fades in backdrop on open
- It slides up modal content on open
- It animates out on close
- It supports custom animation duration
- It prevents interaction during animation [@test](../../../tests/components/Modal.animation.test.tsx)

## Accessibility

- It uses role="dialog" on modal container
- It includes aria-modal="true"
- It includes aria-labelledby pointing to title
- It includes aria-describedby pointing to content
- It announces modal opening to screen readers
- It manages focus trap correctly
- It supports Escape key to close
- It prevents background content from being focused [@test](../../../tests/components/Modal.a11y.test.tsx)

## Confirmation Modal Variant

- It renders a confirmation modal with title and message
- It displays cancel and confirm buttons
- It applies danger styling for destructive confirmations
- It disables confirm button when loading
- It shows loading spinner on confirm button when loading [@test](../../../tests/components/Modal.confirmation.test.tsx)

## Nested Modals

- It supports opening a modal from another modal
- It manages focus correctly with multiple modals
- It closes modals in correct order (last opened, first closed)
- It restores focus correctly when nested modal closes [@test](../../../tests/components/Modal.nested.test.tsx)

## API

```typescript
interface ModalProps {
  open: boolean;
  onClose: () => void;
  title?: string;
  children: ReactNode;
  footer?: ReactNode;
  size?: 'small' | 'medium' | 'large';
  fullScreen?: boolean;
  showCloseButton?: boolean;
  closeOnBackdropClick?: boolean;
  closeOnEscape?: boolean;
  loading?: boolean;
  initialFocus?: RefObject<HTMLElement>;
  className?: string;
  'aria-describedby'?: string;
}

interface ConfirmationModalProps {
  open: boolean;
  onClose: () => void;
  onConfirm: () => void | Promise<void>;
  title: string;
  message: string;
  confirmText?: string;
  cancelText?: string;
  variant?: 'default' | 'danger';
  loading?: boolean;
}
```

## Usage Example

```typescript
<Modal
  open={isOpen}
  onClose={() => setIsOpen(false)}
  title="Edit Profile"
  size="medium"
  footer={
    <>
      <Button variant="secondary" onClick={() => setIsOpen(false)}>
        Cancel
      </Button>
      <Button variant="primary" onClick={handleSave}>
        Save Changes
      </Button>
    </>
  }
>
  <ProfileForm />
</Modal>
```

## Dependencies

### react
Component framework

### react-dom
For portal functionality (createPortal)

### styled-components
For component styling and animations

### focus-trap-react
For focus management and keyboard navigation
