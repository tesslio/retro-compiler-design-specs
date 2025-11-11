# CRT Screen Effects

Authentic CRT monitor effects including scanlines, phosphor glow, screen curvature, chromatic aberration, and glitch animations.

[@generate](../../../src/design-system/effects/crt/index.ts)
[@test](../../../tests/effects/crt.test.ts)

## Scanline Effect

[@generate](../../../src/design-system/effects/crt/Scanlines.tsx)
[@test](../../../tests/effects/crt/scanlines.test.tsx)

- It renders horizontal scanlines across entire viewport
- It uses repeating linear gradient with 4px height lines
- It applies rgba(0, 0, 0, 0.25) for line darkness
- It positions scanlines at z-index: 100 (above content, below modals)
- It uses pointer-events: none to prevent interaction blocking
- It animates scanlines slowly moving down (60s duration)
- It provides toggle to enable/disable scanlines [@test](../../../tests/effects/crt/scanlines.animation.test.tsx)

### CSS Implementation
```css
background: linear-gradient(
  rgba(18, 16, 16, 0) 50%,
  rgba(0, 0, 0, 0.25) 50%
);
background-size: 100% 4px;
animation: scanline 60s linear infinite;

@keyframes scanline {
  0% { transform: translateY(0); }
  100% { transform: translateY(4px); }
}
```

## Phosphor Glow

[@generate](../../../src/design-system/effects/crt/PhosphorGlow.ts)
[@test](../../../tests/effects/crt/phosphor-glow.test.ts)

### Text Glow
- It applies subtle glow: 0 0 5px rgba(67, 160, 71, 0.6)
- It applies medium glow: 0 0 10px rgba(67, 160, 71, 0.6), 0 0 5px rgba(67, 160, 71, 0.3)
- It applies strong glow: 0 0 15px rgba(67, 160, 71, 0.6), 0 0 10px rgba(67, 160, 71, 0.3)
- It increases glow intensity on hover
- It pulses glow on active elements [@test](../../../tests/effects/crt/phosphor-text.test.ts)

### Border Glow
- It adds glow to borders: box-shadow: 0 0 3px phosphorGlow
- It increases on hover: 0 0 8px phosphorGlow
- It blooms inward on active: inset 0 0 10px phosphorBloom [@test](../../../tests/effects/crt/phosphor-border.test.ts)

### Bloom Effect
- It creates soft bloom around bright elements
- It uses multiple shadow layers for depth
- It animates bloom intensity on state changes
- It provides phosphor persistence fade-out effect [@test](../../../tests/effects/crt/phosphor-bloom.test.ts)

## Screen Curvature

[@generate](../../../src/design-system/effects/crt/ScreenCurvature.tsx)
[@test](../../../tests/effects/crt/curvature.test.tsx)

- It applies subtle perspective transform to root element
- It uses border-radius: 5% / 10% for curved edges
- It adds vignette darkening at screen edges
- It applies transform: perspective(1000px) for depth
- It maintains readability while adding authenticity
- It provides toggle to disable curvature for accessibility [@test](../../../tests/effects/crt/curvature.a11y.test.tsx)

### CSS Implementation
```css
.crt-screen {
  transform: perspective(1000px) rotateX(0deg);
  border-radius: 5% / 10%;
  box-shadow: inset 0 0 100px rgba(0, 0, 0, 0.5);
}

.crt-vignette {
  background: radial-gradient(
    ellipse at center,
    transparent 60%,
    rgba(0, 0, 0, 0.7) 100%
  );
}
```

## Chromatic Aberration

[@generate](../../../src/design-system/effects/crt/ChromaticAberration.ts)
[@test](../../../tests/effects/crt/chromatic.test.ts)

- It separates RGB channels by 1-2px on edges
- It applies text-shadow with red/green/blue offsets
- It triggers stronger aberration on glitch effect
- It uses subtle aberration by default (0.5px offset)
- It increases on screen edges (radial gradient mask) [@test](../../../tests/effects/crt/chromatic.edges.test.ts)

### Text Aberration
```css
text-shadow:
  -0.5px 0 0 rgba(255, 0, 0, 0.3),
  0.5px 0 0 rgba(0, 255, 0, 0.3),
  0 0 0 rgba(0, 0, 255, 0.3);
```

## Screen Flicker

[@generate](../../../src/design-system/effects/crt/Flicker.ts)
[@test](../../../tests/effects/crt/flicker.test.ts)

- It randomly flickers screen brightness (very subtle)
- It occurs at random intervals (every 20-60 seconds)
- It lasts 50-100ms
- It adjusts opacity between 0.98-1.0 (barely noticeable)
- It triggers on power-on/boot sequence
- It provides option to disable for accessibility [@test](../../../tests/effects/crt/flicker.random.test.ts)

### Animation
```css
@keyframes flicker {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.98; }
}
```

## Glitch Effect

[@generate](../../../src/design-system/effects/crt/Glitch.ts)
[@test](../../../tests/effects/crt/glitch.test.ts)

### Horizontal Displacement
- It shifts horizontal slices by 2-10px
- It uses random heights for each slice (10-50px)
- It lasts 200ms
- It uses stepped animation (steps(4))
- It triggers on error states or manual call [@test](../../../tests/effects/crt/glitch.displacement.test.ts)

### RGB Separation
- It separates RGB channels by 3-5px on glitch
- It creates offset in random direction
- It combines with horizontal displacement
- It snaps back with stepped animation [@test](../../../tests/effects/crt/glitch.rgb.test.ts)

### Static Noise
- It overlays brief static noise pattern
- It uses random black/white pixels
- It lasts 100ms
- It syncs with horizontal displacement [@test](../../../tests/effects/crt/glitch.static.test.ts)

### Usage
```typescript
import { useGlitch } from './effects/crt/Glitch';

const ErrorComponent = () => {
  const triggerGlitch = useGlitch();

  useEffect(() => {
    if (hasError) {
      triggerGlitch();
    }
  }, [hasError]);

  return <div>Error content</div>;
};
```

## Dot Matrix Pattern

[@generate](../../../src/design-system/effects/crt/DotMatrix.ts)
[@test](../../../tests/effects/crt/dot-matrix.test.ts)

- It overlays subtle dot pattern (phosphor pixels)
- It uses radial-gradient for circular dots
- It spaces dots at 2px intervals
- It applies at very low opacity (0.05)
- It provides toggle for performance [@test](../../../tests/effects/crt/dot-matrix.pattern.test.ts)

### CSS Pattern
```css
background-image: radial-gradient(
  circle,
  rgba(67, 160, 71, 0.05) 1px,
  transparent 1px
);
background-size: 2px 2px;
```

## Boot Sequence

[@generate](../../../src/design-system/effects/crt/BootSequence.tsx)
[@test](../../../tests/effects/crt/boot.test.tsx)

- It displays on application mount
- It shows power-on flicker (200ms)
- It reveals content with vertical sweep (1s)
- It types out system message:
  ```
  > INITIALIZING SYSTEM...
  > LOADING COMPONENTS... [OK]
  > MOUNTING APPLICATION... [OK]
  > READY.
  ```
- It provides skip option (press any key) [@test](../../../tests/effects/crt/boot.sequence.test.tsx)

### Boot Animation
```css
@keyframes bootSweep {
  0% {
    clip-path: inset(0 0 100% 0);
  }
  100% {
    clip-path: inset(0 0 0 0);
  }
}
```

## Screen Burn-In Effect

[@generate](../../../src/design-system/effects/crt/BurnIn.ts)
[@test](../../../tests/effects/crt/burn-in.test.ts)

- It shows ghost images of static elements (very subtle)
- It applies to frequently displayed UI (headers, navbars)
- It uses low opacity overlay (0.02-0.05)
- It fades in over time (simulates actual burn-in)
- It provides option to disable [@test](../../../tests/effects/crt/burn-in.fade.test.ts)

## Phosphor Persistence

[@generate](../../../src/design-system/effects/crt/PhosphorPersistence.ts)
[@test](../../../tests/effects/crt/persistence.test.ts)

- It creates ghosting/trailing effect on moving elements
- It fades out over 200-400ms
- It uses phosphor color with decreasing opacity
- It applies to animations and transitions
- It simulates slow phosphor decay [@test](../../../tests/effects/crt/persistence.trail.test.ts)

### Motion Trail
```css
.moving-element {
  animation: moveWithTrail 1s ease-out;
  box-shadow:
    0 0 20px rgba(67, 160, 71, 0.3),
    0 0 40px rgba(67, 160, 71, 0.1);
}
```

## CRT Effect Provider

[@generate](../../../src/design-system/effects/crt/CRTProvider.tsx)
[@test](../../../tests/effects/crt/provider.test.tsx)

- It wraps application to apply CRT effects globally
- It provides configuration options for all effects
- It offers intensity levels (none, subtle, medium, strong)
- It respects prefers-reduced-motion for accessibility
- It provides useCRT hook for manual control [@test](../../../tests/effects/crt/provider.config.test.tsx)

### API
```typescript
interface CRTConfig {
  scanlines: boolean;
  phosphorGlow: boolean;
  screenCurvature: boolean;
  chromaticAberration: boolean;
  flicker: boolean;
  glitchOnError: boolean;
  dotMatrix: boolean;
  bootSequence: boolean;
  burnIn: boolean;
  intensity: 'none' | 'subtle' | 'medium' | 'strong';
}

<CRTProvider config={crtConfig}>
  <App />
</CRTProvider>
```

## Performance Optimizations

- It uses CSS transforms (GPU accelerated)
- It applies effects as overlays (no content reflow)
- It provides reduced motion fallbacks
- It lazy-loads heavy effects
- It disables effects on low-end devices [@test](../../../tests/effects/crt/performance.test.ts)

## Accessibility Considerations

- It respects prefers-reduced-motion
- It provides toggle for all visual effects
- It maintains minimum contrast ratios
- It ensures text remains readable
- It offers high-contrast mode without effects [@test](../../../tests/effects/crt/accessibility.test.ts)

## Dependencies

### react
For effect components and providers

### styled-components
For CSS-in-JS animations and effects

### use-reduced-motion
For accessibility preferences
