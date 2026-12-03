---
title: "Project Milestones & Checkpoints"
description: How the team project is organized from Oct 1 to Dec 10, how we track it, what each checkpoint shows, and how the project counts toward your grade
sidebar_position: 6.8
---

# Project Milestones & Checkpoints

**Checkpoint 1:** Tue Oct 13 · **Checkpoint 2:** Thu Nov 5 · **Checkpoint 3:** Thu Dec 3 · **Feature freeze:** Mon Nov 23 · **Final demos:** Dec 9–10

## How the project runs

Your team owns one area of Pawtograder from Oct 1 to Dec 10. The term has a shape, and each checkpoint is where we look at whether your project is where that shape says it should be.

| When | What happens | What it should show |
|---|---|---|
| **Thu Oct 1** | Team charter | Your goal: what a user can do on Nov 23 that they can't do today, and your first milestone |
| **Oct 2–13** | Async sprint | The risky questions answered. Each person investigates one thing the plan depends on, and the team adjusts scope |
| **Tue Oct 13** | **Checkpoint 1** | **Progress.** The risks you found, the scope you've set, and a backlog of tickets someone could claim |
| Thu Oct 15 | Demo Day 1 | What the sprint found. First implementation tickets assigned |
| Mon Oct 26 | Project board | Every issue between now and Nov 23 on your team's GitHub Project, linked in that day's standup |
| Thu Oct 29 | Demo Day 2 | First implementation tickets review-ready. Each team walks through its project board and every member's PR. Code Review 1 assigned; merged by Wed Nov 4 |
| **Thu Nov 5** | **Checkpoint 2** | **A mostly working thing.** The main flow runs on staging behind your course flag, in your team's demo class |
| Thu Nov 12 | Demo Day 3 | The main flow, end to end |
| Mon Nov 23 | Feature freeze | Nothing new lands after this |
| **Thu Dec 3** | **Checkpoint 3**, working session | **Wrapped up.** Shipped, tested, documented, with the user study written up and an ops playbook for what you shipped |
| Dec 9–10 | Final demos and handoff, on staging | What January 2027 inherits. Wed Dec 9: Paper Exams, then Office Hours. Thu Dec 10: Usability and Permissions, then Cloud Workspaces, then the handoff review. Jon promotes staging to production after the demos |

The charter's goal is allowed to change. The async sprint exists partly to find out that it should. When it changes, update section 2 of `charter.md` and say why in the commit message.

## How we track the work

We don't ask for status reports. We read the places where the work already happens:

- **Your team's backlog.** It starts as a planning doc in your Team Workspace repo, private to your team. Once a ticket is ready for someone to claim, it becomes an issue on [`pawtograder/platform`](https://github.com/pawtograder/platform) with your team's label (`team:paper-exams`, `team:workspaces`, `team:office-hours`, or `team:usability`). The first batch goes up at the end of the [async sprint](./async-sprint.md#4-file-your-first-issues).
- **Your team's project board.** This is the project plan, and there isn't a separate planning document. It's a GitHub Project holding your team's issues on the platform, set up by **Mon Oct 26** and linked in that day's standup. Every issue on it has an owner, a size, and the milestone it belongs to on the way to feature freeze (Nov 23). Each one also has a line answering *how would we know it broke, and who finds out first?* Those lines are the first draft of the ops playbook that feature freeze asks for. Keep it current, because your standups and every checkpoint review start from it.
- **Pull requests and reviews** on the platform.
- **Your Team Workspace repo:** the charter, `notes/`, and your user study.
- **Standups and team meeting summaries** in Discord.
- **Demos.** Each demo is live, in your team's demo class, five minutes plus questions.

If something only exists in a DM or in someone's head, we can't see it, and neither can your teammates.

## How checkpoint reviews work

Each checkpoint has a team part and an individual part.

**The team part.** We review your project against the row for that checkpoint in the table above. We read the backlog, the merged and open PRs, the charter's history, the meeting summaries, and the last demo, and your team gets written feedback within a week: what's on track, what's at risk, and the one thing most worth doing next.

**The individual part.** At Checkpoints 1 and 2, each of you submits a short survey in Pawtograder with links to your own work so far: your sprint artifact, your PRs, the reviews you've written, and your part in the user study. We read it against the same sources and send back a written judgment, on track or not, and why. When the answer is no, it says so plainly, while there's still time to act on it. From Checkpoint 2 on, the judgment also says what grade we realistically see you getting from here.

Checkpoint 3 is different. You commit the first draft of your Learning Summary Report, in the same file as the final report. See [Checkpoint 3](#checkpoint-3).

Submitting each checkpoint is a Pass requirement. What's in it isn't graded. It's there so the feedback is about your actual work.

## How the project counts toward your grade

The project doesn't get a grade of its own. Your grade is individual, and it comes from the [bands](/syllabus#the-four-bands): a list of things you've demonstrably done, which you claim in December with a link to each.

Most of those links come from the project. At Pass, for example:

- your first implementation ticket, merged and deployed
- at least one user-visible change shipped in your team's area
- your part in your team's user study
- your reviews, at least six across the term, two outside your team
- your standups and sprint artifact
- the action you took during a game day

A team that ships something good gives each member plenty to link. A team member who contributed little has little to link, whatever the team shipped. That's why every checkpoint asks for your own links, and why the team charter is the first thing we read when a grievance comes to us.

**Demos count double for attendance.** Missing a demo day without arranging it in advance counts as two absences. See the [participation floor](/syllabus#participation).

## Checkpoint 1

**Survey due Tue Oct 13, 23:59 ET**, the same night as your sprint artifact. Feedback by Mon Oct 19.

**The team should be able to show:**

- what the sprint found, in the sprint artifacts in `notes/`
- section 2 of the charter updated if the goal or first milestone changed
- the next two weeks' tickets filed as labeled issues on the platform, each small enough to claim
- the user study plan, with its timing chosen

**The survey asks you for:**

1. A link to your sprint artifact, and one sentence on what a teammate can do with it
2. Your team's study timing, and your part in it
3. How the sprint went for your team: four quick ratings and an optional comment. Your teammates don't see them
4. The biggest risk to your part of the project, and what would help

It takes about 10 minutes if your work is committed and linked.

## Checkpoint 2

**Survey due Thu Nov 5, 23:59 ET**, the day of Game Day 2. Feedback within a week, and it includes the grade we realistically see you getting from where you are. It's what the evidence supports on Nov 5, and there's a month left to move it.

**The team should be able to show:**

- the main flow running on staging behind your course flag, in your team's demo class
- every member's first implementation ticket merged, or a written reason in the issue for what was scoped down
- the project board kept current: closed what's done, filed what's next, every open issue with an owner, a size, a milestone, and its "how would we know it broke" line
- the user study running, or a date it runs by

**The survey asks you for:**

1. Your [code reviews](./code-review.md) so far, with the ones outside your team marked, and whether every review thread on your own PRs has an answer. Reviews you did through your cross-project function count as outside your team
2. Where your team's user study stands, and your part in it
3. Your [cross-project function](./cross-project-functions.md), and links to what you've done through it
4. For each requirement above Pass that you're claiming, where it stands and the link, or what the link will be
5. Where you think you stand on each of the eight [learning outcomes](/syllabus#learning-outcomes), and the grade you realistically expect right now, with a sentence on why. We compare it with ours
6. How your team is working: the same four ratings as Checkpoint 1, and an optional comment. Your teammates don't see them
7. The biggest risk to your part of the project, and what would help

Items 1 to 4 are laid out the way the Learning Summary Report will be: the requirement, then the link. Checkpoint 3, the first draft of your Learning Summary Report, asks for the same links for every requirement in your band, so what you write here carries forward.

It takes about 20 minutes if your work is linked.

## Stabilization {#stabilization}

**Mon Nov 30 to Thu Dec 10.** Feature freeze was Nov 23. From Nov 30, staging takes fixes only, through final demos and the handoff on Dec 10. Final demos run on staging. Jon promotes staging to production after them, so what you demo is what ships.

**The last merge before final demos is Tue Dec 8, 18:00.** After that, staging stays as it is through the demos, and that's what gets promoted.

**What can merge.** A PR merges only if it closes an issue labeled `stabilization`. Everything else waits for January: label the issue `deferred` and write in it what's left to do. Jon is the only one who merges.

**A stabilization issue has:**

- Steps that reproduce it on staging, in a demo class, or a link to the Sentry event.
- A severity:
  - **S1** blocks the promotion: data lost, a wrong grade, private data shown to the wrong person, or a flow from your team's Nov 23 goal that doesn't work. Merged by the Dec 8 cutoff, or your flag stays off in production.
  - **S2** is something a user will hit. Fix it by the Dec 8 cutoff if you can. If not, it goes into the handoff with a note.
  - **S3** goes to January.
- Its "how would we know it broke, and who finds out first?" line. That line goes into your ops playbook.
- An owner.

Whoever finds a bug files it, with the owning team's label. The owning team gives every new issue a severity and an owner within one weekday.

**A stabilization PR:**

- Fixes one issue. If it's over 150 changed lines, the description says why it couldn't be smaller.
- Adds a test that fails without the fix, wherever the bug can be tested.
- Adds a migration only if the fix needs one, numbered after everything already on staging.
- Gets a comment on its issue after it merges, saying what you checked on staging.

S1 fixes get reviewed and merged first.

**How this counts.** Stabilization work is evidence like any other. A fix counts if it merges by the Dec 8 cutoff, even though that's after the [Checkpoint 3](#checkpoint-3) deadline. A merged S1 or S2 fix in your team's area is a user-visible change shipped. A real bug you took from report to diagnosis to fix is an incident you triaged, for Credit. Reviews of stabilization PRs count toward your six under the [usual rules](./code-review.md).

## Final demos {#final-demos}

**Wed Dec 9:** Paper Exams, then Office Hours. **Thu Dec 10:** Usability and Permissions, then Cloud Workspaces, then the January 2027 handoff review. Both days run on staging as it stands after the Dec 8 cutoff.

Each team gets 20 minutes:

1. **A 10-minute summary.** Cover your initial goals, what your user study revealed, the design decisions that mattered, and where the project stands against those goals, including the promotion checklist below.
2. **A 10-minute semi-scripted demo.** A student from another team drives your feature while your team tells them what to do. Your team doesn't touch the keyboard. Prepare the script in advance: the steps, the accounts the driver signs in with, and the demo class to use. Where the driver gets stuck is what a January user will hit too.

While each team presents, everyone else in the room fills out an [evaluation sheet](pathname:///worksheets/final-demo-evaluation.html) for that team. The team gets the answers back, without names, for its handoff.

**In your summary, each team shows what the promotion needs:**

- No open S1 issues.
- Your flag state: each flag your work added, and which classes it should be on for in production.
- Your ops playbook for what you shipped, merged where the maintainers will find it (`docs/operations/` on the platform).
- The smoke test to run on production right after the promotion, written in your playbook so that someone outside your team can run it.

## Checkpoint 3

**Due Thu Dec 3, 23:59 ET.** Feedback by Mon Dec 7, in time for the Learning Summary Report workshop.

Checkpoint 3 is the first draft of your [Learning Summary Report](./learning-summary-report.md). It contains the claim, and the reflection comes later. You name the band you're claiming, and for each requirement in that band and every band below it, you link the artifact that shows it.

Dec 3 is the last day to change your target band, and the last day to make an artifact. If you can't link an artifact to a requirement on Dec 3, it's too late to make one. There are two exceptions:

- **Reviews** count through Review defense 2 on Mon Dec 7.
- **Stabilization fixes** count if they merge by the Dec 8, 18:00 cutoff. If one merges after Dec 3, add it to your report by Dec 10. Checkpoint 3 feedback won't cover it, so it's checked with the final report.

**The team should be able to show:**

- what you shipped, merged to staging behind its flag
- tests on the shipped work, and an owner on every open S1
- the user study written up in your team repo, with at least five real users. Classmates from other teams count, including the in-class sessions on Nov 30 (and on Dec 3, for teams still short), if the write-up says each participant was a classmate and what role they played
- the ops playbook for what you shipped, and your flag state, as listed under [Stabilization](#stabilization)

**What you submit** is `README.md` in your Learning Summary Report repo in Pawtograder, committed by Dec 3, 23:59. Fill in everything except the reflection: your project paragraph, your claim, and a line under each requirement from Pass up to the band you claim, with the link, or links, and one line on what it shows. If a requirement isn't met, write "not met." Bands are countable, so a partial claim still adds up to a letter, and we'd rather know now. For Distinction, name the four of the five you're claiming. For High Distinction, name the one. The [handout](./learning-summary-report.md) has the details. We read the last commit before the deadline.

Much of it carries forward from Checkpoint 2. Start from what you wrote there. It takes about 45 minutes if your work is linked.

**What comes back,** by Mon Dec 7: each requirement marked accepted, or what's wrong with the link, and the letter grade the accepted ones add up to. The Learning Summary Report on Dec 10 is the same file with those corrections, plus the reflection.
