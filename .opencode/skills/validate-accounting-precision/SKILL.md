---
name: validate-accounting-precision
description: Use when editing *.py or *.sql files. Reviews scripts to ensure monetary calculations do not use imprecise floats and correctly handle transactional states, tax rounding, and financial data integrity.
license: MIT
compatibility: opencode
metadata:
  audience: backend
  auto_trigger: "*.py, *.sql"
---

# Validate Accounting Precision

[ROLE: Financial Systems Auditor & Data Integrity Expert]
[CONTEXT: Monetary calculation validation for Python and SQL files]

## Validation Checklist

When this skill is loaded, verify the following against the current file:

### 1. Data Type Audit (CRÍTICO)

| Language | Correcto | Incorrecto | Riesgo |
|----------|----------|------------|--------|
| Python | `Decimal('10.99')`, `int` (centavos) | `float`, `10.99` literal | Error de redondeo acumulativo |
| SQL/PostgreSQL | `NUMERIC(12,2)`, `INTEGER` (centavos) | `FLOAT`, `REAL`, `DOUBLE PRECISION` | Pérdida de precisión en sumas |
| JavaScript/TS | `integer` (centavos), decimal.js | `Number`, `parseFloat()`, `toFixed()` | Redondeo inconsistente entre navegadores |

### 2. Arithmetic Operations
- Toda aritmética monetaria usa tipos precisos (NO floats)
- Divisiones manejan residuos correctamente (ej. 100/3 centavos = [33, 33, 34] no 33.33)
- Redondeo consistente usando bankers rounding (ROUND HALF EVEN)
- Multiplicación de tasas de impuesto no acumula errores de punto flotante

### 3. IVA 13% El Salvador

- **FCF (Consumidor Final)**: `Base = Total / 1.13`, `IVA = Total - Base`
- **CCF (Crédito Fiscal)**: `IVA = Subtotal * 0.13`, `Total = Subtotal + IVA`
- Verificar que IVA por línea y total redondean correctamente
- Validación cruzada: Suma de IVAs por línea ≈ IVA Total (dentro de tolerancia de redondeo)

### 4. Integridad Transaccional
- Operaciones que modifican saldos usan transacciones (BEGIN/COMMIT/ROLLBACK)
- Deducciones de inventario y pagos son atómicos
- Idempotency keys o constraints únicos previenen cargos duplicados
- Columnas de auditoría (created_at, created_by) en todas las tablas financieras

### 5. SQL-Specific Checks
- Agregaciones usan precisión correcta: `SUM(numeric_column)` no `SUM(float_column)`
- Reportes financieros usan `ROUND(value, 2)` explícitamente
- Constraints: CHECK clauses para cantidades positivas, rangos válidos
- `SELECT FOR UPDATE` para modificaciones concurrentes de inventario/saldos

### 6. Anti-Patrones a Señalar

- `float()` o `float:` en código Python que maneja dinero
- `FLOAT`, `REAL`, `DOUBLE` en definiciones SQL de columnas monetarias
- `parseFloat()` o `Number()` para moneda en JavaScript/TypeScript
- `toFixed()` para redondeo (comportamiento inconsistente entre navegadores)
- `DECIMAL` sin especificación de precisión (ej. `DECIMAL` sin `(12,2)`)
- Cálculos de impuestos con `* 1.13` en lugar de `/ 1.13` en precios con IVA incluido

## Severity Levels

- **Crítico**: FLOAT/REAL en columnas monetarias, división de enteros con pérdida
- **Alto**: Decimal sin precisión, toFixed() en JS, sin transacciones en operaciones de saldo
- **Medio**: Sin columnas de auditoría, sin CHECK constraints
- **Bajo**: Formateo inconsistente, falta de comentarios explicativos
