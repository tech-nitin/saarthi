# 🗄️ Database Design

# Project

Saarthi

Version: 1.0

---

# Purpose

This document defines the database architecture for Saarthi.

Goals:

- Scalable
- Flexible
- Modular
- Optimized for AI context generation
- Easy to extend

Database

MongoDB Atlas

ODM

Mongoose

---

# Database Collections

Version 1

1. Users
2. CareerProfiles
3. Skills
4. Projects
5. Resumes
6. Opportunities
7. Applications
8. LearningRoadmaps
9. ResumeAnalyses
10. PortfolioAnalyses
11. Notifications

Future

12. Companies
13. Scholarships
14. Hackathons
15. Interviews
16. AIConversations
17. Achievements

---

# Collection: Users

Stores authentication information.

Fields

- _id
- firstName
- lastName
- username
- email
- passwordHash
- avatar
- role
- isVerified
- provider
- createdAt
- updatedAt

Relationships

1 User

↓

1 Career Profile

↓

Many Applications

↓

Many Notifications

---

# Collection: CareerProfiles

Stores the user's professional identity.

Fields

- userId
- college
- branch
- graduationYear
- cgpa
- location
- bio
- github
- linkedin
- portfolio
- preferredRoles
- preferredLocations
- careerGoals
- availableHoursPerWeek

Relationships

One User

↓

One Career Profile

---

# Collection: Skills

Fields

- profileId
- skillName
- category
- proficiency
- verified
- lastUpdated

Examples

React

Node.js

MongoDB

C++

Python

---

# Collection: Projects

Fields

- profileId
- title
- description
- technologies
- githubUrl
- liveUrl
- featured
- startDate
- endDate

---

# Collection: Resumes

Fields

- profileId
- resumeUrl
- version
- uploadedAt
- isActive

---

# Collection: Opportunities

Stores analyzed jobs.

Fields

- title
- company
- type
- description
- requiredSkills
- source
- deadline
- location

---

# Collection: Applications

Tracks application progress.

Fields

- userId
- opportunityId
- status
- notes
- appliedDate
- interviewDate

Status

Saved

Applied

OA

Interview

Offer

Rejected

---

# Collection: ResumeAnalyses

Fields

- resumeId
- atsScore
- grammarScore
- keywordScore
- missingKeywords
- strengths
- weaknesses
- suggestions
- analyzedAt

---

# Collection: PortfolioAnalyses

Fields

- profileId
- githubScore
- projectScore
- deploymentScore
- readmeScore
- suggestions
- analyzedAt

---

# Collection: LearningRoadmaps

Fields

- profileId
- goal
- milestones
- completedMilestones
- estimatedDuration
- generatedAt

---

# Collection: Notifications

Fields

- userId
- title
- message
- type
- isRead
- createdAt

---

# Relationships

User

↓

Career Profile

↓

Projects

↓

Skills

↓

Resume

↓

Resume Analysis

↓

Applications

↓

Analytics

---

# Index Strategy

Users

- email
- username

Career Profiles

- userId

Skills

- profileId

Projects

- profileId

Applications

- userId
- opportunityId

Resume Analyses

- resumeId

---

# Design Principles

No duplicated data.

Reference by ObjectId whenever possible.

Keep AI context easy to retrieve.

Optimize read performance.

Prepare for future scaling.

---

# Future Database Features

Redis Cache

Vector Database

Search Engine

Recommendation Engine

Analytics Warehouse

---

# Database Philosophy

The database should represent a student's career journey, not merely store application data.

Every collection should contribute to building the user's Career Graph.