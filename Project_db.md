# Document Access Control System

## 1. Collection names and number of sample documents

| Collection name | Sample documents |
|---|---:|
| `users` | 7 |
| `documents` | 13 |
| `access_requests` | 61 |

*The numbers above are illustrative sample record counts for the documentation, not verified counts from your live database.*

## 2. Collection names and why they exist

| Collection name | Why it exists |
|---|---|
| `users` | Stores registered accounts, login details, password hashes and roles (`USER` or `ADMIN`). |
| `documents` | Stores documents uploaded by admins, including title, description, file location, uploader and upload date. |
| `access_requests` | Records users' requests to access documents and stores the admin's approval or rejection decision. |

## 3. ER diagram

```mermaid
%%{init: {'theme': 'default'}}%%
erDiagram
    USERS ||--o{ DOCUMENTS : uploads
    USERS ||--o{ ACCESS_REQUESTS : submits
    DOCUMENTS ||--o{ ACCESS_REQUESTS : receives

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
        date requestedAt
        date reviewedAt
    }
```

## 4. Relationships — 3 essential relationships

Cardinality: `1:M` means one-to-many.

| No. | Relationship | Type | Field / implementation | Meaning |
|---:|---|---|---|---|
| 1 | Users → Documents (uploader) | 1:M | `documents.uploadedBy` → `users._id` | One admin can upload many documents; each document has one uploader. |
| 2 | Users → Access requests (requester) | 1:M | `access_requests.userId` → `users._id` | One user can submit many access requests; each request belongs to one user. |
| 3 | Documents → Access requests | 1:M | `access_requests.documentId` → `documents._id` | One document can receive many access requests; each request refers to one document. |
