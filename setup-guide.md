---
title: Setup Guide — Vantage for Jira
layout: default
---

# Setup Guide

This guide covers installing Vantage, the one-time setup by a Jira admin, and where to find each part of the app.

---

## Step 1: Install

Vantage is currently shared by private install link. It is not yet on the Atlassian Marketplace.

1. If your organization blocks apps that are not on the Marketplace, a Jira or organization admin allows Vantage under the organization's app policies.
2. A site admin opens the install link supplied by the app owner and chooses the Jira site.
3. The admin approves the four permissions: `read:jira-work`, `write:jira-work`, `storage:app` and `report:personal-data`.

If you have a sandbox site, install there first.

---

## Step 2: Map your hierarchy (Jira admin)

1. Go to **Jira settings → Apps → Vantage**. The page has four tabs: **Hierarchy**, **Words and context**, **Teams** and **Site agreement**.
2. On the **Hierarchy** tab, choose where to discover from (the whole site, or one project) and press **Discover hierarchy**. Vantage reads your work types and their levels.
3. Under **What each Jira level means to Vantage**, pick a Vantage level for each Jira level (or ignore it), then press **Save mapping**.
4. On the **Words and context** tab, type the words your site uses (for example Feature or Initiative), choose which levels get a context pack, and save.

Team-managed projects keep their own hierarchy, so discover such a project before relying on the site list.

Vantage uses these words everywhere, so your teams see Epic, Feature, Story and Sub-task (or whatever your site calls them).

---

## Step 3: Publish a site agreement (Jira admin)

On the admin page's **Site agreement** tab, press **Start from a suggestion** if you want a starting set, edit the Ready and Done checklists (each has its own tab), then press **Publish version**. Publishing keeps the previous version, and issue panels read the latest one.

The site agreement is used wherever a project, board or team has not published its own.

---

## Step 4: Optional project, team and board agreements

- **Teams:** a Jira admin can create Vantage teams and link them to projects.
- **Project and board agreements:** a project admin opens the project, then the **Vantage** project page, **Agreements** tab.

The most specific agreement wins: team, then board, then project, then site.

---

## Step 5: Sprint capacity

On the project's **Vantage** page, open the **Capacity** tab.

- A project admin chooses the unit: story points, hours, or number of issues.
- Anyone who can edit issues in the project can set each person's standard capacity and override it for one sprint.

---

## Using Vantage on an issue

Open any issue and look for two panels:

- **Vantage readiness** — a summary, then a tab each for the Definition of Ready and the Definition of Done. Each check has a coloured edge: green when met, red when missing, yellow when it needs a person's judgement. Those can be ticked with **Mark met**.
- **Vantage context** — three tabs: **In the pack** (links, notes, spreadsheet text and images for this piece of work), **Add**, and **Draft requirements**. A draft is written to Jira only after you tick the confirmation and press **Write this draft into Jira**.

---

## Removing Vantage

Uninstall from Jira's app management like any other app. See the [Privacy Policy](privacy-policy) for what happens to stored data.
