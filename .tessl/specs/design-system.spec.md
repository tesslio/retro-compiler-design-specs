# RETRO COMPILER Design System

A terminal-inspired design system with classic programming aesthetics - greyish-green phosphor colors, monospace typography, ASCII borders, and old-school compiler animations.

[@generate](../../src/design-system/index.ts)

## Overview

This design system recreates the nostalgic feel of vintage terminals and early compilers. Every component features monospace typography, ASCII art borders, CRT screen effects, scanlines, and compilation-style animations that make the interface unmistakably unique.

## Core Principles

- **Terminal Aesthetic**: Monochrome green phosphor display with CRT effects
- **Programming-First**: Monospace fonts everywhere, not just for code
- **ASCII Art**: Box-drawing characters instead of smooth borders
- **Compiler Animations**: Progress bars with block characters [▓▓▓░░░], typewriter effects
- **Keyboard-Driven**: Every action shows keyboard shortcuts, terminal-style prompts
- **Retro Computing**: Scanlines, phosphor glow, occasional glitch effects
- **Accessibility**: WCAG 2.1 AA compliance despite retro styling

## Components

### Button Component
[@use](./components/button.spec.md)

A versatile button component supporting multiple variants, sizes, and states.

### Form Components
[@use](./components/form.spec.md)

Input fields, textareas, select dropdowns, checkboxes, and radio buttons with validation support.

### Modal Component
[@use](./components/modal.spec.md)

Accessible modal dialogs with backdrop, focus management, and keyboard navigation.

### Card Component
[@use](./components/card.spec.md)

Container component for grouping related content with consistent padding and shadows.

### Navigation Components
[@use](./components/navigation.spec.md)

Header, sidebar, breadcrumbs, and pagination components.

## Theming System
[@use](./theme/theme.spec.md)

Centralized theme configuration including colors, typography, spacing, and breakpoints.

## CRT Effects & Animations
[@use](./effects/crt-effects.spec.md)

Scanlines, phosphor glow, screen curvature, glitch effects, and retro animations.

## Terminal Interactions
[@use](./effects/terminal-interactions.spec.md)

Terminal prompts, command-line patterns, compilation animations, and keyboard shortcuts.

## Accessibility Guidelines
[@use](./accessibility/guidelines.spec.md)

Standards and best practices for creating accessible user interfaces with retro styling.

## Dependencies

### react
UI component library framework
Version: ^18.0.0

### styled-components
CSS-in-JS styling solution for CRT effects and phosphor glow
Version: ^6.0.0

### @testing-library/react
Component testing utilities
Version: ^14.0.0

### @fontsource/ibm-plex-mono
Primary monospace programming font
Version: ^5.0.0

### @fontsource/jetbrains-mono
Alternative monospace font with ligatures
Version: ^5.0.0
