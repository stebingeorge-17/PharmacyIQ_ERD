## User & Inventory Management Diagram

```mermaid
erDiagram
    "**_User & Inventory Management Diagram_**"

    Manufacturer {
        UUID id PK
        string name "Unique name"
        string short_code "Unique short code"
        string country
    }

    Role {
        UUID id PK
        string name "Unique role name"
        string description
    }

    User {
        UUID id PK
        string username
        UUID role_id FK
    }

    Store {
        UUID id PK
        string name
        string location_code
    }

    ProductCategory {
        UUID id PK
        string name
        string description
    }

    ProductMaster {
        UUID id PK
        string sku
        string barcode_primary
        json barcodes_json
        string name
        string form
        string strength
        string uom
        integer pack_size
        string nhs_code
        string storage_conditions
        string status
        UUID category_id FK
        UUID manufacturer_id FK
    }

    BinLocation {
        UUID id PK
        string bin_code
        string type
        integer capacity
        string temp_req
        UUID store_id FK
    }

    BatchStock {
        UUID id PK
        string batch_no
        string lot_no
        date expiry_date
        decimal qty_on_hand
        decimal qty_reserved
        string status
        string hold_reason
        datetime last_movement_at
        UUID product_id FK
        UUID store_id FK
        UUID bin_id FK
    }

    InventoryAdjustment {
        UUID id PK
        decimal qty_delta
        string reason_code
        string comment
        string status
        datetime approved_at
        UUID product_id FK
        UUID batch_id FK "Nullable"
        UUID store_id FK
        UUID requested_by_id FK
        UUID approved_by_id FK "Nullable"
    }

    ReconciliationSession {
        UUID id PK
        string status
        datetime started_at
        datetime closed_at
        UUID store_id FK
        UUID started_by_id FK
    }

    ReconciliationCount {
        UUID id PK
        decimal counted_qty
        decimal system_qty
        decimal variance
        string comment
        UUID session_id FK
        UUID product_id FK
        UUID batch_id FK
        UUID bin_id FK
    }

    InventoryAlert {
        UUID id PK
        string type
        string severity
        string threshold_value
        string observed_value
        string status
        datetime resolved_at
        UUID product_id FK
        UUID batch_id FK "Nullable"
        UUID store_id FK
        UUID assignee_id FK "Nullable"
    }

    CategoryThreshold {
        UUID id PK
        integer min_qty
        integer max_qty
        integer expiring_days
        integer unused_days
        UUID store_id FK
        UUID category_id FK
    }


    %% --- Relationships ---
    Manufacturer ||--|{ ProductMaster : "produces"
    Role ||--|{ User : "is assigned to"
    User ||--|{ InventoryAdjustment : "requests/approves"
    User ||--|{ ReconciliationSession : "starts"
    User ||--o{ InventoryAlert : "is assigned to"
    Store ||--|{ BinLocation : "has"
    Store ||--|{ BatchStock : "contains"
    Store ||--|{ InventoryAdjustment : "occurs in"
    Store ||--|{ ReconciliationSession : "is for"
    Store ||--|{ InventoryAlert : "is raised for"
    Store |o--|{ CategoryThreshold : "has"
    ProductCategory ||--|{ ProductMaster : "categorizes"
    ProductCategory |o--|{ CategoryThreshold : "applies to"
    ProductMaster ||--|{ BatchStock : "has"
    ProductMaster ||--|{ InventoryAdjustment : "is for"
    ProductMaster ||--|{ ReconciliationCount : "is for"
    ProductMaster ||--|{ InventoryAlert : "is for"
    BinLocation ||--o{ BatchStock : "holds"
    BinLocation ||--|{ ReconciliationCount : "happens in"
    BatchStock |o--|| InventoryAdjustment : "can be for"
    BatchStock ||--|{ ReconciliationCount : "is for"
    BatchStock |o--|{ InventoryAlert : "can be for"
    ReconciliationSession ||--|{ ReconciliationCount : "contains"

```
