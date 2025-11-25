# Technical Architecture

## System Overview

Enterprise multi-tenant platform built with three interconnected applications:

### Application Stack

**Backend (Laravel API)**
- Laravel with Vite build system
- Laravel Nova administration panel  
- Custom Vue 3 components for Nova
- Redis for caching and WebSockets
- Socket.IO for real-time features

**Frontend (Next.js Portal)**
- Next.js 13.5 with App Router
- React 18 + TypeScript
- Mantine UI 7.4 component library
- TanStack Query for state management
- NextAuth.js authentication

**White-label Tenants (Pro Sports)**
- Next.js 13.5 with custom theming
- Multi-tenant branding system
- Segment Analytics integration
- Custom port configuration (5001)

## Key Technical Features

### Multi-Tenant Architecture
- Secure data isolation between institutions
- Dynamic domain routing (school1.domain.com, school2.domain.com)
- Custom branding per tenant
- Shared curriculum library

### Real-time Capabilities
- WebSocket server with Socket.IO
- Redis adapter for scalable connections
- Live notifications and progress updates
- Real-time content synchronization

### Custom Admin Components
- Username management system
- Advanced content tools
- Image comparison sliders
- Interactive media handlers

## Development & Deployment

- Docker-based development environments
- GitLab CI/CD pipelines
- Environment-specific builds (local, dev, staging, production)
- Code quality enforcement with Husky hooks
