# StoriX

An intelligent file management platform with chunked uploads, resumable transfers, deduplication, and centralized digital asset organization.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js, Redux Toolkit, Tailwind CSS |
| Backend | NestJS, TypeScript |
| Database | PostgreSQL |
| Cache | Redis |
| API Docs | Swagger |

---

## Features

- **Chunked Uploads** — Large files split into chunks for reliable, resumable transfers
- **Resumable Transfers** — Upload state persisted in Redis; resume interrupted uploads without restarting
- **File Deduplication** — SHA-256 content hashing prevents redundant storage of identical files
- **Metadata-Driven Search** — Filter and search files by name, type, size, and date
- **Access-Controlled Sharing** — Role-based permissions (owner / editor / viewer) per file and folder
- **Version-Aware Lifecycle** — File versioning with history tracking and restore support
- **Storage Analytics** — Per-user storage usage breakdown and quota tracking
- **Folder Hierarchy** — Nested folder structure with full tree navigation

---

## Architecture

```
Client (React + Redux Toolkit)
        ↓
  NestJS REST API
        ↓               ↓
  PostgreSQL          Redis
  (metadata,        (upload session
   folders,          state, dedup
   users, ACL)       hash cache)
```

---

## Project Structure

```
storix/
├── client/                   # React frontend
│   ├── src/
│   │   ├── components/       # UI components
│   │   ├── store/            # Redux Toolkit slices
│   │   ├── pages/            # Route-level pages
│   │   └── services/         # API calls
├── server/                   # NestJS backend
│   ├── src/
│   │   ├── auth/             # JWT auth module
│   │   ├── files/            # Upload, chunking, dedup
│   │   ├── folders/          # Folder tree management
│   │   ├── sharing/          # RBAC + shareable links
│   │   ├── versions/         # File versioning
│   │   └── analytics/        # Storage stats
├── docker-compose.yml
└── README.md
```


---

## Key Design Decisions

**Chunked Upload Flow**
Files are split client-side into 5MB chunks. Each chunk is uploaded independently with an index and upload session ID. The server tracks received chunks in Redis and reassembles the file once all chunks arrive, verifying integrity via SHA-256.

**Deduplication**
Before storing, the server computes a SHA-256 hash of the file content. If the hash already exists in the database, the file blob is not stored again — only a new metadata record pointing to the existing blob is created.

**RBAC**
Each file and folder has an ACL table entry mapping users to roles (`owner`, `editor`, `viewer`). Shareable links generate signed tokens with embedded permissions and optional expiry.

---
