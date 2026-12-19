# 08 · Change Impact & Communication

> **Purpose:** Understand who a change affects and how, spot problems before they surface, and keep everyone affected informed, so the change is never a surprise.
> **When to use:** Any process, data, metric, report, or system change that affects people beyond those who designed it. Start as soon as the change is being defined, not when it's ready to launch.
> **Related:** [06 Communication](../06-communication/) (message templates, audience tailoring) · [04 Validation & QA](../04-validation-qa/) (data effects) · [05 Reporting and Publishing](../05-reporting-and-publishing/) · [07 Organization](../07-organization/)
> **Last reviewed:** YYYY-MM-DD

---

## Principles

1. **Surprise lives where impact is high and awareness is low.** Find those spots first.
2. **The people who designed the change are the least likely to see its blind spots.** Ask people outside the working group.
3. **Explain the why, not just the what.** People accept change more easily when they understand the reason.
4. **Tailor by group.** Each group needs to know what changes *for them*, not a general announcement.
5. **Communicate in stages.** One email is not a change plan: heads-up, details, go-live, and follow-up.
6. **Data changes are changes too.** A process change can break trend lines and change what metrics mean, even when no report was touched.
7. **Keep listening after launch.** Questions and issues after go-live show what the plan missed.

---

## The process

```mermaid
flowchart LR
    A["1. Define<br/>the change"] --> B["2. Map who's<br/>impacted"]
    B --> C["3. Find challenges<br/>early"]
    C --> D["4. Plan<br/>communication"]
    D --> E["5. Launch &<br/>follow up"]
    E -. "new questions<br/>and issues" .-> C
```

| Step | Output | When |
|---|---|---|
| 1. Define the change | Change summary | As soon as the change is being designed |
| 2. Map who's impacted | Impact map, sorted by surprise risk | Before any broad announcement |
| 3. Find challenges early | Challenges list, draft FAQ | Before finalizing the design, while there's still time to adjust |
| 4. Plan communication | Communication plan | At least 2–4 weeks before go-live for high-impact groups |
| 5. Launch & follow up | Issues log, updated FAQ, check-ins | Go-live through 2–4 weeks after |

A ready-to-use Excel worksheet with all of these templates lives outside this repo, so company details can stay in company systems. The blank templates below are the same structure.

---

## Step 1 · Define the change

Write this before talking to anyone outside the working group. Every message later draws from it.

```markdown
## Change summary: [name]

**What's changing:** [plain language, 2–3 sentences]
**What's NOT changing:** [what people might assume is changing but isn't]
**Why:** [the problem it solves or the benefit, in business terms]
**Effective date:** 
**Owner / decision-maker:** 
**Working group:** [who helped define it]
**Where to get help:** [person, channel, or page]
**Status:** Being defined / Approved / Communicating / Live / Complete
```

> If the "why" can't be written in two sentences, people won't be able to repeat it either. Sharpen it before communicating.

---

## Step 2 · Map who's impacted

List every group affected, including indirect ones. Common groups to check:

- People who **do** the process day to day
- People who **approve, receive, or depend on** its output
- People who **use reports or metrics** fed by the process
- **Leaders** who will be asked about it
- **Support or help desk** teams who will get the questions
- **Systems and data** that touch it (and their owners)

**Impact map template**

```markdown
| Group | Contact | What changes for them | Type | Impact | Awareness | Surprise risk | What they need to do |
|---|---|---|---|---|---|---|---|
| | | | Process / Reports & data / Tools / Role | High / Med / Low | Involved / Heard / Unaware | | |
```

**Scoring surprise risk**

| | **Involved** | **Heard about it** | **Unaware** |
|---|---|---|---|
| **High impact** | Medium | **High** | **High** |
| **Medium impact** | Low | Medium | **High** |
| **Low impact** | Low | Low | Medium |

Start communication with the **High** surprise-risk groups. They're the most likely to be caught off guard, and the most likely to push back.

---

## Step 3 · Find challenges early

**Pre-mortem (15 minutes, ideally with someone outside the working group)**

> "It's a month after go-live, and this went badly. What happened?"

List every answer, then work through each high-impact group:

- What will **break** for them, or stop working the way they expect?
- What will they **lose**, or find harder?
- What will they need to **learn or do differently**?
- What will they **ask first**?
- Who might **resist**, and why might they have a fair point?

**Data and reporting checklist**

Because analytics sits downstream of most processes, check these specifically:

- [ ] Do any **metric definitions** change, even slightly?
- [ ] Will **trend lines break**? Are before-and-after numbers still comparable?
- [ ] Do any **reports, Dataflows, or models** need updating? (See the [02 model register](../02-data-modeling/) and [03 report catalog](../03-report-design/).)
- [ ] Will **historical numbers** be restated?
- [ ] Do **targets or baselines** need resetting?
- [ ] Will the **monthly cycle** be affected, such as new data timing or new sources? (See [05](../05-reporting-and-publishing/).)
- [ ] Do the **QA reconciliation baselines** still apply? (See [04](../04-validation-qa/).)

**Challenges template**

```markdown
| Challenge | Group(s) affected | Likelihood | Severity | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|
```

---

## Step 4 · Plan communication

**The four stages**

| Stage | Goal | Typical timing | Content |
|---|---|---|---|
| **Heads-up** | No one hears about it secondhand | 2–4+ weeks before | What's coming, why, and when |
| **Details** | Each group knows what changes for them | 1–2 weeks before | What changes for this group, what to do, where to get help |
| **Go-live** | People act at the right moment | Day of | Reminder, quick reference, support contact |
| **Follow-up** | Problems surface early | 1–2 weeks after | Check-in, FAQ updates, fixes |

**Match the approach to the surprise risk**

| Surprise risk | Approach |
|---|---|
| **High** | Talk live first (meeting or 1:1), then follow up in writing. Consider involving them in the remaining design. |
| **Medium** | Targeted email or team-meeting slot, with a chance to ask questions |
| **Low** | Broad announcement, FAQ, or a note in a regular update |

**Choosing the sender:** Messages are often more credible from a leader the group trusts, or a peer who helped design the change, than from the analytics team alone. Decide who sends each message, not just what it says.

**Communication plan template**

```markdown
| Group | Stage | Message (key points) | Channel | Sender | Date | Status |
|---|---|---|---|---|---|---|
```

**Heads-up template**

```markdown
Subject: Upcoming change to [process] — effective [date]

Hi [Name/team] — I wanted to give you an early heads-up about a change to [process].

**What's changing:** [1–2 sentences]
**Why:** [1 sentence]
**When:** [date]
**What it means for you:** [specific to this group]

More details are coming by [date]. In the meantime, questions are welcome: [contact/channel].
```

**Details template**

```markdown
Subject: [Process] change — what it means for [team]

Hi [Name/team] — here are the details on the [process] change going live [date].

**What changes for you:**
- 
**What you'll need to do:**
- [action] by [date]
**What's not changing:** 
**Reports and data:** [any metric, report, or comparability changes]
**Where to get help:** [contact, FAQ link]
```

For audience tailoring and plain-language wording, see [06 Communication](../06-communication/).

---

## Step 5 · Launch & follow up

- Publish a **FAQ** seeded with the questions predicted in Step 3, and keep adding real questions as they come in.
- Keep an **issues log**, and close the loop with the person who raised each issue.
- **Check in** with high-impact groups 1–2 weeks after go-live: "How is it going? What's harder than expected?"
- Add **change annotations** to affected reports, for example: "Process changed [date]. Figures before and after aren't directly comparable." The note then travels with the numbers.
- Hold a short **retro** once things settle, and add lessons below.

**FAQ template**

```markdown
| Question | Answer | Asked by (group) | Date added |
|---|---|---|---|
```

**Issues log template**

```markdown
| Date | Raised by | Issue | Impact | Owner | Resolution | Closed |
|---|---|---|---|---|---|---|
```

---

## Readiness checklist (before go-live)

- [ ] Change summary written, with a clear "why"
- [ ] Every impacted group identified, including indirect ones
- [ ] No **High** surprise-risk group left uncontacted
- [ ] Pre-mortem done, and top challenges have mitigations and owners
- [ ] Data and reporting checklist completed
- [ ] Heads-up and details messages sent to every group
- [ ] FAQ published, and support contact named
- [ ] Report annotations ready for affected reports
- [ ] Follow-up check-ins scheduled

---

## Lessons
<!-- One line per lesson, newest first. Format: YYYY-MM-DD — what happened → what to do differently -->
