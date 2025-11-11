# Form Components

A comprehensive set of form input components with built-in validation, error handling, and accessibility features.

[@generate](../../../src/design-system/components/Form/index.ts)

## Text Input

[@generate](../../../src/design-system/components/Form/TextInput.tsx)
[@test](../../../tests/components/Form/TextInput.test.tsx)

### Basic Functionality
- It renders a text input with label
- It renders a textarea when multiline prop is true
- It accepts value and onChange props for controlled input
- It supports placeholder text
- It displays helper text below the input

### Input Types
- It supports type="text" for general text input
- It supports type="email" for email validation
- It supports type="password" with show/hide toggle
- It supports type="number" with step controls
- It supports type="tel" for telephone numbers
- It supports type="url" for URL input [@test](../../../tests/components/Form/TextInput.types.test.tsx)

### Validation States
- It displays error message in red when error prop is provided
- It shows error border color when in error state
- It displays success border color when success prop is true
- It shows required asterisk when required prop is true [@test](../../../tests/components/Form/TextInput.validation.test.tsx)

### Sizes
- It renders small input (32px height)
- It renders medium input (40px height) as default
- It renders large input (48px height)

### Icons and Adornments
- It renders a left icon when leftIcon prop is provided
- It renders a right icon when rightIcon prop is provided
- It renders prefix text before input value
- It renders suffix text after input value [@test](../../../tests/components/Form/TextInput.adornments.test.tsx)

### Accessibility
- It associates label with input using htmlFor and id
- It includes aria-describedby for helper text
- It includes aria-invalid when in error state
- It includes aria-required when required
- It announces error messages to screen readers [@test](../../../tests/components/Form/TextInput.a11y.test.tsx)

## Select Dropdown

[@generate](../../../src/design-system/components/Form/Select.tsx)
[@test](../../../tests/components/Form/Select.test.tsx)

### Basic Functionality
- It renders a select dropdown with label
- It accepts options array with label and value
- It handles onChange event with selected value
- It supports placeholder option
- It displays helper text below the dropdown

### Multi-Select
- It allows multiple selections when multiple prop is true
- It displays selected items as chips/tags
- It allows removing selected items individually [@test](../../../tests/components/Form/Select.multi.test.tsx)

### Search/Filter
- It provides search input to filter options when searchable prop is true
- It highlights matching text in options
- It shows "no results" message when no matches found

### Accessibility
- It uses native select for better compatibility when native prop is true
- It implements proper keyboard navigation (Arrow keys, Enter, Escape)
- It includes proper ARIA attributes (role="combobox", aria-expanded)
- It manages focus properly when opened/closed [@test](../../../tests/components/Form/Select.a11y.test.tsx)

## Checkbox

[@generate](../../../src/design-system/components/Form/Checkbox.tsx)
[@test](../../../tests/components/Form/Checkbox.test.tsx)

### Basic Functionality
- It renders a checkbox with label
- It toggles checked state on click
- It supports controlled mode with checked prop
- It supports indeterminate state for partial selection

### States
- It applies disabled styling when disabled prop is true
- It shows error styling when error prop is true
- It displays helper text or error message [@test](../../../tests/components/Form/Checkbox.states.test.tsx)

### Accessibility
- It uses semantic input type="checkbox"
- It associates label with input
- It supports keyboard interaction (Space to toggle)
- It includes proper ARIA attributes [@test](../../../tests/components/Form/Checkbox.a11y.test.tsx)

## Radio Button

[@generate](../../../src/design-system/components/Form/Radio.tsx)
[@test](../../../tests/components/Form/Radio.test.tsx)

### Basic Functionality
- It renders a radio button with label
- It renders radio group with multiple options
- It allows only one selection per group
- It supports controlled mode with value prop

### Orientation
- It renders radio buttons vertically by default
- It renders radio buttons horizontally when orientation="horizontal"

### Accessibility
- It uses semantic input type="radio"
- It groups radios with same name attribute
- It supports keyboard navigation (Arrow keys)
- It includes proper ARIA attributes (role="radiogroup") [@test](../../../tests/components/Form/Radio.a11y.test.tsx)

## Form Validation

[@generate](../../../src/design-system/components/Form/FormValidation.ts)

- It validates required fields
- It validates email format
- It validates URL format
- It validates min/max length
- It validates numeric ranges
- It validates custom regex patterns
- It returns user-friendly error messages [@test](../../../tests/components/Form/FormValidation.test.tsx)

## API Types

```typescript
interface TextInputProps {
  label: string;
  value: string;
  onChange: (value: string) => void;
  type?: 'text' | 'email' | 'password' | 'number' | 'tel' | 'url';
  placeholder?: string;
  helperText?: string;
  error?: string;
  success?: boolean;
  required?: boolean;
  disabled?: boolean;
  multiline?: boolean;
  rows?: number;
  size?: 'small' | 'medium' | 'large';
  leftIcon?: ReactNode;
  rightIcon?: ReactNode;
  prefix?: string;
  suffix?: string;
}

interface SelectProps {
  label: string;
  value: string | string[];
  onChange: (value: string | string[]) => void;
  options: Array<{ label: string; value: string }>;
  placeholder?: string;
  helperText?: string;
  error?: string;
  required?: boolean;
  disabled?: boolean;
  multiple?: boolean;
  searchable?: boolean;
  native?: boolean;
}

interface CheckboxProps {
  label: string;
  checked: boolean;
  onChange: (checked: boolean) => void;
  indeterminate?: boolean;
  disabled?: boolean;
  error?: string;
  helperText?: string;
}

interface RadioGroupProps {
  name: string;
  value: string;
  onChange: (value: string) => void;
  options: Array<{ label: string; value: string }>;
  orientation?: 'vertical' | 'horizontal';
  disabled?: boolean;
  error?: string;
}
```

## Dependencies

### react
Component framework

### styled-components
For component styling

### react-hook-form
Optional integration for form state management
