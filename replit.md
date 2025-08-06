# Interactive Quiz Application

## Overview

This is a full-stack interactive quiz application built with React, Express, and TypeScript. The application allows users to take quizzes with different difficulty levels (Easy/Hard) and categories (Soccer/Personal). It features a modern, responsive design with real-time feedback and comprehensive score tracking.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **State Management**: React Query (@tanstack/react-query) for server state management
- **Routing**: Wouter for lightweight client-side routing
- **UI Components**: Radix UI primitives with shadcn/ui design system
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **Build Tool**: Vite for fast development and optimized production builds

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **API Pattern**: REST API with structured route handlers
- **Data Storage**: In-memory storage with interface-based design for future database integration
- **Validation**: Zod for runtime type checking and API validation
- **Session Management**: Quiz sessions with unique IDs for tracking progress

### Quiz System Design
- **Quiz Structure**: Questions organized by difficulty (Easy/Hard) and category (Soccer/Personal)
- **Session Management**: Each quiz session tracks score, progress, and completion state
- **Question Flow**: Sequential question presentation with immediate feedback
- **Answer Validation**: Server-side answer checking with detailed response feedback

### Component Architecture
- **Screen-based Navigation**: Welcome → Difficulty Selection → Category Selection → Quiz → Results
- **Reusable UI Components**: Modular components for questions, screens, and interactive elements
- **State-driven UI**: Screen transitions managed through React state with proper navigation flow

### Development Experience
- **Hot Module Replacement**: Vite HMR for instant development feedback
- **Type Safety**: Full TypeScript coverage across frontend, backend, and shared schemas
- **Code Organization**: Clear separation between client, server, and shared code
- **Development Tools**: ESBuild for server bundling and optimized production builds

## External Dependencies

### UI and Styling
- **Radix UI**: Comprehensive set of accessible UI primitives for complex components
- **Tailwind CSS**: Utility-first CSS framework with custom design system integration
- **Lucide React**: Icon library for consistent visual elements
- **Class Variance Authority**: Type-safe component variants and styling

### Data Management
- **Drizzle ORM**: Type-safe database toolkit configured for PostgreSQL
- **Zod**: Schema validation for API endpoints and data structures
- **React Query**: Server state management with caching and synchronization

### Database Infrastructure
- **Neon Database**: Serverless PostgreSQL database for production deployment
- **Drizzle Kit**: Database migrations and schema management tools

### Development Tools
- **Vite**: Next-generation build tool with plugin ecosystem
- **TypeScript**: Static type checking across the entire application stack
- **ESBuild**: Fast JavaScript bundler for server-side code compilation

### Additional Features
- **Wouter**: Minimalist routing library for client-side navigation
- **React Hook Form**: Form state management with validation integration
- **Date-fns**: Date manipulation utilities for potential future features