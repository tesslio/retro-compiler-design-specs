# Retro Compiler Design System

> A nostalgic design system recreating the look and feel of vintage terminals and early compilers - complete with greyish-green phosphor colors, monospace typography, ASCII borders, and authentic CRT screen effects.

---

## 🖥️ Features

- **Terminal Aesthetic**: Monochrome green phosphor display with CRT effects
- **Programming-First**: Monospace fonts everywhere (IBM Plex Mono, JetBrains Mono)
- **ASCII Art**: Box-drawing characters instead of smooth borders: `┌─┐│└─┘`
- **Compiler Animations**: Progress bars with block characters `[▓▓▓▓░░░░]`
- **Keyboard-Driven**: Every action shows keyboard shortcuts `[CTRL+S]`
- **CRT Effects**: Scanlines, phosphor glow, screen curvature, glitch animations
- **Retro Computing**: Authentic old-school compiler and terminal vibes

---

## 📦 Installation

### From Local Directory
```bash
tessl registry add file:///home/p/IdeaProjects/tessl-workspace
```

### From Git (after pushing)
```bash
tessl registry add git+https://github.com/your-username/retro-compiler-design-system.git
```

### From NPM (after publishing)
```bash
npm install @your-username/retro-compiler-design-system
tessl registry add npm:@your-username/retro-compiler-design-system
```

---

## 🚀 Quick Start

### 1. Install the spec in your Tessl project
```bash
cd your-tessl-project
tessl registry add file:///home/p/IdeaProjects/tessl-workspace
```

### 2. Reference in your KNOWLEDGE.md
```markdown
[@use](.tessl/usage-specs/retro-compiler-design-system/design-system.spec.md)
```

### 3. Use in your specs
```markdown
# My App Spec

[@use](.tessl/usage-specs/retro-compiler-design-system/design-system.spec.md)

## Button
- It uses the retro terminal button from design system
[@generate](./src/components/Button.tsx)
```

---

## 🎨 Color Palette

### Phosphor Green (Primary)
- `phosphor900`: `#0F380F` - Deep background
- `phosphor500`: `#43A047` - Base color, active states
- `phosphor400`: `#66BB6A` - Bright text
- `phosphor200`: `#A5D6A7` - Muted elements

### Terminal Monochrome (Neutral)
- `terminal900`: `#0A0A0A` - Pure black background
- `terminal600`: `#404040` - Borders
- `terminal400`: `#999999` - Secondary text
- `terminal50`: `#FAFAFA` - Pure white text

---

## 🧩 Components

| Component | Description |
|-----------|-------------|
| **Button** | Terminal-style buttons with ASCII borders |
| **Form** | Input fields with terminal prompts |
| **Modal** | Dialogs with CRT styling |
| **Card** | Container with ASCII borders |
| **Navigation** | Terminal-style nav components |
| **CRT Effects** | Scanlines, glow, curvature |
| **Terminal Interactions** | Prompts, progress bars, typewriter |

---

## 💡 Usage Example

```typescript
// Terminal Button
<TerminalButton
  variant="primary"
  prefix=">"
  keyboardShortcut="CTRL+S"
>
  SAVE
</TerminalButton>
// Renders: ┌─ [CTRL+S] > SAVE _ ─┐

// Progress Bar
<ProgressBar progress={65} status="COMPILING..." />
// Renders: [▓▓▓▓▓▓░░░░] 65% COMPILING...
```

---

## 📚 Documentation

Full specs available in `.tessl/specs/`:
- `design-system.spec.md` - Main entry point
- `components/` - All component specs
- `theme/` - Colors, fonts, spacing
- `effects/` - CRT and terminal effects
- `accessibility/` - A11y guidelines

---

## 🛠️ Dependencies

- React ^18.0.0
- styled-components ^6.0.0
- @fontsource/ibm-plex-mono ^5.0.0
- @fontsource/jetbrains-mono ^5.0.0

---

## ♿ Accessibility

- ✅ WCAG 2.1 AA compliant
- ✅ Keyboard navigation
- ✅ Screen reader compatible
- ✅ Respects `prefers-reduced-motion`

---

## 📄 License

MIT License

---

**Made with ❤️ and nostalgia for the golden age of computing**

```
┌─────────────────────────────────────────┐
│ > RETRO COMPILER DESIGN SYSTEM          │
│                                         │
│ [▓▓▓▓▓▓▓▓▓▓] Ready to use ✓             │
└─────────────────────────────────────────┘
```
