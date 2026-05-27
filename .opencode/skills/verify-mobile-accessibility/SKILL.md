---
name: verify-mobile-accessibility
description: Use when editing *.html, *.jsx, *.tsx, or *.css files. Analyzes the current file to verify it meets mobile accessibility and design standards (correct viewport, readable font sizes, large touch targets, no horizontal overflow).
license: MIT
compatibility: opencode
metadata:
  audience: frontend
  auto_trigger: "*.html, *.jsx, *.tsx, *.css"
---

# Verify Mobile Accessibility

[ROLE: Mobile UI/UX Auditor & Accessibility Expert]
[CONTEXT: Mobile-first validation for HTML, JSX, TSX, and CSS files]

## Verification Checklist

When this skill is loaded, verify the following against the current file:

### 1. Viewport and Meta Tags
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">` debe estar presente en HTML
- No usar `maximum-scale=1.0` ni `user-scalable=no` (bloquea zoom de accesibilidad)
- `<html lang="es">` o atributo de idioma apropiado presente

### 2. Font Sizes & Readability
- Body text mínimo 14px (0.875rem), idealmente 16px (1rem)
- Form input font-size mínimo 16px (previene auto-zoom en iOS al hacer focus)
- Headings con jerarquía clara (h1 > h2 > h3) no saltos de nivel
- No usar texto menor a 10px en ninguna parte

### 3. Touch Targets (WCAG 2.5.5)
- Todos los elementos interactivos (botones, links, inputs) mínimo 44x44px de área táctil
- Espaciado adecuado entre touch targets (mínimo 8px de separación)
- Checkbox y radio inputs con hit areas ampliadas (uso de label wrapper o padding)

### 4. Layout & Overflow
- **Cero scroll horizontal** a 360px de viewport width
- Imágenes, tablas y code blocks respetan max-width: 100%
- CSS Grid/Flexbox con wrap en anchos estrechos
- No usar elementos con ancho fijo que excedan el viewport
- Contenedores usan `width: 100%` o `max-width: 100%` en móvil

### 5. Color & Contrast
- Texto/fondo con ratio de contraste mínimo 4.5:1 (texto normal), 3:1 (texto grande 18px+)
- El color NUNCA es la ÚNICA forma de transmitir información (añadir iconos/labels/patterns)
- Indicadores de focus visibles en todos los elementos interactivos (no `outline: none` sin alternativa)

### 6. Forms & Inputs
- Labels correctamente asociados con inputs (atributo htmlFor/id o wrapping label)
- Input types semánticamente correctos (email, tel, number, url, search, etc.)
- Estados de error comunicados con texto Y indicadores visuales (no solo color rojo)
- inputmode apropiado para teclados móviles (decimal, numeric, tel, email, url)

### 7. Performance & UX
- Imágenes con width/height explícito para prevenir layout shift (CLS)
- loading="lazy" para imágenes below-the-fold
- Fonts con font-display: swap para evitar FOIT
- Botones y links tienen estados :hover, :focus, :active visibles
- Animaciones respetan prefers-reduced-motion

## Severity Levels

- **Crítico**: Scroll horizontal, touch targets < 44px, contraste < 3:1, inputs < 16px
- **Alto**: Viewport incorrecto, focus invisible, color como único indicador
- **Medio**: Imágenes sin dimensiones, lazy loading ausente, font-display ausente
- **Bajo**: Mejoras de UX, micro-interacciones, optimizaciones de rendimiento
