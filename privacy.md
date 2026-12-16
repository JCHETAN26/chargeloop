# ChargeLoop Privacy Policy

Last updated: December 16, 2026

**Summary:** ChargeLoop runs entirely on Atlassian's Forge platform. It makes no calls outside Atlassian and we, the developers, never receive your data.

## What the app reads
- Jira work items for chargers and the items that block them (status, links, assignee, labels, dates, issue properties).
- Display names and account IDs of the people involved, as Jira shows them to the current user.
- Team membership and open work counts for blocker owners, from Atlassian's Teamwork Graph, read as the current user.
- Jira Service Management requests linked to a charger (driver reports).

## What the app stores
- Visit records, overrides and release notes as Jira issue properties, and comments it posts, in your Jira site.
- An audit log (the last 50 actions per charger: who, what, when) and a connection id in Forge app storage, hosted by Atlassian.
- People are stored as Atlassian account IDs. Names in the history are looked up in Jira when someone views the page. The one exception is reminder comments, which mention the blocker's owner by name, like any Jira mention.
- "Fix released" records in your site's Teamwork Graph. These are visible to everyone on the site and hold the bug key, the release note, the keys of the chargers the fix freed, and the date.

**Text you type is stored as typed.** Visit notes, override reasons and release notes can contain anything a user enters, including names. Release notes are visible to everyone on the site, so please leave personal or confidential details out of them.

## What the app does not do
- No data leaves Atlassian. No analytics, tracking, advertising or third-party services.
- No AI model run by us. The chat experience uses Atlassian Rovo, operated by Atlassian.

## Retention and deletion
Uninstalling the app deletes its Forge app storage. Data written into Jira (comments, properties, links) stays in Jira, under your site's own controls.

## Contact
Open an issue: see [Support](support.md).
