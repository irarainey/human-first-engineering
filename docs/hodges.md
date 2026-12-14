---
title: Hodges
description: >-
  Understand how a change affects your codebase. Hodges explains how edits
  fit together across files so you can check the explanation against the diff.
post_title: Hodges
author1: Human-First Engineering
post_slug: hodges
microsoft_alias: null
featured_image: /hodges-logo.png
categories: []
tags: [code review, branches, pull requests, merge requests]
ai_note: Written with AI assistance.
summary: >-
  How to use Hodges to understand changes made by you, another developer or a
  coding agent, then check what the code actually does.
post_date: 2026-11-29
---

## Hodges

![Hodges logo](/hodges-logo.png)

Hodges helps you understand how your codebase changes, whether the edits
come from you, another developer or a coding agent. When a change
spans several files, it explains how the edits fit together, what behaves
differently and where to look in the diff to check that explanation. You can
start with a pushed branch; you don't need to wait for a review request.

Hodges reads from a connected repository on GitHub.com, GitLab.com or Azure
DevOps Services. It can't see uncommitted changes or commits you haven't
pushed. If a pull request (PR) or merge request (MR) is already open, you can
read the author's description and the team's discussion alongside the diff.

Hodges is **read-only**: it can't edit code, post comments, approve or merge.
To reply to a teammate, open the PR or MR on the repository website. Reviews
send code changes to your chosen model provider, but not the team's posted
comments. To browse a diff without sending code to the model, turn off
automatic reviews before opening the change.

## What Hodges helps you review

- **Your branch before a PR or MR.** Choose **+** beside **Branches** to
  follow a pushed branch. Open it to see what you've changed since it last
  shared a commit with the target. Hodges uses the repository's default
  branch unless you choose another in **Preferences → Repos**. This changes
  the comparison in Hodges, not the target of an open request.
- **The whole change.** Hodges reviews files first, then explains in
  **Overview** what the edits do together. If a PR or MR makes several
  distinct changes, each gets a heading, most important first. Open **Files**
  to check the explanation against the diff. On a PR or MR, **Description**
  also compares the author's title and description with the file reviews.
- **A specific concern.** In **Files**, filter by an exact risk rating or a
  minimum such as **At least Medium**. Hodges remembers this filter for each
  PR or MR. For a serious finding, read the note beside the affected lines.
  Ask about the overview, a reviewed file or
  selected lines; on a PR or MR you can also ask about a reviewed commit.
  You can reopen a saved conversation without another model call.
- **What's new since you last looked.** Sort open requests by recent activity
  or filter by author, risk or your own approval. After a push, Hodges can
  automatically review a branch you follow or the request you're reading.
  You can also review a single commit on a PR or MR, but not on a standalone
  branch.
- **A second opinion.** With **Rubberduck**, up to three models examine the
  same change independently; a lead model brings their findings together.
  Agreement between models isn't evidence that the code works.

## Using Hodges in a review

Suppose your branch changes how an editor saves a draft. Before opening
Hodges, write down what you expect: if the save fails, the draft should still
be there. Push the branch and read its **Overview**. In **Files**, open the
editor diff and find the condition that clears the draft. Select it and choose
**Explain these lines** if you need help tracing the timeout. Then check the
condition yourself. If the test only covers a successful save, try a failed
one and check whether the draft survives.

That is how Hodges fits the [Human-First Engineering framework](./framework.md).
You decide what matters before asking AI, use its explanation to find the code
worth reading, and base your review on what you can demonstrate. If the draft
disappears on your branch, you can fix it before asking for review. On
someone else's request, describe how to reproduce the failure rather than
quoting the tool's rating.

## Get Hodges

Download the Windows app from the [Hodges 1.7.0 release][release], open the
browser address your team provides, or host it yourself with Docker. The
[1.7.0 user guide][guide] covers setup and your first review. To run from
source, see the [developer guide][developer-guide].

Your model choice is independent of where the code lives: use GitHub Copilot,
OpenAI, Anthropic, Azure or a compatible local model through Ollama. You can
set the review length and give the model guidance for all reviews or just one
repository. For example, on a library used by older clients, ask it to flag
changes that would break those clients.

[release]: https://github.com/irarainey/hodges/releases/tag/1.7.0
[guide]: https://github.com/irarainey/hodges/blob/1.7.0/USERGUIDE.md
[developer-guide]: https://github.com/irarainey/hodges/blob/1.7.0/DEVELOPERGUIDE.md
