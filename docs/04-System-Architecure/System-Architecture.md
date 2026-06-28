# 🏗️ System Architecture

# Project

Saarthi

Version: 1.0

---

# Purpose

This document defines the overall software architecture of Saarthi.

The architecture must be:

- Scalable
- Maintainable
- Secure
- Modular
- AI-first
- Production-ready

The goal is to support future growth without major rewrites.

---

# High Level Architecture

```
                User
                  │
                  ▼
        Next.js Frontend
                  │
         HTTPS REST API
                  │
                  ▼
      Express.js Backend
                  │
        ┌─────────┼─────────┐
        │         │         │
        ▼         ▼         ▼
 Authentication  AI Layer  Business Services
        │         │         │
        └─────────┼─────────┘
                  │
             MongoDB Atlas
```

---

# Frontend Architecture

Framework

- Next.js (App Router)

Language

- TypeScript

State Management

- Zustand

Server State

- TanStack Query

Styling

- Tailwind CSS

Components

- shadcn/ui

Animations

- Framer Motion

---

# Backend Architecture

Framework

- Node.js
- Express.js

Pattern

Controller

↓

Service

↓

Repository

↓

Database

Controllers never contain business logic.

---

# Business Modules

Authentication

Career Profile

Dashboard

Opportunity Analyzer

Resume Intelligence

Portfolio Intelligence

Learning Roadmap

Application Tracker

Analytics

AI Mentor

Notification Service (Future)

---

# AI Architecture

Frontend

↓

Express API

↓

AI Gateway

↓

Context Builder

↓

Prompt Manager

↓

Gemini API

↓

JSON Validator

↓

Frontend

The AI Gateway allows future support for OpenAI, Claude, and other models.

---

# Authentication Flow

User Login

↓

JWT Access Token

↓

Refresh Token

↓

Protected APIs

↓

Role Verification

↓

Requested Resource

---

# Database Layer

MongoDB Atlas

Collections

- Users
- Career Profiles
- Skills
- Projects
- Opportunities
- Applications
- Roadmaps
- Resume Analyses
- Portfolio Analyses
- Notifications

---

# File Storage

Cloudinary

Stores:

- Resume PDFs
- Profile Images
- Certificates

---

# Folder Structure

Frontend

```
app/
components/
features/
hooks/
services/
store/
types/
utils/
```

Backend

```
src/

controllers/

routes/

services/

repositories/

middlewares/

models/

utils/

config/

validators/
```

---

# Request Lifecycle

User Request

↓

Next.js

↓

API Request

↓

Express Route

↓

Controller

↓

Service

↓

Repository

↓

MongoDB

↓

Response

↓

Frontend Update

---

# Security

JWT Authentication

Password Hashing

Input Validation

Rate Limiting

CORS

Helmet

Environment Variables

Role-Based Authorization

---

# Performance

Lazy Loading

Code Splitting

Image Optimization

API Caching (Future)

Redis (Future)

Pagination

Optimized Queries

Indexes

---

# Scalability

Designed for:

100 Users

↓

1,000 Users

↓

10,000 Users

↓

100,000+ Users

Future additions:

Redis

Docker

Microservices

Message Queue

AI Workers

CDN

---

# Deployment

Frontend

Vercel

Backend

Render

Database

MongoDB Atlas

Media

Cloudinary

Monitoring

Sentry (Future)

Analytics

PostHog (Future)

---

# Engineering Principles

- Clean Architecture
- Separation of Concerns
- Reusable Components
- Reusable Services
- Modular Design
- Production-first Development
- AI-first Thinking

---

# Future Architecture

Future integrations:

Docker

Redis

WebSockets

Vector Database

AI Agents

Background Workers

Email Queue

Push Notifications

Mobile API

Microservices

---

# Architecture Philosophy

Every new feature must integrate into the existing architecture instead of creating isolated code.

The architecture should evolve, not be rewritten.