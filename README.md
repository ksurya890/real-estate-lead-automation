# Real Estate Lead Automation

## Project Overview

This project aims to automate real estate lead collection, qualification, and management using n8n and AI.

## Business Problem

Real estate businesses receive leads from multiple sources. Manually reviewing and qualifying every lead takes time and can result in missed opportunities.

## Project Goal

Build an automated system that collects incoming leads, extracts customer information, evaluates their requirements, and classifies them as Hot, Warm, or Cold.

## Technologies

- n8n
- AI API
- JSON
- Git and GitHub
- Google Sheets

## Lead Qualification Process

The automation will:

1. Collect incoming real estate leads.
2. Extract customer information using AI.
3. Validate customer details.
4. Evaluate property budget and requirements.
5. Classify leads as Hot, Warm, or Cold.
6. Store qualified leads in Google Sheets.

## Project Status

Initial project setup completed.

Git and GitHub version control configured.

## Workflow Architecture

The proposed automation architecture supports multiple incoming lead sources.

Lead sources include:

- Website forms
- WhatsApp
- Email
- Facebook Lead Ads
- Other API integrations

The incoming leads will be processed through n8n.

The AI system will extract customer information, validate the data, evaluate property requirements, and classify leads as Hot, Warm, or Cold.

The qualified lead information will then be stored in Google Sheets.

## Example Lead Input

Example customer information received by the automation:

```json
{
  "customer_name": "Amit",
  "phone": "9876543210",
  "property_type": "Apartment",
  "bedrooms": 3,
  "budget": 7500000,
  "preferred_location": "Hyderabad"
}

```

## Example Lead Output

Illustrative AI classification result (not yet tested in a live workflow):

```json
{
  "customer_name": "Amit",
  "property_type": "Apartment",
  "budget": 7500000,
  "location": "Hyderabad",
  "lead_status": "Hot"
}
```
