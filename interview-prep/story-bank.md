# Story Bank — Master STAR+R Stories

Your reusable interview stories. Evaluations (Block F), `interview-prep` and `interview/debrief` add to this file; `npm run star`, `negotiation-roi.mjs` and `story-provenance-check.mjs` read it. Aim for 5-10 deep stories you can bend to almost any behavioral question, not 100 shallow ones.

## Entry format

Every story is a `### ` block in exactly this shape. The readers match it literally, so:

- One field per line, each starting with its bold label.
- `**A (Action):**` is required. A block without it is invisible to `npm run star`.
- The `### ` heading and the field labels stay in **English**, whatever language the story itself is written in.
- Never paste Block F table rows here. Turn each row into a block.
- Do not add a `**Provenance:**` line when writing from an evaluation: an evaluation does not get to vouch for its own figures. Without a marker, `story-provenance-check.mjs` sorts each figure by `cv.md`: `existing` when the same number appears there in context, `supportedByResume` when `cv.md` supports the fact but not the number, otherwise `derived-unverified`.
- When the user answers for a story's figures, add `**Provenance:**` followed by exactly one of `source: cv.md`, `user-stated YYYY-MM-DD` or `user-cannot-confirm`, alone on its line. Any text after the value makes the readers ignore the marker.
- Other single-line `**Label:** value` lines are allowed and ignored by the readers. Keep tables and `#`/`##` headings out of a story, since the readers stop at them, and keep code fences out too, since their content is skipped.

```markdown
### [Theme] Story Title
**Source:** Report #NNN — Company — Role
**S (Situation):** The context, in one line.
**T (Task):** What you were responsible for.
**A (Action):** What you did, specifically.
**R (Result):** What changed, with figures only if they are in cv.md.
**Reflection:** What you learned or would do differently.
**Best for questions about:** leadership, ambiguity, stakeholder conflict
```

## Stories

### [Ownership] Building a new campaign's pipeline from zero
**Source:** Report #001 — Toggl — Onboarding Specialist (Americas)
**S (Situation):** memoryBlue launched the 4MINDS AI campaign, an outbound program for a startup selling enterprise AI.
**T (Task):** Create qualified pipeline across enterprise accounts, including multibillion-dollar organizations, starting from nothing.
**A (Action):** Ran targeted outbound prospecting through cold calls, personalized emails and LinkedIn messaging, backed by account and stakeholder research into operational challenges, AI use cases and executive priorities.
**R (Result):** Built a qualified pipeline from $0 to $800K+ within 3 months; sourced one of the startup's first closed deals.
**Reflection:** (Grayson to add: what to repeat and what to change on the next new campaign.)
**Best for questions about:** ownership, starting from zero, results, new clients, persistence

### [Handoffs] Passing qualified meetings to sellers without losing context
**Source:** Report #001 — Toggl — Onboarding Specialist (Americas)
**S (Situation):** SDR seat at memoryBlue on an enterprise AI campaign.
**T (Task):** Turn prospect conversations into meetings the sales team could pick up cleanly.
**A (Action):** Coordinated qualified meetings, kept the CRM accurate and supported sales handoffs.
**R (Result):** Qualified opportunities reached sellers with the context they needed (Grayson to add a specific example).
**Reflection:** (to add)
**Best for questions about:** handoffs, cross-team coordination, CRM hygiene, communication

### [Customer] First-contact resolution in sales support
**Source:** Report #001 — Toggl — Onboarding Specialist (Americas)
**S (Situation):** Sales Assistant at East Texas Refrigeration.
**T (Task):** Help customers choose products and resolve their issues.
**A (Action):** Provided product comparisons, coordinated inventory and handled customer issues directly.
**R (Result):** Resolved 95%+ of customer issues on first contact; stockouts down 20%; average transaction value up 5%.
**Reflection:** (to add)
**Best for questions about:** customer service, problem solving, product knowledge, relationships

### [Operations] Running daily warehouse operations
**Source:** Report #001 — Toggl — Onboarding Specialist (Americas)
**S (Situation):** Assistant Warehouse Manager at East Texas Refrigeration.
**T (Task):** Keep daily operations, staff and deliveries running.
**A (Action):** Supervised and scheduled staff and partnered with sales teams on delivery timing.
**R (Result):** Order fulfillment speed up 20%, productivity up 15%, delivery delays down 30%.
**Reflection:** (to add)
**Best for questions about:** juggling priorities, organization, supervising people, process improvement

### [Accuracy] Fixing inventory discrepancies
**Source:** Report #001 — Toggl — Onboarding Specialist (Americas)
**S (Situation):** Inventory records at East Texas Refrigeration did not match stock.
**T (Task):** Reduce discrepancies and improve order accuracy.
**A (Action):** Coordinated inventory counts and reconciliation.
**R (Result):** Discrepancies down 25%; order accuracy up to 98%.
**Reflection:** (to add)
**Best for questions about:** attention to detail, data, root causes, process improvement

### [Communication] Explaining enterprise AI in business terms
**Source:** Report #001 — Toggl — Onboarding Specialist (Americas)
**S (Situation):** Prospecting enterprise executives for an AI product at memoryBlue.
**T (Task):** Make a complex AI solution relevant to busy executives.
**A (Action):** Researched each account's operational challenges and priorities and translated the AI solution into business value for them.
**R (Result):** Qualified meetings with enterprise stakeholders (Grayson to add an example).
**Reflection:** (to add)
**Best for questions about:** explaining complex topics, executive communication, training, customer education
