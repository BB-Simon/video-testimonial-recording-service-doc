# Video Testimonial Service - Project Structure

## Recommended Project Organization

```
video-testimonial-service/
├── frontend/                          # React frontend application
│   ├── public/                        # Static assets
│   ├── src/
│   │   ├── components/               # Reusable UI components
│   │   │   ├── common/               # Generic components (Button, Input, etc.)
│   │   │   ├── recording/            # Recording-specific components
│   │   │   ├── video/                # Video player and management
│   │   │   ├── auth/                 # Authentication components
│   │   │   └── dashboard/            # User dashboard components
│   │   ├── hooks/                    # Custom React hooks
│   │   ├── services/                 # API service layer
│   │   ├── store/                    # State management (Redux/Zustand)
│   │   ├── types/                    # TypeScript type definitions
│   │   ├── utils/                    # Utility functions
│   │   └── pages/                    # Page components
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── tailwind.config.js
│
├── backend/                           # Node.js backend application
│   ├── src/
│   │   ├── controllers/              # Request handlers
│   │   ├── middleware/               # Express middleware
│   │   ├── models/                   # Database models
│   │   ├── routes/                   # API route definitions
│   │   ├── services/                 # Business logic
│   │   ├── utils/                    # Utility functions
│   │   ├── types/                    # TypeScript types
│   │   └── config/                   # Configuration files
│   ├── prisma/                       # Database schema and migrations
│   ├── package.json
│   ├── tsconfig.json
│   └── Dockerfile
│
├── shared/                           # Shared code between frontend/backend
│   ├── types/                        # Common TypeScript types
│   ├── constants/                    # Shared constants
│   └── utils/                        # Shared utility functions
│
├── infrastructure/                    # Infrastructure as code
│   ├── docker/                       # Docker configurations
│   ├── kubernetes/                   # K8s manifests
│   ├── terraform/                    # Infrastructure provisioning
│   └── scripts/                      # Deployment scripts
│
├── docs/                             # Documentation
│   ├── api/                          # API documentation
│   ├── deployment/                   # Deployment guides
│   ├── development/                  # Development setup
│   └── architecture/                 # Architecture diagrams
│
├── tests/                            # End-to-end tests
│   ├── e2e/                         # End-to-end test suites
│   ├── performance/                  # Performance tests
│   └── security/                     # Security tests
│
├── scripts/                          # Build and utility scripts
├── .github/                          # GitHub Actions workflows
├── docker-compose.yml                # Development environment
├── docker-compose.prod.yml           # Production environment
├── .env.example                      # Environment variables template
├── .gitignore
├── README.md
└── package.json                      # Root package.json for scripts
```

## Key Directories Explained

### Frontend Structure

- **components/**: Reusable UI components organized by feature
- **hooks/**: Custom React hooks for common functionality
- **services/**: API communication layer
- **store/**: Global state management
- **types/**: TypeScript interfaces and types

### Backend Structure

- **controllers/**: HTTP request handlers
- **middleware/**: Express middleware (auth, validation, etc.)
- **models/**: Database models and business logic
- **routes/**: API endpoint definitions
- **services/**: Core business logic and external integrations

### Shared Code

- **types/**: Common TypeScript definitions used by both frontend and backend
- **constants/**: Shared configuration values
- **utils/**: Common utility functions

### Infrastructure

- **docker/**: Docker configurations for different environments
- **kubernetes/**: Production deployment manifests
- **terraform/**: Infrastructure provisioning code
- **scripts/**: Automated deployment and maintenance scripts

## Development Workflow

### 1. Local Development Setup

```bash
# Clone repository
git clone <repository-url>
cd video-testimonial-service

# Install dependencies
npm install
cd frontend && npm install
cd ../backend && npm install

# Start development environment
docker-compose up -d
npm run dev:frontend
npm run dev:backend
```

### 2. Code Organization Principles

- **Feature-based organization**: Group related components, services, and types together
- **Separation of concerns**: Clear boundaries between UI, business logic, and data layers
- **Reusability**: Common components and utilities in shared directories
- **Type safety**: Comprehensive TypeScript coverage across the stack

### 3. File Naming Conventions

- **Components**: PascalCase (e.g., `VideoRecorder.tsx`)
- **Hooks**: camelCase with 'use' prefix (e.g., `useVideoRecording.ts`)
- **Services**: camelCase (e.g., `videoService.ts`)
- **Types**: PascalCase (e.g., `VideoMetadata.ts`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `API_ENDPOINTS.ts`)

### 4. Import Organization

```typescript
// External libraries
import React, { useState, useEffect } from "react";
import { useDispatch, useSelector } from "react-redux";

// Internal components
import { Button, Input } from "@/components/common";
import { VideoRecorder } from "@/components/recording";

// Hooks and services
import { useVideoRecording } from "@/hooks";
import { videoService } from "@/services";

// Types and utilities
import { VideoMetadata } from "@/types";
import { formatDuration } from "@/utils";
```

## Environment Configuration

### Development Environment

```bash
# .env.development
NODE_ENV=development
DATABASE_URL=postgresql://user:password@localhost:5432/videotestimonials_dev
REDIS_URL=redis://localhost:6379
STORAGE_BUCKET=videotestimonials-dev
API_BASE_URL=http://localhost:3001
FRONTEND_URL=http://localhost:3000
```

### Production Environment

```bash
# .env.production
NODE_ENV=production
DATABASE_URL=postgresql://user:password@production-db:5432/videotestimonials
REDIS_URL=redis://production-redis:6379
STORAGE_BUCKET=videotestimonials-prod
API_BASE_URL=https://api.videotestimonials.com
FRONTEND_URL=https://videotestimonials.com
```

## Build and Deployment Scripts

### Root package.json Scripts

```json
{
  "scripts": {
    "dev": "concurrently \"npm run dev:frontend\" \"npm run dev:backend\"",
    "dev:frontend": "cd frontend && npm run dev",
    "dev:backend": "cd backend && npm run dev",
    "build": "npm run build:frontend && npm run build:backend",
    "build:frontend": "cd frontend && npm run build",
    "build:backend": "cd backend && npm run build",
    "test": "npm run test:frontend && npm run test:backend",
    "test:frontend": "cd frontend && npm run test",
    "test:backend": "cd backend && npm run test",
    "lint": "npm run lint:frontend && npm run lint:backend",
    "lint:frontend": "cd frontend && npm run lint",
    "lint:backend": "cd backend && npm run lint",
    "docker:build": "docker-compose build",
    "docker:up": "docker-compose up -d",
    "docker:down": "docker-compose down",
    "db:migrate": "cd backend && npm run prisma:migrate",
    "db:seed": "cd backend && npm run prisma:seed"
  }
}
```

## Database Schema Organization

### Prisma Schema Structure

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// User management
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  // ... other fields
}

// Video content
model Video {
  id        String   @id @default(cuid())
  userId    String
  user      User     @relation(fields: [userId], references: [id])
  // ... other fields
}

// Sharing and analytics
model VideoShare {
  id        String   @id @default(cuid())
  videoId   String
  video     Video    @relation(fields: [videoId], references: [id])
  // ... other fields
}
```

## Testing Structure

### Frontend Testing

```
frontend/src/
├── __tests__/                        # Test files
│   ├── components/                   # Component tests
│   ├── hooks/                        # Hook tests
│   ├── services/                     # Service tests
│   └── utils/                        # Utility tests
├── __mocks__/                        # Mock files
└── setupTests.ts                     # Test configuration
```

### Backend Testing

```
backend/src/
├── __tests__/                        # Test files
│   ├── controllers/                  # Controller tests
│   ├── services/                     # Service tests
│   ├── middleware/                   # Middleware tests
│   └── utils/                        # Utility tests
├── __mocks__/                        # Mock files
└── test-setup.ts                     # Test configuration
```

## Monitoring and Logging

### Application Monitoring

```
backend/src/
├── monitoring/                        # Monitoring setup
│   ├── metrics.ts                     # Prometheus metrics
│   ├── health.ts                      # Health check endpoints
│   └── logging.ts                     # Logging configuration
```

### Logging Structure

```typescript
// Structured logging with different levels
logger.info("User started recording", {
  userId: user.id,
  sessionId: session.id,
  timestamp: new Date().toISOString(),
});

logger.error("Video processing failed", {
  videoId: video.id,
  error: error.message,
  stack: error.stack,
});
```

This project structure provides a solid foundation for building a scalable video testimonial service with clear separation of concerns, maintainable code organization, and comprehensive testing coverage.
