# Retro Terminal Theme System

A terminal-inspired theming system featuring greyish-green phosphor colors, monospace programming fonts, and classic CRT display aesthetics.

[@generate](../../../src/design-system/theme/index.ts)
[@test](../../../tests/theme/theme.test.ts)

## Color Palette - Phosphor Green

[@generate](../../../src/design-system/theme/colors.ts)

### Terminal Green Palette (Primary)
- It defines phosphor900: #0F380F (deep forest background - darkest terminal)
- It defines phosphor800: #1B5E20 (dark terminal green)
- It defines phosphor700: #2E7D32 (base terminal green)
- It defines phosphor600: #388E3C (standard green)
- It defines phosphor500: #43A047 (active/highlight green - base color)
- It defines phosphor400: #66BB6A (bright terminal text)
- It defines phosphor300: #81C784 (hover state green)
- It defines phosphor200: #A5D6A7 (muted green)
- It defines phosphor100: #C8E6C9 (background tint)
- It defines phosphor50: #E8F5E9 (subtle highlight)
- It defines phosphor25: #F1F8E9 (near-white green tint) [@test](../../../tests/theme/colors.phosphor.test.ts)

### Monochrome Terminal (Neutral)
- It defines terminal900: #0A0A0A (pure black background)
- It defines terminal800: #1A1A1A (dark background)
- It defines terminal700: #2A2A2A (elevated background)
- It defines terminal600: #404040 (border color)
- It defines terminal500: #666666 (disabled text)
- It defines terminal400: #999999 (secondary text)
- It defines terminal300: #CCCCCC (muted text)
- It defines terminal200: #E0E0E0 (light text)
- It defines terminal100: #F0F0F0 (bright text)
- It defines terminal50: #FAFAFA (pure white text) [@test](../../../tests/theme/colors.terminal.test.ts)

### Semantic Colors (Retro Computer Style)
- It defines success: #4CAF50 (brighter phosphor green)
- It defines error: #FF5722 (amber/red terminal color)
- It defines warning: #FFB000 (amber terminal warning)
- It defines info: #00BCD4 (cyan terminal info)
- It defines amber: #FFA726 (classic amber monitor alternative) [@test](../../../tests/theme/colors.semantic.test.ts)

### Special Effect Colors
- It defines phosphorGlow: rgba(67, 160, 71, 0.6) (for text-shadow glow)
- It defines phosphorBloom: rgba(67, 160, 71, 0.3) (for box-shadow bloom)
- It defines scanlineOverlay: rgba(0, 0, 0, 0.25) (for CRT scanlines)
- It defines crtVignette: radial-gradient(ellipse, transparent 60%, rgba(0,0,0,0.7)) [@test](../../../tests/theme/colors.effects.test.ts)

### Contrast Requirements
- It ensures phosphor400 on terminal900 meets WCAG AA (4.5:1)
- It ensures phosphor500 on terminal800 meets WCAG AA
- It validates all text/background combinations for accessibility
- It provides high contrast mode with phosphor300 on pure black [@test](../../../tests/theme/colors.contrast.test.ts)

## Typography - Programming Fonts Only

[@generate](../../../src/design-system/theme/typography.ts)
[@test](../../../tests/theme/typography.test.ts)

### Font Families (Monospace Only)
- It defines primary font: 'IBM Plex Mono', 'Courier New', monospace
- It defines alternative font: 'JetBrains Mono', 'Consolas', monospace
- It defines classic font: 'Source Code Pro', 'Monaco', monospace
- It defines fallback: 'Courier New', Courier, monospace
- It NEVER uses sans-serif or serif fonts
- It loads fonts via @fontsource packages [@test](../../../tests/theme/typography.fonts.test.ts)

### Font Sizes (Terminal-Appropriate)
- It defines xs: 0.7rem (11.2px) for small labels
- It defines sm: 0.8rem (12.8px) for secondary text
- It defines base: 0.875rem (14px) for body text (terminal standard)
- It defines md: 1rem (16px) for emphasized text
- It defines lg: 1.125rem (18px) for section headers
- It defines xl: 1.25rem (20px) for titles
- It defines 2xl: 1.5rem (24px) for main headings
- It defines 3xl: 2rem (32px) for hero text [@test](../../../tests/theme/typography.sizes.test.ts)

### Font Weights (Limited Range for Monospace)
- It defines regular: 400 (default)
- It defines medium: 500 (slightly emphasized)
- It defines bold: 700 (strong emphasis)
- It does NOT use thin, light, or extrabold (breaks monospace alignment)

### Text Styling
- It applies letter-spacing: 0.5px for better readability
- It uses text-transform: uppercase for all buttons and labels
- It applies line-height: 1.6 for body text (terminal comfort)
- It uses line-height: 1.4 for headings
- It adds text-rendering: optimizeLegibility [@test](../../../tests/theme/typography.styling.test.ts)

### Special Typography Effects
- It applies phosphor glow to active text: text-shadow: 0 0 5px phosphorGlow
- It adds cursor character after inputs: content: '█' (block cursor)
- It provides blinking cursor animation at 530ms interval
- It creates typewriter effect for text reveal animations [@test](../../../tests/theme/typography.effects.test.ts)

## Spacing Scale - Character Grid Based

[@generate](../../../src/design-system/theme/spacing.ts)
[@test](../../../tests/theme/spacing.test.ts)

- It defines xxs: 0.25rem (4px) - half character height
- It defines xs: 0.5rem (8px) - one character height
- It defines sm: 0.75rem (12px) - 1.5 character heights
- It defines md: 1rem (16px) - two character heights (default)
- It defines lg: 1.5rem (24px) - three character heights
- It defines xl: 2rem (32px) - four character heights
- It defines 2xl: 3rem (48px) - six character heights
- It uses 8px (character height) as base unit for grid alignment [@test](../../../tests/theme/spacing.grid.test.ts)

## Breakpoints (Terminal Window Sizes)

[@generate](../../../src/design-system/theme/breakpoints.ts)
[@test](../../../tests/theme/breakpoints.test.ts)

- It defines mobile: 0px (80 column terminal)
- It defines tablet: 768px (120 column terminal)
- It defines desktop: 1024px (160 column terminal)
- It defines wide: 1440px (200+ column terminal)
- It provides ch unit calculations (character width based)
- It supports mobile-first responsive design [@test](../../../tests/theme/breakpoints.terminal.test.ts)

## Shadows - Phosphor Glow (Not Traditional Shadows)

[@generate](../../../src/design-system/theme/shadows.ts)

- It defines none: no shadow (flat terminal)
- It defines glow1: 0 0 5px phosphorGlow (subtle inner glow)
- It defines glow2: 0 0 10px phosphorGlow, 0 0 5px phosphorBloom (medium glow)
- It defines glow3: 0 0 15px phosphorGlow, 0 0 10px phosphorBloom (strong glow)
- It defines glow4: 0 0 20px phosphorGlow, 0 0 15px phosphorBloom, inset 0 0 10px phosphorBloom (maximum bloom)
- It provides hard shadow option: 4px 4px 0 terminal600 (brutalist alternative)
- It does NOT use traditional blur shadows (breaks terminal aesthetic) [@test](../../../tests/theme/shadows.test.ts)

## Border Radius - Sharp Edges Only

[@generate](../../../src/design-system/theme/borderRadius.ts)

- It defines none: 0px (default - sharp corners)
- It defines minimal: 2px (barely perceptible, for anti-aliasing)
- It does NOT support rounded corners (terminals are square)
- It uses sharp, pixelated edges for authentic look [@test](../../../tests/theme/borderRadius.test.ts)

## Borders - ASCII Box Drawing

[@generate](../../../src/design-system/theme/borders.ts)

### Border Styles
- It defines single line borders: 1px solid phosphor500
- It defines double line borders: 3px solid phosphor500
- It defines heavy borders: 4px solid phosphor500
- It provides ASCII border characters: ┌─┐│└─┘ (light)
- It provides ASCII heavy borders: ┏━┓┃┗━┛ (heavy)
- It provides ASCII double borders: ╔═╗║╚═╝ (double) [@test](../../../tests/theme/borders.test.ts)

### Border Effects
- It adds subtle phosphor glow to borders: box-shadow: 0 0 3px phosphorGlow
- It supports dashed terminal lines: ╌╌╌╌
- It supports dotted terminal lines: ┄┄┄┄
- It provides separator characters: ═══ ─── ▀▀▀ [@test](../../../tests/theme/borders.effects.test.ts)

## Transitions - Mechanical/Stepped

[@generate](../../../src/design-system/theme/transitions.ts)

- It defines instant: 0ms (no transition)
- It defines fast: 100ms steps(4) (choppy, computer-like)
- It defines normal: 200ms steps(8) (stepped animation)
- It defines slow: 400ms steps(12) (emphasized stepped)
- It uses steps() instead of smooth easing (retro computer feel)
- It provides smooth option: 250ms cubic-bezier(0.25, 0.1, 0.25, 1) for special cases
- It defines blink: 530ms step-end for cursor [@test](../../../tests/theme/transitions.test.ts)

## Z-Index Scale (Terminal Layers)

[@generate](../../../src/design-system/theme/zIndex.ts)

- It defines base: 0 (background layer)
- It defines content: 10 (main content)
- It defines scanline: 100 (CRT effect overlay)
- It defines dropdown: 1000 (menu overlays)
- It defines overlay: 1200 (modal backdrop)
- It defines modal: 1300 (modal content)
- It defines cursor: 1400 (blinking cursor)
- It defines toast: 1500 (notifications)
- It defines crt: 9999 (screen curvature overlay) [@test](../../../tests/theme/zIndex.test.ts)

## Theme Provider

[@generate](../../../src/design-system/theme/ThemeProvider.tsx)
[@test](../../../tests/theme/ThemeProvider.test.tsx)

- It wraps application with retro terminal theme context
- It applies CRT effects to root element
- It adds scanline overlay to body
- It loads IBM Plex Mono font via @fontsource
- It provides terminal mode preference (green/amber toggle)
- It persists color preference in localStorage
- It provides useTerminalTheme hook for accessing values [@test](../../../tests/theme/ThemeProvider.context.test.tsx)

## Theme Utilities

[@generate](../../../src/design-system/theme/utils.ts)

- It converts theme tokens to CSS variables (--phosphor-500, --terminal-900)
- It provides type-safe theme token access
- It generates phosphor glow helper function
- It provides ASCII border generator function
- It creates scanline effect generator
- It validates contrast ratios for terminal colors
- It provides color mode utilities (green/amber/cyan) [@test](../../../tests/theme/utils.test.ts)

## API

```typescript
interface RetroTerminalTheme {
  colors: {
    phosphor: PhosphorScale;      // Main green palette
    terminal: TerminalScale;       // Monochrome grays
    semantic: SemanticColors;      // Success/error/warning
    effects: EffectColors;         // Glow/bloom/scanlines
  };
  typography: {
    fontFamily: MonospaceFonts;
    fontSize: TerminalSizes;
    fontWeight: MonoWeights;
    letterSpacing: string;
    lineHeight: TerminalLineHeights;
  };
  spacing: CharacterGrid;
  breakpoints: TerminalColumns;
  glow: PhosphorGlow;              // Not traditional shadows
  borderRadius: SharpEdges;
  borders: ASCIIBorders;
  transitions: SteppedAnimations;
  zIndex: TerminalLayers;
  mode: 'green' | 'amber' | 'cyan'; // Terminal color modes
}

interface PhosphorScale {
  900: '#0F380F';
  800: '#1B5E20';
  700: '#2E7D32';
  600: '#388E3C';
  500: '#43A047';  // base
  400: '#66BB6A';
  300: '#81C784';
  200: '#A5D6A7';
  100: '#C8E6C9';
  50: '#E8F5E9';
  25: '#F1F8E9';
}

interface ASCIIBorders {
  light: {
    topLeft: '┌';
    topRight: '┐';
    bottomLeft: '└';
    bottomRight: '┘';
    horizontal: '─';
    vertical: '│';
  };
  heavy: {
    topLeft: '┏';
    topRight: '┓';
    bottomLeft: '┗';
    bottomRight: '┛';
    horizontal: '━';
    vertical: '┃';
  };
  double: {
    topLeft: '╔';
    topRight: '╗';
    bottomLeft: '╚';
    bottomRight: '╝';
    horizontal: '═';
    vertical: '║';
  };
}
```

## Usage Example

```typescript
import { TerminalThemeProvider, useTerminalTheme } from './theme';

// Wrap app with terminal theme
<TerminalThemeProvider mode="green">
  <App />
</TerminalThemeProvider>

// Use theme in components
const TerminalButton = () => {
  const theme = useTerminalTheme();

  return (
    <button style={{
      backgroundColor: theme.colors.terminal[900],
      color: theme.colors.phosphor[400],
      fontFamily: theme.typography.fontFamily.primary,
      padding: `${theme.spacing.sm} ${theme.spacing.md}`,
      border: `2px solid ${theme.colors.phosphor[500]}`,
      borderRadius: theme.borderRadius.none,
      textTransform: 'uppercase',
      letterSpacing: theme.typography.letterSpacing,
      boxShadow: theme.glow.glow2,
      textShadow: `0 0 5px ${theme.colors.effects.phosphorGlow}`,
      transition: theme.transitions.fast,
    }}>
      > EXECUTE _
    </button>
  );
};
```

## Dependencies

### react
For theme context and provider

### styled-components
CSS-in-JS for CRT effects and phosphor glow

### @fontsource/ibm-plex-mono
Primary monospace font

### @fontsource/jetbrains-mono
Alternative monospace font with ligatures
