---
name: artefact-checklist
description: Publish the findings of a discovery session (an audit, a review, a report, a bug hunt, a list of opportunities) as a private Claude artifact where every item has a numeric reference and can be ticked to strike it off. Use when asked to "put this in an artifact so we can strike items off", for an "artefact checklist" or a "findings checklist", or when a review ends in a list of items to work through over several sessions. Not for a plan of work inside one session (use the task list) and not for a dashboard of figures.
argument-hint: "[what to list, or the artifact to update]"
---

Turn what a session found into one page the owner can work down: every item
numbered, each with its evidence and its fix, each with a tick box that
strikes it off and saves.

This skill publishes a page. It changes no code and fixes none of the items.

## 1. Gather the items

Take the items from the session's own findings, not from memory of them: the
figures, URLs and file paths already read. An item is one thing that can be
done or decided on its own. Split an item that needs two decisions; merge two
that one change fixes.

Each item has:

- `title`: the finding in one line, in plain words.
- `what`: what is wrong or possible, one or two sentences.
- `evidence`: the number or observation that shows it, with its date or
  period. If something was not verified, say so here.
- `fix`: what to do, who decides (the owner, or a code change and in which
  repo), and its size in session time or files. Never in human developer
  time.
- `links`: every page, report, admin screen or file the item names, as
  `["label", "https://…"]`. Only `https://` links are drawn. Look ids up
  rather than guessing an address; leave a link out if it cannot be checked.

Group items into two to four sections, ordered as the owner asked (or by
what is most broken first). Within a section, largest effect first.

## 2. Number them

Numbers run 1, 2, 3 … across the whole page and do not restart per section.
They are how the owner names an item in chat ("do 4", "strike off 7").

On a later update of the same artifact the numbers never move: a finished
item is struck off and stays, a dropped item is struck off with the reason in
its `what`, and a new item takes the next free number, whatever section it
joins.

## 3. Build the page

Copy `template.html` from this skill's folder to a new folder in the
session's scratchpad as `index.html`, then change only:

- the `<title>` in the head, and
- the JSON in `<script id="state">`: `title` (the same words as the
  `<title>`, a short noun phrase), `eyebrow`, `lede`, `footer`, `facts` (up
  to four headline figures, or an empty list), `sections`, `items`, and
  `done` (empty on a new page).

Leave the styles and the app script as they are: the page rebuilds itself
from those two blocks each time a tick is saved. In the JSON, write `<` as
`<`.

`done` maps an item's number to the date it was struck off, as text
(`{"3": "6 Dec 2026"}`). To strike an item off from chat, add it there.

## 4. Publish

1. Call the artifacts server's `guide` with topic `pages` if this session has
   not read it.
2. Publish `index.html` with `publish_files`, a `title` and the icon
   `checklist`.
3. Declare the capability that lets a tick save: `declare_capabilities` with
   the new artifact's slug, the version just returned, and
   `{"artifact": {}}`. Without it the page shows but no tick is kept.

To update an existing checklist, read it first (`read_artifact`), keep its
`done` map and its numbers, and republish with its slug and current version.
Ticks made on the page are new versions, so always read before writing or
the owner's ticks are lost.

## 5. Report

Give the link, say the page is private until shared, give the range of
numbers per section, and name anything on the page that is a guess or was
not verified.
