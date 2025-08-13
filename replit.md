# Overview

This is a comprehensive educational management system for "أكاديمية الإتقان التعليمية" (Al-Itqan Educational Academy), a school management platform that handles student and teacher registration, class management, attendance tracking, financial transactions, and administrative operations. The system features both public-facing registration pages and a complete admin dashboard for managing all aspects of the educational institution.

The application is designed with Arabic language support throughout, featuring educational color schemes and culturally appropriate UI elements. It serves as a complete school management solution with features for student enrollment, teacher management, class scheduling, attendance tracking, financial management, and comprehensive reporting.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The frontend is built using **React 18** with **TypeScript** and **Vite** as the build tool. The application uses a component-based architecture with the following key decisions:

- **Routing**: Uses `wouter` for client-side routing, providing a lightweight alternative to React Router
- **State Management**: Leverages **TanStack Query (React Query)** for server state management and caching, eliminating the need for complex global state management
- **UI Framework**: Built on **shadcn/ui** components with **Radix UI** primitives for accessibility and **Tailwind CSS** for styling
- **Form Handling**: Uses **React Hook Form** with **Zod** schema validation for type-safe form management
- **Styling**: Custom CSS variables define educational color schemes with Arabic font support (Cairo, Tajawal, Amiri)

The architecture separates public pages (home, registration) from admin pages with F7 key toggle for admin interface access, providing a clean separation of concerns.

## Backend Architecture
The backend uses **Express.js** with TypeScript in ESM format, structured around:

- **API Routes**: RESTful endpoints for CRUD operations on students, teachers, classes, attendance, and financial transactions
- **Storage Layer**: Implements an interface-based storage pattern (`IStorage`) with an in-memory implementation (`MemStorage`) for development, designed to be easily swappable with database implementations
- **Validation**: Uses Drizzle-Zod integration for runtime type checking and validation of API requests
- **Error Handling**: Centralized error handling middleware with proper HTTP status codes
- **Development Setup**: Integrated Vite middleware for hot reloading in development mode

## Data Storage Solutions
The application uses **Drizzle ORM** with **PostgreSQL** as the target database:

- **Schema Design**: Comprehensive relational schema with tables for students, teachers, classes, enrollments, attendance, and financial transactions
- **Type Safety**: Drizzle generates TypeScript types from database schema, ensuring end-to-end type safety
- **Migration System**: Uses Drizzle Kit for database migrations and schema management
- **Connection**: Configured for Neon Database with connection pooling support

## Authentication and Authorization
The system implements a simple admin authentication mechanism:

- **Admin Access**: F7 key toggle reveals admin interface, separate from public registration flows
- **Session Storage**: Uses localStorage for admin session persistence
- **Route Protection**: Admin routes are protected with authentication checks and automatic redirects
- **Role-Based Access**: Basic admin role system with extensibility for different permission levels

## External Dependencies

### Database and ORM
- **@neondatabase/serverless**: Serverless PostgreSQL database connection for Neon Database
- **drizzle-orm**: Type-safe ORM with PostgreSQL dialect
- **drizzle-kit**: Database migration and introspection toolkit
- **connect-pg-simple**: PostgreSQL session store for Express sessions

### UI and Styling
- **@radix-ui/***: Comprehensive set of unstyled, accessible UI primitives for complex components
- **tailwindcss**: Utility-first CSS framework for rapid UI development
- **class-variance-authority**: Utility for creating variant-based component APIs
- **lucide-react**: Modern icon library with consistent design language

### Forms and Validation
- **react-hook-form**: Performant form library with minimal re-renders
- **@hookform/resolvers**: Resolver library for integration with validation schemas
- **zod**: TypeScript-first schema declaration and validation library
- **drizzle-zod**: Integration between Drizzle ORM and Zod for schema validation

### Development and Build Tools
- **vite**: Fast build tool and development server
- **@vitejs/plugin-react**: Official React plugin for Vite
- **tsx**: TypeScript execution environment for Node.js
- **esbuild**: Fast JavaScript bundler for production builds
- **@replit/vite-plugin-runtime-error-modal**: Development error overlay for Replit environment
- **@replit/vite-plugin-cartographer**: Replit-specific development tooling

The system is architected for scalability with clear separation between presentation, business logic, and data layers. The modular design allows for easy extension of features and swapping of implementations (particularly the storage layer) as requirements evolve.