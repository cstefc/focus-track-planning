# Focus Track – Planning

This repository holds the **planning, design and decisions** for Focus Track, kept separate from the code.

| Repository | What lives there | How it's made |
|---|---|---|
| [focus-track-ui](https://github.com/cstefc/focus-track-ui) | React frontend | AI-assisted development, fully owned by me |
| [focus-track-api](https://github.com/cstefc/focus-track-api) | Spring Boot backend | AI-assisted development, fully owned by me |
| **focus-track-planning** (this repo) | Roadmap, sprint plans, mockups, decisions, learning notes | AI-enhanced planning, co-authored with Claude |

## How I use AI

I use AI throughout this project, because working effectively with AI tools is part of being a developer today.
The way I use it differs between planning and code:

**Planning (this repo) is AI-enhanced.** Claude is a sparring partner to shape the roadmap, scope issues, review
usability and collect learning resources. That work is shared, so commits and issues that Claude helped write carry
a `Co-Authored-By: Claude` line.

**Development (the code repos) is AI-assisted, with full ownership.** I use tools like Claude Code while building,
but every line that gets committed is mine: I review it, understand it, can explain it and take responsibility for
it, exactly as if I had typed it myself. That's why code commits carry my name only.

Focus Track is a personal development project, and AI makes it a better one. I use it to learn faster, not to skip
the learning: it gives me more room to focus on architecture, structure and design, and to build a deeper
understanding of how the underlying mechanisms work.

## Why a separate planning repo?

- Planning and design decisions are kept in the open.
- The code repositories stay focused on the product and its history.
- All issues and milestones live here; pull requests in the code repositories link back to them.

## How planning works

- **Milestones are outcomes.** Each sprint is described as something I can do in the app once it's done
  ("I can plan my day and log how it went"), not as a list of features.
- **Issues are workflow slices.** Each issue makes one step of a user workflow work end to end, with a clear
  *why*, a bounded scope and a "done when".
- **Plan one sprint ahead, not more.** Only the next sprint is worked out in detail; everything further out stays a
  short direction.
- **No deadlines.** Focus Track is a side project next to my job as a developer, built mostly on weekends.
  Progress over pressure.
- **Issues are approved before they're created.** Each issue is linked to the pull requests that implement it, in
  either code repository.

## Structure

```
README.md            this file
ROADMAP.md           current and next outcome, plus longer-term directions
.github/             issue template used when creating new issues
design/              mockups and usability notes
decisions/           short records of important decisions and why they were made
```

## The issue template

Every issue planned here follows the same shape. GitHub prefills it when you open a new issue:

```
## TL;DR
One or two lines on what this issue delivers, so it's clear at a glance.

## Why
The problem it solves for the user (or for the project) and why it matters now.

## Workflow
The steps a user goes through that this issue makes possible, e.g.
"open planning → pick a step → schedule it → see it in my day".

## Scope
In:  what this issue covers.
Out: what it deliberately leaves for later or for another issue.

## Tasks
- [ ] The concrete pieces of work, small enough to tick off one by one.

## Done when
- [ ] Observable results that prove it works, including tests and docs.

## Learning topics & sources
- Topics worth understanding while working on this, with links to docs,
  guides or articles to read up on (now or later).

## Pull requests
- Links to the pull requests in focus-track-api and focus-track-ui that
  implement this issue.
```
