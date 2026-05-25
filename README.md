# Loom

AI SaaS Real-Time Collaboration Platform

A modern collaboration workspace built with Next.js and TypeScript, designed for real-time AI-enhanced video and workspace management. This project targets a production-ready SaaS platform with AWS, CloudFront, Electron, Express, and Socket.IO integration.

## What is Loom?

Loom is a collaborative AI SaaS platform for managing workspaces, projects, videos, users, and real-time communication. It combines:

- **Next.js** for server-rendered React UI and routing
- **TypeScript** for type-safe development
- **AWS / CloudFront** for scalable hosting and content delivery
- **Electron** for desktop app support
- **Express** and **Socket.IO** for real-time collaboration and API services
- **Prisma** for database access and schema modeling
- **Clerk** for authentication

## Key Features

- User authentication and workspace management
- Real-time collaboration and communication
- AI-driven workflows and content interaction
- Video preview and recording integrations
- Responsive dashboard and workspace navigation
- Payment and subscription support

## Tech Stack

- Next.js 15
- TypeScript
- React 18
- Tailwind CSS
- Prisma ORM
- Clerk Authentication
- Stripe / payments
- Socket.IO / real-time sync
- AWS + CloudFront deployment-ready
- Electron-ready desktop experience

## Getting Started

### Install dependencies

```bash
npm install
```

### Run development server

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

### Build for production

```bash
npm run build
```

### Start production server

```bash
npm start
```

## Project Structure

- `app/` — Next.js application routes and pages
- `components/` — UI components and shared widgets
- `lib/` — utilities, Prisma client, and helper functions
- `src/actions/` — server actions for workspaces and users
- `public/` — static assets
- `prisma/` — database schema and migrations

## Deployment

This project is suitable for deployment on AWS using CloudFront and Lambda / ECS for backend services. Desktop packaging is supported with Electron and Express for local app-based experiences.

## Notes

- Configure environment variables for authentication, database, and payment providers before running in production.
- Update the Prisma schema and run migrations when changing data models.

## License

This repository does not include a license file by default. Add a license if you plan to share or publish this project.
