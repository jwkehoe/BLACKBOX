# Proposal: Executive session report

**Status:** Proposed format, 2026-11-28  
**Reference:** `example-report.docx` in this directory  
**Purpose:** Give an executive a concise view of progress, decisions, blockers, time, and the next action.

## Reader and order

The reader is a founder, sponsor, or business leader. A single-page report should answer, in this order:

1. **Bottom line up front:** what moved and the outcome for the business.
2. **Decision needed:** recommendation, decision owner, and what the decision blocks.
3. **Progress toward executive goals:** a short, readable account of the work and its effect.
4. **Time this session:** project management plus development by component, with a total.
5. **Next:** the immediate action and who needs to act when useful.

Header: project name, report date, report sequence number, and project status. The reference uses the Exotic Problems housemark, navy/gold color system, and boxed sections. Projects can use their own identity while preserving the reading order and clarity.

## Time presentation

Show PM and development in a component-level table with a description and a session total. Attributable thinking time may be included with the appropriate work; do not present an “idle” line to the executive. Preserve the source categories and timing assumptions in the underlying record. Do not automatically relabel every between-turn interval as billable development: an interval can also be a break, interruption, or unrelated activity. Leave uncertain time unallocated until its treatment is established.

## Relation to BLACKBOX

BLACKBOX's append-per-turn session history supplies continuity. The executive report is a concise, separately generated presentation of the relevant session or reporting period; it does not replace the underlying record. Provide project-specific input for goals, milestones, decisions, blockers, time, and brand. A founder-facing update may be prepared when needed; it is distinct from the per-turn C-suite record. The example uses illustrative values and is a format reference, not a historical status report.

## Implementation considerations

- Define report numbering, reporting-period boundaries, and how a later report supersedes an earlier one.
- Derive totals from current session data; repeated snapshots must not be summed as separate work.
- Review status, recommendation, owner, and blocker for accuracy before distribution.
- Keep customer content and private transcripts within the project's existing boundaries.
- Render and inspect generated reports for readable type, stable pagination, and unclipped tables.

This proposal describes a presentation format. It does not change BLACKBOX's current hooks, time capture, report generation, or deployment behavior.
