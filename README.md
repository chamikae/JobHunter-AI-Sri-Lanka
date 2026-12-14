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



## Installation & Configuration

### Prerequisites

Before running this project, make sure you have:

- Windows, Linux, or macOS
- Node.js and npm
- n8n installed
- A Google account
- A Google Sheets document for job tracking

### 1. Install n8n

Install n8n globally using npm:

```bash
npm install -g n8n
```

### 2. Start n8n

```bash
n8n start
```

Open the n8n dashboard:

http://localhost:5678

### 3. Import the Workflow

1. Open your n8n dashboard.
2. Create a new workflow or open the workflow menu.
3. Select Import from File.
4. Choose `jobhunter-ai-workflow-public.json`.
5. Review the imported workflow nodes.

### 4. Configure Google Sheets

1. Create a Google Sheets document.
2. Set up the required job-tracking columns.
3. Connect your Google account through n8n credentials.
4. Select your spreadsheet and worksheet.
5. Verify the column mappings.

### 5. Configure Credentials

Configure the required credentials inside n8n.

- Google Sheets account
- Gmail account (when email reporting is enabled)

**Important:** Never upload API keys, passwords, OAuth tokens, or private credentials to GitHub.

### 6. Test the Workflow

1. Execute the workflow manually.
2. Check job collection results.
3. Verify duplicate detection.
4. Review job match scores.
5. Confirm that relevant jobs are saved to Google Sheets.

## Security & Privacy

- Credentials should be stored securely in n8n.
- Do not commit private configuration files.
- Keep personal email addresses and private spreadsheet URLs out of public repositories.
- Follow the terms and usage policies of each job source.

