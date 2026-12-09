# AI PRD · Juno

## Problem & user

The user is the RocketShip PM responsible for collecting customer feedback on the beta of [data product name]. Each week they read through beta Slack channels and the beta Jira project by hand to decide which items matter most: what many customers are asking for, what is getting worse, what is risky, and what is cheap to fix. That takes [X hours] a week, and the result depends on memory. A loud customer posting five times can look like five customers, and old issues get reported as new.

Product Signal Brief is a pop-up inside Juno ("Signals to insight" pillar) that compiles beta feedback into a weekly brief with sourced themes ranked by importance, low-hanging fruit, consistent feedback, risks, and trend labels. Importance is ranked by the number of distinct customer orgs raising a theme first, then by a risk flag, then by recency. Feedback that spans several orgs outranks feedback from one org, however many times that org posts it.

**The boring killer:** the brief says something the sources don't support. For example, "raised by 5 customers" when it was one customer posting five times, a cited ticket that doesn't say what the brief claims, a "growing" label with nothing to compare it to, or customer PII leaking into a brief that leadership sees. One wrong count shown to leadership and the PM stops trusting the brief.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Approved beta Slack channels, the beta Jira project/label, and a customer roster mapping authors to customer orgs. Pulled live when the brief is generated, default window of the last [7] days. No DMs, CRM, revenue, or support-tool data. |
| 02 Tools | 5 read tools, 2 draft tools, 2 write tools, 0 send tools. 8 fixed pipeline steps the model can't call or skip. |
| 03 Loop | A hard cap of 10 search/fetch calls and [15] citation-check fetches per brief. 2 repair attempts per failed check. Escalate to the PM on 2 consecutive failed tool calls or when sources contradict each other. Under [30 s] and [$0.25] per brief. |
| 04 Memory | Approved briefs, PM feedback, and the customer token map persist at team scope. Raw source text stays in the session only. A PM edit is the final state, and the model's original is kept, marked superseded. |
| 05 Permissions | read auto · draft auto · write confirm · send blocked |
| 06 Verification | Every cited claim carries a source excerpt that must appear verbatim in text fetched this session, plus count, category, trend, and output-scan checks. Failed claims are shown under "Needs PM review", never dropped. If PII is found, the whole brief is withheld. |

## 01 Context · Data Requirements

- **Required sources:**
  - Slack channels: [#beta-feedback, #beta-bugs]. Approved beta channels only, messages and thread replies inside the date window.
  - Jira: project [BETA] and/or label [beta-feedback]. Issue summary, description, comments, status, and story point field.
  - Customer roster: [Slack Connect org IDs / beta roster sheet] mapping each Slack user and Jira reporter to a customer org. Each org gets one anonymized token (e.g. CUST-07), and two people from the same org count as one customer.
  - Past briefs: earlier PM-approved briefs from [brief store], used only for trend comparison.
  - Source IDs: a Slack message permalink (channel ID + message timestamp) or a Jira issue key.
- **Deliberate exclusions:**
  - DMs and non-beta channels. Scoping to approved beta channels keeps private conversations out and stops non-beta chatter from inflating beta counts.
  - CRM, ARR, and contract data. The brief must never rank feedback by how much a customer pays or expose deal terms to leadership through a feedback brief, so Juno never receives this data.
  - Support-tool tickets ([Zendesk/Intercom]). A different population from beta customers, so mixing them would skew counts. Candidate for v2.
  - Attachments and images. PII can't be redacted reliably in v1.
  - Unmapped authors (internal staff, unknown users). Kept and labeled "internal" or "unmapped", but never counted toward customer totals, so RocketShip employees can't make a theme look customer-driven.
- **How fresh it must be:** sources are queried live when the PM opens or reruns the brief, with no cache between runs. Any Slack message or Jira update posted before generation starts is included. The default window is the last [7] days, and the PM can extend it to [30] days.
- **When a source is unreachable:** degrade loudly, because the brief informs a decision rather than making one, and a partial brief clearly labeled is still useful.
  - Slack or Jira unreachable: the brief generates from the other source, with a banner at the top ("Jira unavailable: this brief is Slack-only"). All counts are marked partial, and no trend labels are issued.
  - Customer roster unreachable: no customer counts and no "consistent feedback" box. Themes are listed without counts, because counting people instead of orgs is the boring killer.
  - Past briefs unreachable: every trend label becomes "No trend: history unavailable".
  - Both Slack and Jira unreachable: no brief. The PM sees "Brief not generated: no sources reachable".

## 02 Tools · System Capabilities

- **The verb list:**
  - `search_slack(channel, keyword, date_from, date_to)` (**read**): search the approved beta channels.
  - `search_jira(keyword, status, date_from, date_to)` (**read**): query the beta project/label.
  - `get_ticket(source_id)` (**read**): fetch the full text and comments of one Slack thread or Jira issue before citing it.
  - `get_past_briefs(count)` (**read**): retrieve the most recent PM-approved briefs for trend comparison.
  - `get_effort_estimate(jira_key)` (**read**): read story points or effort tags. Items without an estimate can't enter the low-hanging fruit box.
  - `draft_jira_ticket(theme_id, source_ids)` (**draft**): draft a ticket for a low-hanging fruit item inside the pop-up. Nothing is written to Jira.
  - `draft_owner_message(theme_id, owner, source_ids)` (**draft**): draft a Slack message to the relevant engineering lead about a constraint, inside the pop-up. Nothing is posted.
  - `save_brief(brief_id)` (**write**): store the PM-approved brief in [brief store] for trend tracking.
  - `export_brief(brief_id, destination)` (**write**): create a doc in [Google Docs / Confluence] in the PM's space. Sharing it is the PM's action.
  - **Fixed pipeline (not tools; the model can't call or skip these):** `format_record` → `redact_pii` → `dedupe_signals` → `group_themes` (counts distinct customer orgs and ranks themes) → `flag_risks` → `write_summary` → `verify_citations` → `scan_output`.
- **Deliberate omissions:**
  - No `file_jira_ticket()`. A ticket in the shared beta project lands in an engineer's backlog and shapes sprint planning. The PM copies approved drafts into Jira themselves in V1, which also keeps Juno's Jira access read-only.
  - No `post_slack_message()`. A message to an engineering lead about a constraint can read as pressure or blame if the tone is off, and it can't be unsent. Juno drafts it, and a person sends it.
  - No CRM or revenue lookup. Ranking feedback by revenue is a deliberate product decision that hasn't been made, and ARR is banned from the brief.
  - No tool to close, transition, or comment on Jira issues, and no tool to reply to customers. Anything a beta customer reads must come from a person.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** a hard limit of 10 search/fetch calls (`search_slack`, `search_jira`, `get_past_briefs`, `get_effort_estimate`) per brief, and a separate limit of [15] `get_ticket` calls for citation checks. When a limit is reached, Juno returns the brief built so far, labeled "Gathering limit reached: [N] themes not fully sourced", never a silent truncation.
- **Escalation trigger:** Juno stops and hands back to the PM when:
  - A check still fails after 2 repair attempts. The claim moves to "Needs PM review".
  - 2 tool calls in a row fail. The brief ships labeled "Incomplete: [tool] failing" rather than filling gaps.
  - Sources contradict each other, for example a Jira issue marked Done while customers in Slack report the same problem after the close date. Juno shows both sides under "Needs PM review" labeled "Sources disagree", because a contradiction is the PM's call, not a tiebreak the model should invent.
  - A source is unreachable. The rules from 01 apply.
  - PII is detected. The brief is blocked immediately with no retry, and the PM sees "Brief withheld: PII detected in [source ID]".
- **Latency and cost target:** under [30 seconds] from opening the pop-up to a finished brief, almost every time. Cost ceiling of [$0.25] per brief. At [N PMs] × [~8 briefs a month, weekly plus reruns], that is $[total] a month, which is the number to get sign-off on. These are starting estimates, to be reset after the first 10 real runs.

## 04 Memory · Data Requirements

- **What persists, at what scope:**
  - Approved briefs: **team** scope (the beta PM team), used for trend labels.
  - PM feedback (thumbs up/down per box, plus edits and discards on claims): **team** scope, used to tune the category rules.
  - Customer token map (org → CUST-##): **team** scope, kept stable so CUST-07 means the same org in every brief.
  - Raw Slack and Jira text, drafts, and unapproved briefs: **session** only, discarded when the pop-up closes. Nothing about a customer crosses from the raw data into memory except its token and counts.
- **How long it keeps it:**
  - Approved briefs: [12 months].
  - PM feedback and the audit record of superseded claims: [12 months].
  - Token map: until the beta ends plus [90 days], then deleted.
  - Session data: deleted at close.
- **Write rules:** the PM outranks the model. A PM's edit or discard is written as the final state and is never overwritten by the model, so Juno does not re-add a discarded claim in a later run of the same brief. The model's original claim is kept alongside for audit, clearly marked "superseded by PM". A brief is saved only after PM approval, so trend labels only compare against PM-approved history. The model can't change the token map or the category rules. Only the PM, or an admin, can.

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
- **write: confirm.** A saved brief becomes the baseline for every future "new / growing / resolved" label, so one bad save quietly corrupts later trends. An exported doc can be shared onward to leadership. The PM confirms each save and each export.
- **send: blocked.** A Slack message to an engineering lead or a ticket in a shared backlog is both irreversible and widely seen. That combination is never auto, no matter how good the evals look. Juno has no send tools, and a person sends approved drafts.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** each check runs before the brief is shown, against the bar listed:
  - **Citation check** (`verify_citations`): every claim cites at least one Slack permalink or Jira key that exists in the data gathered this session. Each citation carries a short excerpt (up to [25] words) that must appear verbatim in the redacted text fetched this session. Paraphrased or reconstructed excerpts fail. Bar: 100%.
  - **Count check:** each theme's count equals the number of distinct customer_ref tokens behind it. "Raised by 5 customers" means 5 different orgs.
  - **Category check:** each item meets its box's rule. Low-hanging fruit needs a Jira effort estimate at or below [N story points]. Consistent feedback needs 3 or more distinct customers. Items that don't qualify move to the right box or are flagged.
  - **Trend check:** "new", "growing", and "resolved" must come from comparison with a saved past brief. If no past brief exists, the label is "Baseline: no trend yet".
  - **Output scan** (`scan_output`): no PII, no ARR figures, no contract terms, and no numbers that don't trace back to a count computed by `group_themes`.
  - **Evals:** a redacted, labeled set of about 20 real beta tickets is rerun whenever the prompt, data sources, or model changes. Targets: citation validity 100%, PII leaks 0, category accuracy ≥ [90%]. PM thumbs up/down on each box is logged to tune the category rules over time.
- **Failure behavior:**
  - **Trigger:** a claim fails when its cited source ID doesn't exist in the gathered data, its excerpt doesn't appear verbatim in the source, the source doesn't support the claim, the count doesn't match distinct customer_refs, the item doesn't meet its box's rule, or a trend label has no saved past brief to compare against.
  - **What Juno does:** it never rewrites the claim, swaps in a better-sounding citation, rounds the count, or softens the wording to pass the check. It gets up to 2 repair attempts, and each attempt may only re-fetch sources with `get_ticket`.
  - **If repair fails:** the claim moves out of the brief body into a "Needs PM review" section, labeled "Not enough evidence to include", with its source IDs and the check it failed (e.g. "Count check: claimed 5 customers, found 2"). Cautious beats guessing.
  - **Who decides:** the PM approves, edits, or discards the claim. Juno doesn't re-add it on its own.
  - **Never silent:** every failed claim appears in "Needs PM review", and the brief header shows the total (e.g. "12 claims shipped · 3 need review").
  - **Exception, PII:** if `scan_output` finds PII, the whole brief is withheld with no repair, and the PM sees "Brief withheld: PII detected in [source ID]".
  - **Exception, ARR or contract terms:** the brief is withheld until the flagged text is removed and the scan passes.

## Out of scope

- **Not in the verb list:** filing or editing Jira tickets; posting Slack messages; closing, transitioning, or commenting on Jira issues; replying to customers; reading CRM, ARR, or contract data; reading DMs, non-beta channels, support-tool tickets, attachments, or images.
- **Tiered `blocked`:** every send action. Juno drafts, and a person sends.
- **Not decided by the model:** which pipeline steps run, the ranking and category rules, the customer token map, tiebreaks between contradicting sources, and whether a brief is saved or exported.
