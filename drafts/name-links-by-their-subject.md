---
title: "A Pull Request Number Is Not a Name"
published: false
description: Put every link on a phrase that says what the item is about, and name it again in every message. With a rule for your coding agents and a small test of it.
tags: [ai, claude, productivity, writing]
date: 2026-12-22
cover_image:
canonical_url: https://github.com/sadjow/articles/blob/main/drafts/name-links-by-their-subject.md
---

One of my coding agents sent me a reply that mentioned the same pull request four times. Every mention was a link, and every link had the same text: a number, like `#357`.

The links worked. I still had to remember what the number stood for, and I work on many things in parallel.

So I changed the rule that my agents follow. Every link goes on a short phrase that says what the item is about, and every message names the item again, even if an earlier one already did.

## What the number costs

Here is an invented example, taken from the test I describe below. An agent reports on a storefront project and asks for one step:

```markdown
1. Merge [#357](https://github.com/acme/storefront/pull/357), or tell me to.
```

To act on that line, you need to know what `#357` changes. The answer is somewhere else: earlier in the reply, in a previous message, or behind the link. This is the same step, written under the new rule:

```markdown
1. Merge the [image caching change](https://github.com/acme/storefront/pull/357), or tell me to merge it.
```

Now the line answers the question itself.

The number is enough for the agent, because the whole thread is in its context. The reader is the one who left and came back.

## Why a name works better

**Readers scan links.** Nielsen Norman Group's [link writing guidelines](https://www.nngroup.com/articles/writing-links/) say that people mostly look at the first 2 words of a link, based on its eyetracking research. One of its examples replaces the link text `33 percent` with `Silver Spring's shares are down 33 percent`. A bare pull request number has the same problem as that bare percentage.

**Busy readers skim.** In a [busy readers interview](https://news.harvard.edu/gazette/story/2023/10/tips-on-how-to-connect-with-people-who-dont-have-time-to-read) with the Harvard Gazette, behavioral scientist Todd Rogers says that "our readers are not reading what we write carefully." The [Writing for Busy Readers checklist](https://www.mma.org/wp-content/uploads/2026/01/Writing-for-Busy-Readers-6-Principles.pdf) (PDF), from his book with Jessica Lasky-Fink, asks writers to make key information immediately visible and to minimize the attention that a response requires.

**Returning to a task has a cost.** The introduction to a [task interruption study](https://pmc.ncbi.nlm.nih.gov/articles/PMC10896823/) summarizes earlier findings: people typically need more time to complete an interrupted task, and they make more errors. One explanation it describes is that the goal of the paused task fades from memory and has to be reactivated. That research is not about pull request numbers in a chat. Applying it here is my inference: a name helps me pick the task up again, and a number asks me to do that work first.

Accessibility guidance points the same way, with a limit. The W3C page on [link purpose in context](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html) recommends link text that makes sense without additional context whenever possible. The criterion it explains, WCAG 2.4.4, also accepts a description in the same sentence, so a number beside its description can pass. My argument is about usability, not conformance.

## My old rule already asked for this

My agents read a shared instruction file, `AGENTS.md`. It already told them to put each link on a short phrase that says what the work is. It did not say that a number is not a name, or that each message must name the item again.

To compare the wordings, Claude Opus 5.6 at high effort wrote the next reply in one invented thread, whose earlier replies already used number-only links. The table counts the replies in which the first link to a pull request had only a number as its text:

| Instructions | Number-only first link |
| --- | --- |
| Old rule, in an earlier version of my instructions with more guidance on wording | 5 of 20 replies |
| Old rule alone | 20 of 20 replies |
| New rule | 0 of 12 replies |
| New rule, installed in my real setup | 0 of 6 replies |

This is a small test: one scenario, one model, few runs. Codex and Cursor were not tested. The earlier version differed in two places: it had a general section on precise wording, and a broader rule about keeping identifiers out of text that readers see. The new rule also changed several phrases at once. The test cannot say which of these differences mattered most.

The old rule did not leave readers with nothing, either. The first number often stood next to a description, and the later mentions, like the merge step above, were the number alone.

The earlier replies seem to matter. When the model started from a summary of the same work, without those replies, the old rule produced no number-only pull request links in a handful of runs. My reading is that the model continued the shorthand it found in the conversation. If so, one careless reply can set the style for the rest of the thread.

My own threads show the habit outside a test. From December 1 to 22, 2026, the final replies from my agents contained about 3,270 first mentions of a GitHub pull request or issue, counting each item once per reply. About 39% of them were number-only links, some with a description beside the link. In about 41% of those number-only cases, an earlier reply in the same thread had already named the item. A pattern-matching script did the sorting, so treat these figures as approximate.

## The rule to paste

This is the line as tested, with line breaks added. Put it in the instruction file that your agents read, such as `AGENTS.md` or `CLAUDE.md`:

```text
- link every remote resource you mention, including a pull request, issue,
  commit, comment, review, CI run, or document, in markdown on a short phrase
  that says what it is about, such as `[updated the devenv inputs](<url>)`.
  I follow many tasks at once and do not remember numbers: name each item
  again in every message, even when an earlier one named it, and never use a
  bare `#147`, `PR #147`, or hash as link text. Add the identifier only when
  readers need it to search. When a tool returns only an identifier, look up
  the resource's stable URL or build it from the service's permalink format,
  never a signed or expiring URL; if no URL can be found, say so next to the
  identifier
```

Replace the example with one from your own work (devenv is the tool I use for development environments). The [link rule commit](https://github.com/sadjow/home-manager/commit/7ae1acc087d974074b7c17ca0fbba53baf586f10) in my public configuration shows the old and new wording side by side.

The same rule applies to messages that people write. Before you send a status update or a review request, read only the link text. If it does not say what each item is about, rewrite it, and put the subject first. `Image caching change` gets there sooner than `change that makes product images cacheable for a year`.

## When the number should stay

- **Commands and code.** `gh pr checkout 357` needs an identifier, not a description.
- **Search.** If the reader must find the item in a log or another tool, put the identifier after the name: `[image caching change](<url>) (#357)`.
- **Quoted text.** A commit message or tool output keeps whatever it says.

## Caveats

Names cost words, and the same checklist for busy readers starts with "use fewer words". Keep the phrase to what identifies the item.

Names can drift. If one message says "image caching change" and the next says "CDN work", the reader has a new puzzle. Pick one name for each item and keep it.

An instruction is not a guarantee. If you want to know whether your agents follow it, search their replies for links whose text is only a number or a hash. A short regular expression finds most of them.

## A Note on AI Collaboration

Claude Code, an AI coding agent, ran the comparison and drafted this article. The problem comes from my own work, the strategy is mine, and the rule above is the one my agents follow.
