# StoriX
### Distributed File Management System for Intelligent, Secure, and Scalable Storage

StoriX is a modern distributed file management platform designed to provide secure, scalable, and efficient file storage across multiple nodes. It enables users to upload, organize, retrieve, and share files while ensuring reliability through distributed architecture principles.

Built as a system-design focused project, StoriX demonstrates concepts relevant to large-scale backend engineering such as distributed storage, metadata management, replication, authentication, fault tolerance, and scalable API design.

---

## Features

- Distributed file storage across multiple nodes
- File upload, download, delete, and version management
- Folder organization and hierarchical file system
- Metadata indexing for fast retrieval
- Secure user authentication and authorization
- File sharing with permission-based access
- Replication for fault tolerance
- Storage usage analytics dashboard
- Search functionality for files and folders
- Activity logs and audit trails

---

## Tech Stack

### Frontend
- React.js
- Tailwind CSS
- TypeScript

### Backend
- Node.js
- Express.js / NestJS

### Database
- PostgreSQL
- Redis

### Distributed Systems / Infrastructure
- Docker
- MinIO / Local Storage Nodes
- NGINX
- Message Queue (RabbitMQ / Kafka)

### Authentication
- JWT
- Role-Based Access Control

---

## System Architecture

StoriX follows a distributed architecture where:

- Clients interact through a frontend dashboard
- API Gateway handles requests
- Authentication Service validates users
- Metadata Service manages file information
- Storage Nodes store file chunks
- Replication Service ensures redundancy
- Search Service enables fast discovery
- Monitoring Service tracks system health

---

## Core Modules

- User Management
- Authentication & Authorization
- File Upload Service
- Chunking & Distribution Engine
- Metadata Manager
- Replication Manager
- File Retrieval Engine
- Sharing & Permissions
- Activity Logging
- Monitoring Dashboard

---

## Project Structure

```bash
StoriX/
│
├── frontend/
├── backend/
├── services/
│   ├── auth-service/
│   ├── metadata-service/
│   ├── storage-service/
│   ├── replication-service/
│   └── search-service/
│
├── docker/
├── docs/
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone https://github.com/Koushik-aii/StoriX.git
cd StoriX
```

### Backend Setup

```bash
cd backend
npm install
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## Future Enhancements

- Chunk-level deduplication
- End-to-end encryption
- Real-time collaborative file editing
- CDN integration
- AI-powered smart file categorization
- File summarization and semantic search
- Auto backup recovery

---

## Why StoriX?

StoriX is designed to simulate engineering concepts used in systems like:

- Google Drive
- Dropbox
- AWS S3
- OneDrive

This project highlights distributed systems design, scalable backend architecture, storage engineering, and secure file management.

---

## Contributors

- Sai Koushik Chowdary Thati

---

## License

MIT License
