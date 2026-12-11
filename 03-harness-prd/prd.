# AI PRD · Juno

## Problem & user

The user is the RocketShip PM responsible for collecting customer feedback on the beta of [data product name]. Each week they read through beta Slack channels and the beta Jira project by hand to decide which items matter most: what many customers are asking for, what is getting worse, what is risky, and what is cheap to fix. That takes [X hours] a week, and the result depends on memory. A loud customer posting five times can look like five customers, and old issues get reported as new.

Product Signal Brief is a pop-up inside Juno ("Signals to insight" pillar) that compiles beta feedback into a weekly brief. The brief removes duplicates, separates one-off requests from consistent ones, and ranks what's left so the PM can prioritize. Items are ranked by the number of distinct customer orgs raising them: consistent feedback (3+ orgs) first, then emerging (2 orgs), then one-offs (1 org). Risks are pulled to the top no matter how many orgs raised them. Within each tier, items are ordered by recency.

**The boring killer:** the brief says something the sources don't support. For example, "raised by 5 customers" when it was one customer posting five times, a cited ticket that doesn't say what the brief claims, a "growing" label with nothing to compare it to, a source that quietly returned nothing, or customer PII leaking into a brief that leadership sees. One wrong count shown to leadership and the PM stops trusting the brief.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Approved beta Slack channels and the beta Jira project/label, read by the model. A customer roster mapping authors to customer orgs, read only by the pipeline. Pulled live when the brief is generated, default window of the last [7] days. Zero results from a source that usually has data is a warning, not a quiet week. No DMs, CRM, revenue, or support-tool data. |
| 02 Tools | 5 read tools, 2 draft tools, 2 write tools, 0 send tools. 8 fixed pipeline steps the model can't call or skip, including a defined dedupe rule. |
| 03 Loop | A hard cap of 10 search/fetch calls and [15] citation-check fetches per brief, retries included. One automatic retry per failed call. A source is marked unavailable after 2 failures on it. 2 repair attempts per failed check. Escalate when sources contradict each other. A time limit of [60 s], against a target of under [30 s] and [$0.25] per brief. |
| 04 Memory | Approved briefs (themes, org tokens, and per-source record counts), PM feedback, and the customer token map persist at team scope. Raw source text stays in the session only. A PM edit is the final state, and the model's original is kept, marked superseded. |
| 05 Permissions | read auto · draft auto · write confirm · send blocked |
| 06 Verification | Verbatim citation excerpts, plus count, category (one-off / emerging / consistent), duplicate-theme, trend, and output-scan checks run before the brief is shown. Every brief carries one status (Complete / Partial / Withheld) and a source line. Failed claims are shown under "Needs PM review", never dropped. |

## 01 Context · Data Requirements

- **Required sources:**
  - Slack channels: [#beta-feedback, #beta-bugs]. Approved beta channels only, messages and thread replies inside the date window.
  - Jira: project [BETA] and/or label [beta-feedback]. Issue summary, description, comments, status, links, and story point field.
  - Customer roster: [Slack Connect org IDs / beta roster sheet] mapping each Slack user and Jira reporter to a customer org. It is read only by the `format_record` pipeline step, never by the model, so the model sees tokens (e.g. CUST-07) and never names. Two people from the same org count as one customer.
  - Past briefs: earlier PM-approved briefs from [brief store], used for trend comparison, the rolling org count, and normal per-source volumes.
  - Source IDs: a Slack message permalink (channel ID + message timestamp) or a Jira issue key.
- **Deliberate exclusions:**
  - DMs and non-beta channels. Scoping to approved beta channels keeps private conversations out and stops non-beta chatter from inflating beta counts.
  - CRM, ARR, and contract data. The brief must never rank feedback by how much a customer pays or expose deal terms to leadership through a feedback brief, so Juno never receives this data.
  - Support-tool tickets ([Zendesk/Intercom]). A different population from beta customers, so mixing them would skew counts. Candidate for v2.
  - Attachments and images. PII can't be redacted reliably in v1.
  - Unmapped authors (internal staff, unknown users). Kept and labeled "internal" or "unmapped", but never counted toward customer totals, so RocketShip employees can't make a theme look customer-driven.
- **How fresh it must be:** sources are queried live when the PM opens or reruns the brief, with no cache between runs. Any Slack message or Jira update posted before generation starts is included. The default window is the last [7] days, and the PM can extend it to [30] days.
- **When a source is unreachable or suspiciously empty:** degrade loudly, because the brief informs a decision rather than making one, and a partial brief clearly labeled is still useful. When a source is marked unavailable is defined in 03 Loop. What the brief does then:
  - Slack or Jira unavailable: the brief is built from the other source. All counts are marked partial, no trend labels are issued, and the brief status is Partial.
  - Customer roster unavailable: no customer counts and no one-off / emerging / consistent sections. Themes are listed without counts, because counting people instead of orgs is the boring killer. Status: Partial.
  - Past briefs unavailable: every trend label becomes "No trend: history unavailable", and the rolling org count uses the current window only. Status: Partial.
  - Both Slack and Jira unavailable: no brief. The PM sees "Brief not generated: no sources reachable".
  - **Zero-result warning:** an empty result is not a failure, but it can be a silent one (a renamed label, a wrong channel, lost access). If Slack or Jira returns 0 records for the window, and that source averaged [5] or more records across the last [3] approved briefs, the source line shows "Jira: 0 records ⚠️ (usually ~[N]): check the label or access", and the brief status is Partial. With no past briefs to compare against, the source line shows "Jira: 0 records" with no warning.

## 02 Tools · System Capabilities

- **The verb list:**
  - `search_slack(channel, keyword, date_from, date_to)` (**read**): search the approved beta channels.
  - `search_jira(keyword, status, date_from, date_to)` (**read**): query the beta project/label.
  - `get_ticket(source_id)` (**read**): fetch the full text and comments of one Slack thread or Jira issue before citing it.
  - `get_past_briefs(count)` (**read**): retrieve the most recent PM-approved briefs for trend comparison.
  - `get_effort_estimate(jira_key)` (**read**): read story points or effort tags. Items without an estimate can't be tagged low-hanging fruit.
  - `draft_jira_ticket(theme_id, source_ids)` (**draft**): draft a ticket for a low-hanging fruit item inside the pop-up. Nothing is written to Jira.
  - `draft_owner_message(theme_id, owner, source_ids)` (**draft**): draft a Slack message to the relevant engineering lead about a constraint, inside the pop-up. Nothing is posted.
  - `save_brief(brief_id)` (**write**): store the PM-approved brief in [brief store] for trend tracking.
  - `export_brief(brief_id, destination)` (**write**): create a doc in [Google Docs / Confluence] in the PM's space. Sharing it is the PM's action.
  - **Fixed pipeline (not tools; the model can't call or skip these):** `format_record` (reads the customer roster to assign customer_ref tokens) → `redact_pii` → `dedupe_signals` → `group_themes` (counts distinct customer orgs and ranks themes) → `flag_risks` → `write_summary` → `verify_citations` → `scan_output`.
  - **Dedupe rule (`dedupe_signals`):** dedupe merges **the same customer saying the same thing** into one record. Grouping **different customers saying the same thing** is `group_themes`' job, and those customers are never merged away.
    - **Merge automatically** when records share a customer_ref and are explicitly linked: a Slack message contains the Jira key or link, or a Jira issue links the Slack permalink.
    - **Merge as "probable duplicate"** when records share a customer_ref, fall inside the same window, and describe the same request (judged by the model). The merged record is labeled "probable duplicate", and the PM can split it in one click.
    - **Never merge** records from different customer_refs, even when the text is identical. They are grouped into one theme, and each org counts once.
    - **A merged record keeps every source ID**, and its date is the earliest one. A citation to any of the underlying sources is valid.
- **Deliberate omissions:**
  - No `file_jira_ticket()`. A ticket in the shared beta project lands in an engineer's backlog and shapes sprint planning. The PM copies approved drafts into Jira themselves in V1, which also keeps Juno's Jira access read-only.
  - No `post_slack_message()`. A message to an engineering lead about a constraint can read as pressure or blame if the tone is off, and it can't be unsent. Juno drafts it, and a person sends it.
  - No CRM or revenue lookup. Ranking feedback by revenue is a deliberate product decision that hasn't been made, and ARR is banned from the brief.
  - No customer roster tool for the model. The pipeline reads the roster, so the model only ever sees tokens.
  - No tool to close, transition, or comment on Jira issues, and no tool to reply to customers. Anything a beta customer reads must come from a person.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** a hard limit of 10 search/fetch calls (`search_slack`, `search_jira`, `get_past_briefs`, `get_effort_estimate`) per brief, and a separate limit of [15] `get_ticket` calls for citation checks. Retries count toward the cap of the tool being retried. When a cap is reached, Juno stops gathering and returns the brief built so far with status Partial, reason "Gathering limit reached: [N] themes not fully sourced". [N] counts only themes Juno found, so the reason also says "Other themes may not have been fetched." There is a time limit of [60 seconds]: at that point Juno stops gathering and returns the brief so far with status Partial, reason "Time limit reached". It never truncates silently.
- **Escalation trigger:** Juno stops and hands back to the PM when:
  - **A check still fails after 2 repair attempts.** The claim moves to "Needs PM review".
  - **Tool failures and unreachable sources (one rule):**
    - **What counts as a failure:** a call that returns an error, times out after [10 seconds], or is refused for permissions. An empty result is not a failure (see the zero-result warning in 01).
    - **Retries:** the program, not the model, retries a failed call once, automatically. The model never sees the first failure and never decides whether to retry.
    - **Counting:** every attempt counts toward the cap for that tool (10 for search/fetch, [15] for `get_ticket`), retries included, so a failing source can't burn time and budget without limit.
    - **Failures are tracked per source** (Slack, Jira, past briefs, customer roster), not in a single sequence across all tools. A failure on Slack and a failure on Jira don't add up to "2 in a row."
    - **When a source is marked unavailable:** as soon as a call to it fails twice (the original attempt and its retry). After that, Juno makes no more calls to that source for this brief. Records already fetched from it can still be cited. Claims that need a new fetch from it move to "Needs PM review", labeled "Source became unavailable."
    - **One label per source:** an unavailable source is shown only in the source line at the top of the brief, e.g. "Slack: OK · Jira: unavailable (search_jira timed out)". There are no separate "Incomplete" or "tool failing" labels. The brief status becomes Partial, and the fallback rules in 01 apply.
    - **Recovered failures:** if the retry succeeds, the source stays OK, and the source line notes "Jira: OK (1 retry)" so the PM can spot a flaky connection.
  - **Sources contradict each other,** for example a Jira issue marked Done while customers in Slack report the same problem after the close date. Juno shows both sides under "Needs PM review" labeled "Sources disagree", because a contradiction is the PM's call, not a tiebreak the model should invent.
  - **PII is detected.** The brief is blocked immediately with no retry. Status: Withheld, and the PM sees "Brief withheld: PII detected in [source ID]".
- **Latency and cost target:** under [30 seconds] from opening the pop-up to a finished brief, almost every time, with the [60 second] time limit above as the hard stop. Cost ceiling of [$0.25] per brief. At [N PMs] × [~8 briefs a month, weekly plus reruns], that is $[total] a month, which is the number to get sign-off on. These are starting estimates, to be reset after the first 10 real runs.

## 04 Memory · Data Requirements

- **What persists, at what scope:**
  - Approved briefs: **team** scope (the beta PM team). Each saved brief stores its themes, the customer_ref tokens behind each theme, and its per-source record counts. These power the trend labels, the rolling org count, and the zero-result warning.
  - PM feedback (thumbs up/down per box, edits and discards on claims, and splits of "probable duplicate" merges): **team** scope, used to tune the category and dedupe rules.
  - Customer token map (org → CUST-##): **team** scope, kept stable so CUST-07 means the same org in every brief.
  - Raw Slack and Jira text, drafts, and unapproved briefs: **session** only, discarded when the pop-up closes. Nothing about a customer crosses from the raw data into memory except its token and counts.
- **How long it keeps it:**
  - Approved briefs: [12 months].
  - PM feedback and the audit record of superseded claims: [12 months].
  - Token map: until the beta ends plus [90 days], then deleted.
  - Session data: deleted at close.
- **Write rules:** the PM outranks the model. A PM's edit, discard, or split is written as the final state and is never overwritten by the model, so Juno does not re-add a discarded claim or re-merge a split record in a later run of the same brief. The model's original claim is kept alongside for audit, clearly marked "superseded by PM". A brief is saved only after PM approval, so trend labels and rolling counts only use PM-approved history. The model can't change the token map, the category rules, or the dedupe rules. Only the PM, or an admin, can.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | confirm |
| send | blocked |

**Justification:**
- **read: auto.** The worst case is wasted tokens. Access is limited to approved beta channels and project inside a set date range, and PII is redacted before the model sees anything. Data the model never receives can't end up in the brief.
- **draft: auto.** A draft sitting in the pop-up has harmed nobody yet. Nothing reaches Jira or Slack until a person copies it.
- **write: confirm.** A saved brief becomes the baseline for every future trend label, rolling org count, and zero-result warning, so one bad save quietly corrupts later briefs. An exported doc can be shared onward to leadership. The PM confirms each save and each export.
- **send: blocked.** A Slack message to an engineering lead or a ticket in a shared backlog is both irreversible and widely seen. That combination is never auto, no matter how good the evals look. Juno has no send tools, and a person sends approved drafts.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** each check runs before the brief is shown, against the bar listed:
  - **Citation check** (`verify_citations`): every claim cites at least one Slack permalink or Jira key that exists in the data gathered this session. Each citation carries a short excerpt (up to [25] words) that must appear verbatim in the redacted text fetched this session. Paraphrased or reconstructed excerpts fail. Bar: 100%.
  - **Count check:** each theme's count equals the number of distinct customer_ref tokens behind it. "Raised by 5 customers" means 5 different orgs.
  - **Category check:** each item meets its box's rule, based on the number of distinct customer orgs (customer_ref tokens) behind it, not the number of messages or tickets:
    - **One-off:** raised by exactly 1 customer org, however many times or places that org raised it. Shown in a collapsed "One-off requests" section at the bottom of the brief, never dropped, and labeled "1 customer (CUST-07)".
    - **Emerging:** raised by exactly 2 customer orgs. Shown in its own "Emerging" section, so the PM can watch it before it becomes consistent.
    - **Consistent feedback:** raised by 3 or more customer orgs. Shown at the top and ranked first.
    - **Low-hanging fruit:** needs a Jira effort estimate at or below [N story points]. This is an extra tag on any item, so a one-off can also be low-hanging fruit. Items without an estimate are tagged "No effort estimate".
    - **Risk overrides:** an item flagged by `flag_risks` (e.g. data loss, security, a blocked beta customer) appears in the Risks section even if it's a one-off. One customer losing data matters more than ten asking for a feature.
    - **Window:** orgs are counted across the current brief's date window plus the themes in the last [3] approved briefs, so a request raised by a different customer each week builds toward Emerging and Consistent instead of looking like a one-off every week.
    - **Mismatch:** if an item's section doesn't match its org count, it moves to the right section and the move is noted in "Needs PM review".
  - **Duplicate-theme check:** two themes that share at least one customer_ref, or that cite the same source ID, are flagged under "Needs PM review" as "Possible duplicate themes", with both shown side by side. They are not merged automatically, because the PM decides whether they are one issue.
  - **Trend check:** "new", "growing", and "resolved" must come from comparison with a saved past brief. If no past brief exists, the label is "Baseline: no trend yet".
  - **Output scan** (`scan_output`): no PII, no ARR figures, no contract terms, and no numbers that don't trace back to a count computed by `group_themes`.
  - **Evals:** a redacted, labeled set of about 20 real beta tickets is rerun whenever the prompt, data sources, or model changes. It deliberately includes same-customer duplicates across Slack and Jira, one-offs, and a source that returns zero results. Targets: citation validity 100%, PII leaks 0, category accuracy ≥ [90%], duplicate records counted twice 0. PM thumbs up/down on each box is logged to tune the category rules over time.
- **Failure behavior:**
  - **Trigger:** a claim fails when its cited source ID doesn't exist in the gathered data, its excerpt doesn't appear verbatim in the source, the source doesn't support the claim, the count doesn't match distinct customer_refs, the item doesn't meet its box's rule, or a trend label has no saved past brief to compare against.
  - **What Juno does:** it never rewrites the claim, swaps in a better-sounding citation, rounds the count, or softens the wording to pass the check. It gets up to 2 repair attempts, and each attempt may only re-fetch sources with `get_ticket`.
  - **If repair fails:** the claim moves out of the brief body into a "Needs PM review" section, labeled "Not enough evidence to include", with its source IDs and the check it failed (e.g. "Count check: claimed 5 customers, found 2"). Cautious beats guessing.
  - **Who decides:** the PM approves, edits, or discards the claim. Juno doesn't re-add it on its own.
  - **Never silent: the brief header.** Every brief opens with three lines, so the PM sees the brief's state before reading anything else:
    - **Status:** exactly one of Complete, Partial, or Withheld. Partial lists every reason (source unavailable, zero-result warning, gathering limit reached, time limit reached, roster or history unavailable). Withheld gives the reason, and no body is shown.
    - **Source line:** record counts and health for each source, e.g. "Slack: 38 · Jira: 0 ⚠️ (usually ~12) · Roster: OK · History: 3 briefs".
    - **Claims line:** e.g. "12 claims shipped · 3 need review".
  - **Exception, PII:** if `scan_output` finds PII, the whole brief is withheld with no repair. Status: Withheld, and the PM sees "Brief withheld: PII detected in [source ID]".
  - **Exception, ARR or contract terms:** the brief is withheld until the flagged text is removed and the scan passes. Status: Withheld.

## Out of scope

- **Not in the verb list:** filing or editing Jira tickets; posting Slack messages; closing, transitioning, or commenting on Jira issues; replying to customers; reading CRM, ARR, or contract data; the model reading the customer roster directly; reading DMs, non-beta channels, support-tool tickets, attachments, or images.
- **Tiered `blocked`:** every send action. Juno drafts, and a person sends.
- **Not decided by the model:** which pipeline steps run; whether to retry a failed call; the ranking, category, and dedupe rules; merging records from different customers; merging duplicate themes; the customer token map; tiebreaks between contradicting sources; and whether a brief is saved or exported.
