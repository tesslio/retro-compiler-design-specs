# Terminal Interaction Patterns

Command-line style interactions including terminal prompts, compilation animations, progress bars, typewriter effects, and keyboard-driven patterns.

[@generate](../../../src/design-system/effects/terminal/index.ts)
[@test](../../../tests/effects/terminal.test.ts)

## Terminal Prompts

[@generate](../../../src/design-system/effects/terminal/Prompts.ts)
[@test](../../../tests/effects/terminal/prompts.test.ts)

### Prompt Styles
- It renders bash-style prompt: > command
- It renders user prompt: $ command
- It renders root prompt: # command (red/danger)
- It renders command marker: :: command
- It renders path prompt: ~/path $  command
- It renders timestamped: [12:34:56] > command [@test](../../../tests/effects/terminal/prompts.styles.test.ts)

### Prompt Behaviors
- It shows blinking cursor after prompt: > _
- It animates cursor at 530ms interval
- It accepts text input in terminal style
- It displays command history (up/down arrows)
- It provides autocomplete suggestions [@test](../../../tests/effects/terminal/prompts.behavior.test.ts)

## Compilation Progress Bars

[@generate](../../../src/design-system/effects/terminal/ProgressBar.tsx)
[@test](../../../tests/effects/terminal/progress-bar.test.tsx)

### Block Character Progress
- It renders empty bar: [░░░░░░░░░░] 0%
- It fills with blocks: [▓▓▓▓▓░░░░░] 50%
- It completes: [▓▓▓▓▓▓▓▓▓▓] 100%
- It animates with stepped transition
- It updates smoothly on progress change [@test](../../../tests/effects/terminal/progress-bar.blocks.test.tsx)

### Progress Variants
```
Solid blocks: [████████░░] 80%
Light shade:  [▒▒▒▒▒▒▒▒░░] 80%
Medium shade: [▓▓▓▓▓▓▓▓░░] 80%
Arrows:       [>>>>>>>>  ] 80%
Dots:         [••••••••··] 80%
Equals:       [========  ] 80%
```
[@test](../../../tests/effects/terminal/progress-bar.variants.test.tsx)

### Status Messages
- It displays stage labels: "Compiling..."
- It shows completion message: "Build complete ✓"
- It indicates errors: "Build failed ✗"
- It updates label during progress
- It displays elapsed time: [2.3s] [@test](../../../tests/effects/terminal/progress-bar.status.test.tsx)

### Multi-Stage Compilation
```
[▓▓▓▓▓▓▓▓▓▓] Lexical analysis... [OK]
[▓▓▓▓▓▓▓▓▓▓] Syntax parsing...   [OK]
[▓▓▓▓░░░░░░] Semantic analysis... 40%
[░░░░░░░░░░] Code generation...   0%
[░░░░░░░░░░] Linking...           0%
```
[@test](../../../tests/effects/terminal/progress-bar.stages.test.tsx)

## Spinner Animations

[@generate](../../../src/design-system/effects/terminal/Spinner.tsx)
[@test](../../../tests/effects/terminal/spinner.test.tsx)

### Spinner Types
```
Line:   |  /  -  \
Braille: ⠋ ⠙ ⠹ ⠸ ⠼ ⠴ ⠦ ⠧ ⠇ ⠏
Dots:    ⠁ ⠂ ⠄ ⡀ ⢀ ⠠ ⠐ ⠈
Arrows:  ← ↖ ↑ ↗ → ↘ ↓ ↙
Block:   ▖ ▘ ▝ ▗
Circle:  ◐ ◓ ◑ ◒
```
[@test](../../../tests/effects/terminal/spinner.types.test.tsx)

### Spinner Behaviors
- It rotates at 80ms intervals (stepped)
- It shows with loading text: ⠋ Loading...
- It positions inline or block
- It stops on completion [@test](../../../tests/effects/terminal/spinner.behavior.test.tsx)

## Typewriter Effect

[@generate](../../../src/design-system/effects/terminal/Typewriter.tsx)
[@test](../../../tests/effects/terminal/typewriter.test.tsx)

### Character-by-Character
- It reveals text one character at a time
- It types at 50ms per character (configurable)
- It shows blinking cursor during typing
- It supports variable typing speed
- It pauses on punctuation (100ms) [@test](../../../tests/effects/terminal/typewriter.chars.test.tsx)

### Line-by-Line
- It reveals complete lines sequentially
- It waits 500ms between lines
- It scrolls previous lines up
- It simulates terminal output [@test](../../../tests/effects/terminal/typewriter.lines.test.tsx)

### Advanced Features
- It supports typing sound effects (optional)
- It allows interruption (skip to end)
- It handles backspace animation
- It supports error/correction animation
- It provides callbacks on complete [@test](../../../tests/effects/terminal/typewriter.advanced.test.tsx)

## Command Output

[@generate](../../../src/design-system/effects/terminal/CommandOutput.tsx)
[@test](../../../tests/effects/terminal/command-output.test.tsx)

### Success Output
```
> npm install
✓ Packages installed successfully
✓ Dependencies resolved
✓ Build complete
```
[@test](../../../tests/effects/terminal/command-output.success.test.tsx)

### Error Output
```
> npm build
✗ ERROR: Build failed
  at compile (index.ts:42:15)

Exit code: 1
```
[@test](../../../tests/effects/terminal/command-output.error.test.tsx)

### Warning Output
```
> npm test
⚠ Warning: Deprecation notice
⚠ 3 tests have warnings
✓ 47 tests passed
```
[@test](../../../tests/effects/terminal/command-output.warning.test.tsx)

## Keyboard Shortcut Display

[@generate](../../../src/design-system/effects/terminal/KeyboardShortcuts.tsx)
[@test](../../../tests/effects/terminal/shortcuts.test.tsx)

### Shortcut Formatting
- It displays as: [CTRL+S] SAVE
- It renders as: [ESC] CANCEL
- It shows as: [ENTER] SUBMIT
- It formats: [CTRL+SHIFT+P] COMMAND PALETTE
- It uses monospace and uppercase [@test](../../../tests/effects/terminal/shortcuts.format.test.tsx)

### Shortcut Hints
- It shows on focus: "Press [CTRL+ENTER] to submit"
- It displays in tooltips with terminal styling
- It animates in with typewriter effect
- It fades out after 3 seconds [@test](../../../tests/effects/terminal/shortcuts.hints.test.tsx)

### Key Visualization
- It renders individual keys: [K] [E] [Y]
- It shows held keys with glow effect
- It animates key press (inset shadow)
- It displays key combinations visually [@test](../../../tests/effects/terminal/shortcuts.visual.test.tsx)

## Line Numbers

[@generate](../../../src/design-system/effects/terminal/LineNumbers.tsx)
[@test](../../../tests/effects/terminal/line-numbers.test.tsx)

### Display Format
```
001 │ First line
002 │ Second line
003 │ Third line
```
[@test](../../../tests/effects/terminal/line-numbers.format.test.tsx)

### Interactive Features
- It highlights current line on hover
- It shows line number in terminal400 color
- It uses separator character: │
- It aligns to character grid
- It supports scrollable content [@test](../../../tests/effects/terminal/line-numbers.interactive.test.tsx)

## Command History

[@generate](../../../src/design-system/effects/terminal/CommandHistory.tsx)
[@test](../../../tests/effects/terminal/history.test.tsx)

### History Navigation
- It stores previous commands
- It navigates with up/down arrows
- It shows history in dropdown
- It supports search/filter
- It persists to localStorage [@test](../../../tests/effects/terminal/history.navigation.test.tsx)

### History Display
```
> command1
> command2
> command3
> _
```
[@test](../../../tests/effects/terminal/history.display.test.tsx)

## Terminal Notifications

[@generate](../../../src/design-system/effects/terminal/Notifications.tsx)
[@test](../../../tests/effects/terminal/notifications.test.tsx)

### Notification Types
```
[INFO] System message here
[SUCCESS] ✓ Operation completed
[WARNING] ⚠ Potential issue detected
[ERROR] ✗ Critical failure
```
[@test](../../../tests/effects/terminal/notifications.types.test.tsx)

### Notification Behavior
- It slides in from top with stepped animation
- It auto-dismisses after 5 seconds
- It stacks multiple notifications
- It includes dismiss button: [X]
- It uses terminal styling with borders [@test](../../../tests/effects/terminal/notifications.behavior.test.tsx)

## ASCII Art Decorations

[@generate](../../../src/design-system/effects/terminal/ASCIIArt.ts)
[@test](../../../tests/effects/terminal/ascii-art.test.ts)

### Border Characters
```
Box:    ┌─┬─┐
        ├─┼─┤
        └─┴─┘

Heavy:  ┏━┳━┓
        ┣━╋━┫
        ┗━┻━┛

Double: ╔═╦═╗
        ╠═╬═╣
        ╚═╩═╝
```
[@test](../../../tests/effects/terminal/ascii-art.borders.test.ts)

### Dividers
```
═══════════════════════════
───────────────────────────
▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀▀
━━━━━━━━━━━━━━━━━━━━━━━━━━━
╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌
```
[@test](../../../tests/effects/terminal/ascii-art.dividers.test.ts)

### Icons
```
Status:  ✓ ✗ ⚠ ⚡
Actions: ▶ ■ ◄ ►
UI:      ☰ ⚙ ⚡ ▲ ▼
```
[@test](../../../tests/effects/terminal/ascii-art.icons.test.ts)

## Blinking Cursor

[@generate](../../../src/design-system/effects/terminal/Cursor.tsx)
[@test](../../../tests/effects/terminal/cursor.test.tsx)

### Cursor Styles
- It renders underscore: _
- It renders block: █
- It renders vertical bar: |
- It blinks at 530ms interval
- It stops blinking when inactive [@test](../../../tests/effects/terminal/cursor.styles.test.tsx)

### Cursor Positioning
- It positions after text content
- It follows typing animation
- It indicates input focus
- It shows in terminal prompts [@test](../../../tests/effects/terminal/cursor.position.test.tsx)

## Terminal Input Field

[@generate](../../../src/design-system/effects/terminal/Input.tsx)
[@test](../../../tests/effects/terminal/input.test.tsx)

### Input Styling
```
> user@terminal: value_
$ password: ••••••_
:: command: help_
```
[@test](../../../tests/effects/terminal/input.styling.test.tsx)

### Input Features
- It uses monospace font
- It shows blinking cursor at caret position
- It displays character count: [42/80]
- It highlights syntax when applicable
- It provides autocomplete dropdown [@test](../../../tests/effects/terminal/input.features.test.tsx)

## API

```typescript
// Progress Bar
interface TerminalProgressBarProps {
  progress: number; // 0-100
  variant?: 'blocks' | 'arrows' | 'dots' | 'equals';
  status?: string; // "Compiling..."
  showPercent?: boolean;
  showTime?: boolean;
}

// Typewriter
interface TypewriterProps {
  text: string | string[];
  speed?: number; // ms per character
  onComplete?: () => void;
  skipable?: boolean;
  soundEnabled?: boolean;
}

// Command Output
interface CommandOutputProps {
  command: string;
  output: string[];
  status: 'success' | 'error' | 'warning';
  exitCode?: number;
}

// Keyboard Shortcut
interface KeyboardShortcutProps {
  keys: string[]; // ['CTRL', 'S']
  action: string; // "SAVE"
  hint?: boolean; // Show hint text
}
```

## Dependencies

### react
For interactive terminal components

### styled-components
For terminal styling and animations

### use-sound
Optional for typing sound effects
