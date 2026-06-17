# AI Resume Checker

AI Resume Checker is a full-stack web application that helps users improve their resumes through ATS (Applicant Tracking System) analysis, AI-powered resume rewriting, version management, and detailed analytics.

## Features

### Authentication

* User Registration and Login
* JWT-based Authentication
* Secure Session Management
* Profile Management

### Resume Management

* Upload Resume Files (PDF/DOCX)
* Resume Parsing and Section Extraction
* Resume Version Control
* Multiple Resume Support
* Delete and Manage Resumes

### ATS Analysis

* ATS Score Calculation
* Keyword Matching Analysis
* Missing Keyword Detection
* Resume Issue Identification
* Resume Strength and Weakness Reports

### AI Resume Rewriting

* AI-Powered Resume Enhancement
* Professional Content Suggestions
* Resume Optimization for ATS
* Multiple Rewrite Versions
* Rewrite History Tracking

### Resume Versioning

* Version Creation and Tracking
* Resume Comparison
* Version Difference Analysis
* Version History Timeline
* Restore Previous Versions

### Analytics Dashboard

* ATS Score Trends
* Resume Performance Metrics
* Keyword Statistics
* Rewrite Statistics
* Activity Monitoring
* Historical Performance Analysis

### Activity History

* Resume Upload Events
* Analysis Events
* Rewrite Events
* Chronological Activity Timeline

## Tech Stack

### Frontend

* React.js
* Vite
* Tailwind CSS
* Axios
* React Router

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication

### AI & Analysis

* Resume Parsing
* ATS Scoring Engine
* Keyword Analysis
* AI Resume Rewriting

## Project Architecture

```text
AIResumeChecker
│
├── backend
│   ├── models
│   ├── routes
│   ├── middleware
│   ├── services
│   ├── utils
│   └── server.js
│
├── frontend
│   └── AiResumeChecker
│       ├── src
│       │   ├── api
│       │   ├── components
│       │   ├── pages
│       │   ├── hooks
│       │   ├── context
│       │   └── assets
│       └── public
│
└── README.md
```

## API Modules

### Dashboard API

* Resume Statistics
* ATS Score Trends
* KPI Analytics
* Activity Tracking

### Resume API

* Upload Resume
* Analyze Resume
* Rewrite Resume
* Compare Versions
* Manage Resume Versions

### Insights API

* Keyword Analysis
* Issue Analysis
* Resume Performance Metrics

### History API

* Activity Timeline
* Resume Events
* Analysis Events
* Rewrite Events

## Installation

### Clone Repository

```bash
git clone https://github.com/divyendra1510/AIResumeChecker.git
cd AIResumeChecker
```

### Backend Setup

```bash
cd backend
npm install
npm run dev
```

### Frontend Setup

```bash
cd frontend/AiResumeChecker/ai-resume-checker-ui-boilerplate-code
npm install
npm run dev
```


## Future Enhancements

* Resume Templates
* Cover Letter Generation
* Interview Preparation Assistant
* LinkedIn Profile Analysis
* Job Description Matching
* Resume Export to PDF
* AI Career Recommendations

## Author

**Kanakam Divyendra**

B.Tech Computer Science and Engineering

Vignan University, Andhra Pradesh

## License

This project is developed for educational, research, and portfolio purposes.
