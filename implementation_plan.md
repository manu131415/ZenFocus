# Implementation Plan - Student Productivity and Focus Homepage (ZenFocus)

This plan outlines the architecture, design token system, assets, and step-by-step layout for creating a visually stunning, premium, dark-themed student productivity homepage.

## Proposed Layout & Components

We will structure the project with three core files inside the workspace directory.
1. `index.html` - Semantic structure.
2. `style.css` - Custom styling rules, glassmorphism UI, transitions, animations, and dark mode theme.
3. `app.js` - Logic for the interactive Pomodoro timer, profile dropdown menu, task checking, and chart animation.

### Assets Generation
We will use the image generation tool to create high-quality assets to give the app a premium, production-ready feel:
- `assets/logo.png` - A sleek, modern glowing abstract emblem representing focus/zen.
- `assets/avatar.png` - A circular, stylish profile avatar.
- `assets/hero-illustration.png` - A floating futuristic productivity 3D illustration (e.g. sandglass, neon shapes, abstract glowing book).

---

- CSS Variables for color system:
  - `--bg-base`: `#050811` (ultra dark slate)
  - `--bg-surface`: `rgba(13, 20, 38, 0.45)` (glassmorphism base)
  - `--bg-surface-hover`: `rgba(21, 31, 58, 0.6)`
  - `--border-color`: `rgba(255, 255, 255, 0.08)`
  - `--border-glow`: `rgba(139, 92, 246, 0.3)`
  - `--text-primary`: `#F8FAFC`
  - `--text-secondary`: `#94A3B8`
  - `--color-primary`: `#8B5CF6` (purple)
  - `--color-secondary`: `#6366F1` (indigo)
  - `--color-accent`: `#06B6D4` (cyan)
  - `--color-success`: `#10B981` (emerald)
- Beautiful fonts (Outfit & Inter) loaded from Google Fonts.
- Responsive flexbox/grid layout (mobile responsive, scales up to large screens).
- Transitions and custom scrollbar styles.
