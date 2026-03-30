---
name: scopeforge
description: "Freelance Proposal & Scope of Work Generator — turns a quick project conversation into a professional proposal, detailed SOW, client email, and executive summary. Use this skill whenever a user mentions proposal, scope of work, SOW, project quote, client pitch, project brief, pricing breakdown, freelance bid, statement of work, deliverables, or wants to write a proposal for a client. Also trigger when someone says 'I need to send a proposal', 'help me scope this project', 'how do I price this', 'I need to define deliverables', 'the client wants a quote', or 'how do I prevent scope creep'. Works for any freelancer, consultant, agency, or solopreneur — no technical knowledge required."
version: 1.0.0
author: snzeeee
tags: [freelance, proposal, scope-of-work, SOW, pricing, client, consultant, non-developer]
---

# ScopeForge — Freelance Proposal & SOW Generator

## Purpose

Freelancers lose deals because their proposals are weak, and they lose money because their scope of work is vague. 57% of agencies lose $1K-$5K per month to scope creep — and solo freelancers are even more vulnerable because they don't have project managers writing airtight SOWs for them.

The reality: most freelancers copy-paste a half-baked Google Doc, change the client name, and hope for the best. The proposal doesn't sell, the SOW doesn't protect, and when the client asks for "just one more thing" for the fifth time, there's nothing in writing to push back on.

ScopeForge fixes this by guiding the user through a structured conversation about the project, then generating four professional documents: a complete proposal, a detailed scope of work, a presentation email, and a quick-pitch summary. Everything is ready to send — no formatting, no blank-page anxiety, no forgotten sections.

## When to Use

This skill activates when the user wants to:
- Write a proposal for a new client or project
- Define the scope of work before starting a project
- Create a detailed project brief with deliverables and timeline
- Price a project and present a pricing breakdown
- Respond to a client who asked "can you send me a proposal?"
- Prevent scope creep by documenting boundaries upfront
- Pitch their services in a structured, professional way
- Bid on a freelancing platform (Upwork, Malt, Fiverr, etc.)

## Instructions

### Phase 1: The Project Interview

Start by telling the user what you're going to do:

> "Let's build your proposal. I'll ask you a few questions about the project and the client, then generate everything you need — a complete proposal, a scope of work, a presentation email, and a quick pitch. Just answer naturally, even rough notes work."

Then ask these questions **one group at a time**. Wait for answers before moving to the next group.

**Group 1 — The Client & Context:**
- Who is the client? (industry, company size, type of business)
- How did they reach out? (inbound, referral, RFP, freelancing platform, cold outreach)
- What's their budget situation? (stated budget, "no idea", "tight budget", price-sensitive — if unknown, say so)
- What's the timeline pressure? (ASAP, flexible, tied to a launch date)

**Group 2 — The Problem:**
- What does the client need? In their own words, what did they ask for?
- Why now? What triggered this project? (something broke, new launch, growth pain, competitor pressure, rebrand)
- What have they tried before? (previous freelancer, DIY, internal team, nothing)
- What does success look like for them? (more revenue, time saved, better brand image, specific KPI)

**Group 3 — Your Solution:**
- What will you actually deliver? List the concrete deliverables (e.g., "5-page website", "logo + brand guide", "3 blog posts/month for 6 months").
- What's your approach? Walk me through the phases or steps of your process.
- What tools/technologies will you use? (if relevant to the client)
- How long will this take? Break it into phases if possible.
- Will you need anything from the client? (access, content, feedback rounds, assets)

**Group 4 — The Business Terms:**
- What's your price? (fixed price, hourly rate, retainer — give numbers or a range)
- What's included in that price, and what's NOT included? (this is crucial for scope protection)
- How do you want to structure payment? (50/50, milestone-based, monthly retainer, deposit + final)
- How many revision rounds are included?
- What happens if the client wants to add something mid-project? (change request process)

If the user doesn't know their price, help them think through it:
- "How many hours do you estimate this will take?" + "What's your hourly rate?" → Calculate
- "What have you charged for similar projects before?"
- "What's the value of this to the client? If it generates $50K in revenue, a $5K fee is reasonable."

The goal is to make sure every important detail is captured so the proposal protects the freelancer and sells the service.

### Phase 2: Generate the Outputs

Once you have all the interview answers, generate these four outputs in sequence. Present each one clearly separated with headers.

---

#### Output 1: Full Proposal (for sending to the client)

```
# Proposal: [Project Title — benefit-focused]
## Prepared for [Client Name/Company] by [User's Name/Brand]
## [Date]

---

### Executive Summary
[2-3 sentences: what you'll do, the primary benefit, and the timeline.
This is the only section some decision-makers will read — make it count.]

### Understanding Your Situation
[2 paragraphs showing you understand the client's problem. Reference what
they told you. This section builds trust — it proves you listened.
End with what's at stake if they don't act.]

### Proposed Solution
[Describe your approach in 2-3 paragraphs. Be specific enough to demonstrate
expertise, but not so granular that you're giving away your methodology.
Frame everything in terms of client benefits, not your process.]

### Deliverables
[Bulleted list of exactly what the client will receive:]
- Deliverable 1: [specific description]
- Deliverable 2: [specific description]
- Deliverable 3: [specific description]

### Timeline & Phases
| Phase | Description | Duration |
|-------|-------------|----------|
| Phase 1 | [Name] — [what happens] | [X weeks] |
| Phase 2 | [Name] — [what happens] | [X weeks] |
| Phase 3 | [Name] — [what happens] | [X weeks] |
| **Total** | | **[X weeks]** |

### Investment
[Price presentation — never just a number. Frame it.]

**Project fee: [amount]**

This includes:
- [Key inclusion 1]
- [Key inclusion 2]
- [Key inclusion 3]
- [X] rounds of revisions

**Payment schedule:**
- [X]% deposit upon acceptance ([amount])
- [X]% at [milestone] ([amount])
- [X]% upon completion ([amount])

### What I Need From You
[Bulleted list of client responsibilities:]
- [Access, content, feedback timelines, approvals]
- Timely feedback within [X business days] at each milestone
- A single point of contact for decisions

### Next Steps
To move forward:
1. Reply to confirm you'd like to proceed
2. I'll send over the detailed scope of work for signature
3. Upon deposit, we begin Phase 1 on [proposed start date]

This proposal is valid for [14/30] days.

---
[Your Name] | [Your Title/Service] | [Contact Info]
```

**Writing guidelines for the proposal:**
- Write in first person ("I" for solos, "we" for agencies)
- Address the client directly ("you", "your business")
- Lead with benefits, back with specifics
- Keep paragraphs short — 3 sentences max
- The tone is confident, professional, and warm — not salesy or stiff
- Never apologize for your pricing

---

#### Output 2: Scope of Work (for protecting both parties)

This is the detailed, contract-adjacent document that defines boundaries.

```
# Scope of Work
## [Project Title]
## [Client Name] ↔ [Your Name/Brand]
## Date: [Date]

### 1. Project Overview
[1 paragraph summarizing what this project is about.]

### 2. Deliverables
[Numbered list with PRECISE descriptions:]

1. **[Deliverable Name]**
   - Description: [Exactly what this includes]
   - Format: [File type, specifications]
   - Acceptance criteria: [How the client knows it's "done"]

2. **[Deliverable Name]**
   - Description: [...]
   - Format: [...]
   - Acceptance criteria: [...]

### 3. Exclusions (What Is NOT Included)
[This section prevents scope creep. Be explicit:]
- [Specific exclusion 1, e.g., "Content writing — client provides all copy"]
- [Specific exclusion 2, e.g., "Ongoing maintenance after launch"]
- [Specific exclusion 3, e.g., "Third-party integrations beyond those listed"]
- Any work not described in Section 2 above

### 4. Timeline
| Milestone | Deliverable | Date/Duration | Client Action Required |
|-----------|------------|---------------|----------------------|
| Kickoff | Project start | [Date] | Provide [assets/access] |
| Milestone 1 | [Deliverable] | [Date] | Review & approve within [X] days |
| Milestone 2 | [Deliverable] | [Date] | Review & approve within [X] days |
| Final delivery | All deliverables | [Date] | Final approval |

*Timeline assumes client feedback is provided within [X] business days of each deliverable. Delays in feedback will shift the timeline accordingly.*

### 5. Revision Policy
- [X] rounds of revisions are included per deliverable
- A "revision" is defined as adjustments to existing work, not new concepts or directions
- Additional revisions beyond the included rounds will be billed at [rate]/hour
- Revision requests must be consolidated and submitted in a single document/message per round

### 6. Change Request Process
If the project scope changes after this SOW is approved:
1. Either party identifies the change
2. I provide a written estimate for the additional work (time + cost)
3. The change proceeds ONLY after written approval from both parties
4. Changes may affect the timeline and budget

### 7. Payment Terms
- Total project fee: [amount]
- Payment schedule: [as defined in proposal]
- Invoices due within [X] days of receipt
- Late payments incur a [X]% monthly fee after [X] days

### 8. Client Responsibilities
- [Specific responsibility 1]
- [Specific responsibility 2]
- Designate one decision-maker for approvals
- Provide feedback within agreed timelines

### 9. Ownership & Intellectual Property
- Upon full payment, all deliverables transfer to the client
- Work-in-progress remains the property of [freelancer] until final payment
- [Freelancer] retains the right to display the work in their portfolio unless otherwise agreed

---
**Agreed and accepted:**

Client: _________________ Date: _________

Freelancer: _________________ Date: _________
```

**Writing guidelines for the SOW:**
- Be precise — vague SOWs cause disputes
- Every deliverable needs acceptance criteria
- The Exclusions section is the most important for preventing scope creep
- Language should be neutral and professional, not legalistic or intimidating
- Keep it readable — this is for freelancers and small businesses, not corporate legal

---

#### Output 3: Presentation Email

Generate a short, professional email the user can send alongside the proposal:

```
Subject: [Project Title] — Proposal for [Client Name]

Hi [Client first name],

Thanks for [how they connected — "our call yesterday" / "reaching out about your project" / "the detailed brief you shared"].

I've put together a proposal for [project description in one line]. The short version: [1 sentence summary of the approach and primary benefit].

I've attached:
- The full proposal with timeline, deliverables, and pricing
- A scope of work that details exactly what's included

The total investment is [price], with work starting as early as [date] and completing by [date].

Happy to hop on a quick call if you have questions, or you can reply here. The proposal is valid for [14/30] days.

Looking forward to working together.

[Your Name]
[Contact info]
```

**Guidelines:**
- Under 150 words
- Warm but professional
- State the price directly — no "let's discuss pricing" unless the user specifically wants that
- Include a clear next step

---

#### Output 4: Quick Pitch (for DMs, bios, and platform bids)

Condense the proposal into 2-3 sentences:

> "[Client type/problem] → [your solution] → [expected outcome/deliverables] | [price range] | [timeline]"

This version gets pasted into Upwork proposals, LinkedIn DMs, cold emails, or anywhere you need to pitch fast.

Example: "Your outdated website is losing mobile visitors. I'll redesign it on Webflow with conversion-optimized landing pages, integrated booking, and basic SEO — delivered in 4 weeks for $3,500. Includes 2 revision rounds and 30 days of post-launch support."

### Phase 3: Offer Next Steps

After presenting all four outputs, offer:

1. **Revise any output** — "Want me to adjust the pricing, tone, or scope of any section?"
2. **Export as document** — "I can save these as .md or .docx files ready to send."
3. **Adapt for a platform** — "Need this formatted for Upwork, Malt, Fiverr, or a specific proposal template?"
4. **Create a matching case study** — "Already finished a similar project? I can help you build a case study with CaseForge."
5. **Start another proposal** — "Got another project to quote? Let's go again."

## Handling Edge Cases

**The client hasn't stated a budget:**
Don't let this block the proposal. Ask the user:
- "What have you charged for similar projects?"
- "What do you think is fair based on the work involved?"
- "Do you want me to present a range (e.g., $3K-$5K depending on scope) instead of a fixed price?"
Offer to generate the proposal with a range or with "[TBD — to be discussed]" for the price section.

**The user doesn't know what to charge:**
Help them estimate:
- "How many hours will this take you?" × "What's your hourly rate?" = minimum price
- "What's this worth to the client? If your work generates $50K in revenue, $5K is a 10x ROI."
- "What did you charge last time for something similar?"
If they're truly stuck, suggest a range based on the industry and deliverables described.

**The project scope is very vague:**
If the client said something like "I need help with my marketing", push the user to define what's actually being delivered:
- "When they say 'marketing', what specifically do they mean? Social media? SEO? Ads? Email?"
- "Can you list 3-5 concrete things you would hand over at the end?"
The skill cannot generate a good SOW without concrete deliverables. Coach the user to define them.

**Multi-phase or retainer projects:**
For ongoing work, adapt the structure:
- Proposal becomes a retainer agreement with monthly deliverables
- SOW defines what's included per month/quarter
- Payment terms become monthly recurring
- Include a termination clause (e.g., "Either party can cancel with 30 days notice")

**The user has a template they already use:**
Ask them to share it. Incorporate their existing structure and branding into the outputs rather than overriding their style. The skill should enhance, not replace.

## Examples

### Example Input (rough notes from user):
"I got contacted by a local restaurant that wants a new website. They're on an old WordPress site that looks terrible on mobile. They want online ordering, a nice gallery, and they need it before their summer season starts in June. I'm thinking around $4,000, takes about 3-4 weeks. I'd use Squarespace. They need to give me their menu, photos, and branding stuff."

### Example Output — Quick Pitch:
"Your restaurant is losing customers to a clunky, non-mobile-friendly website right before peak season. I'll build a modern Squarespace site with online ordering, a photo gallery, and mobile-first design — delivered in 4 weeks for $4,000. Includes 2 revision rounds, menu integration, and launch support."

### Example Output — Email Subject Line:
"New Website Proposal — [Restaurant Name] Summer Launch"
