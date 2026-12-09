---
title: Vantage for Jira
layout: default
---

# Vantage for Jira

**Shared Definitions of Ready and Done, readiness checks, context packs and sprint capacity — inside Jira Cloud.**

Vantage helps teams agree what "ready" and "done" mean, see at a glance whether a piece of work meets that agreement, keep the background for each piece of work in one place, and plan sprints against each person's capacity.

[Setup Guide](setup-guide){: .btn} &nbsp; [Privacy Policy](privacy-policy){: .btn .btn-secondary}

---

## What Vantage does

### Your hierarchy, your words
Vantage reads your site's work types and levels (for example Epic, Feature, Story, Sub-task) and uses your names for them everywhere. A Jira admin confirms the mapping once.

### Definitions of Ready and Done
Publish a Definition of Ready and a Definition of Done for the whole site, a project, a team or a board. Each publish keeps a version, and the previous 25 versions are kept.

### Readiness panel
On each issue, a panel checks the work against the agreement that applies to it and shows what is met and what is missing. Items that need a person's judgement can be ticked by hand.

### Context pack
On the levels you choose, keep links, pasted notes, text read from attached CSV and Excel files, and images from the issue's attachments, all in one panel.

### Draft requirements
Build a draft description, acceptance criteria and child issues from the context pack. Nothing is written to Jira until a person confirms the draft.

### Sprint capacity
Give each person a standard capacity, override it for one sprint when needed, and see each person's load from the issues assigned to them, in story points, hours or issue count.

### Rovo agent (optional)
On sites where Atlassian Rovo is switched on, the Vantage agent can read a context pack and agreements, check readiness, and preview or apply a draft after you confirm.

---

## Security and data

- Runs only on Atlassian Forge. No outside servers, and no data is sent outside Atlassian.
- Every Jira read and write is made as the signed-in person, with their own Jira permissions.
- Writes to Jira happen only after a person confirms.
- Images are not copied; they are shown from the Jira attachment.
- Four permissions requested: `read:jira-work`, `write:jira-work`, `storage:app`, `report:personal-data`.

Full details: [Privacy Policy](privacy-policy).

---

## Requirements

- Jira Cloud, Standard or Premium. On Premium, levels above Epic are supported.
- Atlassian Rovo is optional. Everything except the agent works without it.
- No extra servers, databases or infrastructure.
