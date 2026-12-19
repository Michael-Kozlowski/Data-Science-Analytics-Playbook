# 07 · Organization

> **Purpose:** Keep work visible, prioritized, and findable, so nothing gets dropped and past work is easy to reuse.
> **When to use:** Logging and tracking requests, planning the week, documenting decisions, and keeping this playbook current.
> **Related:** [01 Intake & Scoping](../01-intake-scoping/) (logging and prioritizing) · [05 Reporting and Publishing](../05-reporting-and-publishing/) (monthly cycle) · [06 Communication](../06-communication/) (status updates)
> **Last reviewed:** YYYY-MM-DD

---

## Principles

1. **If it isn't written down, it doesn't exist.** Every request, decision, and definition gets a home.
2. **One place per kind of thing.** One tracker for work, one log for definitions, one register for models. Never two competing lists.
3. **Plan the week, not just the day.** A short weekly plan prevents reacting to whatever is loudest.
4. **Document as you go.** Notes written during the work take minutes. Reconstructing them later takes hours.
5. **Keep the system light.** A simple system that's used every day beats an elaborate one that's abandoned.

---

## The system at a glance

```mermaid
flowchart LR
    A["Request arrives"] --> B["Request tracker"]
    B --> C["Weekly plan"]
    C --> D["Daily work"]
    D --> E["Docs & registers<br/>definitions, models, reports"]
    D --> F["_inbox.md<br/>lessons"]
    F --> G["Playbook<br/>Lessons + checklists"]
```

---

## Request tracker

Every request goes here, including quick fixes. This is the single list of everything in flight. Any tool works (Microsoft Planner, To Do, an Excel table, GitHub Issues) as long as it's the only list.

**Fields**

| Field | Notes |
|---|---|
| Request | Short name, in the requester's words |
| Requested by | Name and team |
| Date received | |
| Size | Quick fix / Small / Project (from [01](../01-intake-scoping/)) |
| Priority | Do now / Schedule / Quick win / Backlog (from [01](../01-intake-scoping/README.md#prioritizing-competing-requests)) |
| Status | See below |
| Due date | The date agreed in the scope confirmation |
| Next step | One concrete action |
| Link | Scope confirmation email, report, or related files |

**Statuses**

```mermaid
flowchart LR
    A["New"] --> B["Scoping"] --> C["Ready"] --> D["In progress"] --> E["QA"] --> F["Delivered"]
    D --> G["Waiting on…"]
    G --> D
```

- **Waiting on…** always names who or what it's waiting on, and when to follow up.
- **Delivered** items stay visible for a week, then get archived (not deleted).
- A request with no **next step** is stalled. Either add one or move it to the backlog.

**Recurring work:** Monthly reports are tracked through the [05 cycle calendar](../05-reporting-and-publishing/), not as new requests each month. Block their time first in the weekly plan.

---

## Weekly routine

### Monday plan (15 minutes)

- [ ] Review the request tracker. Update statuses, and close anything done.
- [ ] Check the calendar for the week, including monthly cycle dates from 05.
- [ ] Pick the **top 3 outcomes** for the week.
- [ ] Block focus time for building and QA, not just meetings.
- [ ] Follow up on anything marked **Waiting on…**
- [ ] Note any request that needs a priority call from your manager.

### Friday wrap (15 minutes)

- [ ] Update the tracker, and note what moved and what didn't.
- [ ] Send any **status updates** due ([06 template](../06-communication/README.md#status-updates)).
- [ ] Empty `_inbox.md` into the right Lessons lists or checklists (or leave it for next week if there's no time).
- [ ] Jot a one-line note in the work log (below).
- [ ] Note anything left open, so Monday starts quickly.

### Daily (5 minutes)

- Start the day by picking the **one thing** that matters most.
- When a new request lands mid-day, log it in the tracker before doing anything else. Don't start it on the spot unless it's truly urgent.

---

## Prioritizing day to day

The full approach is in [01 → Prioritizing competing requests](../01-intake-scoping/README.md#prioritizing-competing-requests). Day to day:

1. Monthly reporting deadlines come first during the cycle.
2. Then committed due dates, starting with the nearest.
3. Then quick wins that unblock someone.
4. Then backlog.

When two things genuinely compete, ask the requesters or a manager rather than choosing silently. [06 → Pushing back](../06-communication/README.md#pushing-back-and-saying-no) has the wording.

---

## Where things live

Each kind of information has one home. When in doubt, look here.

| What | Where |
|---|---|
| Active requests | Request tracker |
| Scope agreements | Email thread with the scope confirmation |
| Metric definitions | Metric definitions log (format in [01](../01-intake-scoping/)) |
| Models, Dataflows, refresh schedules | Model register in [02](../02-data-modeling/) |
| Source system quirks and contacts | Source notes in [02](../02-data-modeling/) |
| Model changes | Change log in [02](../02-data-modeling/) |
| Reports and their audiences | Report catalog in [03](../03-report-design/) |
| What was checked and when | QA log in [04](../04-validation-qa/) |
| Monthly steps per report | Runbooks in [05](../05-reporting-and-publishing/) |
| SQL queries worth keeping | A `queries/` folder, named by what they answer |
| Lessons learned | `_inbox.md` first, then each section's Lessons list |

---

## Documentation habits

- **Write the "why," not just the "what."** A comment like `// Excludes internal accounts per Finance, 2026-03` saves an hour of digging later.
- **Save useful queries.** If a SQL or DAX query took more than ten minutes to write, save it with a short header saying what it answers and when it was written.
- **Capture decisions where they're made.** Reply on the original email thread to confirm decisions, so there's one record.
- **Update registers when things change,** not in a cleanup sprint later.
- **Write a handoff note** for anything someone else might need to run while you're out (runbooks in 05 cover monthly reports).

---

## Naming and files

Consistent names make things findable. The data modeling conventions are in [02 → Naming conventions](../02-data-modeling/README.md#naming-conventions). For everything else:

| Item | Convention | Example |
|---|---|---|
| Working files | `YYYY-MM-DD_topic_version` | `2026-12-15_sales-recon_v2.xlsx` |
| Saved queries | `subject_what-it-answers.sql` | `sales_monthly-totals-by-region.sql` |
| Reports | Business-friendly subject name | `Monthly Sales Summary` |
| Folders | By subject or report, not by person or date | `Sales/`, `Operations/` |

> Date-first names (`YYYY-MM-DD`) sort correctly. Avoid `final`, `final2`, and `new` in file names.

---

## Work log

A running list of what was delivered, kept in the tracker or a simple `work-log.md`. It takes one line per week, and it pays off at review time and when updating the [Role Expertise Map](../role-expertise-map.md).

```markdown
| Week of | Delivered / accomplished | Impact or feedback |
|---|---|---|
| 2026-12-14 | Monthly Sales on time; new Ops exceptions page | Ops team now uses it daily |
```

---

## Maintaining this playbook

The playbook follows the same habits as the rest of the work:

1. **Capture** lessons in [`_inbox.md`](../_inbox.md) the moment they happen.
2. **File** them during the Friday wrap.
3. **Fix the checklist,** not just the incident.
4. **Update "Last reviewed"** at the top of a page whenever it changes meaningfully.
5. **Review the [Role Expertise Map](../role-expertise-map.md) quarterly,** using the work log as evidence.

---

## Lessons
<!-- One line per lesson, newest first. Format: YYYY-MM-DD — what happened → what to do differently -->
