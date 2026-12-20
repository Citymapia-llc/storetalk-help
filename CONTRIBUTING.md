# Contributing to StoreTalk Help

## How to add or update an article

Each article is a single MDX file. Edit the file directly — standard Markdown works,
plus the Mintlify components below for callouts and steps.

### File locations

| Section | Folder |
|---------|--------|
| Getting Started | `getting-started/` |
| Knowledge Base | `knowledge-base/` |
| AI Staff | `ai-staff/` |
| Inbox | `inbox/` |
| Contacts & CRM | `contacts/` |
| Sales Pipeline | `pipeline/` |
| Campaigns | `campaigns/` |
| Team & Roles | `team/` |
| Billing | `billing/` |
| Consultant Guide | `consultants/` |

### Article frontmatter

Every MDX file must start with:

```mdx
---
title: "Article title"
description: "One-line summary shown in search results."
---
```

### Mintlify components

```mdx
<Tip>Green tip box — use for helpful shortcuts.</Tip>

<Warning>Yellow warning box — use for things that can't be undone.</Warning>

<Note>Blue info box — use for neutral context.</Note>

<Steps>
  <Step title="Step one">Content</Step>
  <Step title="Step two">Content</Step>
</Steps>

<CardGroup cols={2}>
  <Card title="Do" icon="check" color="#1a7f5a">- Item</Card>
  <Card title="Don't" icon="xmark" color="#e8294a">- Item</Card>
</CardGroup>
```

### Adding a new article

1. Create the MDX file in the right folder
2. Add it to the `navigation` array in `mint.json` under the correct group
3. Commit and push
4. Trigger a manual deploy in the Mintlify dashboard (until auto-deploy webhook is configured)

### Adding a new section

1. Create a new folder
2. Add MDX files inside it
3. Add a new `{ "group": "...", "pages": [...] }` entry in `mint.json`

## How to add a "What's new" entry

The public change log is `changelog.mdx` (help.storetalk.app/changelog). Store owners, the
sales and support team and QA all read it, so it has to be easy for a non-technical person.

**When:** one entry for each production release (a merge to `master` in Core or Apps). If Core
and Apps go out on the same day, write one entry for both. Add it in the same week, while the
release PR is fresh. Nothing goes in before it is live in production.

**Where:** add a new `<Update>` block at the **top** of `changelog.mdx`, above the last one.
Leave only blank lines between `<Update>` blocks.

```mdx
<Update label="December 21, 2026" description="Order chat, refunds and WhatsApp alerts" tags={["Online Store", "Campaigns"]}>

## Online Store

- **Chat with your customer about an order.** Open an order and tap **Chat**.

## Campaigns

- **Number health.** **Campaigns → Number health** lists numbers that keep failing.

</Update>
```

- `label` is the release date in India time, written as `Month D, YYYY`. Keep this exact
  format and keep each label unique: the page groups entries by month only when every label
  is a date, and the label is also the link to that entry.
- `description` is a short title: the two or three biggest things, in plain words.
- `tags` are the products touched. Use the same names every time so the filter works:
  `Online Store`, `Restaurant`, `BookingPro`, `Campaigns`, `Inbox and dashboard`,
  `WhatsApp setup`, `Billing`, `Business app`.
- Inside, use one `##` heading per product, in that same order.

**Only what stores can use today**

- Include a feature only when it is confirmed working for stores in production.
- No setup conditions, admin switches or "not yet verified" notes on the page. Those are
  developer-level messages and do not belong on a page store owners read.
- If a feature depends on a switch, a setting the StoreTalk team has to make, or a check that
  has not been done, leave it out until it is confirmed. If in doubt, leave it out.

**How to write each line**

- Say what the reader can now do, and where to find it: **Settings → Payments**, the order
  page, **Campaigns → Insights**. Use the exact words shown on the screen, in bold.
- Plain, short sentences. Many store staff are older or read English as a second language.
- No PR numbers, QA numbers, code words or internal names (API, SDK, webhook, migration,
  Redis, tenant, WABA). Say "store", "your number", "notification".
- Link to the help article when there is one.
- Group small fixes into one line ("Many smaller fixes to…"). Leave out anything only the
  StoreTalk team sees: admin pages, monitoring, security internals, developer changes.

**Source:** the release PR (`stage → master`) in `Gm.WhatsAppManager` and `StoreTalk.Apps`
and the PRs it lists. `gh pr view <number>` in each repo.

**Before you open the PR:** check that every link in the entry opens a real page, and that
the top of the page still starts with the newest date.

## Logos and favicon

Logos are hosted on Cloudflare R2 at `media.storetalk.app/help/` — do NOT edit via
the Mintlify dashboard logo uploader (it will break). To update logos:

```bash
npx wrangler r2 object put storetalk-media/help/storetalk-light.svg \
  --file logo/storetalk-light.svg --content-type "image/svg+xml" --remote

npx wrangler r2 object put storetalk-media/help/storetalk-dark.svg \
  --file logo/storetalk-dark.svg --content-type "image/svg+xml" --remote
```
