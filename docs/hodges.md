---
title: Hodges
description: >-
  A read-only AI review tool for GitHub, Azure DevOps and GitLab. Follow a
  change across files and find the lines you need to check for yourself.
post_title: Hodges
author1: Human-First Engineering
post_slug: hodges
microsoft_alias: null
featured_image: /hodges-logo.png
categories: []
tags: [code review, pull requests, merge requests]
ai_note: Written with AI assistance.
summary: >-
  How to use Hodges to understand a pull or merge request, investigate a risk
  in the diff and check what changed after the next push.
post_date: 2026-11-29
---

## Hodges

![Hodges logo](/hodges-logo.png)

Hodges is a code review application in the Human-First Engineering toolkit.
You can [install it on Windows or use it in your browser](#get-hodges).
It uses AI to help you understand pull requests on GitHub and Azure DevOps
and merge requests on GitLab.

When a coding agent edits several files at once, it can be hard to tell what
changes for the person using the software. Hodges explains the difference and
points you to the code behind it.

Hodges is **read-only**. You can read the team's discussion alongside the diff;
Hodges doesn't send posted comments to the model. To reply, request changes,
approve or merge, go to the repository. Hodges cannot edit the code for you.

## What Hodges helps you review

- **The whole change.** The **Overview** explains how the edits fit together.
  When a behaviour spans files, a guided walkthrough can take you from a caller
  to the implementation or test. The **Description** tab checks whether the
  author's title and description match what the files show.
- **A specific concern.** File risk ratings help you choose where to spend
  time. A note beside the affected lines explains what might go wrong. Ask
  about the whole request, a commit, a file or just the lines you've selected.
  You can return to a saved conversation without starting again.
- **What's new since you last looked.** Sort open requests by recent activity
  or time open, or filter by author, risk or your own approval. A saved review
  shows which commit it covers. After a push, you can review just the new
  commit or let Hodges refresh the open request's overview automatically.
- **A second opinion.** With **Rubberduck**, up to three models examine the
  same change independently;
  a lead model brings their findings together. Agreement between models isn't
  evidence that the code works.

## Using Hodges in a review

Suppose a pull request changes how an editor saves a draft. Before opening
Hodges, write down what you expect: if the save fails, the draft should still
be there. Use the walkthrough, if one is available, to find the code that
clears the editor. Select those lines and ask whether a timeout reaches them.
Then read the condition yourself. If the test only covers a successful save,
try a failed one and check whether the draft survives.

That is how Hodges fits the [Human-First Engineering framework](./framework.md).
You decide what matters before asking AI, use its explanation to find the code
worth reading, and base your review on what you can demonstrate. If the draft
disappears, your review comment can describe what happened and how to repeat
it, rather than quoting a rating from the tool.

## Get Hodges

The [Hodges user guide](https://github.com/irarainey/hodges/blob/main/USERGUIDE.md)
covers the Windows app and the browser version hosted with Docker. Your model
choice is independent of where the code lives: you can use GitHub Copilot,
OpenAI, Anthropic, Azure or a compatible local model through Ollama. You can
also set the review length and ask the model to focus on a concern such as
compatibility. To run Hodges from source, see
[Hodges on GitHub](https://github.com/irarainey/hodges).
