---
layout: default
title: AI Lead Qualification Workflow
description: A governed lead qualification workflow that scores, enriches, and routes inbound leads with human review. Includes a downloadable n8n template.
---

# AI Lead Qualification Workflow

<div class="badge-row">
  <span class="badge">Sales</span>
  <span class="badge">Routing + Chaining</span>
  <span class="badge">Guided Automation</span>
</div>

<p class="page-intro">A workflow that takes inbound leads, enriches them with external data, scores them against your ideal customer profile, and routes them to the right handler -- with human review on high-value leads.</p>

---

## Desired outcome

Reduce time-to-response on inbound leads from hours to minutes. Ensure high-value leads get human attention fast and low-quality leads are handled automatically without wasting rep time.

---

## Trigger

- Form submission (website, landing page, lead magnet)
- Alternatively: new CRM record, inbound email, or webhook from a third-party tool

---

## Inputs

- Lead data: name, email, company, message, source
- Enrichment API: company size, industry, funding, tech stack
- ICP definition: your ideal customer profile criteria and scoring weights
- Routing rules: which team or rep handles which lead tier

---

## Workflow steps

### Step 1 -- Capture and normalize

The workflow triggers on a new lead submission. Input data is cleaned and normalized: trim whitespace, standardize company names, validate email format.

### Step 2 -- Enrich

The lead record is enriched using external data. Company size, industry, recent funding, tech stack, and social presence are appended. This step uses a data enrichment API (Clearbit, Apollo, or similar).

### Step 3 -- Score

An LLM scores the lead against your ICP definition. The score is based on:

- Company fit (size, industry, geography)
- Signal strength (funding, hiring, tech changes)
- Engagement quality (message specificity, source quality)
- Timing indicators (urgency language, budget mentions)

The output is a numeric score (1-100) and a tier assignment: hot, warm, or cold.

### Step 4 -- Route

Based on the tier:

- **Hot leads (80-100):** Routed to senior rep with full context packet. Human review required before outreach.
- **Warm leads (50-79):** Routed to nurture sequence. Automated follow-up with human monitoring.
- **Cold leads (below 50):** Added to long-term nurture list. Fully automated.

### Step 5 -- Draft outreach (hot leads only)

For hot leads, the agent drafts a personalized outreach message using the enriched data. The draft goes to the assigned rep for review and editing before sending.

### Step 6 -- Log and notify

All lead data, scores, and routing decisions are logged to the CRM. The assigned rep is notified via Slack or email with a summary and the enriched lead profile.

---

## Human role

- **Hot leads:** Human reviews the score, reads the context packet, and edits or approves the outreach draft before it sends. The agent does not send on its own.
- **Warm leads:** Human monitors the nurture sequence performance weekly. Can override routing at any time.
- **Cold leads:** No human involvement unless the lead re-engages.

The key principle: the agent handles volume and speed, the human handles judgment on high-stakes leads.

---

## Governance notes

- The agent must not send outreach to hot leads without human approval
- Enrichment data must be stored in compliance with your data processing policies
- Scoring weights should be reviewed quarterly to prevent drift
- All routing decisions must be logged with the reasoning for auditability
- If enrichment fails, the lead should be flagged for manual review rather than scored on incomplete data

---

## Tools and systems

- n8n (workflow orchestration)
- LLM (lead scoring, outreach drafting)
- Enrichment API (Clearbit, Apollo, or equivalent)
- CRM (HubSpot, Salesforce, Pipedrive, or equivalent)
- Slack or email (rep notification)
- Forms tool (Typeform, Tally, or native website form)

---

<div class="download-block">
  <h3>Download n8n Template</h3>
  <p>Lead Qualification Workflow v1 -- import into n8n and customize for your ICP and CRM.</p>
  <a href="{{ '/downloads/n8n/lead-qualification-v1.json' | relative_url }}" class="download-btn" download>Download JSON</a>
</div>

### Setup requirements

1. Import the JSON into your n8n instance
2. Connect your form trigger or webhook
3. Add your enrichment API credentials
4. Configure your CRM connection
5. Update the ICP scoring prompt with your criteria
6. Set up Slack/email notification credentials
7. Test with a sample lead before going live

### Customization notes

- The scoring prompt is the most important thing to customize. Generic scoring produces generic results.
- Adjust tier thresholds based on your volume. If you get 10 leads/day, you can afford more human review. If you get 500, tighten the hot threshold.
- The outreach draft step is optional. Remove it if your reps prefer to write from scratch.

---

## Metrics to track

- Time from submission to first response (hot leads)
- Scoring accuracy (compare agent scores to eventual deal outcomes quarterly)
- Routing accuracy (are hot leads actually converting at a higher rate?)
- Rep satisfaction (is the context packet actually useful?)
- False negative rate (good leads scored as cold)

---

## Related resources

- [Workflow Patterns]({{ '/workflow-patterns/' | relative_url }}) -- this workflow uses routing and chaining
- [What Is an Agent Operating System?]({{ '/agent-operating-system/' | relative_url }}) -- the design principles behind this workflow
- [uncannyOS]({{ '/uncannyos/' | relative_url }}) -- how we design governed workflows like this one

<div class="cta-box" markdown="1">

This template shows the pattern. For production deployment with custom ICP scoring, CRM integration, and ongoing governance, see [Uncanny Labs](https://uncannylabs.ai).

</div>
