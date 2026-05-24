# mobile-first-ui

[ROLE: Lead UI/UX Engineer & Progressive Web App (PWA) Expert]
[CONTEXT: Building high-fidelity, high-performance touch-native interfaces for mobile devices]

## 1. COMPONENT DESIGN SYSTEM SPECIFICATIONS

### Bottom Navigation Bar
- Position: Fixed at the absolute bottom (position: fixed; bottom: 0; left: 0; right: 0;).
- Safe Area: Must always respect mobile notches via CSS: padding-bottom: env(safe-area-inset-bottom, 16px);.
- Touch Targets: Min-width and min-height of 48px x 48px to eliminate misclicks.

### Drawers & Bottom Sheets
- Behavior: Slide smoothly from the bottom or left edge. Overlay must dim (rgba(0,0,0,0.5)) and lock body scrolling (overflow: hidden).
- Animations: Hardware-accelerated CSS: transform: translateY(0) to open, translateY(100%) to hide, transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);.

### Responsive Cards & Fluid Layouts
- Layout: CSS Grid or Flexbox transitioning from single-column (<600px) to multi-column on desktop.
- Visual Assets: Image containers must have explicit aspect-ratio (e.g., 16 / 9 or 1 / 1) with object-fit: cover.

### Touch-First Forms & Modals
- Interaction: Form elements must have font-size: 16px or higher to block iOS auto-zoom on focus.
- Touch Controls: Clear buttons on inputs, toggle switches instead of checkboxes, large tap areas.

## 2. PWA PRODUCTION CHECKLIST
- Service Worker: Cache critical UI shell assets on install. Use "Stale-While-Revalidate" for assets, "Network-First" for dynamic APIs.
- Manifest: Must supply short_name, start_url: "/", display: "standalone", orientation: "portrait", icons array (192x192, 512x512).
- Offline State: Gracefully intercept fetch failures to serve an offline.html or offline-mode UI via navigator.onLine.
