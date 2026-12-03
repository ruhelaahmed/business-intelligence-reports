# Business Intelligence Report Generator - n8n Workflow

## Overview
An executive-level reporting tool that aggregates data from Google Analytics, Salesforce, HubSpot, and Stripe. It uses AI to generate a text-based executive summary and prepares data for visualization tools like Tableau.

## Workflow Stats
- **Total Nodes**: 17
- **Key Integrations**: Google Analytics, Salesforce, HubSpot, Stripe, OpenAI, Tableau, Power BI
- **Complexity**: Very High (Multi-source data aggregation, Financial calculation, AI synthesis)

## How It Works
1. **Data Fetch**: Pulls weekly data from:
   - **Google Analytics** (Web traffic)
   - **Salesforce** (Opportunities)
   - **HubSpot** (Deals)
   - **Stripe** (Revenue)
2. **Processing**: A complex `Function` node merges these disparate data sources into a unified business metric object.
3. **AI Analysis**: **ChatGPT** acts as a BI Analyst to write an Executive Summary (KPIs, risks, opportunities).
4. **Visualization Prep**: **ChatGPT** suggests dashboard layouts and chart configurations.
5. **Export**: Pushes the processed dataset to **Tableau** and **Power BI** for visualization.
6. **Distribution**: Sends the Executive Summary via Email/Slack.

## Setup Instructions
1. **Import**: Import `business-intelligence-report.json`.
2. **Configure Credentials**: Replace placeholders:
   - `YOUR_OPENAI_API_KEY_HERE`
   - `YOUR_GA_ACCESS_TOKEN_HERE` (Google Analytics)
   - `YOUR_SALESFORCE_ACCESS_TOKEN_HERE`
   - `YOUR_HUBSPOT_API_KEY_HERE`
   - `YOUR_STRIPE_SECRET_KEY_HERE`
   - `YOUR_TABLEAU_TOKEN_HERE`
3. **Activate**: Turn on the workflow.

## JSON Search & Replace Keys
- `YOUR_OPENAI_API_KEY_HERE`: OpenAI API Key
- `YOUR_GA_ACCESS_TOKEN_HERE`: Google Analytics OAuth Token
- `YOUR_SALESFORCE_ACCESS_TOKEN_HERE`: Salesforce Token
- `YOUR_HUBSPOT_API_KEY_HERE`: HubSpot Token
- `YOUR_STRIPE_SECRET_KEY_HERE`: Stripe Secret Key
