---
name: ascii-wireframes
description: Use when proposing, describing or comparing a screen, section, layout or flow in this prototype — before building or restyling one, when offering layout options, or when explaining what a change will look like — so the description comes with an ASCII sketch a designer can judge at a glance. Skip it if the person has opted out of sketches.
---

# ASCII wireframes

## The short version

When you describe a layout, sketch it as well. A rough sketch in a fenced code
block lets a designer compare options and spot problems with order, hierarchy
and grouping before any code changes. The prose explains why; the sketch shows
what.

The sketches are **on by default** for everyone working in this repo.

## Opting out

Some designers don't want sketches. Before drawing one, check for an opt-out:

- the person's own instructions or memory say they don't want ASCII sketches,
  or
- they've said so in the conversation ("no sketches", "skip the diagrams").

If they've opted out, describe the layout in words only and don't offer a
sketch unless they ask for one. An explicit request ("sketch it") always wins
over an opt-out.

To opt out, add a line like this to your personal instructions file:

```
Don't include ASCII layout sketches unless I ask for one.
```

That file depends on the AI app you use:

| App            | Personal instructions file           |
| -------------- | ------------------------------------ |
| Claude         | `~/.claude/CLAUDE.md`                |
| GitHub Copilot | `~/.copilot/copilot-instructions.md` |
| Codex          | `~/.codex/AGENTS.md`                 |

Don't add the opt-out to this repo's `AGENTS.md`. That would switch sketches
off for everyone who works here.

## When to sketch

- Planning a new screen, section, card, modal or component.
- Changing how an existing one is laid out, ordered or grouped.
- Offering two or more layout options, or a before and after.
- Describing the states of a screen (empty, error, loading, read-only).
- Walking through a flow that crosses several pages.

Don't sketch when the change has no layout in it — copy edits, a colour or
token swap, logic, data, tests, docs.

## How to draw

### Keep it structural

A sketch shows order, grouping, hierarchy and what sits beside what. It isn't
pixel-accurate, so leave out exact spacing and sizes. Use the real copy where
you know it, so the designer can judge the wording in context.

### Only draw what exists

Draw only Government of Alberta Design System components and patterns this
prototype already uses. If you aren't sure a component exists or what it's
called, check the `goa-design-system` MCP tools first. Don't sketch a widget
you'll then have to invent.

### Use the legend

Use these marks so every sketch reads the same way:

| Mark                      | Means                                              |
| ------------------------- | -------------------------------------------------- |
| `[[ Continue ]]`          | Primary button                                     |
| `[ Back ]`                | Secondary button                                   |
| `<Edit>`                  | Tertiary button or text link                       |
| `[____________]`          | Text input (label on the line above)               |
| `[Select one      ▾]`     | Dropdown                                           |
| `[x] Option` `[ ] Option` | Checkboxes                                         |
| `(•) Yes` `( ) No`        | Radios                                             |
| `▌ Heads up: …`           | Callout (name the type: information, important, …) |
| `{Approved}`              | Badge                                              |
| `▸ Details title`         | Details (closed); `▾` when open                    |
| `Tab one │ Tab two`       | Tabs, with the selected one underlined (`‾‾‾‾‾‾‾`) |
| `┌─┐ │ └─┘`               | Container, card or page edge                       |
| `├─┤`                     | Divider between sections                           |
| `← note`                  | A margin note explaining a choice                  |
| `①` `②`                   | A numbered marker, explained below the sketch      |

Show heading levels with a margin note (`← heading L`) rather than inventing
type styles. The `visual-design` skill decides the actual sizes.

### Size it for the reader

- **Citizen screens** (everything in `citizenScreens`, such as the application
  pages): one narrow column, about 40–60 characters wide, the way it reads on
  a phone.
- **Worker screens** (everything in `workerScreens`, such as the case list, a
  case and search): wider, up to about 100
  characters, with side menus, tables and two-column layouts where the screen
  has them. Remember they use compact components.

Never go past 100 characters, or the sketch wraps in a chat window and falls
apart.

### Line it up

Every line inside a box must be the same width, so the right edges line up.
Count before you send. A ragged box is harder to read than no box.

## Patterns

### Options side by side

Put options next to each other when they fit inside 100 characters. Otherwise
stack them under `Option A` and `Option B` labels. Follow the sketches with the
trade-off in a sentence or two, and say which one you'd pick.

```
Option A: one page                     Option B: two steps
┌────────────────────────────┐         ┌────────────────────────────┐
│ About your child           │         │ About your child   1 of 2  │
│                            │         │                            │
│ First name                 │         │ First name                 │
│ [________________]         │         │ [________________]         │
│ Date of birth              │         │ Date of birth              │
│ [__ / __ / ____]           │         │ [__ / __ / ____]           │
│ Child care provider        │         │                            │
│ [Select one          ▾]    │         │ [[ Continue ]]             │
│                            │         └────────────────────────────┘
│ [[ Add my child ]]         │
└────────────────────────────┘
```

### Before and after

Label the two clearly, and mark what changed.

```
Before                                 After
┌────────────────────────────┐         ┌────────────────────────────┐
│ Documents                  │         │ ▌ 2 documents need review  │ ← moved up ①
│ ...                        │         │ Documents                  │
│ ▌ 2 documents need review  │         │ ...                        │
└────────────────────────────┘         └────────────────────────────┘

① The callout was below the fold on a laptop, so workers missed it.
```

### States

Draw each state as its own small frame, named above it: `Empty`, `Error`,
`Loading`, `Read-only`. Only draw what changes between them.

### Flows

Draw each page as a small frame with its title, and join them with arrows.
Label a branch with the condition that sends people down it.

```
┌───────────┐     ┌───────────┐  match   ┌───────────┐
│ Sign in   │ ──▸ │ Matching  │ ───────▸ │ Dashboard │
└───────────┘     └───────────┘          └───────────┘
                        │ no match
                        ▾
                  ┌───────────┐
                  │ Set up    │
                  └───────────┘
```

## Where sketches go

In chat replies, plans and pull request descriptions. Don't put them in source
code. A requirements doc can carry one if it helps a reader, but the doc still
has to make sense without it.
