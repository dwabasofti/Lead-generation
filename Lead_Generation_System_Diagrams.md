# Lead Generation System Diagrams

## 1. System Architecture Diagram

```mermaid
flowchart LR
    A[Web/Data Sources<br/>- Mock APIs<br/>- Simulated scraping<br/>- Manual insert]
    B[Contact Extraction<br/>- Name / email<br/>- Company<br/>- Job title<br/>- Industry]
    C[AI Enrichment and Scoring<br/>- Lead score 0 to 100<br/>- Hot / Warm / Cold<br/>- Personalized message generation]
    D[(Lead Database<br/>Stateful storage)]
    E[Outreach Engine<br/>- Mock SMTP<br/>- Bulk send<br/>- Per-lead send]
    F[Reply Collector<br/>- Manual entry<br/>- Simulated auto-reply]
    G[Lead Pipeline UI / API<br/>- Table view<br/>- Stats<br/>- Filters]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    D --> G
    E --> G
    F --> G
    F --> D
```

## 2. Workflow Diagram

```mermaid
flowchart TD
    A([Start])
    B[Trigger<br/>Manual Scrape<br/>or Background Timer every 12s]
    C[Simulate Web Scraping<br/>Generate 1 to 2 random leads]
    D{Duplicate email?}
    E[Discard lead]
    F[Add lead to array<br/>email_sent = false<br/>reply = null]
    G[Display updated lead table<br/>Update total lead stats]
    H[Send email<br/>Per lead or bulk unsent leads]
    I[Mark email_sent = true<br/>Store timestamp<br/>Show toast / console log]
    J[Collect reply<br/>Manual input or auto-generate]
    K[Store reply text and timestamp]
    L[Update UI<br/>Reply preview<br/>Reply stats]
    M([Workflow continues])

    A --> B --> C --> D
    D -- Yes --> E --> M
    D -- No --> F --> G --> H --> I --> J --> K --> L --> M
```

## 3. Lifecycle Summary

```mermaid
flowchart LR
    A[Capture] --> B[Enrich]
    B --> C[Score]
    C --> D[Store]
    D --> E[Outreach]
    E --> F[Reply]
    F --> G[Track]
```

## 4. n8n Implementation Architecture

```mermaid
flowchart LR
    A[Lead Sources<br/>Webhook / CSV / Form / API / Scraper]
    B[n8n Intake Workflow<br/>Normalize and validate]
    C{Duplicate email?}
    D[(Lead Store<br/>Postgres / Supabase / Airtable / Google Sheets)]
    E[n8n AI Scoring Workflow<br/>Score + temperature + message draft]
    F[n8n Outreach Workflow<br/>Gmail / SMTP / SendGrid]
    G[n8n Reply Workflow<br/>Gmail / IMAP / Webhook]
    H[Dashboard<br/>Retool / Appsmith / Sheets / CRM]
    I[Duplicate Log]

    A --> B --> C
    C -- Yes --> I
    C -- No --> D
    D --> E --> D
    D --> F --> D
    F --> G --> D
    D --> H
```

## 5. n8n Workflow Breakdown

```mermaid
flowchart TD
    A([Manual Trigger / Webhook / Cron])
    B[Collect lead data]
    C[Code node<br/>Normalize fields and lowercase email]
    D[Lookup node<br/>Find lead by email]
    E{Lead exists?}
    F[Stop and log duplicate]
    G[Create lead record<br/>status = new]
    H[Execute scoring workflow]
    I[Code node<br/>Rule-based score]
    J[AI node<br/>Generate outreach draft]
    K[Update lead<br/>status = ready_for_outreach]
    L[Outreach workflow<br/>Send reviewed email]
    M[Update lead<br/>status = contacted]
    N[Reply workflow<br/>Capture reply]
    O[Update lead<br/>status = replied]

    A --> B --> C --> D --> E
    E -- Yes --> F
    E -- No --> G --> H --> I --> J --> K --> L --> M --> N --> O
```
