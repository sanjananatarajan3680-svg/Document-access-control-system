# Document Access Control System

## 1. Collection Names and Number of Sample Documents

| Collection name | Sample documents |
|---|---:|
| `users` | 7 |
| `documents` | 13 |
| `access_requests` | 61 |

*The numbers above are illustrative sample record counts for the documentation, not verified counts from your live database.*

## 2. Collection Names and Why They Exist

| Collection name | Why it exists |
|---|---|
| `users` | Stores registered user and admin account details, login information, password hashes, and roles (`USER` or `ADMIN`). |
| `documents` | Stores the documents uploaded by admins, including document title, description, file location, uploader, and upload date. |
| `access_requests` | Records users' requests to access documents and stores the admin's approval or rejection decision. |

## 3. ER Diagram

```mermaid
erDiagram
    USERS ||--o{ DOCUMENTS : uploads
    USERS ||--o{ ACCESS_REQUESTS : submits
    DOCUMENTS ||--o{ ACCESS_REQUESTS : receives

    USERS {
        INT user_id PK
        VARCHAR name
        VARCHAR email
        VARCHAR password
        ENUM role
        DATETIME created_at
    }

    DOCUMENTS {
        INT document_id PK
        VARCHAR title
        TEXT description
        VARCHAR file_path
        INT uploaded_by FK
        DATETIME uploaded_at
    }

    ACCESS_REQUESTS {
        INT request_id PK
        INT user_id FK
        INT document_id FK
        ENUM status
        DATETIME requested_at
        DATETIME reviewed_at
    }
```

## 4. Relationships — Essential Relationships

| No. | Relationship | Type | Field / implementation | Meaning |
|---:|---|---|---|---|
| 1 | Users → Documents (uploads) | 1:M | `documents.uploaded_by` → `users.user_id` | One admin can upload many documents. Each document records the admin who uploaded it. |
| 2 | Users → Access Requests (submits) | 1:M | `access_requests.user_id` → `users.user_id` | One user can submit many access requests. Each request belongs to one user. |
| 3 | Documents → Access Requests (receives) | 1:M | `access_requests.document_id` → `documents.document_id` | One document can receive many access requests. Each request refers to one document. |
