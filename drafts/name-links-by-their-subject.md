---
title: "A Pull Request Number Is Not a Name"
published: false
description: "What a link like #357 costs a busy reader, why my coding agents kept writing it despite my instructions, and the rule that stopped it in my tests."
tags: [ai, claude, productivity, writing]
date: 2026-12-22
cover_image:
canonical_url: https://github.com/sadjow/articles/blob/main/drafts/name-links-by-their-subject.md
---

One of my coding agents sent me a reply that mentioned the same pull request four times. It linked every mention, and every link had the same text: a number, like `#357`.

Four working links, and I still had to stop and remember what `#357` was.

I work on many things in parallel. When I come back to a conversation, a number tells me that something needs my attention, but not what. So I gave my agents a rule: **name the work in every link, in every message.**

The awkward part is that my instructions already asked for something very close to that.

## One step, two readers

Here is a step from an agent's report on an invented storefront project:

```markdown
1. Merge [#357](https://github.com/acme/storefront/pull/357), or tell me to.
```

And here is the same step with the work named:

```markdown
1. Merge the [image caching change](https://github.com/acme/storefront/pull/357), or tell me to merge it.
```

For the agent, the two lines say the same thing. The whole conversation is in its context, so `#357` already means "the image caching change".

I am the other reader. I left, worked on something else, and came back. The first line sends me looking for its meaning: up the conversation, into an older message, or through the link. The second line lets me decide.

## What the number costs

**It wastes the words people look at.** Nielsen Norman Group's [link writing guidelines](https://www.nngroup.com/articles/writing-links/) report that people mostly look at the first 2 words of a link. In one of its examples, the link text `33 percent` becomes `Silver Spring's shares are down 33 percent`. A bare `#357` has the same problem as that bare percentage.

**It assumes a careful reader.** "Our readers are not reading what we write carefully," behavioral scientist Todd Rogers says in a [busy readers interview](https://news.harvard.edu/gazette/story/2023/10/tips-on-how-to-connect-with-people-who-dont-have-time-to-read) with the Harvard Gazette. If the description sits three paragraphs above the number, a skimming reader may never connect the two.

**It arrives at the worst moment.** People who resume an interrupted task typically need more time and make more errors, according to earlier research summarized in the introduction to a [task interruption study](https://pmc.ncbi.nlm.nih.gov/articles/PMC10896823/). One explanation is that the goal of the paused task fades and has to be reactivated. That research is not about pull requests, so this step is my own inference: a name helps me pick the task up again, and a number gives me one more thing to recall first.

## Why my first rule failed

My agents read a shared instruction file, `AGENTS.md`. It already told them to put each link on a short phrase that says what the work is. I was still getting numbers.

So I had the wording tested. Claude Opus 5.6, at high effort, wrote the next reply in an invented conversation whose earlier replies already used number-only links. For each reply, the test asked one question: is the first link to a pull request only a number?

| Instructions | Number-only first link |
| --- | --- |
| Old rule, in an earlier version of my instructions with more guidance on wording | 5 of 20 replies |
| Old rule alone | 20 of 20 replies |
| New rule | 0 of 12 replies |
| New rule, installed in my real setup | 0 of 6 replies |

In that conversation, the old rule on its own failed every time.

Then the same rule passed. When the model started from a summary of the same work, without the earlier replies, it wrote no number-only pull request links in six runs. My reading is that the model was following the conversation more closely than the instruction. If so, one careless reply can set the style for the rest of the thread.

The old rule also left a gap. It never said that a number is not a name, or that a message must name the work again after an earlier one already did. The new rule says both.

This is a small test: one conversation, one model, few runs, and nothing on Codex or Cursor. The new rule changed several phrases at once. The earlier version in the first row also had a general section on precise wording and a broader rule about keeping identifiers out of text that readers see. The test cannot say which of these differences mattered most.

My own threads show the habit outside a test. From December 1 to 22, 2026, the final replies from my agents contained about 3,270 first mentions of a GitHub pull request or issue, counting each item once per reply. About 39% of them were number-only links, some with a description beside the link. In about 41% of those number-only cases, an earlier reply in the same thread had already named the item. A pattern-matching script did the sorting, so treat these figures as approximate.

## The rule to paste

Put this in the file your agents read, such as `AGENTS.md` or `CLAUDE.md`. It is the tested wording, with line breaks added:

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

Swap the example for one from your own work; devenv is the tool I use for development environments. The [link rule commit](https://github.com/sadjow/home-manager/commit/7ae1acc087d974074b7c17ca0fbba53baf586f10) in my public configuration shows the old and new wording side by side.

An instruction is not a guarantee, so check it. Search your agents' replies for links whose text is only a number or a hash. A short regular expression finds most of them.

## It works on people too

Before you send a status update or a review request, read only the link text. If you cannot tell what each item is about, neither can a reader who skims.

Put the subject first. `Image caching change` gets there sooner than `change that makes product images cacheable for a year`. Then keep that name. If today's message says "image caching change" and tomorrow's says "CDN work", you have replaced one puzzle with another.

## When the number should stay

- **Commands and code.** `gh pr checkout 357` needs the identifier, not a description.
- **Search.** If the reader has to find the item in a log or another tool, put the number after the name: `[image caching change](<url>) (#357)`.
- **Quoted text.** A commit message or tool output keeps whatever it says.

A number beside a clear description can also be accessible. The W3C's guidance on [link purpose in context](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html) recommends link text that makes sense without extra context whenever possible, but it accepts a description in the same sentence. My case against bare numbers is about the reader's time, not conformance.

A name costs a few more words than a number. I think they are the cheapest words in the message: the number tells GitHub which page to open, and the name tells a person whether to open it.

## A Note on AI Collaboration

Claude Code, an AI coding agent, ran the comparison and drafted this article. The problem comes from my own work, the strategy is mine, and the rule above is the one my agents follow.
