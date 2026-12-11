---
title: Privacy Policy — Vantage for Jira
layout: default
---

# Privacy Policy

**Effective date:** December 9, 2026
**Last updated:** December 11, 2026
**App:** Vantage for Jira (Atlassian Forge)
**Developer:** Mike Smith
**Contact:** mikejsmith1985@yahoo.com

---

## 1. Overview

Vantage for Jira ("Vantage", "the app") is an Atlassian Forge app. It adds shared Definitions of Ready and Done, readiness checks on issues, a context pack for each piece of work, sprint capacity per person, and an optional Rovo agent.

Vantage runs only on Atlassian's Forge platform. It has no servers of its own, no remote backend, and it does not send data to any host outside Atlassian. This policy explains what Vantage reads, what it stores, where, and for how long.

---

## 2. Jira data Vantage reads

Every Jira request Vantage makes is made **as the person using it** (Forge `asUser()`). Jira applies that person's own permissions, so Vantage can never show or change more than the person could in Jira itself.

Vantage reads:

- projects, work types and the work type hierarchy, and fields — to map the site's levels (for example Epic, Feature, Story, Sub-task);
- the person's own Jira permissions — to decide whether they may change Vantage settings;
- issues and their child issues — to check readiness and to show context;
- issue attachments — to read text from CSV and Excel files a person adds to a context pack, and to show an image when someone presses **Show image**;
- sprints and assignees, found through ordinary issue search — for the Capacity tab;
- the app's licence status, which Atlassian's Forge platform passes to the app with each request.

## 3. Jira data Vantage writes

Vantage writes to Jira **only after a person ticks a confirmation**:

- it updates an issue's description and acceptance criteria. Criteria go in the site's acceptance criteria field when it has one; otherwise, or if Jira refuses that field, they go in the description under an "Acceptance criteria" heading;
- it creates child issues from a confirmed draft (at most 15 at a time), labelled `vantage-draft`.

Vantage does not delete issues, change workflow status, or add comments.

---

## 4. What Vantage stores

Vantage's own data is kept in **Forge app storage**, which Atlassian hosts and keeps separate for each installation. Jira content stays in Jira.

| Data | Where | How long |
| --- | --- | --- |
| Hierarchy mapping, chosen words, discovery snapshot | Forge app storage | Until an admin changes it, or the app is uninstalled |
| Agreements (Definitions of Ready and Done), plus the previous 25 versions | Forge app storage | Until changed or uninstalled. Older versions are removed as new ones are published |
| Vantage teams (name and project keys) | Forge app storage | Until an admin deletes the team, or the app is uninstalled |
| Context packs (up to 40 items each): link URLs, pasted notes, text read from attached CSV and Excel files (up to 20,000 characters per file), image descriptions | Forge app storage | Until a person removes the item, or the app is uninstalled |
| Images | Not copied. They stay attached to the Jira issue and are loaded from Jira, as the viewer, when someone presses Show image | Jira's own retention |
| Manual readiness ticks and capacity numbers | Forge app storage | Until changed or uninstalled |
| Descriptions and child issues written after confirmation | Jira | Jira's own retention |

Small image copies saved by versions of Vantage before December 2026 remain in app storage until their context item is removed or the app is uninstalled.

Vantage stores no passwords, API tokens or other credentials.

---

## 5. Personal data

Vantage stores:

- the Atlassian account ID of whoever saved the hierarchy, published an agreement, ticked a readiness check, added a context item, or saved capacity;
- each person's capacity numbers, keyed by account ID;
- the display name of each person on a capacity table, so that a person with no work in a sprint still has a name.

Vantage never stores email addresses and does not ask Jira for permission to read user profiles.

**Weekly privacy check.** As Atlassian's [user privacy guidelines](https://developer.atlassian.com/platform/forge/user-privacy-guidelines/) require, once a week Vantage sends the account IDs it has stored to Atlassian's personal-data reporting service. When Atlassian says an account is closed, Vantage replaces that account ID with an erased marker and removes the person's capacity numbers and stored name. When Atlassian says an account has changed, Vantage forgets the stored display name. The check records and logs counts only, never account IDs.

---

## 6. Sharing

Vantage does not sell, rent or share data with anyone. It makes no calls to hosts outside Atlassian. There is no analytics or tracking code.

**Rovo.** If Atlassian Rovo is switched on for your site, Vantage's Rovo agent can read a context pack, agreements and readiness results for an issue the person can see, and preview or apply a draft after the person confirms. Conversations with Rovo are handled by Atlassian under Atlassian's own terms. Vantage itself does not call any AI model, and it never passes image contents to Rovo, only text and image descriptions.

---

## 7. Security

- **Acts as the user.** Every Jira read and write uses the signed-in person's own permissions.
- **Permission checks.** Changing the hierarchy, teams or the site agreement needs Jira's Administer permission. Project and board agreements need project admin. Context packs, readiness ticks and capacity numbers need permission to edit issues in that project. These are checked on Atlassian's servers on every request.
- **Confirmed writes only.** Writing a draft to Jira is refused unless the person has confirmed it.
- **No outside access.** Links saved in a context pack must start with `http` or `https`.
- **Platform protections.** Storage, encryption and isolation between installations are provided by Atlassian Forge.

---

## 8. Uninstalling

When Vantage is uninstalled, Atlassian handles its stored data under the Forge [hosted storage data lifecycle](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/): the installation's app storage is soft-deleted and then removed after Atlassian's retention period. Vantage does not keep a copy anywhere else. Anything Vantage wrote into Jira (descriptions and child issues) stays in Jira, like any other edit.

---

## 9. Your choices and requests

- Admins can change or remove settings, agreements and teams in Vantage at any time.
- Anyone who can edit an issue can remove items from its context pack and clear readiness ticks.
- Uninstalling Vantage removes its app storage as described above.

For any other request about data Vantage holds, contact **mikejsmith1985@yahoo.com**.

---

## 10. Children

Vantage is a business tool for Jira Cloud sites. It is not intended for children under 16.

---

## 11. Changes to this policy

If Vantage's data handling changes, this page will be updated and the "Last updated" date above will change.

---

## 12. Contact

**Email:** mikejsmith1985@yahoo.com
