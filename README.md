# StoriX

### Secure File Management Platform

StoriX is a backend-focused file management platform being built to provide secure storage, organization, retrieval, and controlled sharing of digital assets through a clean dashboard experience.

The project focuses on solving common file management challenges such as unorganized storage, inefficient retrieval, lack of secure access control, and difficulty managing growing digital content.

StoriX is designed with scalable application architecture in mind, emphasizing modular backend services, structured file handling workflows, metadata organization, and secure API-driven communication.

---

## Features

StoriX enables users to:

- Upload and securely store files
- Download and retrieve stored files efficiently
- Organize content using folder-based management
- Search files through metadata-driven lookup
- Share files with controlled access permissions
- Monitor storage usage and file activity
- Manage file lifecycle operations including upload, retrieval, organization, and deletion

---

## Tech Stack

**Frontend**
- React.js
- Redux Toolkit
- Tailwind CSS

**Backend**
- NestJS
- TypeScript
- REST APIs
- Multer

**Database**
- PostgreSQL

**Tools**
- Swagger
- Git/GitHub

---

## Architecture

StoriX follows a modular client-server architecture.

The frontend dashboard provides an interface for user interactions such as file uploads, browsing stored content, searching files, and managing access.

The backend handles business logic including:

- authentication and authorization
- secure file handling
- metadata management
- storage operations
- permission validation
- API request processing

PostgreSQL is used for structured storage of user records, file metadata, access permissions, and organizational data.

Multer manages secure file upload handling within backend workflows.

Redux Toolkit supports frontend state management for responsive user interactions.

---

## Project Structure

```bash
StoriX/
│
├── frontend/
│   ├── components/
│   ├── pages/
│   ├── redux/
│   └── services/
│
├── backend/
│   ├── modules/
│   ├── controllers/
│   ├── services/
│   ├── dto/
│   └── guards/
│
└── README.md
```

---

## Use Case

A user can upload important documents, organize them into folders, quickly search and retrieve them when needed, and securely share access with authorized users.

This makes StoriX useful as a centralized digital asset management platform for personal or organizational workflows.

---

