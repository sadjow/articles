---
title: "I Test My Agent Skills With an Empty Home Directory"
published: false
description: "How I try an agent skill privately and give a teammate the reviewed version in a fresh clone, even if I've long since deleted my copy."
tags: [ai, claude, codex, productivity]
date: 2026-12-26
cover_image:
canonical_url: https://github.com/sadjow/articles/blob/main/drafts/agent-skills-in-a-fresh-clone.md
---

I once made a disabled agent skill visible again by renaming a Markdown file.

```sh
mv draft.md SKILL.md
```

I was testing my installer with a throwaway skill. I renamed `SKILL.md` to `draft.md`, opted out of the skill and ran the installer. Without `SKILL.md`, the installer no longer recognized the directory as a skill, so it left a symbolic link to it in my agent's search path. As soon as I put the file back, the agent could find it again.

Now the installer keeps a list of the links it created. My favorite line in [the regression test](https://github.com/sadjow/home-manager/blob/0e82867e0e9ea1fac60912ffebb227f569a9764f/scripts/check-agent-skills#L47-L56) is the one that puts the file back.

I work across several organizations. I want to be able to spend a week getting a workflow wrong without inflicting any of those versions on a teammate. And if we decide to use it, I want someone who joins the project six months later to get the version we reviewed, even if I have since left.

That second part is surprisingly easy to test badly. I can clone the project into a new directory, start my coding agent and watch it use the right skill.

**It could have picked up my copy.**

## A ticket for the wrong seat

Here is a made-up project you can use to try this. A small theater sells tickets online. Its ticket printer takes two numbers per line, row first, seat second. Someone changes the order of the fields to match the seating chart.

```diff
-return [ticket.row, ticket.seat].join(",")
+return [ticket.seat, ticket.row].join(",")
```

The printer accepts `4,12` just as happily as `12,4`. The person who bought a seat in the twelfth row is going to have a very good view of the stage.

I'd like my agents to check what the printer will do whenever they review a change to the export. That's a good candidate for a skill, a set of instructions the agent can load for a specific job.

I keep my first attempts local, outside the team checkout and away from the places my agents look for skills. Some of those search paths overlap. In one test a client found a skill I'd put in another client's directory.

To try this one locally with Claude Code, start a throwaway project. Put `Each line is row,seat` in `docs/ticket-printer.md` and save this first attempt in `.claude/skills/review-ticket-export/SKILL.md`.

```markdown
---
name: review-ticket-export
description: Review changes to the ticket printer's input format.
disable-model-invocation: true
---

Find the printer's field order in the project docs.
Pick a booking and show the exact line sent before and after the change.
Read both lines the way the printer does. Where will the customer sit?
```

That last line in the header lets me decide when to run it. I'd type `/review-ticket-export` and give Claude the diff and a booking in row 4, seat 4.

Both versions print `4,4`. The agent can follow every step I wrote and miss the bug.

So I change `Pick a booking` to `Pick a booking where the row and seat differ`. That's the part of the skill I'd like to remember six months from now.

Then I remove `disable-model-invocation` and open two fresh sessions. I ask the same question in each. *Can you review this change?*

In one I give it the printer diff and a booking for row 12, seat 4. I want to see the review explain why that customer ends up with a ticket for row 4, seat 12. In the other I give it the same booking and a diff that swaps those two fields in the seating chart's tooltip. I'd be annoyed to get a lecture about a printer.

I also check whether the agent opened the skill. It might catch a swapped pair of fields all by itself.

## What a teammate gets

I might keep that checklist to myself. A preference like asking for the answer in one sentence before showing me the diff can stay personal forever. My teammate can spend the same week trying something completely different.

Suppose we both review changes to the printer often enough to want the checklist. If only the theater's website uses it, I'd commit the reviewed skill right there in that project. Before sharing it, I replace real examples with invented ones and remove my paths, writing preferences and anything that depends on my account. We review the exact files going in, including any scripts and what they can do.

Now suppose the box office has a separate application that sends tickets to the same printer. I'd put the shared skill in a Git repository the organization owns. Both projects can take improvements from that catalog without having to upgrade on the same day. Each organization I work with gets to decide what belongs in its own catalog.

The theater project still has to choose the skill. In [my setup for sharing workflows](https://github.com/sadjow/home-manager/blob/0e82867e0e9ea1fac60912ffebb227f569a9764f/docs/AGENT_HARNESS.md#share-a-workflow-through-an-organization), the project records the full Git revision of the catalog and the skills it wants. My sync script copies the selected files from that commit. We review and commit the result in the project.

```text
.agents/catalog.json
.agents/catalog.lock.json
.agents/skills/review-ticket-export/SKILL.md
.claude/skills/review-ticket-export -> ../../.agents/skills/review-ticket-export
```

There's a symbolic link again. This time you can follow it all the way to the other end without leaving the checkout. My teammate gets the reviewed skill with `git clone`, even without my dotfiles or access to the catalog.

The project also chooses when to suggest the skill. I used `reviewing a change to the ticket export` as the condition. My sync script added this line to the project's `AGENTS.md`.

> When reviewing a change to the ticket export, use `review-ticket-export`.

I put a pointer to `docs/ticket-printer.md` above that line. Claude Code can read the same instructions through an `@AGENTS.md` import in `CLAUDE.md`.

The field order lives in the printer docs. The trick about picking two different numbers lives in the skill. I'd also add a CI test that runs row 12 and seat 4 through the actual exporter and checks for `12,4`. That test runs even if nobody asks an agent for a review.

## The first thing the empty home directory caught

When I tried the theater example with an empty home directory, I didn't even get as far as cloning the project.

```text
ModuleNotFoundError: No module named 'yaml'
```

I had run the sync script with the system Python, which was finding PyYAML in my home directory. I was testing whether a teammate needed my personal skills and had accidentally tested whether they needed my Python packages.

I ran the script again with the [Python environment I ship with it](https://github.com/sadjow/home-manager/blob/0e82867e0e9ea1fac60912ffebb227f569a9764f/home/agent-tools.nix). This time I could commit the generated files in the throwaway project, clone it and move the catalog out of reach. The offline check compared the files in the clone with `.agents/catalog.lock.json` and passed. I added one line to the skill in the clone and the check failed, just as it should.

## How clean is a cloud machine?

Before an agent makes its first edit, I want to know which project it's about to touch, what it intends to change and why. I once had that rule in a plan. The next session didn't get it. Now it's in the short instructions I load at startup.

I generate those instructions from the same source for my Mac and my Linux VM. A provisioning test once found instructions for a Mac-only helper in the Linux files. Now I add each machine's details when I generate its copy and leave them out of the version I can take to a hosted account. I update each machine separately and choose which skills to link into each profile.

I could try the ticket review on a machine I've never touched and still get my own copy of the skill. [Hosted Claude Code sessions](https://code.claude.com/docs/en/skills#skills-in-cowork-and-cloud-sessions) can get skills from my account as well as the project's `.claude/skills/`. If I opt into [personal skill sync for Cursor cloud agents](https://cursor.com/docs/skills#use-personal-skills-with-cloud-agents), a run I start myself can use that copy. An automation can't.

Or I can have a skill locally and lose it when I send the review to [Codex Cloud](https://learn.chatgpt.com/docs/environments/cloud-environments#current-limitations). A skill in the repository is available to a cloud task. A personal skill installed only on my laptop stays there.

To try the skill privately in the cloud, I'd put the fictional example in a separate repository only I can read, in a personal account. Anyone who can read the theater's repository could also read an experimental branch I pushed there.

So I ask three questions. Did the files arrive? Does this client list the skill? When I ask for a review, does the agent use it and notice where the customer will sit?

In [my Mac and Linux tests](https://github.com/sadjow/home-manager/blob/0e82867e0e9ea1fac60912ffebb227f569a9764f/docs/AGENT_HARNESS_PLAN.md#validation-record), a fresh clone of a sample project passed the offline checks against its lock file. Two isolated Codex profiles found the team skills. Only the profile I chose for the private experiment could see it. That answers the first two questions for those tests. I'd still run both reviews in each hosted environment.

## Who gets tomorrow's edit?

For my own writing skills I'm happy to get updates automatically. I packaged eight public skills into [three optional plugins](https://github.com/sadjow/agent-plugins) and kept each skill available separately. A push to the default branch of my skills repository runs [the workflow that builds and publishes the marketplace](https://github.com/sadjow/skills/blob/6b216bdb9e4c2b3125323de5819c7013cacbe955/.github/workflows/ci.yml).

How soon I get the update depends on where I installed the plugin. On Claude I can [turn on automatic sync](https://claude.com/docs/plugins/overview) for a marketplace I added from GitHub. If I [import a personal plugin ZIP into ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt), I get a copy and have to bring in the next version myself.

Suppose a teammate improves the printer skill to check what happens when the seat is blank. They can try it privately, with a booking for a standing ticket, and send the improvement for review when it's useful. Even after the catalog changes, the theater project gets that step only when someone updates the pin, runs the sync and reviews the diff. We can undo the change by restoring the previous snapshot.

I tried that update in the throwaway project. Running the sync again gave me the old checklist until I changed the pinned revision. Then I removed the skill from the selection and synced one last time. The skill, the link and the generated instruction disappeared together. The second clone still had the original checklist.

If you have a skill you think your team already shares, try this before the next person joins. Start with a fresh clone in a disposable environment and an account with none of your personal skills. Ask the agent for a review without naming the skill. Find the file it actually opens and follow any symbolic links. Can you get all the way to the instructions without leaving the checkout?

Then check the review itself. If you're trying the theater example, ask where the customer in row 12, seat 4 will sit. Row 4, seat 4 makes both versions look right.

## A Note on AI Collaboration

Codex drafted this article from my public configuration and ran the installer and checkout tests with the fictional theater example. The cloud behavior described here comes from the linked documentation.
