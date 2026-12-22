# Day 06 – Airtable AI Agency Operations & Automation

## Project Overview

This project was developed as part of the MATalogics AI Automation Internship – Day 06.

It demonstrates the implementation of a centralized AI Agency Operations Database using Airtable, integrated with n8n for workflow automation, Slack for operational notifications, and Gmail for project updates.

## Project Objectives

- Design a relational AI agency database.
- Automate lead management and client onboarding.
- Monitor project and AI agent deployment statuses.
- Dynamically calculate internship performance metrics.
- Perform Airtable CRUD operations through REST API integration.
- Develop a centralized operations dashboard.

## Technology Stack

| Tool | Purpose |
|---|---|
| Airtable | Relational database and operations dashboard |
| n8n | Workflow automation and orchestration |
| Slack | Real-time operational notifications |
| Gmail | Automated project email notifications |
| JavaScript | Dynamic data validation and calculations |
| REST API | Airtable CRUD operations |
| JSON | Workflow configuration and export |
| GitHub | Project documentation and version control |

## Database Architecture

Base Name: MATalogics AI Operations Base

The database consists of six tables:

1. Clients
2. Projects
3. Leads
4. AI Agents
5. Interns
6. Tasks

Linked records establish relationships between clients, projects, AI agents, interns, and assigned tasks.

## Automation Workflows

| Workflow | Description | Manual Test Result |
|---|---|---|
| WF-01 Lead Management | Detects new leads and sends Slack notifications | Passed |
| WF-02 Client Onboarding | Generates a unique client ID, updates Airtable, and notifies the team | Passed |
| WF-03 Project Tracking | Sends personalized project status updates through Gmail | Passed |
| WF-04 AI Agent Monitoring | Generates notifications based on agent deployment status | Passed |
| WF-05 Internship Tracker | Recalculates task counts and intern performance scores | Passed |
| WF-06 Airtable CRUD Demo | Demonstrates Create, Read, Update, and Delete operations | Passed |

## CRUD Operations

The dedicated nine-node workflow demonstrates:

- CREATE: POST request
- READ / SEARCH: GET request
- UPDATE: PATCH request
- DELETE: DELETE request

The workflow creates a temporary test record, verifies its identity, updates it, deletes it, and generates a final success summary.

## AI Agency Operations Dashboard

The Airtable Interface includes six management sections:

- Client Management
- Lead Management
- Project Tracking
- AI Agent Monitoring
- Internship Tracker
- Task Completion

The dashboard provides KPI cards, charts, record directories, status distributions, and interactive filters.

## Testing and Results

All six n8n workflows were manually tested successfully.

Demonstrated outcomes include:

- Automated client ID generation
- Successful Slack notifications
- Successful Gmail project updates
- AI agent status monitoring
- Automated internship performance calculation
- Verified CRUD operations

## Workflow Exports

- [WF-01 Lead Management](01%20Lead%20Management.json)
- [WF-02 Client Onboarding](02%20Client%20Onboarding.json)
- [WF-03 Project Tracking](03%20Project%20Tracking.json)
- [WF-04 AI Agent Monitoring](04%20AI%20Agent%20Monitoring.json)
- [WF-05 Internship Tracker](05%20Internship%20Tracker.json)
- [WF-06 Airtable CRUD DEMO](06%20Airtable%20CRUD%20DEMO.json)

## Execution Evidence

The following report contains 36 numbered screenshots documenting workflow execution, database records, CRUD operations, dashboard visualizations, Slack notifications, and Gmail delivery.

[View Complete Execution Evidence (PDF)](Day_06_Airtable_n8n_Execution_Evidence.pdf)

## Setup Instructions

1. Import the required JSON workflow into n8n.
2. Configure your own Airtable Personal Access Token credentials.
3. Configure Slack and Gmail credentials where applicable.
4. Update the Airtable base, table and notification destination settings.
5. Create sample records and manually test the workflows.
6. Publish workflows only when scheduled automation is required.

## Author

**Shirza Shahjahan**

MATalogics AI Automation Internship  
Day 06 – Airtable and n8n Integration  
22 December 2026

## Acknowledgment

Submitted as part of the MATalogics AI Automation Internship under the guidance of course instructor Sir Ahmad Tahir.





