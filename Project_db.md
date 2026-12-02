# Document Access Control System

## 1. Collection names and number of sample documents

![Collection names and number of sample documents](images/table1_collections.png)

*The numbers above are illustrative sample record counts for the documentation, not verified counts from your live database.*

## 2. Collection names and why they exist

![Collection names and why they exist](images/table2_why_they_exist.png)

## 3. ER diagram

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': '#ffffff', 'mainBkg': '#E6E6FA', 'primaryColor': '#E6E6FA', 'primaryTextColor': '#333333', 'primaryBorderColor': '#B4A7D6', 'secondaryColor': '#E6E6FA', 'tertiaryColor': '#ffffff', 'lineColor': '#333333', 'textColor': '#333333', 'edgeLabelBackground': '#ffffff', 'attributeBackgroundColorOdd': '#EFEBFC', 'attributeBackgroundColorEven': '#E6E6FA'}, 'themeCSS': 'svg { background-color: #ffffff; } .relationshipLabelBox { fill: #ffffff; opacity: 1; } .relationshipLabel { fill: #333333; }'}}%%
erDiagram
    USERS ||--o{ DOCUMENTS : uploads
    USERS ||--o{ ACCESS_REQUESTS : submits
    USERS ||--o{ ACCESS_REQUESTS : reviews
    DOCUMENTS ||--o{ ACCESS_REQUESTS : receives
    USERS ||--o{ AUDIT_LOGS : performs
    USERS ||--o{ REVOKED_TOKENS : owns

    USERS {
        ObjectId _id PK
        string name
        string email
        string passwordHash
        string role
        date createdAt
    }

    DOCUMENTS {
        ObjectId _id PK
        string title
        string description
        string filePath
        ObjectId uploadedBy FK
        date uploadedAt
    }

    ACCESS_REQUESTS {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId documentId FK
        string status
        ObjectId reviewedBy FK
        date requestedAt
        date reviewedAt
    }

    AUDIT_LOGS {
        ObjectId _id PK
        ObjectId userId FK
        string action
        string entityType
        ObjectId entityId
        date createdAt
    }

    REVOKED_TOKENS {
        ObjectId _id PK
        ObjectId userId FK
        string token
        date expiresAt
    }
```

## 4. Relationships — 6 essential relationships

Cardinality: `1:M` means one-to-many.

![Essential relationships](images/table4_relationships.png)
