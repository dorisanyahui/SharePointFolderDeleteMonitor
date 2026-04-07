# SharePoint Folder Delete Monitor

This repository is a sanitized portfolio version of a Power Platform automation project I built to monitor protected SharePoint sites and folders for missing content, broken locations, or accidental deletions.

The solution uses SharePoint, Power Automate, Microsoft Graph, Azure Key Vault, and email notifications to register monitored folders, validate their existence, and send operational alerts when protected targets are no longer available.

## Project Summary

Teams often rely on important SharePoint folders for shared documents, records, and operational workflows. When those folders are renamed, moved, deleted, or become inaccessible, the issue may go unnoticed until users report broken links or missing content.

I designed this solution to create a lightweight monitoring process for high-value SharePoint locations. Instead of waiting for manual complaints, the flow registers protected sites and folders from a SharePoint list, resolves them to Microsoft Graph endpoints, and runs recurring validation checks to detect missing folders or access issues.

## Business Value

This project demonstrates how I build preventive governance solutions, not just reactive automation.

- Reduced the risk of unnoticed SharePoint folder deletions
- Created a repeatable monitoring process for protected business locations
- Improved response time by notifying support teams automatically
- Centralized monitored folder records in a SharePoint list
- Produced structured CSV-based alerts that are easy to review and act on

## What The Solution Does

The automation includes two main flows:

1. Registration flow
   Watches a SharePoint list item when it is created or modified, resolves the target site and document library through Microsoft Graph, checks the site and folder, and stores the resolved Graph drive-item endpoint for future validation.

2. Monthly monitoring flow
   Runs on a schedule, loops through registered folder endpoints, checks whether each target still exists, updates the SharePoint list with the result, and sends an email summary. If missing or error cases are found, it attaches a CSV report for follow-up.

## Core Workflow

High-level process:

1. A protected site or folder is registered in a SharePoint list.
2. The flow authenticates to Microsoft Graph using app credentials from Key Vault.
3. The target SharePoint site is resolved by URL.
4. The correct document library drive is identified.
5. The folder path is converted into a reusable Graph drive-item endpoint.
6. The SharePoint list item is updated with status and endpoint details.
7. A scheduled flow re-checks every protected target regularly.
8. Missing folders or errors are recorded and reported by email.

## Architecture

```mermaid
flowchart LR
    A[SharePoint Monitoring List] --> B[Power Automate Registration Flow]
    B --> C[Azure Key Vault]
    C --> B
    B --> D[Microsoft Graph]
    D --> B
    B --> E[Stored Drive Item Endpoint]
    E --> F[Scheduled Monitoring Flow]
    F --> D
    F --> G[Update SharePoint Status]
    F --> H[Email Alert with CSV]
```

## Main Capabilities

- register SharePoint sites and folder paths for monitoring
- resolve site and library details through Microsoft Graph
- store reusable drive-item endpoints for later checks
- validate folders on a recurring schedule
- classify results as exist, missing, or error
- send email notifications with CSV details when action is required
- confirm successful runs when no deletions are detected

## Technical Highlights

- Used Microsoft Graph instead of only SharePoint connectors so the flow could work directly with site and drive resources
- Designed a registration step that converts user-entered site and folder details into a reusable monitoring endpoint
- Stored monitoring results back in SharePoint to create a simple operations dashboard
- Built a scheduled validation pattern that scales across many protected targets
- Generated CSV output for failed items to support fast triage by the support team
- Used Azure Key Vault for credential retrieval instead of hardcoding secrets inside the flow

## Tech Stack

- Microsoft Power Platform
- Power Automate
- SharePoint Online
- Microsoft Graph API
- Azure Key Vault
- Office 365 Outlook connector

## Engineering Decisions

A few design choices were especially important in this project:

- Endpoint reuse: after registration, the solution stores a direct Graph drive-item endpoint so recurring checks are simpler and faster
- Registration plus monitoring split: separating initial setup from recurring scans made the design easier to maintain
- Status tracked in SharePoint: the monitoring list doubles as the operational record for protected locations
- Email plus attachment reporting: support staff receive actionable details rather than a generic failure message
- Graph-based validation: using Graph made it possible to verify the exact site, library, and folder object behind the monitored path

## Repository Contents

This is a portfolio case study, not a production deployment repository.

- `README.md`: project overview and architecture summary
- `public-safe-checklist.md`: notes on values removed for public sharing
- `docs/`: place for screenshots, diagrams, and supporting notes

## Confidentiality Note

The original solution package includes organization-specific SharePoint URLs, list identifiers, support email addresses, and references to tenant credentials retrieved from Azure Key Vault. This public repository is intentionally sanitized and focuses on the design, workflow logic, and governance value rather than the raw export.

## Why This Project Matters In My Portfolio

This project highlights the kind of practical automation work that is valuable in Microsoft 365 and Power Platform roles:

- improving reliability through proactive monitoring
- building governance-friendly solutions around existing business tools
- integrating SharePoint, Graph, and cloud automation cleanly
- designing operational alerts that help teams act quickly

## Next Improvements

Planned additions to this portfolio repo:

- redacted screenshots of the SharePoint monitoring list
- a small diagram showing registration flow vs monitoring flow
- example CSV alert output with private values removed
- impact notes such as number of monitored folders or incidents prevented
