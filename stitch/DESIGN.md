---
name: Neon Kinetic
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#bbc9cf'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#859399'
  outline-variant: '#3c494e'
  surface-tint: '#4cd6ff'
  primary: '#a4e6ff'
  on-primary: '#003543'
  primary-container: '#00d1ff'
  on-primary-container: '#00566a'
  inverse-primary: '#00677f'
  secondary: '#ecb2ff'
  on-secondary: '#520071'
  secondary-container: '#cf5cff'
  on-secondary-container: '#480063'
  tertiary: '#f6de00'
  on-tertiary: '#373100'
  tertiary-container: '#d7c200'
  on-tertiary-container: '#594f00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#b7eaff'
  primary-fixed-dim: '#4cd6ff'
  on-primary-fixed: '#001f28'
  on-primary-fixed-variant: '#004e60'
  secondary-fixed: '#f8d8ff'
  secondary-fixed-dim: '#ecb2ff'
  on-secondary-fixed: '#320047'
  on-secondary-fixed-variant: '#74009f'
  tertiary-fixed: '#fde400'
  tertiary-fixed-dim: '#dec800'
  on-tertiary-fixed: '#201c00'
  on-tertiary-fixed-variant: '#504700'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-md:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '800'
    lineHeight: '1.2'
  h1-mobile:
    fontFamily: Sora
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
  hud-value:
    fontFamily: JetBrains Mono
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.05em
  hud-label:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.1em
  body-sm:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  button:
    fontFamily: Sora
    fontSize: 16px
    fontWeight: '600'
    lineHeight: '1'
spacing:
  hud-margin: 1.5rem
  hud-gap: 2rem
  stack-xs: 0.25rem
  stack-sm: 0.5rem
  container-padding: 1rem
---

## Brand & Style

The design system is engineered for high-velocity engagement and rhythmic precision. It targets a competitive player base that values "flow state" gameplay and immediate visual feedback. The aesthetic is a fusion of **Cyberpunk Minimalism** and **High-Contrast Neon**, utilizing a deep space backdrop to make interactive elements appear as if they are surging with electricity.

The interface prioritizes the playfield, treating the UI as an integrated Head-Up Display (HUD) rather than a separate layer. The emotional response is one of urgency, technological sophistication, and high-energy focus.

## Colors

The palette uses a "Void and Glow" strategy. The background is a non-distracting charcoal to ensure maximum contrast for functional elements.

- **Primary (Electric Blue):** Used for orbital latches and primary interaction points. It represents stability and connection.
- **Secondary (Vibrant Purple):** Reserved for energy nodes, power-ups, and progression indicators.
- **Tertiary (Energy Yellow):** High-visibility color for multipliers and critical "perfect" timing windows.
- **Danger (Warning Red):** Purely functional for shield loss, timers reaching zero, and boundary collisions.

All neon colors should be implemented with a 4px to 8px outer glow (drop-shadow) using the same hex code at 50% opacity to simulate light emission.

## Typography

This design system utilizes a dual-font strategy to balance character and utility. 

**Sora** provides a geometric, futuristic feel for large headings and game-over states. Its wide stance and bold weights ground the high-energy aesthetic. 

**JetBrains Mono** is used for all HUD elements and technical data. The monospaced nature prevents "jumping" layouts when scores or timers fluctuate rapidly, ensuring the UI feels stable during intense gameplay. All labels use uppercase styling with increased letter spacing to mimic aerospace instrumentation.

## Layout & Spacing

The layout follows a **HUD-centric Fluid Grid**. The central viewport is protected, with UI elements pinned to the corners of the screen to minimize visual occlusion of the game path.

- **Desktop:** Elements are pinned with a 24px margin from the edge.
- **Mobile:** Elements reflow to the top and bottom edges, utilizing a 16px safe-zone margin.
- **Spacing Logic:** A strict 4px base unit is used. HUD groups (e.g., Score + Multiplier) use 32px spacing to remain distinct.

All overlays (menus/settings) use a centered fixed-width container (max 400px) to keep player focus localized.

## Elevation & Depth

This design system uses **Glassmorphism** and **Tonal Layering** to create a sense of digital depth.

1.  **Playfield (Base):** Deep charcoal (#121212) with a subtle, fixed starfield or grid texture.
2.  **Interactive Elements:** These do not use shadows; they use "Light Emission." Active states feature a bloom effect (Gaussian blur of the element's color) to appear as if projected.
3.  **UI Overlays:** Menus use a backdrop-blur (20px) with a semi-transparent black fill (60% opacity). 
4.  **Borders:** Instead of shadows, depth is defined by 1px solid borders in Primary or Secondary colors, creating a "wireframe" feel common in retro-futuristic arcade games.

## Shapes

The design system employs **Sharp (0px)** geometry to reinforce a technical, aggressive, and precision-oriented aesthetic. 

- **Interactive Elements:** Perfect circles are used for orbital nodes to denote rotation and physics.
- **Containers:** All HUD containers, buttons, and menu cards use 90-degree corners.
- **Visual Accents:** 45-degree clipped corners (dog-ears) are permitted for the main menu and high-score cards to enhance the "sci-fi" hardware feel.

## Components

### HUD Elements
HUD modules consist of a `hud-label` stacked vertically above a `hud-value`. Values in active states (like the multiplier) should pulse in size or glow intensity.

### Buttons
Buttons are rectangular with 1px borders in Primary Blue. On hover/active, the button fills with a 10% opacity Primary Blue tint and the border glow intensity doubles. Text remains centered and uppercase.

### Glass Overlays
The Pause and Settings menus use a "Full-Screen Blur" background. The menu card itself has a 1px white (10% opacity) border and no background color, relying purely on the `backdrop-filter: blur(20px)`.

### Shield Bar
A horizontal segmented bar. Each segment is a sharp-edged rectangle. As shields are lost, segments disappear and the remaining bar flickers in Warning Red.

### Active Indicators
Any element in an "active" or "targeted" state must feature a constant 1px border glow. For orbital latches, use a secondary outer ring that rotates slowly to signify interactability.