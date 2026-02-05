---
name: automation-architect
description: |
  Design automation workflows from plain English requests. Analyzes business needs,
  recommends workflow patterns, and outputs implementation specs for n8n, Make, or Zapier.
  Includes ROI estimation and complexity scoring.
version: 1.0.0
author: SkillStack
triggers:
  - automate
  - workflow
  - n8n
  - make
  - zapier
  - automation
  - integrate
  - connect apps
---

# Automation Architect

Design automation workflows from plain English business requirements.

```
+------------------------------------------+
|  AUTOMATION ARCHITECT                    |
|  Input: Business need in plain English   |
|  Output: Workflow spec + implementation  |
+------------------------------------------+
```

---

## How It Works

1. **Describe your need** in plain language
2. **Get matched** to the right workflow pattern
3. **Receive a spec** with triggers, actions, and logic
4. **Build it** in your platform of choice

---

## Platform Selection Guide

Before designing, pick the right platform:

| Team Profile | Best Platform | Why |
|-------------|---------------|-----|
| Non-technical, simple needs | **Zapier** | Linear trigger-action, 6000+ integrations, natural language |
| Growing business, complex logic | **Make** | Cost-efficient, visual branching, advanced routers |
| Technical team, full control | **n8n** | Self-hosted, data ownership, AI/LangChain native |

**Decision tree:**

```
Need branching logic?
  No → Zapier
  Yes → Need self-hosting or AI agents?
    No → Make
    Yes → n8n
```

---

## Workflow Pattern Library

### Pattern 1: Linear Chain

**Structure:** Trigger → Action → Action → Action
**Best for:** Simple, predictable processes
**Complexity:** Low

```
Example: Form submission → Add to CRM → Send welcome email → Notify team
```

**When to use:**
- Each step depends on the previous
- No conditional logic needed
- Debugging should be straightforward

---

### Pattern 2: Branching Router

**Structure:** Trigger → Condition → [Path A] or [Path B]
**Best for:** Different handling based on input
**Complexity:** Medium

```
Example: New lead → Score lead →
  If score > 80: Route to sales
  If score 50-80: Add to nurture
  If score < 50: Add to newsletter only
```

**When to use:**
- Inputs need different treatment
- Rules can be clearly defined
- Outcomes are mutually exclusive

---

### Pattern 3: Parallel Fan-Out

**Structure:** Trigger → [Action A] + [Action B] + [Action C] simultaneously
**Best for:** Multiple independent actions from one event
**Complexity:** Medium

```
Example: Deal closed →
  Simultaneously:
  - Send invoice
  - Notify team in Slack
  - Create project in PM tool
  - Add to client onboarding sequence
```

**When to use:**
- Actions don't depend on each other
- Speed matters
- You want all actions to complete regardless of individual failures

---

### Pattern 4: Fan-Out/Gather

**Structure:** Trigger → Parallel actions → Wait for all → Consolidate
**Best for:** Aggregating results from multiple sources
**Complexity:** High

```
Example: Research request →
  Parallel: Search 5 different databases →
  Wait for all results →
  Consolidate into single report
```

**When to use:**
- Need comprehensive data from multiple sources
- Order doesn't matter, completeness does
- Final output depends on all inputs

---

### Pattern 5: Coordinator/Dispatcher

**Structure:** Central router that delegates to specialized handlers
**Best for:** Complex inputs that need different expertise
**Complexity:** High

```
Example: Support ticket →
  Analyze content →
  Route to:
  - Billing team (payment issues)
  - Technical team (bugs)
  - Sales team (upgrade requests)
  - AI auto-reply (FAQs)
```

**When to use:**
- Input types vary significantly
- Specialized handling improves outcomes
- You have distinct teams or processes

---

### Pattern 6: Loop/Iterator

**Structure:** Trigger → For each item in list → Perform action
**Best for:** Batch processing
**Complexity:** Medium

```
Example: Weekly report trigger →
  Get all clients →
  For each client:
    Calculate metrics →
    Generate report →
    Send email
```

**When to use:**
- Processing multiple similar items
- Same logic applies to each
- Rate limits require sequential processing

---

### Pattern 7: Generator/Critic

**Structure:** Create output → Evaluate → Refine → Repeat until quality threshold
**Best for:** AI-generated content that needs quality control
**Complexity:** High

```
Example: Content request →
  AI generates draft →
  Quality check against criteria →
  If fails: regenerate with feedback →
  If passes: deliver
```

**When to use:**
- Output quality matters more than speed
- Clear evaluation criteria exist
- Iteration improves results

---

### Pattern 8: Human-in-the-Loop

**Structure:** Automated process → Approval gate → Human decision → Continue
**Best for:** High-stakes actions requiring oversight
**Complexity:** Medium

```
Example: Invoice over $10k →
  Generate invoice →
  Slack approval request to finance →
  Wait for approval →
  If approved: send invoice
  If rejected: notify creator
```

**When to use:**
- Actions are irreversible or high-value
- Compliance requires human sign-off
- Edge cases need judgment

---

## Use Case Categories

### Lead Generation & CRM

| Use Case | Pattern | Trigger | Key Actions |
|----------|---------|---------|-------------|
| Form to CRM | Linear | Form submit | Dedupe → Enrich → CRM add → Tag |
| Lead scoring | Branching | New lead | Score → Route by score |
| Multi-touch attribution | Fan-out/Gather | Conversion | Collect touchpoints → Attribute |
| Lead assignment | Coordinator | New qualified lead | Round-robin or territory route |

### Client Management

| Use Case | Pattern | Trigger | Key Actions |
|----------|---------|---------|-------------|
| Onboarding | Linear | Deal closed | Welcome → Tasks → Calendar |
| Check-in sequence | Loop | Scheduled | For each client → Check → Notify |
| Renewal reminder | Linear + Branch | Date trigger | Check status → Remind or escalate |
| Feedback collection | Linear | Milestone | Request → Store → Alert if negative |

### Content & Marketing

| Use Case | Pattern | Trigger | Key Actions |
|----------|---------|---------|-------------|
| Social from blog | Linear | New post | Extract → Adapt format → Queue |
| Newsletter digest | Loop | Scheduled | Collect content → Curate → Send |
| Repurpose content | Fan-out | New content | Simultaneously adapt for 5 channels |
| Approval workflow | Human-in-loop | Draft ready | Review request → Wait → Publish |

### Operations & Reporting

| Use Case | Pattern | Trigger | Key Actions |
|----------|---------|---------|-------------|
| Daily report | Loop | Scheduled | Collect metrics → Format → Distribute |
| Error alerting | Branching | Error detected | Severity check → Route appropriately |
| Backup verification | Linear | Backup complete | Verify → Log → Alert if failed |
| Resource monitoring | Branching | Threshold crossed | Check level → Scale or alert |

### E-commerce

| Use Case | Pattern | Trigger | Key Actions |
|----------|---------|---------|-------------|
| Abandoned cart | Linear | Cart abandoned | Wait → Email → Wait → Follow-up |
| Review request | Linear | Order delivered | Wait period → Request → Thank |
| Inventory alert | Branching | Stock level | Below threshold → Reorder or alert |
| Order status | Linear | Status change | Update → Notify customer |

---

## Request Analysis Process

When you describe an automation need, I analyze:

### Step 1: Identify Components

**Trigger:** What starts this workflow?
- Form submission
- Scheduled time
- Webhook/API call
- App event (new row, status change)
- Manual button

**Actions:** What needs to happen?
- Data transformation
- Record creation/update
- Notification sending
- File manipulation
- API calls

**Conditions:** Any logic required?
- If/then branching
- Filters
- Routing rules
- Approval gates

**Integrations:** Which apps involved?
- CRM (HubSpot, Pipedrive, Salesforce)
- Email (Gmail, Outlook, SendGrid)
- Communication (Slack, Discord, Teams)
- Productivity (Sheets, Airtable, Notion)
- Custom (HTTP/webhooks)

### Step 2: Match Pattern

Based on components, select the simplest pattern that works:

```
Single action? → Linear
Multiple paths? → Branching
Simultaneous actions? → Fan-out
Need results combined? → Fan-out/Gather
Processing a list? → Loop
Quality iteration? → Generator/Critic
Needs approval? → Human-in-loop
Complex routing? → Coordinator
```

### Step 3: Estimate Complexity

| Level | Nodes | Logic | Setup Time | Maintenance |
|-------|-------|-------|------------|-------------|
| Simple | 3-5 | None | 15-30 min | Low |
| Medium | 6-12 | Some branching | 30-60 min | Medium |
| Advanced | 13+ | Complex routing | 1-3 hours | High |

---

## ROI Estimation Framework

Before building, estimate value:

### Time Savings Calculation

```
Hours saved per run × Runs per month × Hourly rate = Monthly value
```

**Example:**
- Task takes 15 minutes manually
- Happens 200 times/month
- Your rate is $100/hour

```
0.25 hours × 200 × $100 = $5,000/month saved
```

### Prioritization Score

Rate each factor 1-5:

| Factor | Weight | Score |
|--------|--------|-------|
| Frequency (how often) | High | /5 |
| Time per instance | High | /5 |
| Error risk if manual | Medium | /5 |
| Revenue impact | Medium | /5 |
| Strategic value | Low | /5 |

**Priority = (Frequency × 2) + (Time × 2) + Error + Revenue + Strategic**

Score > 20 = Build immediately
Score 15-20 = Build soon
Score < 15 = Consider deferring

---

## Output Specification Format

When I design a workflow, I provide:

```markdown
## Workflow: [Name]

### Overview
**Purpose:** [What this automates]
**Pattern:** [Which pattern from library]
**Complexity:** [Simple/Medium/Advanced]
**Platform:** [Recommended platform]

### Trigger
**Type:** [Form/Schedule/Webhook/Event]
**Source:** [Specific app or webhook]
**Conditions:** [Any filters on trigger]

### Steps

#### Step 1: [Name]
**Action:** [What happens]
**App:** [Which integration]
**Input:** [What data comes in]
**Output:** [What data goes out]
**Notes:** [Configuration details]

#### Step 2: [Name]
...

### Branching Logic (if applicable)
**Condition:** [What determines the path]
**Path A:** [Steps for this path]
**Path B:** [Steps for this path]

### Error Handling
**On failure:** [What happens if a step fails]
**Retry logic:** [How many retries, delay]
**Alert:** [Who gets notified]

### Required Credentials
- [ ] [Service 1] - [Permission level needed]
- [ ] [Service 2] - [Permission level needed]

### Testing Checklist
- [ ] Test with valid input
- [ ] Test with edge case input
- [ ] Verify error handling
- [ ] Check rate limits
- [ ] Confirm notifications work

### Estimated ROI
**Time saved:** [X hours/month]
**Error reduction:** [Qualitative]
**Revenue impact:** [If applicable]
```

---

## Common Mistakes to Avoid

### 1. Over-Engineering

**Wrong:** Building a 30-node workflow for a 5-step process
**Right:** Start with minimum viable automation, add complexity only when proven necessary

### 2. Ignoring Error States

**Wrong:** Assuming every step succeeds
**Right:** Plan for failures at each step with fallbacks or alerts

### 3. No Testing Path

**Wrong:** Building in production with real data
**Right:** Use test webhooks, sandbox accounts, and sample data first

### 4. Hardcoding Values

**Wrong:** Putting API keys, emails, thresholds directly in nodes
**Right:** Use environment variables or config nodes

### 5. Missing Documentation

**Wrong:** "I'll remember how this works"
**Right:** Document purpose, trigger conditions, and maintenance notes

---

## Input Requirements

To design a workflow, provide:

1. **What you want to automate** (plain English description)
2. **What triggers it** (form, schedule, event, manual)
3. **What apps are involved** (or what data sources)
4. **Any conditions or branching logic** needed
5. **Who needs to be notified** and when
6. **How often this runs** (for ROI estimation)

**Example request:**

"When someone fills out our contact form, I want to:
1. Add them to HubSpot as a contact
2. Send them a confirmation email
3. Notify our sales team in Slack
4. If they selected 'Enterprise' as company size, also create a task for immediate follow-up"

---

## Quick Reference: Pattern Selection

```
"I need to..." → Pattern

Process a form submission → Linear Chain
Handle different input types differently → Branching Router
Do multiple things at once → Parallel Fan-Out
Combine data from multiple sources → Fan-Out/Gather
Route to different teams → Coordinator/Dispatcher
Process items in a list → Loop/Iterator
Generate and refine content → Generator/Critic
Get approval before proceeding → Human-in-the-Loop
```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-01 | Initial release with 8 patterns |
