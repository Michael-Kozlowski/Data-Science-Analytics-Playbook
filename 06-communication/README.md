# 06 · Communication

> **Purpose:** Keep stakeholders informed, aligned, and confident in the numbers, so there are no surprises and no confusion about what was asked, what's coming, or what a number means.
> **When to use:** Any time a message goes to a stakeholder: confirming scope, sharing status, delivering a report, explaining a number, pushing back, or flagging a problem.
> **Related:** [01 Intake & Scoping](../01-intake-scoping/) · [04 Validation & QA](../04-validation-qa/) · [05 Reporting and Publishing](../05-reporting-and-publishing/) · [07 Organization](../07-organization/)
> **Last reviewed:** YYYY-MM-DD

---

## Principles

1. **No surprises.** Bad news shared early is a heads-up. Bad news shared late is a problem.
2. **Lead with the answer.** Put the conclusion or the ask in the first line, and the detail after it.
3. **Speak the business's language.** Talk about sales, customers, and decisions, not joins, refreshes, and DAX.
4. **Put agreements in writing.** If it was agreed in a meeting or a hallway, follow up with a short written note.
5. **Be calm and evidence-based when numbers are questioned.** Curiosity first, defensiveness never.
6. **Match the channel to the message.** Quick updates go in chat, decisions and records go in email, and hard conversations happen live.

---

## Where communication happens in the workflow

```mermaid
flowchart LR
    A["01 Intake<br/>scope confirmation"] --> B["Build<br/>status updates"]
    B --> C["04 QA<br/>error notice, if needed"]
    C --> D["05 Delivery<br/>delivery note + takeaways"]
    D --> E["After delivery<br/>handoff + questions"]
    B -. "scope change" .-> A
    B -. "data late" .-> F["05 Escalation<br/>delay notice"]
```

---

## Message template index

Templates live in the section where they're used. This index points to every one.

| Moment | Template | Where it lives |
|---|---|---|
| Confirming what will be built | Scope confirmation | [01 → Step 5](../01-intake-scoping/README.md#step-5--send-the-scope-confirmation) |
| Request grows mid-build | Scope change trade-off | [01 → Handling scope changes](../01-intake-scoping/README.md#handling-scope-changes) |
| Checking on a late data source | Follow-up to data owner | [05 → Late data](../05-reporting-and-publishing/README.md#late-data-escalation) |
| Delivery date at risk | Delay notice | [05 → Late data](../05-reporting-and-publishing/README.md#late-data-escalation) |
| Monthly report is ready | Delivery note | [05 → Delivery](../05-reporting-and-publishing/README.md#delivery) |
| An error was published | Error notification | [04 → When an error gets through](../04-validation-qa/README.md#when-an-error-gets-through) |
| Progress on a longer project | Status update | This page, below |
| New report goes live | Launch / handoff note | This page, below |
| "These numbers look wrong" | Data question response | This page, below |
| Saying no or "not now" | Pushback / decline | This page, below |
| Asking for something you need | Request to a data or business owner | This page, below |

---

## Tailoring to the audience

Use the same audience types as [03 Report Design](../03-report-design/).

| | **Executive** | **Manager-Operator** | **Analyst** |
|---|---|---|---|
| **What they want** | The answer and what it means | What needs action and by when | How it works and why |
| **Lead with** | The headline number or decision | Exceptions and next steps | Method and definitions |
| **Length** | 3–5 lines | Short message plus a link | As long as needed |
| **Detail** | Only what changes a decision | Enough to act on | Full detail, assumptions, caveats |
| **Avoid** | Technical terms, long caveats | Vague "it depends" answers | Hand-waving over method |

**Translating technical to business language**

| Instead of… | Say… |
|---|---|
| "The Dataflow refresh failed" | "Today's numbers aren't updated yet. Expect them by [time]." |
| "There's a many-to-many relationship inflating totals" | "Some sales were counted twice. Corrected figures are coming." |
| "The source schema changed" | "A change in [system] broke the report. I'm fixing it now." |
| "Filter context in the measure" | "The number changes depending on which filters are selected." |
| "It reconciles within 0.3%" | "It matches Finance's figure, with a small timing difference." |

---

## Status updates

Use for anything sized **Project** in [intake](../01-intake-scoping/), or anything taking more than a few days. Send on a set rhythm (for example, every Friday) so stakeholders don't have to ask.

```markdown
**[Project name] — status as of [date]**

**Overall:** 🟢 On track / 🟡 At risk / 🔴 Off track
**Target date:** [date] (unchanged / moved from [date])

**Done since last update:**
- 

**Next:**
- 

**Needs from you:** [decision, data, feedback, or "nothing right now"]
**Risks:** [anything that could move the date]
```

> **Status color rule:** Go yellow the moment a date is in doubt, not when it's already missed. Yellow is an early warning, and stakeholders appreciate it.

---

## Launch / handoff note

Send when a new or significantly changed report goes live. It sets expectations and reduces "how do I…?" questions.

```markdown
Hi [Name/team] — [report name] is live: [link]

**What it answers:** [the question or decision from intake]
**How to use it:** [1–2 tips: key filters, drill-through, where to start]
**Data:** refreshes [daily at X / monthly by BDX]; reconciles to [baseline]
**Definitions:** see the About page in the report
**Questions or issues:** reply here, or contact [name]

I'll check in after [1–2 weeks] to see if anything needs adjusting.
```

Follow up at the time you promised. It's the cheapest way to find out if the report is actually being used.

---

## When someone says "these numbers look wrong"

This is one of the most important moments for building trust. Handle it calmly, and treat it as a shared investigation rather than an accusation.

**Steps**
1. **Thank them and acknowledge it.** "Thanks for flagging that. Let me look into it."
2. **Get specifics.** Which number, which filters, and what did they expect it to be (and where does that come from)?
3. **Give a time frame.** "I'll get back to you by [time]."
4. **Investigate.** Use the [04 common issues table](../04-validation-qa/README.md#common-issues--where-they-start) to trace it back to where it started.
5. **Reply with evidence**, using one of the outcomes below.

**Common outcomes**

| Finding | How to respond |
|---|---|
| **The report is wrong** | Own it, give the corrected number, and use the [04 error notification](../04-validation-qa/README.md#when-an-error-gets-through). |
| **Different definition** | Explain both definitions in plain terms, then agree on which one this report should use. |
| **Different timing or source** | Show where each number comes from and why they differ. |
| **Filters or context** | Walk through what's selected and show how to get the number they expected. |
| **The report is right** | Share the reconciliation calmly, and offer to walk through it together. |

**Response template**

```markdown
Hi [Name] — I looked into the [metric] question.

**Short answer:** [the number is correct / there's an issue, details below / we're using different definitions]

**What I found:** [1–3 plain-language sentences]
**Supporting detail:** [reconciliation, definition, or screenshot]
**Next step:** [nothing needed / fix coming by X / let's agree on a definition]
```

> Even when the report is right, the question is useful. It often points to a confusing label, a missing definition, or a filter that's easy to miss, so it's worth fixing that too.

---

## Pushing back and saying no

Saying yes to everything leads to missed dates and rushed QA. Pushback is easier when it comes with options.

**Approach**
1. **Acknowledge the need.** Show it was heard.
2. **Name the constraint.** Time, priorities, data availability, or risk to quality.
3. **Offer options.** Rather than a flat no, give a "yes, if…" or a "not now, but…"
4. **Let them choose,** or escalate to your manager if priorities conflict.

**Useful phrases**
- "I can do that by [date], or a smaller version by [earlier date]. Which works better?"
- "To fit this in, something else will move. Would you rather I delay [X] or [Y]?"
- "I can get you a rough number today, with the caveat that it hasn't been through full QA."
- "This overlaps with [existing report]. Could that work with a filter added, or is something different needed?"

**Decline / "not now" template**

```markdown
Hi [Name] — thanks for the request. I understand [the need].

Right now I'm committed to [current priorities] through [date], so I can't take this on
until [date] without moving something else.

**Options:**
1. Start on [date] and deliver by [date]
2. A smaller version: [what] by [date]
3. If this is more urgent than [X], let's check with [manager] on priorities

Which would you prefer?
```

---

## Asking for what you need

Analysts depend on others for data, definitions, and decisions. Clear asks get faster answers.

```markdown
Hi [Name] — I'm working on [project/report] for [stakeholder].

**What I need:** [specific data, definition, access, or decision]
**Why:** [one line on what it unblocks]
**By when:** [date], so we can deliver by [date]

[Optional: what I'll assume if I don't hear back: "If I don't hear back,
I'll use [assumption] and note it in the report."]
```

> Stating a default assumption keeps work moving and gives people an easy reason to reply.

---

## Presenting and walking through reports

For a report review, monthly readout, or demo:

**Before**
- [ ] Know the 2–3 things the audience should take away
- [ ] Check that the report is refreshed and QA'd
- [ ] Open the report in the **Service** and set the filters you'll start with
- [ ] Prepare an answer for the question you'd least like to be asked

**During**
- Start with the **takeaway**, then show the evidence. ("Sales are up 8%, mainly because of the West region. Here's where you can see that.")
- Walk through the page **in reading order**: top-left first, then down and right.
- Pause after key points. Ask, "Does this match what you're seeing?"
- When you don't know something, say "Let me confirm and get back to you," and then do it.

**After**
- Send a short recap within a day: decisions, open questions, and follow-ups with owners and dates.
- Log changes or requests as new items through [intake](../01-intake-scoping/).

---

## Choosing a channel

| Situation | Channel |
|---|---|
| Quick question, quick update | Chat (Teams) |
| Scope agreement, decisions, anything to keep as a record | Email, or a reply to the original thread |
| Bad news, conflict, or a sensitive data discussion | Talk live first, then follow up in writing |
| Recurring delivery | Email, report subscription, or app notification |
| Anything complex with back-and-forth | A short meeting, followed by a written recap |

---

## Lessons
<!-- One line per lesson, newest first. Format: YYYY-MM-DD — what happened → what to do differently -->
