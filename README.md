# APS Viewer Agent Platform

A full-stack platform integrating Autodesk Platform Services (APS) Viewer SDK with GitHub Copilot SDK to enable natural language interaction with 3D models.

## Features

- **3D Model Visualization**: View and interact with APS models using the Viewer SDK v7
- **AI-Powered Agent**: Natural language interaction via GitHub Copilot SDK
- **Element Manipulation**: Hide/show elements, transitions, isolation
- **BOQ Calculation**: Extract and calculate Bill of Quantities from model properties
- **Drawing & Markup**: Draw annotations and add notes to viewer elements
- **Project Management**: Organize models into projects with database storage
- **Data Synchronization**: Automatic sync of buckets, objects, manifests, and metadata from APS

## Architecture Overview

```mermaid
graph TB
    subgraph Frontend["Frontend (React + TypeScript)"]
        UI[Project Browser UI]
        Viewer[APS Viewer Component]
        Toolbar[Toolbar Component]
        AgentUI[Agent Window]
        Store[Zustand State Store]
    end

    subgraph Backend["Backend (Express + TypeScript)"]
        API[API Routes]
        SyncService[Sync Service]
        ProjectService[Project Service]
        APSClient[APS API Client]
        AgentService[Agent Service]
    end

    subgraph Database["Database (SQLite + Prisma)"]
        Projects[(Projects)]
        Buckets[(Buckets)]
        Files[(Object Files)]
        Manifests[(Manifests)]
        Derivatives[(Derivatives)]
        Viewables[(Model Viewables)]
        Thumbnails[(Thumbnails)]
    end

    subgraph External["External Services"]
        APS[Autodesk Platform Services]
        Copilot[GitHub Copilot SDK]
    end

    UI --> API
    Viewer --> API
    Toolbar --> API
    AgentUI --> API

    API --> ProjectService
    API --> SyncService
    API --> AgentService

    SyncService --> APSClient
    ProjectService --> Database
    SyncService --> Database
    APSClient --> APS

    AgentService --> Copilot
    AgentService --> APSClient

    Database --> Projects
    Database --> Buckets
    Database --> Files
    Database --> Manifests
    Database --> Derivatives
    Database --> Viewables
    Database --> Thumbnails

    Viewer --> APS
```

## Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant SyncService
    participant APS
    participant Database

    User->>Frontend: Click "Sync" Button
    Frontend->>Backend: POST /api/sync
    Backend->>SyncService: Trigger Sync
    
    SyncService->>APS: List Buckets
    APS-->>SyncService: Buckets List
    
    loop For Each Bucket
        SyncService->>APS: List Objects
        APS-->>SyncService: Objects List
        
        loop For Each Object
            SyncService->>APS: Get Manifest
            APS-->>SyncService: Manifest Data
            
            alt Manifest Success
                SyncService->>APS: Get Metadata
                APS-->>SyncService: Viewables/GUIDs
                SyncService->>APS: Get Thumbnail
                APS-->>SyncService: Thumbnail Image
            end
            
            SyncService->>Database: Upsert ObjectFile
            SyncService->>Database: Upsert Manifest
            SyncService->>Database: Upsert Derivatives
            SyncService->>Database: Upsert Viewables
            SyncService->>Database: Save Thumbnail
        end
    end
    
    SyncService-->>Backend: Sync Complete
    Backend-->>Frontend: Sync Status
    Frontend-->>User: Show Progress/Complete
```

## Project Data Model

```mermaid
erDiagram
    Project ||--o{ ProjectFile : "has"
    ProjectFile }o--|| ObjectFile : "references"
    Bucket ||--o{ ObjectFile : "contains"
    ObjectFile ||--o| Manifest : "has"
    Manifest ||--o{ Derivative : "has"
    Derivative ||--o{ Derivative : "parent-child"
    ObjectFile ||--o{ ModelViewable : "has"
    ObjectFile ||--o| Thumbnail : "has"

    Project {
        int id PK
        string name
        string description
        datetime createdAt
        datetime updatedAt
    }

    Bucket {
        int id PK
        string bucketKey UK
        string policyKey
        datetime createdDate
        string region
        datetime syncedAt
    }

    ObjectFile {
        int id PK
        int bucketId FK
        string objectKey
        string objectId UK
        string urn UK
        string sha1
        int size
        string fileName
        string fileExtension
        datetime syncedAt
    }

    ProjectFile {
        int id PK
        int projectId FK
        int objectFileId FK
    }

    Manifest {
        int id PK
        int objectFileId FK
        string status
        string progress
        string urn
        datetime syncedAt
    }

    Derivative {
        int id PK
        int manifestId FK
        int parentId FK
        string name
        string status
        string outputType
    }

    ModelViewable {
        int id PK
        int objectFileId FK
        string guid
        string role
        string name
    }

    Thumbnail {
        int id PK
        int objectFileId FK
        string filePath
        int width
        int height
    }
```

## User Interaction Flow

```mermaid
sequenceDiagram
    participant User
    participant ProjectBrowser
    participant Backend
    participant Database
    participant Viewer

    User->>ProjectBrowser: Open Project Browser
    ProjectBrowser->>Backend: GET /api/projects
    Backend->>Database: Query Projects & Files
    Database-->>Backend: Projects Data
    Backend-->>ProjectBrowser: Projects List
    
    User->>ProjectBrowser: Select File
    ProjectBrowser->>Backend: GET /api/files/:id
    Backend->>Database: Get File Details
    Database-->>Backend: File with URN
    Backend-->>ProjectBrowser: File Data
    
    ProjectBrowser->>Viewer: Load Model (URN)
    Viewer->>Backend: GET /api/aps/viewer-token
    Backend-->>Viewer: Access Token
    Viewer->>APS: Load Model with Token
    APS-->>Viewer: Model Data
    Viewer-->>User: Display 3D Model
```

## Component Relationships

```mermaid
graph LR
    subgraph "Frontend Components"
        PB[ProjectBrowser]
        TB[Toolbar]
        VW[Viewer]
        AW[AgentWindow]
    end

    subgraph "Backend Services"
        PS[ProjectService]
        SS[SyncService]
        AC[APSClient]
        AS[AgentService]
    end

    subgraph "Data Layer"
        DB[(SQLite)]
        FS[(File System<br/>Thumbnails)]
    end

    PB -->|"Query Projects"| PS
    PB -->|"Trigger Sync"| SS
    TB -->|"Open Browser"| PB
    VW -->|"Load Model"| AC
    AW -->|"Send Message"| AS
    
    PS -->|"Read/Write"| DB
    SS -->|"Sync Data"| DB
    SS -->|"Fetch"| AC
    AC -->|"Store"| FS
    
    AS -->|"Execute Actions"| VW
    AS -->|"Query Data"| AC

## Project Structure

```
AutodeskAgent/
├── frontend/          # React + TypeScript frontend
├── backend/           # Express + TypeScript backend
└── shared/            # Shared types and utilities
```

## Setup

### Prerequisites

- Node.js 18+ 
- APS account with Client ID and Secret
- GitHub Copilot SDK access token

### Installation

1. Install frontend dependencies:
```bash
cd frontend
npm install
```

2. Install backend dependencies:
```bash
cd backend
npm install
```

3. Set up database:
```bash
cd backend
npm run prisma:generate
npm run prisma:migrate
```

4. Configure environment variables:
```bash
# Backend .env file should include:
APS_CLIENT_ID=your_client_id
APS_CLIENT_SECRET=your_client_secret
DATABASE_URL="file:./data.db"
PORT=3001
FRONTEND_URL=http://localhost:3000
```

### Running

1. Start backend server:
```bash
cd backend
npm run dev
```

2. Start frontend dev server:
```bash
cd frontend
npm run dev
```

3. Open http://localhost:3000 in your browser

## Database Schema

The application uses SQLite with Prisma ORM to store:
- **Projects**: User-created project groupings
- **Buckets**: APS storage buckets
- **Object Files**: Files stored in buckets with metadata
- **Manifests**: Translation status and derivatives
- **Model Viewables**: 3D/2D viewable GUIDs
- **Thumbnails**: Cached thumbnail images

See the [Project Data Model](#project-data-model) diagram above for the complete schema.

## API Endpoints

### Projects & Files
- `GET /api/projects` - List all projects
- `POST /api/projects` - Create a project
- `GET /api/projects/:id` - Get project with files
- `POST /api/projects/:id/files` - Assign files to project
- `GET /api/files` - Query files (filters: bucketKey, projectId, name, status)
- `GET /api/files/unassigned` - Get files not in any project

### Sync
- `POST /api/sync` - Trigger full APS data sync
- `GET /api/sync/status` - Get sync progress

### APS Integration
- `GET /api/aps/models` - List available models (from database)
- `GET /api/aps/viewer-token` - Get viewer access token
- `GET /api/buckets` - List all synced buckets

## Development

- Frontend: React + TypeScript + Vite
- Backend: Express + TypeScript + tsx
- Database: SQLite + Prisma ORM
- State Management: Zustand
- Viewer: APS Viewer SDK v7
- Agent: GitHub Copilot SDK

## Usage

1. **Initial Sync**: Click "Sync" in the Project Browser to fetch all data from your Autodesk account
2. **Create Projects**: Use the "New Project" button to organize files
3. **Assign Files**: Files can be assigned to projects for better organization
4. **Load Models**: Click any file card to load it in the viewer
5. **AI Agent**: Start an agent session to interact with models using natural language

## License

MIT
# autodesk-agent
