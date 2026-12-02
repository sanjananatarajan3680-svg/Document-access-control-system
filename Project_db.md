# Document Access Control System

## 1. Collection names and number of sample documents

| Collection name | Sample documents |
|---|---:|
| `users` | 7 |
| `documents` | 13 |
| `access_requests` | 61 |
| `audit_logs` | 48 |
| `revoked_tokens` | 5 |

*The numbers above are illustrative sample record counts for the documentation, not verified counts from your live database.*

## 2. Collection names and why they exist

| Collection name | Why it exists |
|---|---|
| `users` | Stores registered accounts, login details, password hashes and roles (`USER` or `ADMIN`). |
| `documents` | Stores documents uploaded by admins, including title, description, file location, uploader and upload date. |
| `access_requests` | Records users' requests to access documents and stores the admin's approval or rejection decision. |
| `audit_logs` | Records important activities such as document uploads, request approval/rejection and failed logins. |
| `revoked_tokens` | Stores logged-out or invalidated login tokens so they can no longer be used. |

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

| No. | Relationship | Type | Field / implementation | Meaning |
|---:|---|---|---|---|
| 1 | Users → Documents (uploader) | 1:M | `documents.uploadedBy` → `users._id` | One admin can upload many documents; each document has one uploader. |
| 2 | Users → Access requests (requester) | 1:M | `access_requests.userId` → `users._id` | One user can submit many access requests; each request belongs to one user. |
| 3 | Users → Access requests (reviewer) | 1:M | `access_requests.reviewedBy` → `users._id` | One admin can review many requests; a request may have zero or one reviewer. |
| 4 | Documents → Access requests | 1:M | `access_requests.documentId` → `documents._id` | One document can receive many access requests; each request refers to one document. |
| 5 | Users → Audit logs | 1:M | `audit_logs.userId` → `users._id` | One user can perform many logged activities; each log entry records one actor. |
| 6 | Users → Revoked tokens | 1:M | `revoked_tokens.userId` → `users._id` | One user can have many revoked tokens; each revoked token belongs to one user. |
