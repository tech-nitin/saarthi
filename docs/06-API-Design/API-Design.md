# 🌐 API Design

Project

Saarthi

Version 1.0

---

# Purpose

This document defines all REST APIs used by Saarthi.

Goals

- Consistent API structure
- Versioning
- Secure authentication
- Predictable responses
- Easy frontend integration

---

# API Base URL

Development

/api/v1

Production

https://api.saarthi.dev/api/v1

---

# Response Format

Success

{
  "success": true,
  "message": "",
  "data": {}
}

Failure

{
  "success": false,
  "message": "",
  "error": {}
}

---

# Authentication

POST /auth/register

Create account

---

POST /auth/login

Login user

Returns

- Access Token
- Refresh Token

---

POST /auth/logout

Logout

---

GET /auth/me

Current user

---

POST /auth/refresh

Refresh JWT

---

# Career Profile

GET /profile

Get profile

POST /profile

Create profile

PATCH /profile

Update profile

DELETE /profile

Delete profile

---

# Skills

GET /skills

POST /skills

PATCH /skills/:id

DELETE /skills/:id

---

# Projects

GET /projects

POST /projects

PATCH /projects/:id

DELETE /projects/:id

---

# Resume

POST /resume/upload

Upload PDF

GET /resume

Current resume

DELETE /resume

Delete resume

---

# Resume Intelligence

POST /ai/resume/analyze

Input

Resume

Output

ATS Score

Suggestions

Keywords

Weak Sections

---

# Opportunity Analyzer

POST /ai/opportunity/analyze

Input

Job Description

Output

Match Score

Missing Skills

Recommendation

Learning Plan

---

# Portfolio Intelligence

POST /ai/portfolio/analyze

Input

GitHub

Portfolio URL

Output

Scores

Suggestions

Recruiter Impression

---

# Learning Roadmap

POST /ai/roadmap

Input

Career Goal

Output

Weekly Plan

Projects

Resources

Timeline

---

# AI Mentor

POST /ai/chat

Input

Question

Output

Context-aware response

Next actions

---

# Applications

GET /applications

POST /applications

PATCH /applications/:id

DELETE /applications/:id

---

# Analytics

GET /analytics/dashboard

Returns

Career Score

Applications

Charts

Weekly Activity

Growth

---

# Notifications

GET /notifications

PATCH /notifications/:id

DELETE /notifications/:id

---

# HTTP Status Codes

200 OK

201 Created

400 Bad Request

401 Unauthorized

403 Forbidden

404 Not Found

409 Conflict

422 Validation Error

500 Internal Server Error

---

# Authentication

JWT Access Token

Refresh Token

Authorization Header

Bearer Token

---

# Validation

Every request validates

Required Fields

Email

Password

URLs

File Types

Maximum Length

---

# Versioning

/api/v1

Future

/api/v2

No breaking changes inside versions.

---

# API Principles

RESTful

Predictable

Secure

Consistent

Documented

Versioned

Reusable