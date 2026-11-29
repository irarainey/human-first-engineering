---
title: Hodges
description: A read-only tool for understanding pull requests before you approve them.
post_title: Hodges
author1: Human-First Engineering
post_slug: hodges
microsoft_alias: null
featured_image: /hodges-logo.png
categories: []
tags: [code review, pull requests]
ai_note: Written with AI assistance.
summary: How to use Hodges to understand a change and check it for yourself.
post_date: 2026-11-29
---

## Hodges

![Hodges logo](/hodges-logo.png)

Hodges is a read-only tool that helps you understand a pull request on GitHub
or Azure DevOps. When a coding agent changes several files at once, it can be
hard to see what those edits mean for the person using the software. Hodges
explains the change and lets you ask questions about specific lines. It cannot
edit the code, post review comments, approve the change or merge it.

## Using Hodges in a review

Suppose a pull request changes how an editor saves a draft. Before opening
Hodges, write down what you expect: if the save fails, the draft should still
be there. Then ask Hodges to help you trace the failure path, from the save
request to the code that clears the editor. Read those lines in the diff and
try a failed save. Does the draft survive?

That is how Hodges fits the [Human-First Engineering framework](./framework.md).
You decide what matters before asking AI, use its explanation to find the code
worth reading, and base your review on what you can demonstrate. If the draft
disappears, your review comment can describe what happened and how to repeat
it, rather than quoting a rating from the tool.

## Get Hodges

[Hodges on GitHub](https://github.com/irarainey/hodges) has the source code
and instructions for running it with Docker, from source or as a Windows app.
The [Hodges user guide](https://github.com/irarainey/hodges/blob/main/USERGUIDE.md)
walks you through connecting a model, adding a repository and opening your
first pull request.
