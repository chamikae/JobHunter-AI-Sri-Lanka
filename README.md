# JobHunter AI – Sri Lanka

An automated job discovery and matching system built using n8n and JavaScript.

## Project Overview

JobHunter AI is designed to collect job vacancies from Sri Lankan job platforms and international remote job sources, identify relevant opportunities, evaluate job matches, and organize vacancies in Google Sheets.

## Current Features

- Automated job collection from configured sources
- Job relevance filtering
- Technical skill matching
- Job role matching
- Seniority keyword detection
- Duplicate job handling
- AI match scoring
- Google Sheets job tracking
- Application status tracking

## Technology Stack

- n8n
- JavaScript
- Google Sheets
- Node.js (n8n runtime)

## Target Job Categories

- Web Developer
- Junior Web Developer
- Full Stack Developer
- WordPress Developer
- Software Engineer
- Frontend Developer
- Backend Developer

## Project Status

Version 1.0 – Initial Development

## Future Improvements

- Daily email job reports
- Improved job matching and ranking
- AI-generated application emails
- Application review and approval workflow
- Additional job source integrations

## Security

Credentials, API keys, passwords, personal information, and private CV files are not included in this repository.

## Disclaimer

This project is intended for personal job discovery and application assistance. Job source access must follow each website's terms and applicable usage restrictions.



## Workflow Architecture

The following diagram illustrates the current workflow and planned future enhancements.

```mermaid
flowchart TD
    A["Job Sources<br/>ITPro.lk and configured sources"]
    B["n8n Job Collection"]
    C["Remove Duplicate Jobs"]
    D["Job Match Scoring"]
    E["Filter Relevant Jobs"]
    F["Google Sheets Job Tracker"]

    A --> B --> C --> D --> E --> F

    F -.-> G["Daily Gmail Report"]
    G -.-> H["AI Application Preparation"]
    H -.-> I["Human Review and Approval"]

    classDef current fill:#d1fae5,stroke:#059669,color:#064e3b
    classDef planned fill:#fef3c7,stroke:#d97706,color:#78350f

    class A,B,C,D,E,F current
    class G,H,I planned
```

**Technology Stack**

- n8n – Workflow Automation
- JavaScript – Job Processing and Matching
- Google Sheets – Job Tracking
- Gmail – Daily Notifications (planned)
- AI – Job Matching and Application Preparation (planned)

