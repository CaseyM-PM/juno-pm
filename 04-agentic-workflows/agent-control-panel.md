# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 2 Semi-Autonomous (human-in-the-loop)

**Why this level:** It needs to gather all the information that represents customer feedback (Jira, Slack, and more) to represent the most important issues to tackle.

**Loop shape:** ReAct

**Failure modes to watch:** Silent Failures, Duplicates, Partial Completion

## Control Panel

**Stop condition:** A hard cap of 10 search/fetch calls and [15] citation-check fetches per brief. 2 repair attempts per failed check. Escalate to the PM on 2 consecutive failed tool calls or when sources contradict each other. Under [30 s] and [$0.25] per brief.

Turn ceiling: a hard limit of 10 search/fetch calls (search_slack, search_jira, get_past_briefs, get_effort_estimate) per brief, and a separate limit of [15] get_ticket calls for citation checks. When a limit is reached, Juno returns the brief built so far, labeled "Gathering limit reached: [N] themes not fully sourced", never a silent truncation.
Escalation trigger: Juno stops and hands back to the PM when:
A check still fails after 2 repair attempts. The claim moves to "Needs PM review".
2 tool calls in a row fail. The brief ships labeled "Incomplete: [tool] failing" rather than filling gaps.
Sources contradict each other, for example a Jira issue marked Done while customers in Slack report the same problem after the close date. Juno shows both sides under "Needs PM review" labeled "Sources disagree", because a contradiction is the PM's call, not a tiebreak the model should invent.
A source is unreachable. The rules from 01 apply.
PII is detected. The brief is blocked immediately with no retry, and the PM sees "Brief withheld: PII detected in [source ID]".
Latency and cost target: under [30 seconds] from opening the pop-up to a finished brief, almost every time. Cost ceiling of [$0.25] per brief. At [N PMs] × [~8 briefs a month, weekly plus reruns], that is $[total] a month, which is the number to get sign-off on. These are starting estimates, to be reset after the first 10 real runs.

**Tool output shape:** The verb list:
search_slack(channel, keyword, date_from, date_to) (read): search the approved beta channels.
search_jira(keyword, status, date_from, date_to) (read): query the beta project/label.
get_ticket(source_id) (read): fetch the full text and comments of one Slack thread or Jira issue before citing it.
get_past_briefs(count) (read): retrieve the most recent PM-approved briefs for trend comparison.
get_effort_estimate(jira_key) (read): read story points or effort tags. Items without an estimate can't enter the low-hanging fruit box.
draft_jira_ticket(theme_id, source_ids) (draft): draft a ticket for a low-hanging fruit item inside the pop-up. Nothing is written to Jira.
draft_owner_message(theme_id, owner, source_ids) (draft): draft a Slack message to the relevant engineering lead about a constraint, inside the pop-up. Nothing is posted.
save_brief(brief_id) (write): store the PM-approved brief in [brief store] for trend tracking.
export_brief(brief_id, destination) (write): create a doc in [Google Docs / Confluence] in the PM's space. Sharing it is the PM's action.
Fixed pipeline (not tools; the model can't call or skip these): format_record → redact_pii → dedupe_signals → group_themes (counts distinct customer orgs and ranks themes) → flag_risks → write_summary → verify_citations → scan_output.
Deliberate omissions:
No file_jira_ticket(). A ticket in the shared beta project lands in an engineer's backlog and shapes sprint planning. The PM copies approved drafts into Jira themselves in V1, which also keeps Juno's Jira access read-only.
No post_slack_message(). A message to an engineering lead about a constraint can read as pressure or blame if the tone is off, and it can't be unsent. Juno drafts it, and a person sends it.
No CRM or revenue lookup. Ranking feedback by revenue is a deliberate product decision that hasn't been made, and ARR is banned from the brief.
No tool to close, transition, or comment on Jira issues, and no tool to reply to customers. Anything a beta customer reads must come from a person.

**Confidence threshold:** The check before output ships: each check runs before the brief is shown, against the bar listed:
Citation check (verify_citations): every claim cites at least one Slack permalink or Jira key that exists in the data gathered this session. Each citation carries a short excerpt (up to [25] words) that must appear verbatim in the redacted text fetched this session. Paraphrased or reconstructed excerpts fail. Bar: 100%.
Count check: each theme's count equals the number of distinct customer_ref tokens behind it. "Raised by 5 customers" means 5 different orgs.
Category check: each item meets its box's rule. Low-hanging fruit needs a Jira effort estimate at or below [N story points]. Consistent feedback needs 3 or more distinct customers. Items that don't qualify move to the right box or are flagged.
Trend check: "new", "growing", and "resolved" must come from comparison with a saved past brief. If no past brief exists, the label is "Baseline: no trend yet".
Output scan (scan_output): no PII, no ARR figures, no contract terms, and no numbers that don't trace back to a count computed by group_themes.
Evals: a redacted, labeled set of about 20 real beta tickets is rerun whenever the prompt, data sources, or model changes. Targets: citation validity 100%, PII leaks 0, category accuracy ≥ [90%]. PM thumbs up/down on each box is logged to tune the category rules over time.
Failure behavior:
Trigger: a claim fails when its cited source ID doesn't exist in the gathered data, its excerpt doesn't appear verbatim in the source, the source doesn't support the claim, the count doesn't match distinct customer_refs, the item doesn't meet its box's rule, or a trend label has no saved past brief to compare against.
What Juno does: it never rewrites the claim, swaps in a better-sounding citation, rounds the count, or softens the wording to pass the check. It gets up to 2 repair attempts, and each attempt may only re-fetch sources with get_ticket.
If repair fails: the claim moves out of the brief body into a "Needs PM review" section, labeled "Not enough evidence to include", with its source IDs and the check it failed (e.g. "Count check: claimed 5 customers, found 2"). Cautious beats guessing.
Who decides: the PM approves, edits, or discards the claim. Juno doesn't re-add it on its own.
Never silent: every failed claim appears in "Needs PM review", and the brief header shows the total (e.g. "12 claims shipped · 3 need review").
Exception, PII: if scan_output finds PII, the whole brief is withheld with no repair, and the PM sees "Brief withheld: PII detected in [source ID]".
Exception, ARR or contract terms: the brief is withheld until the flagged text is removed and the scan passes.

**North Star:** Does this represent the feedback to help prioritize the work? Is it removing duplication and separating one-offs?

## Test Cases

### Silent Failures

**Situation:** An issue reading the Jira tickets or slack messages

**What should happen:** A hard cap of 10 search/fetch calls and [15] citation-check fetches per brief. 2 repair attempts per failed check. Escalate to the PM

**Result:** It did not go as it should.

**PRD section to tighten:** Tools: Corrected failure rule, ready for Loop

### Duplicates

**Situation:** If a customer writes in two ways we do not want to capture the feedback twice

**What should happen:** Cross check Jira and slack to de-duplicate any issues it has surfaced

**Result:** It did not go as it should.

**PRD section to tighten:** Verification: replacing the Category check bullet. It counts customer orgs, not messages, so one customer asking five times is still a one-off

### Partial Completion

**Situation:** It could have gaps in some of the knowledge or technical errors

**What should happen:** after following the constraints in the loop notate it as "could not complete" and alert the PM

**Result:** _(not recorded)_

**PRD section to tighten:** The cap and tool failures were labeled, but there were five different labels, no timeout behavior, and data gaps weren't rolled up into a status. (one status in the brief header, Complete / Partial / Withheld, with a list of reasons; a timeout rule, e.g. at [60 s] return the partial brief); 06 Verification (gaps like missing estimates count toward Partial)
