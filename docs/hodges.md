---
title: Hodges
description: >-
  Trace a change from the Hodges overview to the code and tests behind it.
  Check the behaviour before you open or review a pull or merge request.
post_title: Hodges
author1: Human-First Engineering
post_slug: hodges
microsoft_alias: null
featured_image: /hodges-logo.png
categories: []
tags: [code review, branches, pull requests, merge requests]
ai_note: Written with AI assistance.
summary: >-
  How to use Hodges to check a change against the diff, test what happens
  and draft a pull or merge request from a reviewed branch.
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
Where the provider reports it, you can see which threads are still open,
resolved or closed.

Hodges is **read-only**. It can draft a PR or MR, but you submit it on the
repository website. Hodges can't edit code, post comments, approve or merge.

Reviews send changed paths and diffs to your chosen model provider, but not
the team's posted comments. To browse a diff without sending code to a model,
turn off **Preferences → Review runs → Automatically review PRs and files**
before opening the change. This setting also applies to branches. Manual
reviews, questions and line explanations still use the model.

## What Hodges helps you review

- **Your branch before a PR or MR.** Choose **+** beside **Branches**, type
  any part of the branch name, select a match and choose **Add**. Open the
  branch to see what you've changed since it last shared a commit with the
  target. Hodges uses the repository's default branch unless you choose
  another in **Preferences → Repos**. This doesn't retarget an open request.
- **The whole change.** Hodges reviews files first. **Overview** then
  compares behaviour before and after the edits, with a heading for each
  distinct change. For a refactor, it explains what moved or was renamed
  and what still works the same way. On a PR or MR, **Description** also
  checks the author's title and description against the file reviews.
- **One behaviour across files.** Expand **Sources** under an overview
  heading. Open a file's diff directly or choose **Follow this change** to
  step through the relevant code, configuration, tests and documentation.
  **Back to overview** returns you to the same heading. If a file you expect
  isn't listed, look for it in **Files**.
- **A specific concern.** In **Files**, filter by an exact risk rating or a
  minimum such as **At least Medium**. Hodges remembers this filter for each
  PR or MR. For a serious finding, read the note beside the affected lines.
  Ask about the overview, a reviewed file or selected lines. On a PR or MR
  you can also ask about a reviewed commit.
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
be there. Push the branch and read its **Overview**.

Under the explanation of the save behaviour, expand **Sources** and choose
**Follow this change**. Find the line that clears the draft. Does it run
after every attempt or only when the save succeeds? Select the condition
and choose **Explain these lines** if you need help tracing it. Use **Next**
to look for a test that checks the draft survives a timeout. Run it yourself.
If the tests only cover successful saves, try a failed one.

That is how Hodges fits the [Human-First Engineering framework](./framework.md).
You decide what matters before asking AI, use its explanation to find the code
worth reading, and base your review on what you can demonstrate. If the draft
disappears on your branch, you can fix it before asking for review. On
someone else's request, describe how to reproduce the failure rather than
quoting the tool's rating.

## Opening a pull or merge request

When the branch review finishes, choose **Create PR…** (**Create MR…** on
GitLab) in the branch toolbar to [draft a request][create-request]. The
button appears when the branch has changes, its overview is up to date and
Hodges has checked that there's no open request from that branch.

Your primary model turns the overview into a title and one to three bullet
points. Hodges opens the provider's form with the source and target branches
selected. GitHub and GitLab fill in both fields; Azure DevOps may leave the
description blank. The link to the form includes the generated text and may
stay in your browser history.

Check the branches and edit the draft to match what you verified. In the
editor example, say how you tested a timeout and what happened to the draft.
Submit the request yourself on the provider's website.

## Get Hodges

Download the Windows installer or portable ZIP from the
[Hodges 2.2.0 release][release]. Both need the Microsoft Edge WebView2
Runtime. To use Hodges in a browser, open the address your team provides
or host it yourself with Docker.

**Upgrading from 1.x on Windows?** The new app can't import your connections,
preferences or saved reviews. If you installed the APPX or Setup EXE, close
and uninstall it before running the 2.x installer. Sign in and reconnect
your repositories. See the [Windows upgrade instructions][upgrade].

The [2.2.0 user guide][guide] covers setup and your first review. For Docker
or running from source, see the [developer guide][developer-guide].

Your model choice is independent of where the code lives: use GitHub Copilot,
OpenAI, Anthropic, Azure or a compatible local model through Ollama. You can
set the review length and give the model guidance for all reviews or just one
repository. For example, on a library used by older clients, ask it to flag
changes that would break those clients.

[create-request]: https://github.com/irarainey/hodges/blob/2.2.0/docs/guide/pull-list.md#open-a-pull-or-merge-request
[release]: https://github.com/irarainey/hodges/releases/tag/2.2.0
[upgrade]: https://github.com/irarainey/hodges/blob/2.2.0/docs/guide/install.md#windows-requirements-and-upgrades
[guide]: https://github.com/irarainey/hodges/blob/2.2.0/USERGUIDE.md
[developer-guide]: https://github.com/irarainey/hodges/blob/2.2.0/DEVELOPERGUIDE.md
