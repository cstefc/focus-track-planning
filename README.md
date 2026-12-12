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
- Issues in the code repos are generated from the approved plans in this repo.

## How planning works

- **Milestones are outcomes.** Each sprint is described as something I can do in the app once it's done
  ("I can plan my day and log how it went"), not as a list of features.
- **Issues are workflow slices.** Each issue makes one step of a user workflow work end to end, with a clear
  *why*, a bounded scope and a "done when".
- **Plan one sprint ahead, not more.** Only the next sprint is worked out in detail; everything further out stays a
  short direction.
- **No deadlines.** Progress over pressure.
- **Changes go through pull requests.** Issue drafts are markdown files in `sprints/`; once a pull request is
  merged, a GitHub Action creates or updates the matching issues in the code repositories.

## Structure

```
README.md            this file
ROADMAP.md           current and next outcome, plus longer-term directions
templates/           issue template used for the code repos
sprints/             one file per sprint with the outcome and the drafted issues
design/              mockups and usability notes
decisions/           short records of important decisions and why they were made
```

## The issue template

Every issue planned here follows the same shape: **TL;DR → Why → Workflow → Scope (in/out) → Tasks → Done when →
Learning topics & sources**. See [`templates/issue.md`](templates/issue.md).
