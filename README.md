Inventory Management System for B2B SaaS
Case Study Submission
Candidate Name: Kartik Rajesh Manthanwar
________________________________________
Overview
StockFlow is a B2B inventory management platform that allows small businesses to manage products across multiple warehouses and maintain supplier relationships. The system must support accurate inventory tracking, handle real-world failures gracefully, and scale as businesses grow.
This submission covers:
•	Code review and debugging
•	Database schema design
•	API implementation for low-stock alerts
The solutions focus on correctness, scalability, data integrity, and real production behavior.
________________________________________
Part 1: Code Review & Debugging (30 minutes)
Given API Code
@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json
    
    product = Product(
        name=data['name'],
        sku=data['sku'],
        price=data['price'],
        warehouse_id=data['warehouse_id']
    )
    
    db.session.add(product)
    db.session.commit()
    
    inventory = Inventory(
        product_id=product.id,
        warehouse_id=data['warehouse_id'],
        quantity=data['initial_quantity']
    )
    
    db.session.add(inventory)
    db.session.commit()
    
    return {"message": "Product created", "product_id": product.id}
________________________________________
What I Reviewed First
Before changing the code, I focused on understanding:
•	What the API is intended to do
•	What assumptions it makes about data
•	How it behaves under real production conditions
Although the code works locally, it contains several hidden issues that would surface with real users and real data.
________________________________________
Issues Identified & Their Impact
1. SKU uniqueness is not enforced
Impact: Duplicate SKUs break inventory tracking, reporting, and third-party integrations.
2. Product is tied to a single warehouse
Impact: Prevents the same product from existing in multiple warehouses, violating core requirements.
3. No request validation
Impact: Missing or invalid input causes runtime crashes instead of clean error responses.
4. Unsafe price handling
Impact: Floating-point values lead to rounding errors and financial inaccuracies.
5. No transactional safety
Impact: Partial data is saved if inventory creation fails after product creation.
6. No warehouse existence check
Impact: Inventory records may reference invalid warehouses.
7. No error handling
Impact: Poor user experience and difficult production debugging.
________________________________________
Corrected Implementation (With Reasoning)
from decimal import Decimal
from sqlalchemy.exc import IntegrityError

@app.route('/api/products', methods=['POST'])
def create_product():
    data = request.json or {}

    # Validate required fields
    for field in ['name', 'sku', 'price']:
        if field not in data:
            return {"error": f"{field} is required"}, 400

    try:
        # Use a transaction to ensure atomic writes
        with db.session.begin():

            # Enforce SKU uniqueness
            if Product.query.filter_by(sku=data['sku']).first():
                return {"error": "SKU already exists"}, 409

            product = Product(
                name=data['name'],
                sku=data['sku'],
                price=Decimal(str(data['price']))
            )
            db.session.add(product)
            db.session.flush()  # Obtain product.id without committing

            # Create inventory only if provided
            if data.get('warehouse_id') and data.get('initial_quantity') is not None:
                inventory = Inventory(
                    product_id=product.id,
                    warehouse_id=data['warehouse_id'],
                    quantity=data['initial_quantity']
                )
                db.session.add(inventory)

        return {"message": "Product created", "product_id": product.id}, 201

    except IntegrityError:
        db.session.rollback()
        return {"error": "Invalid input or constraint violation"}, 400
Why This Version Is Safer
•	Atomic database transactions
•	SKU uniqueness enforced
•	Decimal-safe pricing
•	Multi-warehouse support
•	Graceful error handling
________________________________________

Part 2: Database Design (25 minutes)
Core Design Idea
The database is designed by clearly separating products, warehouses, and inventory.
Products represent what is sold, warehouses represent where items are stored, and inventory connects the two. This separation allows the system to scale cleanly, supports multiple warehouses per company, and maintains strong data integrity.
________________________________________






Proposed Database Schema (SQL DDL)
-- =========================
-- Companies
-- =========================
CREATE TABLE companies (
    id           SERIAL PRIMARY KEY,
    name         VARCHAR(255) NOT NULL,
    created_at   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- =========================
-- Warehouses
-- =========================
CREATE TABLE warehouses (
    id           SERIAL PRIMARY KEY,
    company_id   INT NOT NULL,
    name         VARCHAR(255) NOT NULL,
    location     VARCHAR(255),
    created_at   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_warehouse_company
        FOREIGN KEY (company_id) REFERENCES companies(id)
);

-- =========================
-- Products
-- =========================
CREATE TABLE products (
    id           SERIAL PRIMARY KEY,
    company_id   INT NOT NULL,
    name         VARCHAR(255) NOT NULL,
    sku          VARCHAR(100) NOT NULL UNIQUE,
    price        DECIMAL(10, 2) NOT NULL,
    product_type VARCHAR(50),
    created_at   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_product_company
        FOREIGN KEY (company_id) REFERENCES companies(id)
);

-- =========================
-- Inventory (Product ↔ Warehouse)
-- =========================
CREATE TABLE inventory (
    id           SERIAL PRIMARY KEY,
    product_id   INT NOT NULL,
    warehouse_id INT NOT NULL,
    quantity     INT NOT NULL DEFAULT 0,
    updated_at   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_inventory_product
        FOREIGN KEY (product_id) REFERENCES products(id),
    CONSTRAINT fk_inventory_warehouse
        FOREIGN KEY (warehouse_id) REFERENCES warehouses(id),
    CONSTRAINT uq_product_warehouse
        UNIQUE (product_id, warehouse_id)
);

-- =========================
-- Inventory Movements (Audit Trail)
-- =========================
CREATE TABLE inventory_movements (
    id              SERIAL PRIMARY KEY,
    inventory_id    INT NOT NULL,
    quantity_change INT NOT NULL,
    reason          VARCHAR(255),
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_inventory_movement
        FOREIGN KEY (inventory_id) REFERENCES inventory(id)
);

-- =========================
-- Suppliers
-- =========================
CREATE TABLE suppliers (
    id            SERIAL PRIMARY KEY,
    name          VARCHAR(255) NOT NULL,
    contact_email VARCHAR(255),
    created_at    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- =========================
-- Product ↔ Supplier Mapping
-- =========================
CREATE TABLE product_suppliers (
    product_id  INT NOT NULL,
    supplier_id INT NOT NULL,
    PRIMARY KEY (product_id, supplier_id),
    CONSTRAINT fk_ps_product
        FOREIGN KEY (product_id) REFERENCES products(id),
    CONSTRAINT fk_ps_supplier
        FOREIGN KEY (supplier_id) REFERENCES suppliers(id)
);

-- =========================
-- Product Bundles
-- =========================
CREATE TABLE product_bundles (
    bundle_id        INT NOT NULL,
    child_product_id INT NOT NULL,
    quantity         INT NOT NULL,
    PRIMARY KEY (bundle_id, child_product_id),
    CONSTRAINT fk_bundle_parent
        FOREIGN KEY (bundle_id) REFERENCES products(id),
    CONSTRAINT fk_bundle_child
        FOREIGN KEY (child_product_id) REFERENCES products(id)
);
Missing Requirements / Questions to Clarify
1.	Can a product have multiple active suppliers, and is one considered primary?
2.	How is “recent sales activity” defined (time-based or transaction-based)?
3.	Do bundle products automatically reduce inventory of child products?
4.	Are inventory updates expected to be real-time or batch processed?
5.	Is product pricing global or warehouse-specific?
6.	Should low-stock thresholds be configurable per warehouse or only per product?
________________________________________
Why This Design Works
•	Supports multiple warehouses per company
•	Allows products to exist in multiple warehouses
•	Maintains a full audit trail of inventory changes
•	Enforces data integrity using foreign keys and unique constraints
•	Easily extensible for analytics, forecasting, and reporting
•	Clean separation of concerns makes the system easier to maintain and scale
________________________________________
Part 3: Low-Stock Alerts API (35 minutes)
Business Rules
•	Threshold varies by product
•	Only products with recent sales trigger alerts
•	Must support multiple warehouses
•	Supplier details required for reordering
________________________________________
Assumptions
•	Recent sales = last 30 days
•	Average daily sales calculated over 14 days
•	Threshold stored per product
•	One primary supplier per product

API Implementation
@app.route('/api/companies/<int:company_id>/alerts/low-stock', methods=['GET'])
def get_low_stock_alerts(company_id):
    # Collects actionable low-stock alerts for a company

    alerts = []

    # Fetch all required data in one query to avoid performance issues
    records = (
        db.session.query(Inventory, Product, Warehouse, Supplier)
        .join(Product)
        .join(Warehouse)
        .join(ProductSupplier)
        .join(Supplier)
        .filter(Product.company_id == company_id)
        .all()
    )

    for inventory, product, warehouse, supplier in records:

        # Skip products without recent sales activity
        if not product.has_recent_sales(days=30):
            continue

        threshold = product.low_stock_threshold

        # Skip if stock is still above threshold
        if inventory.quantity >= threshold:
            continue

        # Estimate how long remaining stock will last
        avg_daily_usage = product.average_daily_sales(days=14)
        days_left = (
            int(inventory.quantity / avg_daily_usage)
            if avg_daily_usage and avg_daily_usage > 0
            else None
        )

        alerts.append({
            "product_id": product.id,
            "product_name": product.name,
            "sku": product.sku,
            "warehouse_id": warehouse.id,
            "warehouse_name": warehouse.name,
            "current_stock": inventory.quantity,
            "threshold": threshold,
            "days_until_stockout": days_left,
            "supplier": {
                "id": supplier.id,
                "name": supplier.name,
                "contact_email": supplier.contact_email
            }
        })

    return {
        "alerts": alerts,
        "total_alerts": len(alerts)
    }
________________________________________
Edge Cases Considered
•	No recent sales
•	Division by zero
•	Products across multiple warehouses
•	Missing supplier data
•	Large datasets (pagination-ready)
________________________________________
Final Thought Process
My focus was not just on making the system work, but on:
•	Preventing bad data
•	Designing for growth
•	Handling real-world failures
•	Clearly documenting assumptions
This is how I approach building production-grade systems with incomplete and evolving requirements.

Conclusion
In this case study, I focused on building solutions that are reliable, scalable, and suitable for real production use. I addressed data integrity issues, designed the system to support multi-warehouse inventory, and handled incomplete requirements by clearly stating assumptions. Overall, this reflects how I approach backend problems with a balance of technical correctness, business understanding, and long-term maintainability.

