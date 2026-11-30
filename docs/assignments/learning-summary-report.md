---
title: "Learning Summary Report"
description: Due Dec 10. A record of what you did this semester, with a link to the evidence for each item. You can use it in interviews, I use it for reference letters, and it's your grade claim
sidebar_position: 6.9
---

# Learning Summary Report

**Assigned:** Mon Nov 30 · **Due:** Thu Dec 10, 23:59 ET · **Individual** · **Feeds:** your grade, which is this claim, verified

## Overview

The Learning Summary Report is a record of what you did on a real software project this semester, with a link to the evidence for each thing you did. It has three readers:

- **You, in an interview.** When someone says "tell me about a project you worked on," this is your answer, already organized: what the project was, what you did on it, and what it shows you can do. The PR you'd want to pull up is one click away.
- **Me, when you ask for a reference.** A letter that says "a strong student" doesn't help you much. A letter that says what you shipped, what your review caught, and what you did during an incident does, and I can only write that with the specifics in front of me. Most of your links point at `pawtograder/platform`, which is public, so anyone reading the letter can check what I say about you.
- **This course.** The report is your grade claim. You name the band you're claiming, link the artifact that meets each requirement in that band and every band below it, and write a short reflection on the semester.

You write it twice, in the same file. [Checkpoint 3](./checkpoints.md#checkpoint-3), due Thu Dec 3, is the first draft: everything except the reflection. Its feedback, by Mon Dec 7, marks each requirement accepted or says what's wrong with the link. The final report, due Thu Dec 10, is that draft with the corrections, plus the reflection.

Grading the report verifies a claim. It doesn't re-assess the work. Every PR was reviewed when it merged, and every demo was watched when it ran. We check that each link shows what you say it shows, and that the work is yours. If you did the work, the report is quick to write.

## Learning Outcomes

The report doesn't add an outcome. It's where you show all eight, with a link for each requirement. The reflection asks you to look back at them in your own words ([syllabus](/syllabus#learning-outcomes)).

## Instructions

### 1. Open your repo

Open the **Learning Summary Report** assignment in Pawtograder and clone the repo it creates for you. Only you and course staff can see it. The file is yours to keep, so copy it out when the course ends. It starts with `README.md`, which has a heading for every requirement in every band, and an empty `images/` folder for screenshots. The report is the README, so it's the first thing anyone sees when they open the repo.

### 2. Name your claim

At the top of the file, name the band you're claiming. Dec 3 is the last day to change it, so the band in your final report is the one in your Checkpoint 3 draft.

- **Distinction:** say which four of the five requirements you're claiming. List five only if you want a spare in case one link doesn't hold.
- **High Distinction:** say which one of the four options you're claiming.

Bands are countable. A requirement that doesn't hold costs that one requirement, and your letter is what the accepted ones add up to under the [letter grade table](/syllabus#letter-grade-requirements). Delete the sections for bands above your claim.

### 3. Say what you worked on

Under "Your project," write one paragraph of four to six sentences: what your team built and who uses it, what your part was, and the one or two pieces of work you'd show an interviewer first, with links. Write it for someone who has never heard of Pawtograder or this course. It's the paragraph you'd say out loud in the first minute of an interview, and the one I'd start a letter from.

**Add screenshots.** One or two images of what you built, in use, make the paragraph concrete for someone who will never log in to Pawtograder. They also outlast the links. The demo classes and staging will change after you leave, and a screenshot won't. Put the images in an `images/` folder in your repo and embed them with `![what it shows](images/file.png)`. Screenshots help under individual requirements too, wherever a link alone doesn't show what you did, such as the dashboard or query you'd check, a game day terminal, or a before and after. **Take them in a demo class, with test accounts, never with real students' names or grades on screen.**

### 4. Link each requirement

Under each requirement heading, write the link, or links, and one line on what it shows. If it isn't met, write "not met" and leave it there. A claim that names its own gaps is easier to verify than one that hides them.

Write each line for a reader outside the course, such as an interviewer or the person reading your reference letter. "Fixed the queue bug" means nothing to them. "Stopped two TAs from being able to claim the same help request at once" does.

Where you have a choice, link the public artifact: the PR, the review comment, or the issue on `pawtograder/platform`, not a copy in your team repo. Anyone can open a public link, which is what lets a letter point to it.

**For Checkpoint 3 (Dec 3),** start from what you wrote at Checkpoint 2. **For the final report (Dec 10),** work through the Checkpoint 3 feedback:

- **Accepted:** keep it as it is.
- **Wrong or unclear link:** replace it with a link to the artifact that does show it, or rewrite the line so it's clear what we're looking at.
- **Not met:** it stays "not met," unless one of the exceptions below covers it.

**No new artifacts after Dec 3.** Between Dec 3 and Dec 10 you can point to a different artifact, as long as it existed on Dec 3. There are two exceptions:

- **Reviews** written through Review defense 2 on Mon Dec 7 count.
- **Stabilization fixes** count if they merged by the Tue Dec 8, 18:00 cutoff. If you linked an open issue at Checkpoint 3, link the merged PR now. See [Stabilization](./checkpoints.md#stabilization) for what a fix counts toward.

Link your own work. For a team artifact, such as the user study, a design note, or a playbook, say which part was yours. We check against the git history and the PR records. If two teammates claim the same commit, we'll ask both of them about it.

You don't need to list what changed since Checkpoint 3. It's the same file, so we compare your Dec 3 and Dec 10 commits.

**Some Pass requirements aren't in the file,** because we check them from our own records: the async sprint artifact and standups, the checkpoint submissions, and attendance.

**Let an agent find the links.** Most of your evidence is public, and an agent with `gh` can collect it far faster than you can scroll for it. Open Claude Code in your report repo and paste this, with your details filled in:

```text
I'm a student in CS 4535 (Fall 2026), filling in README.md in this repo.
My GitHub handle is <HANDLE>. My team is <TEAM>, and my teammates' handles are <HANDLES>.
Find the public evidence for each requirement heading in the file. Don't decide whether a
requirement is met: propose candidates, and I'll choose. Don't touch the Reflection section.

Use gh (I'm logged in). Look in:
- pawtograder/platform: PRs I authored (with merge dates), PRs I reviewed, issues I filed
  or triaged, and stabilization issues I worked on.
- neu-cs4535/fa26-handout-hw1-onboarding: my onboarding PR.
- neu-se/CS4535-Fall-2026: my reading presentation pre-read, and any code review
  checklist entry I proposed.
- My team's repo in neu-cs4535: design notes or ADRs I wrote, and the user study write-up.

For each heading, propose one to three links, each with one line on what it shows, written
for someone who has never heard of this course. Prefer a direct link (a review comment, a
commit, a line in a file) over a whole PR or repo. In particular:
- Reviews: every PR where I left a review with comments, with its date and size, and whether
  its author is on my team. For each, say whether a commit pushed after my review changed
  the lines I commented on, and link that commit.
- My own PRs: any human review thread I never answered.
- Dates: an artifact counts only if it existed by Thu Dec 3, 2026, except reviews (through
  Mon Dec 7) and stabilization fixes merged by Tue Dec 8, 18:00 ET. Flag anything outside.

Start any line you're unsure of with "CHECK:". Show me the proposed lines before you write
anything into the file.
```

Then open every link it proposes before you keep it. You're the one claiming it.

### 5. Write the reflection

Answer these three questions, each in its own section:

1. **What did you learn?** Pick something you can do now that you couldn't do in September.
2. **What surprised you?** It could be something about the codebase, your team, the users, or yourself.
3. **What would you do differently?** Name something you'd change if you started this project again tomorrow.

Tie each answer to a specific moment or artifact from your semester and link it. A review thread, a game day, a study session, or a PR that took three tries would all work. About 300 to 600 words across all three is enough. Interviewers ask these same three questions, and you'll answer them better with a real example already worked out. Two honest, specific paragraphs are worth more than a page that anyone in the course could have written.

### 6. Commit it, twice

- **Checkpoint 3: Thu Dec 3, 23:59 ET.** Steps 2 to 4 done. The reflection can wait.
- **Final report: Thu Dec 10, 23:59 ET.** Everything, including the reflection, with the Checkpoint 3 feedback addressed.

Commit and push `README.md` to the same repo both times. We read the last commit before each deadline. You don't upload anything separately.

## AI Policy

**The reflection is the one artifact in this course you may not use AI for.** Don't use AI to draft it, rewrite it, or polish it. The point of a reflection is the thinking, and a reflection you didn't write tells us nothing about what you learned. A spell checker is fine. See the [AI policy](/syllabus#ai-policy).

For the rest of the report, use AI as you would anywhere else. Step 4 has a prompt that collects your links, and it tells you to open each one before you keep it.

## Grading Rubric

The report itself is a Pass requirement: "Learning Summary Report submitted." It counts as submitted when it has a claim, the project paragraph, a line for every requirement through your band, and a reflection that answers all three questions.

Then we read the claim. For each requirement, we open the link and mark it accepted or not, with the reason. The letter is what the accepted requirements add up to, and the [participation floor](/syllabus#participation) applies after that.

The reflection must be there, and it must be about your semester, but it isn't graded. If it could have been written by anyone in the course, with no specific moment or artifact in it, we send it back once, and you have 48 hours to revise it. Its quality doesn't change your letter.

| Expectation | Standard |
|---|---|
| **Complete** | A claim, the project paragraph, a line for every requirement in your band and every band below it, and "not met" where that's the truth |
| **Readable** | Someone who has never heard of this course can tell from the project paragraph and each line what you did |
| **Verifiable** | Every link opens to the artifact and shows what its line says, and it's the public artifact wherever there is one. The work is yours, and it existed by Dec 3, or falls under one of the two exceptions |
| **Corrected** | Every point in your Checkpoint 3 feedback is addressed in the final report |
| **Reflected** | All three questions answered in your own words, each tied to a linked moment or artifact |

### What strong looks like

A project paragraph a recruiter could follow: the team made the office-hours queue something students trust, and you built the piece that shows a student where they are in line, with a link to that PR, a screenshot of it in a demo class, and a link to the study session where a participant first used it. Each requirement has a link straight to the evidence: a review comment and the commit it changed, not a whole PR with 40 comments. The line says what to look for in it. Requirements that aren't met say "not met," and the letter still adds up. In the final report, the open issue linked at Checkpoint 3 for a user-visible change is now the S1 fix that merged on Dec 7. The reflection names the review thread where someone's question changed how you test, says what you got wrong in your first study session, and says you'd file the S1 a week earlier.

### What weak looks like

A project paragraph that only makes sense if you were in the room: "Worked on the ticket from standup and the permissions stuff." Links to a repo's root, or to a list of your commits, with nothing that says what to look at. A teammate's PR claimed as yours. An artifact dated Dec 6. Checkpoint 3 feedback that asked for a different link, answered with the same link. A reflection that says you "learned a lot about teamwork and communication" and could be about any course.

## Regrades

Open a regrade request in Pawtograder within **7 days** of receiving your grade. Point to the requirement and the link, and say what we missed. See [Late work, regrades and grievances](/syllabus#late-work-regrades-and-grievances).

## Dates

| | |
|---|---|
| Learning Summary Report repo opens | Mon Nov 30 |
| **Checkpoint 3: draft committed (everything but the reflection). Last day to change your band or make an artifact** | **Thu Dec 3, 23:59** |
| Checkpoint 3 feedback back, and the Learning Summary Report workshop in class | Mon Dec 7 |
| Review defense 2: last day reviews count | Mon Dec 7 |
| Last stabilization merge before final demos | Tue Dec 8, 18:00 |
| Final demos, on staging | Wed Dec 9 and Thu Dec 10 |
| **Learning Summary Report committed** | **Thu Dec 10, 23:59** |
