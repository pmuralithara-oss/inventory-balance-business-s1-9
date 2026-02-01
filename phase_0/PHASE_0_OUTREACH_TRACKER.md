# Phase 0: Outreach Tracker

**Purpose:** Track all outreach activity, responses, and pipeline progress toward closing the first pilot.

---

## Tracking Spreadsheet Template

### Google Sheets Structure

**Sheet 1: Prospect Pipeline**

| Column | Description | Format |
|--------|-------------|--------|
| A | Prospect # | 1–50 |
| B | Company Name | Text |
| C | Contact Name | Text |
| D | Title | Text |
| E | Segment | Dropdown: Boutique / Ecom / Distributor / Manufacturer |
| F | Email | Text |
| G | LinkedIn URL | Link |
| H | Revenue Est. | $XXX,XXX |
| I | Pain Indicator | Text |
| J | Tier | 1 / 2 / 3 / 4 |
| K | Email Version | A / B / C |
| L | Send Date | MM/DD/YYYY |
| M | Opened? | Y / N (auto-track with Mailtrack) |
| N | Response Date | MM/DD/YYYY |
| O | Response Type | Dropdown: Positive / Neutral / Objection / No |
| P | Meeting Booked? | Y / N |
| Q | Meeting Date | MM/DD/YYYY |
| R | Discovery Call Outcome | Dropdown: Pilot Closed / Follow-Up / Dead |
| S | Pilot Fee | $X,XXX |
| T | Status | Dropdown: Not Sent / Sent / Responded / Meeting / Pilot / Dead |
| U | Notes | Text (objections, follow-up needed, etc.) |

---

**Sheet 2: Weekly Metrics**

| Week | Emails Sent | Open Rate | Response Rate | Meetings Booked | Pilots Closed |
|------|-------------|-----------|---------------|-----------------|---------------|
| Week 1 | 20 | 45% | 10% (2) | 1 | 0 |
| Week 2 | 20 | 50% | 15% (3) | 2 | 1 |
| Week 3 | 10 | 40% | 10% (1) | 0 | 0 |
| **Total** | **50** | **46%** | **12%** | **3** | **1** |

---

**Sheet 3: Email Version Performance**

| Version | Subject Line | Sent | Opened | Open Rate | Responses | Response Rate | Meetings | Close Rate |
|---------|--------------|------|--------|-----------|-----------|---------------|----------|------------|
| A (Direct) | "Free up $X in working capital?" | 20 | 10 | 50% | 3 | 15% | 2 | 67% |
| B (Question) | "How do you decide what to reorder?" | 20 | 8 | 40% | 2 | 10% | 1 | 50% |
| C (Case Study) | "How [Business] freed $28K" | 10 | 5 | 50% | 1 | 10% | 0 | 0% |

**Winner:** Version A (highest response rate + meeting conversion)

---

## Daily Workflow

### Morning (15 minutes)
1. Check for new responses
2. Update spreadsheet (Response Date, Response Type)
3. Reply to positive responses (book meeting)
4. Handle objections (see COLD_EMAIL.md response templates)

### Midday (30 minutes)
5. Send day's batch of emails (5–10 per day)
6. Personalize each email (2–5 minutes each)
7. Track send date in spreadsheet

### End of Day (10 minutes)
8. Review open rates (Mailtrack)
9. Update spreadsheet (Opened? column)
10. Plan tomorrow's outreach (next 5–10 prospects)

---

## Response Handling Guide

### Response Type: POSITIVE ("Tell me more" / "Interested")

**Immediate Action:**
1. Reply within 2 hours (shows responsiveness)
2. Send Calendly link + 3 pre-qualification questions
3. Update spreadsheet: Status = "Responded", Response Type = "Positive"

**Email Template:**
```
Great! Let's hop on a quick call so I can understand your situation.

Here's my calendar: [Calendly link]

In the meantime, curious:
1. Roughly how much inventory are you carrying?
2. How many SKUs?
3. What's your biggest inventory headache right now?

Looking forward to chatting!
```

**Next Step:** Wait for meeting booking. If no booking in 48 hours, send gentle nudge.

---

### Response Type: NEUTRAL ("Not sure we need this" / "Maybe later")

**Immediate Action:**
1. Reply with soft re-qualification question
2. Update spreadsheet: Status = "Responded", Response Type = "Neutral"

**Email Template:**
```
Totally fair. Quick question: If I could show you a way to free up $X in working capital in the next 60 days, would that be worth a 15-minute call?

No pressure either way — just thought I'd ask.
```

**Next Step:**
- If they reply "yes" → Send Calendly link
- If they reply "no" → Mark as "Dead" (politely thank them)
- If no reply → Follow up in 7 days with value-add email (inventory checklist)

---

### Response Type: OBJECTION (Price, timing, already have solution)

**Immediate Action:**
1. Identify objection type (see categories below)
2. Reply with objection-handling template
3. Update spreadsheet: Status = "Responded", Response Type = "Objection", Notes = [specific objection]

**Objection Categories:**

**"Too expensive"** → ROI reframe (see COLD_EMAIL.md)  
**"Already have software"** → Clarify we're strategy, not software  
**"Too busy right now"** → Emphasize low time commitment (3–5 hours total)  
**"Need to talk to partner/CFO"** → Offer to join that conversation  

**Next Step:** Wait for reply. If no reply in 5 days, send breakup email.

---

### Response Type: NO (Hard pass / unsubscribe / angry)

**Immediate Action:**
1. Honor the "no" (don't argue)
2. Update spreadsheet: Status = "Dead"
3. If angry/rude, add to "Do Not Contact" list

**Email Template:**
```
No problem at all — thanks for letting me know.

If things change down the road, feel free to reach out.

Good luck with the business!
```

**No further follow-up.**

---

## Follow-Up Schedule (Non-Responders)

### Email 1 → No Response

**Day 4:** Soft bump (see COLD_EMAIL.md Email 2)  
Update spreadsheet: Add follow-up note

---

### Email 1 + 2 → No Response

**Day 8:** Value-add email with inventory checklist (see COLD_EMAIL.md Email 3)  
Update spreadsheet: Add follow-up note

---

### Email 1 + 2 + 3 → No Response

**Day 14:** Breakup email (see COLD_EMAIL.md Email 4)  
Update spreadsheet: Status = "Dead" (unless they respond to breakup email)

---

## Meeting Booking Workflow

### When Prospect Books via Calendly

**Immediate (Auto):**
- Calendly sends confirmation email
- Meeting added to Google Calendar

**Within 1 Hour (Manual):**
1. Update spreadsheet: Meeting Booked? = Y, Meeting Date = [date]
2. Send confirmation email with prep instructions

**Email Template:**
```
Hi [Name],

Just saw you booked time on [date/time]. Looking forward to it!

To make the most of our 15 minutes, it'd be helpful if you could have these handy:
- Rough inventory value (ballpark is fine)
- Number of SKUs
- Your biggest inventory pain point right now

No need to send in advance — just bring them to the call.

See you [day]!

[Your Name]
```

**24 Hours Before Meeting:**
- Send calendar reminder (manual or auto via Calendly)
- Confirm they're still good for the time

---

## Discovery Call Outcome Tracking

### After Each Call, Update Spreadsheet:

**Outcome Options:**
1. **Pilot Closed** (signed agreement, deposit received)
2. **Follow-Up Needed** (interested but needs partner approval, budget timing, etc.)
3. **Dead** (not a fit, too expensive, not ready)

**For "Pilot Closed":**
- Update: Status = "Pilot", Pilot Fee = $X,XXX
- Move to Phase 1 (data intake, delivery)

**For "Follow-Up Needed":**
- Update: Status = "Follow-Up", Notes = [what's needed]
- Set reminder to follow up in [X days]

**For "Dead":**
- Update: Status = "Dead", Notes = [why]
- Archive, move on

---

## Pipeline Health Metrics

### Daily Check-In

**Questions to answer:**
- How many emails sent today? (Target: 5–10/day)
- Any new responses? (Target: 1–2/day once volume is up)
- Any meetings booked? (Target: 1–2/week)

---

### Weekly Review (Every Friday)

**Questions to answer:**
1. **Volume:** Did we send 20–30 emails this week?
2. **Open Rate:** Are we hitting 40–60%? (If not, test new subject lines)
3. **Response Rate:** Are we hitting 8–15%? (If not, refine email copy or personalization)
4. **Meeting Conversion:** Are 30–50% of responses booking meetings? (If not, improve CTA or pre-qualification)
5. **Close Rate:** Did we close a pilot this week? (If not, why? Objections? Price? Fit?)

**Action Items:**
- Double down on what's working (email version, subject line, segment)
- Kill what's not working (low open/response rates)
- Refine objection handling based on common themes

---

## Red Flags (When to Pivot)

### Scenario 1: Low Open Rates (<30%)

**Likely Causes:**
- Subject lines too salesy
- Emails landing in spam (check sender reputation)
- Sending at wrong time of day

**Fix:**
- Test new subject lines (more curiosity-based)
- Use personalization in subject line ("[First Name]")
- Check spam score (use Mail Tester)

---

### Scenario 2: High Opens, Low Responses (<5%)

**Likely Causes:**
- Email body not compelling
- Value prop unclear
- CTA too vague

**Fix:**
- Shorten email (5 sentences max)
- Lead with specific pain point
- Make CTA crystal clear ("Reply 'yes' if interested")

---

### Scenario 3: High Responses, Low Meetings (<20%)

**Likely Causes:**
- Attracting wrong prospects (not qualified)
- Pre-qualification questions scaring them off
- Calendly friction (too many steps)

**Fix:**
- Tighten ICP (only reach out to highly qualified)
- Simplify pre-qualification (1 question instead of 3)
- Remove Calendly, offer 2 specific time slots

---

### Scenario 4: Meetings Booked, No Pilots Closed

**Likely Causes:**
- Pricing too high for segment
- ROI case not clear
- Not handling objections well on call

**Fix:**
- Offer pilot discount ($1,500 instead of $2,500)
- Improve discovery call script (see SALES_SCRIPT.md)
- Record calls, review objections

---

## Success Criteria (Phase 0)

### Minimum Viable Pilot

**Goal:** Close 1 paid pilot at $1,500–$2,500

**Timeline:** 4–6 weeks from first email

**Path to Goal:**
- 50 emails sent
- 5 responses (10% rate)
- 2 discovery calls (40% conversion)
- 1 pilot closed (50% conversion)

**If not met by Week 6:**
- Extend to 75–100 prospects
- Refine ICP (focus on highest-pain segment)
- Lower pilot price to $1,000 (prove value first)

---

## Tools & Setup

### Recommended Stack

**Email Tracking:**
- Mailtrack (Gmail extension, free)

**Scheduling:**
- Calendly (free tier)

**CRM/Tracking:**
- Google Sheets (free)
- OR HubSpot free CRM (if you want automation)

**Email Finding:**
- Hunter.io (25 free/month)
- Apollo.io (50 free/month)

**Total Monthly Cost:** $0 (bootstrap mode)

---

## Weekly Reporting Template

**Copy this into spreadsheet or Slack/email update:**

```
## Week [X] Outreach Update

**Activity:**
- Emails sent: [X]
- New responses: [X]
- Meetings booked: [X]
- Pilots closed: [X]

**Metrics:**
- Open rate: [X%]
- Response rate: [X%]
- Meeting conversion: [X%]

**Top performers:**
- Email version: [A/B/C]
- Best subject line: [text]
- Best segment: [Boutique/Ecom/etc.]

**Challenges:**
- [List any blockers: low response rate, pricing objections, etc.]

**Next week plan:**
- [E.g., "Send 20 emails, Version A, focus on ecom sellers"]
```

---

**Next Step:** Set up tracking spreadsheet, send first batch of 5–10 emails, track results daily.
