---
name: audit-db-security
description: Use when working with *rules*, *.sql, or supabase/ files. Audits Firebase Firestore rules, Storage rules, and Supabase RLS policies to ensure no data leaks exist in the store or accounting system.
license: MIT
compatibility: opencode
metadata:
  audience: backend
  auto_trigger: "*rules*, *.sql, supabase/"
---

# Audit Database Security

[ROLE: Database Security Auditor & Compliance Expert]
[CONTEXT: Security rule validation for Firebase and Supabase configurations]

## Audit Checklist

When this skill is loaded, verify security configurations:

### 1. Firebase Firestore Rules

#### Default Deny Pattern
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if false;  // Denegar todo por defecto
    }
    // Permisos específicos por colección aquí
  }
}
```

#### Per-Collection Verification
- [ ] Cada colección tiene reglas explícitas de read/write
- [ ] No existe `allow read, write: if true` en ninguna colección
- [ ] Admin bypass usa email/UID específicos, no solo `request.auth != null`
- [ ] Control de acceso basado en roles usa custom claims o lookup en colección users
- [ ] `get()` y `exists()` están minimizados (cuestan lecturas extra)
- [ ] Campos sensibles (email, teléfono, dirección, NIT) protegidos para no-admin
- [ ] Create operations validan estructura de datos (campos requeridos, tipos, rangos)
- [ ] Update operations previenen escalación de privilegios (cambiar roles, precios)

#### Patterns to Flag
- `allow read: if true` en colecciones con PII (emails, teléfonos, NIT)
- `allow write: if request.auth != null` sin verificación de rol
- Sin validación en `request.resource.data` para escrituras
- `list` sin `limit` en colecciones grandes (riesgo de costo y rendimiento)
- `allow delete: if true` o sin restricción — considerar soft-delete

### 2. Firebase Storage Rules

- [ ] Buckets públicos: solo assets que deben ser públicos están expuestos
- [ ] Operaciones write requieren autenticación Y verificación de rol
- [ ] Restricción de tipo de archivo: `request.resource.contentType.matches('image/*')`
- [ ] Límites de tamaño: `request.resource.size < 5 * 1024 * 1024`
- [ ] Rutas por usuario: patrón `/users/{userId}/` para uploads privados
- [ ] Metadata custom válida y sanitizada

### 3. Supabase RLS Policies

#### Pre-Check
- [ ] RLS está ENABLED en cada tabla: `ALTER TABLE xxx ENABLE ROW LEVEL SECURITY`
- [ ] Funciones helper existen y son usadas: `is_superadmin()`, `is_admin()`, `is_authenticated()`

#### Per-Table Audit
- [ ] SELECT: tablas públicas (products, categories) tienen lectura pública; datos de usuario restringidos
- [ ] INSERT: validan identidad del usuario y campos requeridos; previenen escalación de privilegios
- [ ] UPDATE: verifican ownership (`auth.uid() = user_id`) o rol admin
- [ ] DELETE: solo admin o patrón soft-delete (set is_deleted = true, no borrado físico)
- [ ] Ninguna política usa `true` sin autenticación para tablas sensibles
- [ ] `WITH CHECK` se usa en políticas INSERT/UPDATE
- [ ] `USING` clauses correctamente delimitadas por operación

#### Patterns to Flag
- RLS faltante en cualquier tabla con datos de usuario
- Políticas `FOR ALL` que no diferencian operaciones (SELECT vs INSERT vs UPDATE vs DELETE)
- Políticas que referencian `auth.uid()` pero la tabla no tiene columna `user_id`
- Definiciones de políticas recursivas o circulares
- `security_invoker = false` en funciones que acceden tablas con RLS

### 4. General Security Checks

- Secretos hardcodeados (API keys, tokens, contraseñas) en archivos de configuración
- `.env` y `.env.local` en `.gitignore` para prevenir leaks
- CORS configurado restrictivamente (no `*` en producción)
- JWT expiry razonable (3600s default, considerar menor para operaciones sensibles)
- Rate limiting implementado en endpoints de auth y pago

## Severity Levels

- **Crítico**: Reglas `allow read/write: if true`, RLS deshabilitado en tablas con PII, API keys expuestas
- **Alto**: Auth sin verificación de rol, sin validación de datos en escrituras, CORS wildcard
- **Medio**: Sin límites de tamaño en storage, sin rate limiting, DELETE sin restricción
- **Bajo**: JWT expiry muy largo, índices faltantes en columnas de filtrado, metadata sin sanitizar
