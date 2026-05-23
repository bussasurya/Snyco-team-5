# Snyco Team 5 — Social Media & Content Creation Automation

## Overview

AI-powered social media automation platform that:
- Generates LinkedIn posts
- Generates Twitter/X threads
- Supports scheduling
- Supports multi-platform publishing
- Uses Google Gemini for AI content generation

---

# MVP Flow

Topic Input
→ AI Content Generation
→ Preview UI
→ Schedule Post
→ Auto Publish

---

# Tech Stack

## Backend
- Node.js
- TypeScript
- Express

## AI
- Google Gemini SDK

## Frontend
- Next.js / React

---

# Team Members

| Name | Role |
|------|------|
| Bussa Surya | Feature Lead |
| Keerthi | LLM / Content Generation |
| Pranjali | RAG / Brand Voice |
| Anvesha Rastogi | Backend / APIs |
| Bryan John A. | Frontend / UI |
| Aditya S. | Full Stack / Cross Platform Logic |

---

# Contribution Rules

## IMPORTANT

- Do NOT push directly to `main`
- Do NOT work on random code without a branch
- Always create a feature branch
- Open Pull Requests (PRs) for merging
- Keep commits meaningful and clean

---

# Branch Workflow

## Main Branches

- `main` → Stable production-ready code
- `dev` → Active integration branch

---

# Feature Branch Naming

Use:

feature/<feature-name>

Examples:

feature/content-generation
feature/linkedin-api
feature/ui-preview
feature/scheduler

---

# Git Workflow

## 1. Pull latest changes

git pull origin dev

## 2. Create branch

git checkout -b feature/your-feature-name

## 3. Work on feature

## 4. Commit changes

git commit -m "feat: add content generation module"

## 5. Push branch

git push origin feature/your-feature-name

## 6. Open Pull Request to dev branch

---

# Initial MVP Scope

## Current MVP Includes

- Topic input
- AI-generated LinkedIn content
- AI-generated Twitter/X threads
- Preview UI
- Scheduling using setTimeout()
- Auto publishing flow

---

# Future Scope

- Redis
- BullMQ
- Analytics
- Brand voice RAG
- Instagram integration
- Dev.to publishing
- Engagement tracking