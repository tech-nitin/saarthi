# 🤖 AI Architecture

# Project

Saarthi

Version 1.0

---

# Purpose

This document defines how AI works inside Saarthi.

AI is not a feature.

AI is the intelligence layer powering the entire platform.

Every AI response should be:

- Personalized
- Context-aware
- Explainable
- Structured
- Reliable

---

# AI Philosophy

Most AI products answer questions.

Saarthi helps users make better career decisions.

The AI should not simply generate answers.

It should analyze, reason, explain, and recommend.

---

# AI Design Principles

1. Personalization over Generalization

2. Explainability over Magic

3. Context over Prompting

4. Recommendation over Conversation

5. Growth over Evaluation

---

# AI Workflow

User

↓

Frontend

↓

Express API

↓

AI Gateway

↓

Context Engine

↓

Prompt Builder

↓

AI Provider

↓

JSON Validator

↓

Frontend

---

# AI Gateway

Purpose

The AI Gateway acts as the central intelligence layer.

Responsibilities

- Select AI provider
- Build prompts
- Validate responses
- Handle retries
- Log usage
- Parse structured output

Future Providers

- Gemini
- OpenAI
- Claude
- Local Models

---

# Context Engine

The Context Engine prepares all information before sending it to the AI.

Sources

Career Profile

Resume

Projects

Skills

Learning Progress

Career Goals

Applications

Portfolio

Analytics

Instead of asking:

"Review my resume"

AI receives

Career Profile

+

Resume

+

Projects

+

Goals

+

Target Role

+

Current Skills

This produces personalized responses.

---

# Prompt Builder

Every feature uses its own prompt template.

Examples

Resume Analysis

Opportunity Analysis

Portfolio Review

Career Mentor

Learning Roadmap

Interview Preparation

Prompt templates are version controlled.

---

# Structured Responses

Every AI response must return JSON.

Example

{

"summary":"",

"strengths":[],

"weaknesses":[],

"missingSkills":[],

"recommendations":[],

"nextSteps":[]

}

No free-form text parsing.

---

# AI Modules

Resume Intelligence

Opportunity Analyzer

Portfolio Intelligence

Learning Roadmap

Career Mentor

Future

Interview Simulator

Email Generator

Cover Letter Generator

Scholarship Analyzer

Company Research

---

# AI Memory

Version 1

No long-term conversation memory.

Instead,

Every request rebuilds context from the database.

Future

Persistent Memory

Conversation History

User Preferences

Vector Database

---

# AI Safety

Never hallucinate scores.

Explain every recommendation.

Never invent experience.

Always indicate uncertainty.

Respect privacy.

---

# AI Logging

Store

Feature Used

Execution Time

Provider

Tokens

Errors

Prompt Version

Response Version

Future

Cost Analytics

Performance Metrics

Prompt Evaluation

---

# Future AI Features

AI Agents

Career Planner

Interview Coach

Research Assistant

Company Analyst

Learning Coach

Voice Mentor

---

# AI Philosophy

AI should feel like a mentor.

Not a chatbot.

The user should finish every interaction with:

"I know exactly what to do next."