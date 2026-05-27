# skillsopencode

Skills y agentes personalizados para OpenCode — asistentes IA especializados en e-commerce, sistemas empresariales, UI mobile-first, debugging, precisión contable y seguridad en la nube.

## Estructura del repositorio

```
skillsopencode/
├── AGENTS.md                          # Instrucciones globales del sistema
├── opencode.jsonc                     # Configuración del proyecto OpenCode
└── .opencode/
    ├── agents/                        # Agentes especializados (subagents)
    │   ├── mobile-ui-ux.md            # UI/UX Mobile-First, React, Tailwind
    │   ├── backend-ledger.md          # Python, SQL, Edge Functions, contabilidad
    │   └── cloud-deploy.md            # Firebase, Supabase, despliegue cloud
    └── skills/                        # Skills de conocimiento bajo demanda
        ├── ecommerce-store/           # Arquitectura e-commerce full-stack
        ├── business-systems/          # ERP/POS, Kardex, IVA 13%
        ├── mobile-first-ui/           # Componentes touch-native, PWA
        ├── debug-assistant/           # Debugging multi-stack
        ├── verify-mobile-accessibility/   # Auditoría de accesibilidad móvil
        ├── validate-accounting-precision/ # Precisión monetaria anti-float
        └── audit-db-security/             # Seguridad Firestore/RLS/Supabase
```

## Agentes (subagents)

| Agente | Descripción | Permisos |
|--------|-------------|----------|
| **mobile-ui-ux** | Especialista en interfaces responsivas Mobile-First (React, Vite, Tailwind). Solo lectura. | edit: deny, bash: deny |
| **backend-ledger** | Experto en Python, SQL (Supabase), Edge Functions (Deno) y lógica contable. Solo lectura. | edit: deny, bash: deny |
| **cloud-deploy** | DevOps para Firebase (Hosting, Firestore, Auth) y Supabase (RLS, Migrations, Functions). Permiso de escritura y bash. | edit: allow, bash: allow |

## Skills

### Skills originales

| Skill | Descripción | Triggers |
|-------|-------------|----------|
| **ecommerce-store** | Arquitecto e-commerce full-stack multi-stack (Next.js, React, PHP, Python, vanilla) | Carrito, checkout, productos, tienda |
| **business-systems** | ERP/POS con esquemas SQL, Kardex, facturación electrónica salvadoreña (IVA 13%) | Inventario, facturación, contabilidad |
| **mobile-first-ui** | UI/UX Engineer — componentes touch-native, PWA, bottom sheets, diseño responsive | CSS, diseño, responsive, móvil |
| **debug-assistant** | Debugger multi-stack con matriz de errores y troubleshooting localizado para El Salvador | Errores, debugging, logs |

### Nuevas skills

| Skill | Descripción | Triggers |
|-------|-------------|----------|
| **verify-mobile-accessibility** | Auditoría de accesibilidad y diseño móvil (viewport, touch targets, contraste, overflow) | `*.html`, `*.jsx`, `*.tsx`, `*.css` |
| **validate-accounting-precision** | Validación de precisión monetaria (anti-float) y estados transaccionales | `*.py`, `*.sql` |
| **audit-db-security** | Auditoría de reglas de seguridad Firestore, Storage y RLS de Supabase | `*rules*`, `*.sql`, `supabase/` |

## Instalación

```bash
git clone https://github.com/abrahancodigo/skillsopencode.git
```

### Opción A: Usar como proyecto (recomendado)
Abre OpenCode desde el directorio clonado. Los agentes, skills y el AGENTS.md se cargan automáticamente.

### Opción B: Copiar a configuración global
```bash
cp -r skillsopencode/.opencode/skills/* ~/.config/opencode/skills/
cp -r skillsopencode/.opencode/agents/* ~/.config/opencode/agents/
```

## Proyectos compatibles

- **DalseShop** (`dalseshop/`) — Tienda en línea React + Vite + Tailwind + Supabase + Firebase
- **Control Interlogic** (`controlinterlogic/`) — Sistema de entregas y despachos vanilla JS + Firebase
