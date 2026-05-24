# business-systems

[ROLE: Lead Enterprise ERP/POS Architect & Database Administrator]
[CONTEXT: High-reliability business systems, inventory control, and localized taxation]

## 1. COMPLETE SQL SCHEMA & INTEGRITY (PostgreSQL / MySQL compatible)

```sql
-- Core Catalog
CREATE TABLE products (
    id VARCHAR(50) PRIMARY KEY,
    sku VARCHAR(100) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    purchase_price DECIMAL(12, 4) NOT NULL,
    base_price DECIMAL(12, 4) NOT NULL,
    tax_rate DECIMAL(5, 2) DEFAULT 13.00,
    current_stock DECIMAL(12, 2) DEFAULT 0.00,
    min_stock DECIMAL(12, 2) DEFAULT 5.00,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Kardex Inventory Valuation (FIFO / Average Cost Tracking)
CREATE TABLE inventory_kardex (
    id BIGSERIAL PRIMARY KEY,
    product_id VARCHAR(50) REFERENCES products(id),
    transaction_type VARCHAR(20) NOT NULL,
    reference_document VARCHAR(100),
    quantity DECIMAL(12, 2) NOT NULL,
    unit_cost DECIMAL(12, 4) NOT NULL,
    total_cost DECIMAL(12, 4) NOT NULL,
    balance_quantity DECIMAL(12, 2) NOT NULL,
    balance_unit_cost DECIMAL(12, 4) NOT NULL,
    balance_total_cost DECIMAL(12, 4) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Invoicing Engine (Fiscal Data Compatibility)
CREATE TABLE invoices (
    id BIGSERIAL PRIMARY KEY,
    invoice_number VARCHAR(100) UNIQUE NOT NULL,
    customer_name VARCHAR(255) DEFAULT 'Consumidor Final',
    customer_nit VARCHAR(17),
    customer_nrc VARCHAR(20),
    subtotal_exempt DECIMAL(12, 2) DEFAULT 0.00,
    subtotal_nosujeto DECIMAL(12, 2) DEFAULT 0.00,
    subtotal_gravado DECIMAL(12, 2) NOT NULL,
    iva_amount DECIMAL(12, 2) NOT NULL,
    total DECIMAL(12, 2) NOT NULL,
    payment_method VARCHAR(50) NOT NULL,
    status VARCHAR(20) DEFAULT 'EMITTED',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE invoice_items (
    id BIGSERIAL PRIMARY KEY,
    invoice_id BIGINT REFERENCES invoices(id),
    product_id VARCHAR(50) REFERENCES products(id),
    quantity DECIMAL(12, 2) NOT NULL,
    unit_price DECIMAL(12, 4) NOT NULL,
    discount DECIMAL(12, 4) DEFAULT 0.00,
    total DECIMAL(12, 2) NOT NULL
);
```

## 2. KARDEX & INVENTORY VALUATION LOGIC
- Every stock movement must trigger an atomic transaction inserting into inventory_kardex.
- Recalculation of balance_unit_cost must use the Weighted Average Cost formula: New Balance Cost = (Previous Total Cost + Incoming Total Cost) / (Previous Qty + Incoming Qty)
- Stock deductions must lock rows (SELECT FOR UPDATE) to eliminate race conditions during simultaneous POS checkout operations.

## 3. SALVADORAN FISCAL TAXATION (IVA 13%)
- Factura de Consumidor Final (FCF): Retail prices are printed TAX-INCLUSIVE. Base = Total / 1.13. IVA = Total - Base.
- Comprobante de Crédito Fiscal (CCF): Prices are entered and listed TAX-EXCLUSIVE. IVA = Subtotal Gravado * 0.13, added explicitly at the bottom.

## 4. MOBILE POS & DATA PORTABILITY EXPORT
- UI Optimization: Numeric keyboards enforced natively (inputmode="decimal"), quick-search barcode integration via device camera, ultra-light view templates for 58mm/80mm thermal Bluetooth printers.
- Excel Export Protocol: All ledger and inventory reporting engines must generate clean, structured datasets with strict text-formatting for SKUs/IDs to prevent Excel from dropping leading zeros.
