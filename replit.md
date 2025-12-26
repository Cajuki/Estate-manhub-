# EstateHub - Estate Management System

## Overview
EstateHub is a comprehensive estate management system for managing residential, commercial, and rental properties. It provides tools for property managers and real estate agents to track properties, tenants, payments, maintenance requests, and documents with detailed analytics.

## Tech Stack
- **Frontend**: React with TypeScript, Tailwind CSS, Shadcn UI components
- **Backend**: Express.js with TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Authentication**: Replit Auth (OpenID Connect)
- **State Management**: TanStack Query (React Query)
- **Routing**: Wouter

## Project Structure
```
├── client/
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   │   ├── ui/          # Shadcn UI components
│   │   │   ├── AppSidebar.tsx
│   │   │   └── ThemeToggle.tsx
│   │   ├── hooks/           # Custom React hooks
│   │   │   ├── useAuth.ts
│   │   │   └── use-toast.ts
│   │   ├── lib/             # Utility functions
│   │   │   ├── queryClient.ts
│   │   │   ├── authUtils.ts
│   │   │   └── utils.ts
│   │   ├── pages/           # Page components
│   │   │   ├── Landing.tsx
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Properties.tsx
│   │   │   ├── Tenants.tsx
│   │   │   ├── Payments.tsx
│   │   │   ├── Maintenance.tsx
│   │   │   ├── Documents.tsx
│   │   │   └── Analytics.tsx
│   │   └── App.tsx          # Main app with routing
│   └── index.html
├── server/
│   ├── index.ts             # Express server setup
│   ├── routes.ts            # API routes
│   ├── storage.ts           # Database operations
│   ├── db.ts                # Database connection
│   └── replitAuth.ts        # Authentication setup
├── shared/
│   └── schema.ts            # Database schemas and types
└── design_guidelines.md     # UI/UX design guidelines
```

## Features
1. **Property Management**: Add, edit, and delete properties with details like type (residential/commercial/rental), status, price, bedrooms, bathrooms, and square footage.

2. **Tenant Management**: Track tenants with contact information, lease dates, rent amounts, and property assignments.

3. **Payment Tracking**: Record and manage rent payments with status tracking (pending, paid, overdue).

4. **Maintenance Requests**: Create and track maintenance requests with priority levels and status updates.

5. **Document Management**: Store and organize property-related documents with type categorization.

6. **Analytics Dashboard**: View key metrics including total properties, occupancy rates, revenue, and maintenance status.

7. **Dark Mode**: Full dark/light theme support.

## Database Schema
- **users**: User accounts (Replit Auth)
- **sessions**: Session storage for authentication
- **properties**: Property listings
- **tenants**: Tenant information
- **payments**: Payment records
- **maintenance_requests**: Maintenance tracking
- **documents**: Document metadata

## Recent Changes
- December 2024: Initial implementation with all core features
- Added Replit Auth for user authentication
- Implemented PostgreSQL database with Drizzle ORM
- Created responsive UI with Shadcn components
- Added analytics dashboard with charts

## User Preferences
- Uses modern, clean design following the design guidelines
- Sidebar navigation for easy access to all features
- Responsive layout for mobile and desktop
