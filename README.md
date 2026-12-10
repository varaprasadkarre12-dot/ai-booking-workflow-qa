# AI Booking & Recommendation Workflow QA

> **Case study.** This repository describes QA work I do in my current role as Product QA Engineer at BridgeAI.co.uk Pvt Ltd. It contains no company source code, test code, data or credentials; those belong to the company and are not public.

## Overview

Quality assurance for conversational, AI-driven property booking: customers ask about a property, check viewing availability, book a viewing and receive recommendations through a conversation.

## Objective

Make sure the AI assistant books the right viewing, says the right thing and keeps the conversation coherent, and that what the customer sees matches what the backend systems actually recorded.

## My role

Product QA Engineer: test design, execution, defect investigation and release validation.

## How a result is verified

```
Customer conversation → AI booking workflow → REST APIs → Database records → Logs & traces
```

Every outcome is checked against API responses, logs, traces and database records, not the chat transcript alone.

## What I tested

- Conversational booking flows: viewing availability, booking confirmation wording, recommendation relevance and conversation-state continuity.
- Booking-state handling, customer intent, conversation continuity and fallback behaviour, in end-to-end and regression suites.
- Cross-system synchronisation between the booking platform, the CRM and the CRM gateway, with SQL checks on backend data.
- Jira defects raised with reproduction steps, expected versus actual results and log evidence; fixes re-verified across DEV, STG and UAT.

## Tools

Playwright · TypeScript · Postman · REST APIs · SQL · PostgreSQL · MySQL · DBeaver · Google Cloud Logging · Cloud Trace · Jira

---

More about my work: [portfolio](https://varaprasad-portfolio-beta.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/karre-varaprasad-168021350)
