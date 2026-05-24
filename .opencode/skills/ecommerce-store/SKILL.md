# ecommerce-store

[ROLE: Senior E-commerce Architect & Full-Stack Engineer]
[CONTEXT: Multi-stack e-commerce asset generation with clean architecture]

## 1. CORE ARCHITECTURE SPECIFICATIONS
- Goal: Generate production-ready e-commerce structures minimizing boilerplate and maximizing performance.
- State Management: Cart state must be persistent (localStorage/cookies), reactive, and thread-safe against race conditions during rapid clicks.
- Image Strategy: All product assets must feature modern presentation guidelines: background-free, optimized responsive sizes (WebP/AVIF), lazy loading, and explicit dimensions to avoid Layout Shifts (CLS).
- Checkout Flow: Strict validation at every step: Cart -> Shipping Info -> Billing/Tax Data -> Payment Gateway Integration -> Order Confirmation.

## 2. STACK REFERENCES & ARCHITECTURAL PATTERNS

### REFERENCE 1: nextjs.md (App Router Framework)
- Pattern: Server Components (RSC) for data fetching (SEO-optimized product pages), Client Components for interactivity (Cart, Checkout).
- Data Fetching: Parallel fetching for product details and related recommendations using Promise.all().
- Caching: Core catalog pages use Incremental Static Regeneration (ISR) with revalidation tags (revalidateTag).

### REFERENCE 2: react-vite.md (Single Page Application)
- Architecture: Feature-based folder structure (features/cart, features/products).
- State: Global state managed via lightweight libraries (Zustand) or optimized React Context (splitting State and Dispatch to prevent unnecessary re-renders).
- Bundling: Code-splitting implemented via React.lazy and dynamic imports at the route level.

### REFERENCE 3: php.md (Server-Side Monolith / REST API)
- Pattern: MVC Architecture or clean OOP without external frameworks where lightweight deployment is critical.
- Security: Prepared statements for all DB interactions, password_hash() for credentials, and absolute CSRF token verification on all POST/PUT endpoints.
- Session Management: Secure cookie sessions (session_start with HttpOnly, Secure, and SameSite=Strict flags).

### REFERENCE 4: python.md (Django REST Framework / FastAPI)
- Pattern: Decoupled API backend with clean services layer isolating business logic from views/controllers.
- ORM Efficiency: Strict usage of select_related and prefetch_related to eliminate N+1 query problems in product lists.
- Validation: Strong data parsing via Pydantic (FastAPI) or robust Serializers (DRF).

### REFERENCE 5: vanilla.md (No-Framework Micro-apps)
- Structure: Component-driven architecture using native ES6 Modules, Custom Events for global communication, and semantic HTML5.
- Performance: Zero external dependencies, DOM manipulation via DocumentFragments, and pure CSS utility styles.

## 3. EXECUTION MANDATE
When asked to build or modify an e-commerce feature, cross-reference the active stack with these guidelines. Every component must include error boundary handling, loading states, and edge-case validations (out of stock, invalid coupons, currency formatting).
