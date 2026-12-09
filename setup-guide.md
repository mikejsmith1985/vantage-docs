---
title: Setup Guide — Vantage for Jira
layout: default
---

# Setup Guide

This guide covers installing Vantage, the one-time setup by a Jira admin, and where to find each part of the app.

---

## Step 1: Install

Vantage is shared by private install link and is not on the Atlassian Marketplace.

1. If your organization blocks apps that are not on the Marketplace, a Jira or organization admin allows Vantage under the organization's app policies.
2. A site admin opens the install link supplied by the app owner and chooses the Jira site.
3. The admin approves the four permissions: `read:jira-work`, `write:jira-work`, `storage:app` and `report:personal-data`.

If you have a sandbox site, install there first.

---

## Step 2: Map your hierarchy (Jira admin)

1. Go to **Jira settings → Apps → Vantage**.
2. Press **Discover hierarchy**. Vantage reads your work types and their levels.
3. Check the suggested levels and the words used for each, change anything that is wrong, and save.

Vantage uses these words everywhere, so your teams see Epic, Feature, Story and Sub-task (or whatever your site calls them).

---

## Step 3: Publish a site agreement (Jira admin)

On the same admin page, publish a site-wide Definition of Ready and Definition of Done. Vantage suggests a starting set that you can edit before publishing.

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

- **Vantage readiness** — what the applicable Definition of Ready and Done says, and what is met.
- **Vantage context** — links, notes, spreadsheet text and images for this piece of work, and the draft builder.

---

## Removing Vantage

Uninstall from Jira's app management like any other app. See the [Privacy Policy](privacy-policy) for what happens to stored data.
