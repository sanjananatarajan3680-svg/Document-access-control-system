# DOCUMENT ACCESS CONTROL SYSTEM
### Database Design & Collection Documentation

> **Database:** MongoDB  
> **Database name:** `document_access_control`  
> **Status:** Proposed schema — to be verified against the final backend implementation.

---

## 1. Database Overview

The Document Access Control System provides controlled access to documents through an admin approval workflow.

| Role | Responsibilities |
|---|---|
| **USER** | Register, log in, view available documents, request access, and download documents after approval |
| **ADMIN** | Log in, upload and manage documents, review access requests, and approve or reject requests |

**Core rule:** A document can be downloaded only when the requesting user's access request for that document has the status `APPROVED`. The backend must verify this permission on every download request.

---

## 2. Collection Structure

The database contains three main collections.

| S. No. | Collection | Purpose |
|:---:|---|---|
| 1 | `users` | Stores user and admin account details |
| 2 | `documents` | Stores document metadata and the private file storage location |
| 3 | `access_requests` | Stores document access requests and admin review details |

---

## 3. Collection: `users`

**Purpose:** Stores registered account details for both USER and ADMIN roles.

| Field Name | Data Type | Key / Constraint | Description |
|---|---|---|---|
| `_id` | ObjectId | Primary identifier | Unique account ID |
| `name` | String | Required | Full name of the account holder |
| `email` | String | Required, Unique | Login email address |
| `passwordHash` | String | Required | BCrypt-hashed password |
| `role` | String | Required, Enum | Account role: `USER` or `ADMIN` |
| `createdAt` | Date | — | Account creation timestamp |
| `updatedAt` | Date | — | Last account update timestamp |

**Important validation:** Email must be unique. Passwords must never be stored as plain text.

---

## 4. Collection: `documents`

**Purpose:** Stores document details. The actual file should be stored privately; this collection stores its metadata and storage reference.

| Field Name | Data Type | Key / Constraint | Description |
|---|---|---|---|
| `_id` | ObjectId | Primary identifier | Unique document ID |
| `title` | String | Required | Document title |
| `description` | String | Optional | Short document description |
| `originalFileName` | String | Required | Original uploaded file name |
| `storagePath` | String | Required | Private file storage location |
| `contentType` | String | Required | File MIME type |
| `sizeBytes` | Number | — | File size in bytes |
| `uploadedBy` | ObjectId | Reference: `users._id` | Admin who uploaded the document |
| `createdAt` | Date | — | Upload timestamp |
| `isActive` | Boolean | Default: `true` | Indicates whether the document is available for requests |

**Important validation:** The file storage location must not be exposed as a public download URL. The backend should stream or serve the file only after checking approval.

---

## 5. Collection: `access_requests`

**Purpose:** Tracks each user's request to access a document and the admin's decision.

| Field Name | Data Type | Key / Constraint | Description |
|---|---|---|---|
| `_id` | ObjectId | Primary identifier | Unique request ID |
| `userId` | ObjectId | Reference: `users._id` | User who requested access |
| `documentId` | ObjectId | Reference: `documents._id` | Document for which access is requested |
| `status` | String | Required, Enum | `PENDING`, `APPROVED`, or `REJECTED` |
| `requestedAt` | Date | — | Request creation timestamp |
| `reviewedBy` | ObjectId | Reference: `users._id`, Optional | Admin who reviewed the request |
| `reviewedAt` | Date | Optional | Review timestamp |
| `reviewComment` | String | Optional | Admin's review note |

**Workflow:** A new request starts with `PENDING`. An admin changes it to `APPROVED` or `REJECTED`. Only `APPROVED` requests permit downloads.

---

## 6. Entity Relationship Diagram (ER Diagram)

The diagram below shows the logical relationships between the MongoDB collections. ObjectId references are used to connect documents across collections.

```mermaid
```mermaid
%%{init: {"theme": "base", "themeVariables": {"background": "#ffffff", "primaryColor": "#FCE4EC", "primaryTextColor": "#333333", "primaryBorderColor": "#E5A0B4", "lineColor": "#C98DA1", "secondaryColor": "#FFF1F5", "tertiaryColor": "#FFF8FA", "mainBkg": "#FCE4EC", "textColor": "#333333", "nodeBorder": "#E5A0B4"}}}%%
erDiagram
    USERS ||--o{ ACCESS_REQUESTS : submits
erDiagram
    USERS ||--o{ DOCUMENTS : uploads
    USERS ||--o{ ACCESS_REQUESTS : submits
    DOCUMENTS ||--o{ ACCESS_REQUESTS : receives
    USERS o|--o{ ACCESS_REQUESTS : reviews

    USERS {
        ObjectId _id PK
        String name
        String email UK
        String passwordHash
        String role
        Date createdAt
        Date updatedAt
    }

    DOCUMENTS {
        ObjectId _id PK
        String title
        String description
        String originalFileName
        String storagePath
        String contentType
        Number sizeBytes
        ObjectId uploadedBy FK
        Date createdAt
        Boolean isActive
    }

    ACCESS_REQUESTS {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId documentId FK
        String status
        Date requestedAt
        ObjectId reviewedBy FK
        Date reviewedAt
        String reviewComment
    }
```

---

## 7. Relationship Table

| S. No. | Parent Collection | Child Collection | Relationship | Reference Field |
|:---:|---|---|---|---|
| 1 | `users` | `documents` | One-to-Many | `documents.uploadedBy` → `users._id` |
| 2 | `users` | `access_requests` | One-to-Many | `access_requests.userId` → `users._id` |
| 3 | `documents` | `access_requests` | One-to-Many | `access_requests.documentId` → `documents._id` |
| 4 | `users` | `access_requests` | One-to-Many (admin review) | `access_requests.reviewedBy` → `users._id` |

**MongoDB note:** These are logical references using ObjectId values. MongoDB does not automatically enforce foreign-key constraints; the application must validate that referenced records exist and that the referenced user has the correct role.

---

## 8. Access Request Status

| Status | Meaning | Download Permission |
|---|---|---|
| `PENDING` | Waiting for admin review | Not allowed |
| `APPROVED` | Admin approved the request | Allowed |
| `REJECTED` | Admin rejected the request | Not allowed |

---

## 9. Suggested Indexes and Validation

| Collection | Field(s) | Index / Validation | Reason |
|---|---|---|---|
| `users` | `email` | Unique index | Prevent duplicate accounts |
| `documents` | `isActive` | Index | Efficiently list active documents |
| `access_requests` | `userId`, `documentId` | Compound index | Efficiently find a user's request for a document |
| `access_requests` | `status` | Index | Efficiently filter requests by approval status |

The backend should also validate role values, request status transitions, and referenced ObjectIds. If the application permits only one active request per user-document pair, enforce that rule in the service logic or with an appropriate database constraint.

---

## 10. Security Rules

1. Store passwords only as BCrypt hashes.
2. Require JWT authentication for protected endpoints.
3. Only ADMIN users can upload, update, or manage documents.
4. Only ADMIN users can approve or reject access requests.
5. Authenticated USER accounts can request document access.
6. Allow downloads only when the matching access request is `APPROVED`.
7. Check download permission on the backend for every download attempt.
8. Keep uploaded files in private storage; do not expose storage paths publicly.
9. Read sensitive configuration from environment variables.

---

## 11. Database Summary

| Item | Design |
|---|---|
| Database | `document_access_control` |
| Database type | MongoDB |
| Total collections | 3 |
| Collections | `users`, `documents`, `access_requests` |
| Relationship method | ObjectId references |
| Access control | JWT authentication + role-based authorization + approval check |

---

*Documentation note: This file describes the proposed database design. Update the field names, constraints, and indexes if the implemented MongoDB models differ.*
