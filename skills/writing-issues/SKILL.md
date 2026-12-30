---
name: writing-issues
description: >-
  Writing git forge issues. Use when raising a bug, feature, or task issue on
  any forge (GitHub, Forgejo, GitLab, etc.) so it states the intent and
  acceptance criteria clearly.
---

# Writing issues

An issue is what ties an ask and its review together. It states the **intent**
(what hurts, or what is wanted, and why) and the **floor** the implementation
must clear (acceptance criteria).

A reviewer should need only the issue and the repository's conventions (e.g.
through `CONTRIBUTING.md`) to judge whether a pull request properly answers the
ask. An issue is insufficient if it leaves open questions that would go back
to the author.

This skill is about issue *content*; for the mechanics of filing on a specific
forge, use that forge's skill.

## Anatomy of an issue

There is no template; these are the matters to consider including, adapted to the ask.

- **Title**—states the change the issue asks for: the outcome to reach, not a
  snapshot of how things stand now, and not a solution. Short: 80 characters
  maximum.
- **Problem / intent**—what hurts or what is wanted, and why, from the
  perspective of someone who has the problem. This is the primary yardstick to
  hold an implementation against; an implementer may need to interpret the ask
  to arrive at an implementation and it is therefore important that the
  outcome the issue desires is described here in terms of values and beliefs.
- **Context**—An issue generally will be written in the context of some
  situation. This will matter to how one reads the intent description. If e.g.
  this was found out while working on something else or a section of log lines
  evidence the behaviour, provide such (and how to get them).
- **Acceptance criteria**—the *minimum* observable conditions under which the
  ask is satisfied. See below.
- **Out of scope** *(optional)*—explicit non-goals, so the fix doesn't sprawl.
- **References** *(optional)*—related issues, PRs, and specification sections
  in `repo#42` style, as links. Use plain-text `Fixes #N` only where a forge
  needs that magic text to close issues automatically.

These are not keywords or a checklist. Judgement of relevance still applies—and
prefer bullets over prose. If a matter is a visual one, screenshots that
describe the problem are appropriate to attach (validate they actually do
describe).

An issue must be kept brief. As long as the intent is clear, the
implementation-review cycle will hash out any details.

## Acceptance criteria

Criteria must be written so a reader can tell, from the issue alone, whether
they are met.

- Describe **observable behaviour or outcomes**, not implementation. If the
  only implementations satisfying your criteria look like the solution you
  already have in mind, you are over-specifying—loosen them.
- State the **minimum**, not the ideal. Everything beyond the floor is
  enhancement; if it matters, it belongs in the intent prose or another issue.
- Don't restate repository conventions (formatting, tooling, language levels).
  The reviewer leans on those already; repeating them adds noise and rots.

For a behavioural ask, one phrasing that helps is Given/When/Then—*given a
logged-out visitor, when they open `/dashboard`, then they are redirected to
login*—but any checkable sentence will do. The shape isn't the point; the
checkability is.

## Asking well

- **Noise is worse than silence.** Poorly-written issues throw verbiage at the
  reader to the point that the issue text can become internally
  self-contradicting. It is better to simply not get into that.
- **One issue, one ask.** Split multi-part work, or create DAGs of issues when
  the order matters.
- **Problems, not solutions.** "Login should not time out after 5 minutes" is
  an issue; "Move session storage to Redis" is a decision disguised as one. The
  title names the *change* asked for, not the world as it stands—"Login times
  out after 5 minutes" only describes the status quo, so the ask is left for
  the reader to infer. 
- **Raising an issue is scheduling work.** This skill describes how to write
  issues; it does not give permission to do so. Depending on the context this
  skill is read in, that permission may be implied. E.g. an issue-raising
  workflow would carry that permission, an implementation task for another
  issue generally will not. In any such case, leverage other escalation
  mechanisms available.
- **Draft the issue text first, then self-critique.** This skill asks that
  before raising any issue, the agent doing this should propose the draft to
  itself first (or many drafts together, if composing multiple issues
  concurrently), then re-read. Are there internal contradictions? Could it be
  more succinct? Does the title name the change to be made rather than describe
  how things are today? Does it generally live up to the rules set forth in this
  skill combined with relevant repository conventions? If working on many drafts,
  do they work both independently and in unison?
