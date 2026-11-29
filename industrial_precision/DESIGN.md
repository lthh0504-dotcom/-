---
name: Industrial Precision
colors:
  surface: '#0d1320'
  surface-dim: '#0d1320'
  surface-bright: '#333948'
  surface-container-lowest: '#080e1b'
  surface-container-low: '#161b29'
  surface-container: '#1a1f2d'
  surface-container-high: '#242a38'
  surface-container-highest: '#2f3543'
  on-surface: '#dde2f5'
  on-surface-variant: '#bec8d2'
  inverse-surface: '#dde2f5'
  inverse-on-surface: '#2a303f'
  outline: '#88929b'
  outline-variant: '#3e4850'
  surface-tint: '#89ceff'
  primary: '#89ceff'
  on-primary: '#00344d'
  primary-container: '#0ea5e9'
  on-primary-container: '#003751'
  inverse-primary: '#006591'
  secondary: '#b4c5ff'
  on-secondary: '#002a78'
  secondary-container: '#0053db'
  on-secondary-container: '#cdd7ff'
  tertiary: '#b7c8e1'
  on-tertiary: '#213145'
  tertiary-container: '#8d9db5'
  on-tertiary-container: '#243449'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#c9e6ff'
  primary-fixed-dim: '#89ceff'
  on-primary-fixed: '#001e2f'
  on-primary-fixed-variant: '#004c6e'
  secondary-fixed: '#dbe1ff'
  secondary-fixed-dim: '#b4c5ff'
  on-secondary-fixed: '#00174b'
  on-secondary-fixed-variant: '#003ea8'
  tertiary-fixed: '#d3e4fe'
  tertiary-fixed-dim: '#b7c8e1'
  on-tertiary-fixed: '#0b1c30'
  on-tertiary-fixed-variant: '#38485d'
  background: '#0d1320'
  on-background: '#dde2f5'
  surface-variant: '#2f3543'
typography:
  headline-xl:
    fontFamily: Space Grotesk
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: Space Grotesk
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: 0em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Space Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 26px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-lg:
    fontFamily: JetBrains Mono
    fontSize: 15px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: 0.03em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.04em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1rem
  gutter-desktop: 1.5rem
  margin: 1rem
  margin-desktop: 2rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system delivers an operational interface tailored for precision valve and fitting production environments, inspection stations, and handheld factory floor devices. The visual aesthetic fuses tactical utility with cutting-edge manufacturing intelligence. It prioritizes instantaneous legibility under varied ambient factory lighting, robust touch targets calibrated for gloved interactions, and distinct diagnostic clarity.

The aesthetic follows an **Industrial Technical / Dark Precision** philosophy:
- **Atmosphere:** Deep obsidian and slate navy tones that minimize glare, reduce battery consumption on portable devices, and isolate critical diagnostic telemetry.
- **Audience:** Quality control technicians, assembly line operators, maintenance engineers, and plant managers executing real-time tolerance verification and pressure tests.
- **Emotional Response:** High confidence, mechanical accuracy, unwavering reliability, and rapid situational awareness without visual fatigue.

## Colors

The palette establishes a high-contrast dark foundation engineered for harsh facility lighting and high-speed glanceability.

- **Foundations:** The canvas operates on a base of `#0B111E` (Deep Void Navy) with layered surface containers at `#131E32` (Structural Slate Navy) and `#1E293B` (Elevated Panel). 
- **Brand & Primary Interactions:** Primary actions, focal outlines, and active machinery selection use Vibrant Technical Cyan (`#0EA5E9`), supported by Cobalt Core (`#2563EB`) for secondary interactive structures and bulk actions.
- **Accents & Steel Detailing:** `#64748B` and `#94A3B8` serve as cold rolled steel accents for metric units, subtle borders, and structural framing.
- **Operational Status Indicators:**
  - **Pass / Normal:** Vivid Emerald (`#10B981`) — represents confirmed tolerances, normal pressure ranges, and completed cycles.
  - **Warning / Ambiguous:** Industrial Amber (`#F59E0B`) — signals approaching maintenance intervals, drift in valve seal parameters, or pending inspections.
  - **Defect / Fail:** Neon Coral Red (`#EF4444`) — immediate halt, failed pressure cycle, or dimensional defect requiring physical quarantine.
- **Text & Contrast:** High-contrast crisp titanium white (`#F8FAFC`) serves as the primary text, ensuring WCAG AAA legibility against deep slate backgrounds. Muted text steps down to `#94A3B8`.

## Typography

The typographic hierarchy is divided by functional role to ensure rapid data digestion on the plant floor:

- **Display & Section Headers (Space Grotesk):** Provides a clean, technical, geometric authority suitable for large line status overviews, machine cell IDs, and critical metric banners.
- **Body & Operational Guidance (Hanken Grotesk):** Neutral, human-factored grotesque offering maximum legibility for standard operating procedures (SOPs), calibration instructions, and batch descriptions.
- **Telemetry, Values, and Badges (JetBrains Mono):** Monospaced precision for numeric outputs, tolerance deviations (e.g., `±0.002 mm`), torque figures, serial numbers, and status labels. Numbers remain vertically aligned in tables and dashboards during real-time telemetry streaming.

## Layout & Spacing

The interface employs a dense, structured fluid-grid system built to withstand high-information throughput while preventing mis-taps during gloved operation.

- **Rhythm & Touch Standards:** The core layout adheres to an 8px base rhythm. Interactive elements (buttons, inputs, status toggles) strictly enforce a minimum 48px hit target (64px in critical mobile inspection contexts) with a minimum gap of `space-sm` (8px) between adjacent interactive regions.
- **Breakpoints & Layout Models:**
  - **Mobile (< 768px):** Single-column stacked cards. Full-width telemetry bars, anchored bottom-sheet inspection controls, and 16px lateral canvas margins.
  - **Tablet (768px – 1199px):** Split-view layouts; left-hand persistent line list/schematic navigation paired with right-hand inspection workflows using an 8-column layout.
  - **Desktop / Workstation (≥ 1200px):** 12-column high-density layout. Sidebars lock to persistent operational modes; live SCADA telemetry grids span multi-cell card arrangements with 24px gutters.

## Elevation & Depth

To maximize screen clarity in plant environments, visual depth avoids blurred shadows and diffusion effects that wash out under overhead fluorescent and industrial LED bay lights.

- **Tonal Layering & Ghost Borders:** Depth is achieved via crisp surface contrast and razor-sharp architectural borders. Surfaces step from `#0B111E` (canvas) to `#131E32` (containers), bordered with a 1px solid cold-rolled steel stroke (`rgba(148, 163, 184, 0.15)`).
- **Active State Highlights:** Active or focused panels utilize an energized 1px or 2px outline of `#0EA5E9` accompanied by a localized, tight ambient glow (`box-shadow: 0 0 12px rgba(14, 165, 233, 0.25)`).
- **Hazard & Alert Elevation:** Over-tolerance alerts and critical stop cards replace ambient treatment with solid high-contrast borders (`#EF4444`) and dark red container underlays (`rgba(239, 68, 68, 0.08)`), demanding instant operator attention.

## Shapes

The interface embraces a ruggedized, architectural aesthetic. The shape level is set to **1 (Soft)**:

- Standard controls, cards, and input fields utilize `0.25rem` (4px) corner radii, echoing the chamfered edges of CNC-machined steel valves and pipe connectors.
- Outer container cards and modal dialogs use `rounded-lg` (`0.5rem` / 8px).
- Small inline status pills and indicators use `rounded-sm` (2px) to maintain a mechanical, technical footprint. Soft circular organic radii are avoided to preserve the functional, industrial identity.

## Components

### Buttons
- **Primary Action (Calibration/Confirm):** Solid Vibrant Cyan (`#0EA5E9`) fill with `#0B111E` bold label. Minimum height of 48px (56px for handheld inspections). 
- **Secondary Action (Manual Override/Log):** Steel-tinted surface (`#1E293B`) with a 1px border (`#64748B`) and `#F8FAFC` label.
- **Destructive/Emergency (E-Stop/Reject Part):** Solid `#EF4444` fill with titanium white bold text.
- **Glove-Optimized States:** Distinct `:active` states invert backgrounds or expand borders to 3px to verify physical contact on resistive or dirty screens.

### Inspection Cards & Data Cells
- Background `#131E32`, wrapped with a 1px border in `#334155`. Cards feature an integrated header containing the machine ID or fitting spec in `label-sm` (`JetBrains Mono`).
- Telemetry values are displayed prominently in `Space Grotesk` with unit suffixes in muted gray (`#94A3B8`).

### Status Badges & Pills
- Monospaced text inside squared-pill frames (`0.25rem` border radius).
- **Normal:** Emerald green border (`#10B981`) with 12% opacity emerald background and `#10B981` text. Includes an optional pulsing steady-state icon.
- **Warning:** Amber border (`#F59E0B`), 12% amber background, `#F59E0B` text.
- **Defect:** Neon Red border (`#EF4444`), 20% red background, bold `#F8FAFC` text for instant fault identification.

### Input Fields & Steppers
- Optimized for numeric tolerances. Background `#0B111E`, 1px steel border (`#475569`). Focus state shifts the border to `#0EA5E9`.
- Equipped with oversized decrement/increment touch zones (+ / -) flanking the field for quick single-unit glove adjustments without requiring a soft keyboard.

### Checkboxes & Segmented Toggles
- Sized at a minimum of 28x28px inside a 48px hit wrapper. Checked state features a solid cyan `#0EA5E9` fill with a high-contrast dark navy checkmark.
- Segmented pass/fail toggle groups use edge-to-edge buttons with active states mapped to the corresponding status colors (Green for Pass, Red for Fail).

### Valve & Tolerance Gauges (Custom Component)
- Horizontal bar or circular dial featuring hard-coded color bands: center `#10B981` bracketed by `#F59E0B` buffer zones and exterior `#EF4444` out-of-spec zones.
- Real-time needle indicators rendered in high-contrast `#F8FAFC` with numeric offset indicators displayed in `JetBrains Mono`.