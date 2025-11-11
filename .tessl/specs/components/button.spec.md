# Terminal Button Component

A command-line inspired button component with ASCII borders, phosphor glow, terminal prompts, and retro computer interactions.

[@generate](../../../src/design-system/components/Button/Button.tsx)
[@test](../../../tests/components/Button.test.tsx)

## Variants - Terminal Styles

- It renders primary button with solid phosphor background and terminal900 text
- It renders secondary button with phosphor500 border, terminal900 background, phosphor400 text
- It renders ghost button with no background, only phosphor400 text with glow
- It renders danger button with error color border and text (#FF5722)
- It renders success button with success color (#4CAF50) [@test](../../../tests/components/Button.variant.test.tsx)

## Visual Style - ASCII Aesthetic

- It uses monospace font (IBM Plex Mono) for all text
- It renders text in UPPERCASE by default
- It displays ASCII box-drawing border: ┌─ BUTTON ─┐
- It shows terminal prompt prefix: > EXECUTE
- It displays blinking cursor suffix: EXECUTE _
- It applies sharp corners (border-radius: 0)
- It uses phosphor glow on hover: box-shadow: 0 0 10px phosphorGlow [@test](../../../tests/components/Button.visual.test.tsx)

## Sizes - Character Grid Based

- It renders small button (height: 32px, padding: 0.5rem 0.75rem)
- It renders medium button (height: 40px, padding: 0.75rem 1rem) as default
- It renders large button (height: 48px, padding: 1rem 1.5rem)
- It maintains character grid alignment (8px multiples) [@test](../../../tests/components/Button.size.test.tsx)

## States - Terminal Feedback

### Normal State
- It displays with phosphor500 border
- It shows text with letter-spacing: 0.5px
- It has subtle phosphor glow: 0 0 5px phosphorGlow

### Hover State
- It increases phosphor glow: 0 0 15px phosphorGlow
- It adds text-shadow: 0 0 5px phosphorGlow
- It brightens border to phosphor400
- It applies stepped transition (steps(4), 100ms)
- It changes cursor suffix to block: █ [@test](../../../tests/components/Button.hover.test.tsx)

### Active/Pressed State
- It applies inset glow: inset 0 0 10px phosphorBloom
- It shifts content 1px down and right (mechanical press)
- It shows stronger text glow
- It uses stepped animation for press effect [@test](../../../tests/components/Button.active.test.tsx)

### Disabled State
- It renders with terminal600 border (dark gray)
- It displays terminal500 text (muted gray)
- It removes all glow effects
- It prevents interaction
- It shows [DISABLED] suffix [@test](../../../tests/components/Button.disabled.test.tsx)

### Loading State
- It displays compilation-style loader: [▓▓▓▓░░░░] 50%
- It animates progress bar with stepped transition
- It shows "PROCESSING..." text
- It disables interaction while loading
- It updates progress percentage [@test](../../../tests/components/Button.loading.test.tsx)

## Terminal Prompt Styling

### Prefix Options
- It supports > prefix (default bash-style)
- It supports $ prefix (terminal user prompt)
- It supports :: prefix (command marker)
- It supports # prefix (root/admin) [@test](../../../tests/components/Button.prefix.test.tsx)

### Command-Style Labels
- It renders as command: [CTRL+S] SAVE
- It shows keyboard shortcut: [ESC] CANCEL
- It displays status: [✓] SUCCESS
- It shows error: [✗] FAILED [@test](../../../tests/components/Button.command.test.tsx)

## Icon Support - ASCII Icons

- It renders ASCII icon on left: ▶ PLAY
- It renders ASCII icon on right: NEXT ►
- It renders icon-only button: [▶]
- It maintains proper spacing (0.5rem gap)
- It supports these ASCII icons:
  - ▶ Play/Execute
  - ■ Stop
  - ✓ Success/Confirm
  - ✗ Error/Cancel
  - ⚙ Settings
  - ☰ Menu
  - ⚡ Power/Fast [@test](../../../tests/components/Button.icon.test.tsx)

## Accessibility

- It uses semantic button element
- It includes aria-label for icon-only or command buttons
- It sets aria-disabled="true" when disabled
- It sets aria-busy="true" when loading
- It supports keyboard navigation (Enter and Space)
- It shows focus ring with double phosphor glow
- It announces state changes to screen readers
- It maintains 4.5:1 contrast ratio (phosphor400 on terminal900) [@test](../../../tests/components/Button.a11y.test.tsx)

## Keyboard Shortcuts

- It displays keyboard shortcut in brackets: [CTRL+S]
- It responds to keyboard shortcut when specified
- It shows shortcut hint on focus
- It supports common shortcuts (Enter, Esc, Ctrl+Key, etc.) [@test](../../../tests/components/Button.keyboard.test.tsx)

## Full Width

- It expands to full container width when fullWidth prop is true
- It maintains ASCII border styling at full width

## Animation Effects

### Compilation Loading
```
[          ] 0%  COMPILING...
[▓         ] 10% COMPILING...
[▓▓▓       ] 30% COMPILING...
[▓▓▓▓▓     ] 50% COMPILING...
[▓▓▓▓▓▓▓▓  ] 80% COMPILING...
[▓▓▓▓▓▓▓▓▓▓] 100% COMPLETE ✓
```
[@test](../../../tests/components/Button.compilation.test.tsx)

### Glitch Effect
- It applies brief glitch on error state
- It shows RGB channel separation (1-2px offset)
- It lasts 200ms with stepped animation [@test](../../../tests/components/Button.glitch.test.tsx)

### Typewriter Effect
- It types out button text character by character on mount
- It uses 50ms per character
- It shows blinking cursor during typing [@test](../../../tests/components/Button.typewriter.test.tsx)

## Custom Styling

- It accepts className prop for additional styles
- It forwards ref to underlying button element
- It accepts standard button HTML attributes (type, onClick, etc.)
- It maintains terminal aesthetic regardless of custom styles

## API

```typescript
interface TerminalButtonProps {
  variant?: 'primary' | 'secondary' | 'ghost' | 'danger' | 'success';
  size?: 'small' | 'medium' | 'large';
  disabled?: boolean;
  loading?: boolean;
  loadingProgress?: number; // 0-100
  prefix?: '>' | '$' | '::' | '#' | false;
  leftIcon?: ASCIIIcon;
  rightIcon?: ASCIIIcon;
  icon?: ASCIIIcon; // Icon-only mode
  fullWidth?: boolean;
  uppercase?: boolean; // Default true
  showCursor?: boolean; // Blinking cursor suffix, default true
  keyboardShortcut?: string; // e.g., "CTRL+S"
  glitchOnError?: boolean; // Glitch animation on error
  typewriterEffect?: boolean; // Reveal text with typewriter
  type?: 'button' | 'submit' | 'reset';
  onClick?: (event: MouseEvent) => void;
  children?: ReactNode;
  className?: string;
  'aria-label'?: string;
}

type ASCIIIcon = '▶' | '■' | '✓' | '✗' | '⚙' | '☰' | '⚡' | '◄' | '►' | '▲' | '▼';
```

## Usage Examples

```typescript
// Primary action with prompt
<TerminalButton variant="primary" prefix=">">
  EXECUTE
</TerminalButton>
// Renders: ┌─ > EXECUTE _ ─┐

// With keyboard shortcut
<TerminalButton keyboardShortcut="CTRL+S">
  SAVE
</TerminalButton>
// Renders: ┌─ [CTRL+S] SAVE _ ─┐

// Loading with progress
<TerminalButton loading loadingProgress={65}>
  BUILD
</TerminalButton>
// Renders: ┌─ [▓▓▓▓▓▓░░░░] 65% BUILDING... ─┐

// Icon button
<TerminalButton icon="▶" aria-label="Play" />
// Renders: ┌─ [▶] ─┐

// Danger with typewriter
<TerminalButton
  variant="danger"
  typewriterEffect
  prefix="#"
>
  DELETE ALL
</TerminalButton>
// Types out: ┌─ # DELETE ALL _ ─┐
```

## CSS/Styled Components Structure

```typescript
const TerminalButton = styled.button`
  /* Base terminal styling */
  font-family: 'IBM Plex Mono', monospace;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  border: 2px solid ${props => props.theme.colors.phosphor[500]};
  border-radius: 0;
  background: ${props => props.theme.colors.terminal[900]};
  color: ${props => props.theme.colors.phosphor[400]};

  /* Phosphor glow */
  box-shadow: 0 0 5px ${props => props.theme.colors.effects.phosphorGlow};
  text-shadow: 0 0 3px ${props => props.theme.colors.effects.phosphorGlow};

  /* Stepped transitions */
  transition: all 100ms steps(4);

  /* Hover state */
  &:hover:not(:disabled) {
    box-shadow: 0 0 15px ${props => props.theme.colors.effects.phosphorGlow};
    text-shadow: 0 0 8px ${props => props.theme.colors.effects.phosphorGlow};
    border-color: ${props => props.theme.colors.phosphor[400]};
  }

  /* Active state */
  &:active:not(:disabled) {
    box-shadow: inset 0 0 10px ${props => props.theme.colors.effects.phosphorBloom};
    transform: translate(1px, 1px);
  }

  /* Focus state */
  &:focus-visible {
    outline: none;
    box-shadow:
      0 0 10px ${props => props.theme.colors.effects.phosphorGlow},
      0 0 20px ${props => props.theme.colors.effects.phosphorGlow};
  }

  /* Disabled state */
  &:disabled {
    border-color: ${props => props.theme.colors.terminal[600]};
    color: ${props => props.theme.colors.terminal[500]};
    box-shadow: none;
    text-shadow: none;
    cursor: not-allowed;
  }
`;
```

## Dependencies

### react
Component framework

### styled-components
For terminal styling, phosphor glow, and CRT effects

### @fontsource/ibm-plex-mono
Monospace font for button text
