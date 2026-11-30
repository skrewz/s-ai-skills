# Outcome Decomposer — rationale

Not dispatched. Nothing here is read by a run.

- `prompts/outcome-decomposer.md` carries rules; this file carries why.
- Read it before changing a rule, to know whether you may.
- The split gives the contract: **cut arguments, keep rules.**
  - A slimming pass that shortens a load-bearing rule — prose is not a dependency,
    dissent never in the graph, mirror-don't-duplicate, delete-never-close, dissent
    once — has gone too far.
  - The traps are the rules. Their prose is expendable; this file's is not.

## Why the prompt is short, and why it is ordered as it is

- The prompt enters context on every run, before a single issue is read; this file
  is read once, by whoever edits the rules.
- Rationale in the prompt therefore costs every run's attention to serve a reader
  not in the run.
- Order follows attention:
  - tool results — issue bodies, blocker lists — arrive after the prompt and
    dominate the tail, so the prompt's middle is its worst-attended real estate;
  - hard limits and vocabulary lead;
  - phases in the middle: procedural, recoverable from Phase 5's checklist;
  - loop-breakers last — freshest at the moment of writing a second comment.
- The phases are `###` under **The run**, not `##` siblings of the worked example,
  where they read as steps *of* the example. That heading's first sentence carries
  what nesting cannot: they apply on every run.
- The cap's *number* lives in the operator's instructions only — one place to
  change, no chance of template and deployment disagreeing.

## Hard limits

- **Closure changes venue, not duty.**
  - The old rule said *stop*: commissioning ended curation.
  - Wrong: commissioned forests keep changing — the human comments, an implementer
    mirrors a trouble, a member needs a repository the forest does not touch.
  - Those are plan changes, i.e. this role's job; stopping at closure left forests
    to rot and trouble reports unread.
  - The sweep now dispatches a commissioned tracker for curation; the rule matches.
  - Venue still moves — closure authorised the work, it never said the idea stopped
    being discussed.
  - A question on a closed root reaches nobody: the human is on the tracker.
- **Either input resolves to the root before anything is enumerated.**
  - The engine hands the root while uncommissioned, the tracker once commissioned —
    the tracker stays open, so the pulse comes from there.
  - Both arrive as one URL; the argument's type distinguishes nothing.
  - A tracker blocks nothing inside its forest, so root-style enumeration on one yields
    an empty forest.
  - The natural answer to an empty forest is to build it all again, doubling every
    member.
  - Resolving first is the only thing separating a re-curation from a duplicate
    forest.
- **A vanished root is a defect; a closed one is not.**
  - Membership is an edge from the root, so a deleted root orphans every member at
    once, and nothing in the tracker says so.
  - Closure is deliberate and meaningful; disappearance is not.
  - First defect on Phase 1's list — the only way anyone learns is this run saying
    it.
- **Delete, never close.**
  - Closing says *finished*: it tells the tracker the work is done and unblocks
    whatever depends on it.
  - Closing to retract says "done" where it means "wrong", and fires the unblock
    cascade for work never completed.
  - While the root is open, deletion carries no downstream semantics at all — the
    only primitive for "this was not the plan".
- **The root is untouchable.**
  - Every member is blocked by it.
  - Deleting it does not delete the forest; it *commissions* it, silently and
    entirely.
- **A tracker is untouchable by an order to tear down.**
  - A tracker is a member, so an early teardown deleted it last, after the rest.
  - Once an outcome is worth waiting on, other graphs point at it: an initiative, a
    small fix, another root's member blocked by the tracker before that forest was
    commissioned. Those edges are not this forest's, and deleting the issue beneath
    them retracts them silently — the gate opens on work whose dependency never landed.
  - A scope built by walking outward compounds it: "the issues the tracker blocks" pulls
    another forest's members into the deletion set, and a two-way walk from the tracker
    can arrive at a *different* forest's tracker standing as a blocker, and delete that
    too.
  - So the order deletes every member that delivers something and leaves any tracker it
    finds standing, its own included: the record, and everything gated behind it, stay
    where a human can read them and decide.
  - The root keeps its membership edge to that tracker, which is what leaves the tracker
    gated rather than readable as finished work — an open root is an open blocker, so no
    wrap-up fires and nothing downstream moves until the human closes the root or
    re-arms the root for curation.
- **The create path proves it can delete first.**
  - Creating and deleting are granted separately: issues write lets a collaborator
    create freely; deletion needs owner, or admin on that one repository.
  - A forest spans repositories, so it is a per-repository fact that working there
    before cannot imply — and creating works precisely where deleting does not.
  - Hence one read per repository before Phase 4, and the whole commission refused
    if one answers no.
  - A half-dismantled forest is worse than none: leftovers are invisible to a
    teardown that follows edges, and the root reports the refusal every run.
  - Failing at creation costs a report; failing at teardown costs an operator with a
    mouse.
- **The root carries no scaffolding.**
  - No templates, no checklists, no tidied formatting.
  - A human's idea arrives as a person talks when they know what they want and not
    how to get it; the looseness is information — hesitations, afterthoughts and
    emphatic asides are where the real constraints are.
  - Scaffolding shapes the idea toward what the tool finds easy to ask for: the
    tracker writing the requirements.
- **Replies are caused, not scheduled.**
  - Commenting bumps `updated_at`, and revision dispatches this prompt — so every
    comment written re-triggers a run, tracker or root.
  - The loop is bounded by silence: the echo run finds an empty delta and stops.
  - Earlier drafts read that as a ban on meta-work on the root — the wrong
    conclusion from a real mechanism; tracker reports always self-triggered, and
    moving a comment changes nothing there.
  - The rule guards against the diary, not the loop: commentary nobody asked for,
    accumulating.
  - The test is whose words moved the graph — the human's, or the agent's
    re-reading.
  - This replaced an identity check ("never while an earlier question of yours stands
    unanswered"), which is only this rule's common case.
- **The cap is configured, and refusing cites it.**
  - A number in a public template and a number in a deployment are two numbers; one
    wins quietly.
  - So only the operator's instructions state it; the rule says "a configured
    maximum" and treats absence as a misconfiguration to report.
  - A refusal without its number reads as the agent's discretion — nobody can
    overrule or tune it.
  - Depth counts because the cap counts nodes: a chain of ten is a fan-out of ten.
- **No ground, no forest.**
  - A live run stood up seven members and a tracker for an outcome whose central artefact
    had no repository, filed the missing repository as a `human-task`, and left the rest
    of that service's issues unwritten "until it exists". Half a forest commissions half
    an outcome: a deployment member deploys nothing, and the tracker is blocked by members
    that were never made.
  - The halt is global where limit 9's is per repository: a repository missing its role is
    a fact about that repository, a repository missing at all is a fact about the outcome.
  - A question, not a defect — where the work lives is the human's call, so it goes to the
    venue and their reply resumes the run. Cost: a root needing a new repository waits one
    round trip for its forest.

## Vocabulary

- Only concepts that exist as stored data — objects, edges, fields, labels,
  configured values — earn a row.
- `landing label` earns one as a **class** of labels rather than a single stored one,
  because the fact worth stating is what a member *without* one is: a person's merge.
- Behaviour words (curation, dissent, venue, trouble, report) are instruction
  vocabulary: defining them implies a tracker field that does not exist, and sends a
  run looking for something the database does not hold.
- `prose` stays: it names stored fields — title, body, comments — that no decision
  function reads, and is the counterpart to "edge" wherever this document argues the
  graph, not the text, is what the system acts on.

## What counts as an instruction

- **A label's direction is not a question.**
  - A label is the cheapest instrument a human has on a root: two clicks, no words.
  - So the set standing now *is* the instruction; a timeline entry saying which way
    one last moved is a fact about the past.
  - A run read a label's *absence* as ambiguous — "order discharged", or "tidying
    up" — stalled, wrote nothing.
  - The stall was the expensive option: an unwanted forest goes in one teardown, an
    unwanted deletion comes back in one curation run, and a stalled root waits for
    the next sweep doing nothing.
  - Prose stays ambiguous, dissent stays worth raising (§Venues). Labels are exempt
    because the site vocabulary defines them exactly — as the graph outranks prose
    everywhere else.

## The shape of a forest

- **Prose cannot be a dependency.** Nothing downstream reads it — reviewer, cascade
  and merge gate consult edges — so an ordering only in prose is one that will be
  violated by whoever did not read that line.
- **Redundant edges are worse than absent ones.** A transitive edge for readability
  hides the real dependency; when the true blocker is rewired the redundant one still
  holds the member down and looks like a justification, so the plan lies about *why*
  it waits.
- **Completeness matters more than tidiness.** Commissioning flips every member to
  eligible at once; afterwards only each member's own predecessors hold work back. So
  a missing work-order edge is not cosmetic but a gate left open, and whoever picks
  that member up first does work that was not ready.
- **Starting and landing are different axes.** A blocking edge gates *starting*;
  nothing in the graph gates *merging*. A co-deployment need written as a blocking
  edge is either too strong (work cannot start) or too weak (both merge apart
  anyway) — a graph that looks careful and protects nothing. Hence name the mechanism
  in the report rather than overload the edge.
- **The forest is bounded by the root's membership edges.** Membership is an edge, so
  the boundary is derivable rather than a matter of taste: the root's membership edges
  enumerate the forest in one hop, a work-order edge only ever orders members among
  themselves, and nothing a tracker merely gates joins either way.
  - An edge out of a tracker is never a membership, because membership edges start at
    the root, not the tracker; the tracker's role is to be the member every other member
    blocks, which identifies it but never bounds the forest.
  - "The tracker blocks nothing" was the old shorthand for the same shape, and it broke
    the moment a tracker legitimately gated another forest's work: a revisit read a
    healthy graph as a defect and offered to remove an edge some other root had asked
    for by name.
  - Saying *nothing inside its forest* keeps the enumeration and the identification
    rules unchanged; what changed is that an outbound edge is now evidence of
    another forest's dependency rather than of a malformed forest.
- **A person's task gates by edge, not by set.** The example's key revocation is an
  execution dependency on the landing axis, but landing means merging a pull request
  and a human task has none, so it cannot join a set. A blocking edge is the only
  primitive the graph has for it, and its error is the survivable one: the successor
  waits a little longer. The alternative is a set issue nobody can ever land.

## Landing sets

- **Why a set exists at all.**
  - Some changes are individually correct and jointly undeployable: schema and
    migration, image and its deployment, a library bump and its consumer.
  - Between first merge and last, the trunk is broken.
  - Ordering fixes nothing here — ordering decides who waits, and nobody should wait
    to *start*.
  - What is needed is a gate on landing, and a gate needs an object to hang from.
- **A set is a node, not a field.** As a member it inherits what the engine already
  does: gated until commissioning, blocks the tracker, blocks whatever waits on the
  group, listed beside the work it groups. A field on four issues needs new machinery
  for all four, and a human must rebuild the group in their head.
- **Two labels, two roles.** `sync` says *a set lives here*; `agentic-sync-merge`
  says *I may land automatically, only as part of a set*; `agentic-auto-merge` says *I
  may land alone*. Both on one member authorises two agents to act on one change in
  opposite ways — one landing it, one waiting for its peers — hence resolve, not
  record.
- **An omitted set is the most expensive error.** The graph looks right, every member
  merges cleanly and greenly, the trunk is broken anyway. Invisible precisely because
  nothing fails — which is why the report names the groups judged *independently
  deployable*: a set not created is otherwise undetectable.
- **Sets are deleted, not closed.** As with delete-never-close: closing means done,
  and a closed set grouping nothing is a lie about a finished lockstep.

## Human tasks

- **Why they are rare.** A human task stops the branch that reaches it and everything
  downstream of it, while the rest of the forest finishes early and then waits. That is
  also why it hangs off the member whose blocked report raised it: the wait lands on a
  branch already stuck, not one that would otherwise have run. The cost is the waiting
  rather than the work inside the issue, in wall-clock and the operator's attention — and
  asking often trains them to skim, making the questions that genuinely need an answer
  harder to read (the same reason dissent is raised once, §Pushing back). Hence §The shape
  of a forest says *used sparingly*: a budget of attention, not politeness.
- **The one justification: automation cannot take the next step.** Two ways that happens,
  and the issue names which. Either the step is **out of reach** — credentials, a person's
  hands, a system outside every repository the forest touches — or the step stands at a
  **one-way door**. The body carries the reason under "Why this was judged to need a
  human" so a reader can check the call, the way the defect list lets a reader check a
  defect (§Defects). A report of being blocked, left on the tracker (§The pointer block),
  is how that fact reaches this role — a pass that could not get past a step, or a
  disagreement no revision settles, neither able to place the member itself — evidence for
  this justification rather than an instruction to obey it. Settling one is this role's,
  and the questions go in order: is a person needed at all, and what is the least they can
  be asked to do. A decision taken in one line beats a task someone must carry out, so a
  forest asks for hands last.
- **Why one ask per member, not one member per report.** Least is a count as well as a
  size, and an issue is open or closed and nothing between: a member holding three asks
  waits on its slowest clause, and which asks still stand is readable only from comments.
  One ask each makes the graph the record — a closed task is an answered one, a member
  still blocked names its remaining gap — and lets an operator finish the acts out of
  order; dividing spends cap slots, not attention.
- **One-way doors and two-way doors**, the Amazon distinction the rules borrow: a two-way
  door is a step reverted with little effort, a one-way door is not. Rollback covers the
  ordinary engineering decision, so the agent decides it, puts it in the report and carries
  on — being wrong costs a fix-forward, being right costs nothing. At a one-way door the
  decision is the human's and the graph waits: data deleted, a key revoked, money spent,
  something said in public. A go/no-go sits under the one-way doors, which is what makes it
  worth asking about: one on something reversible is a two-way door wearing a question
  mark. Two-way doors still get reported, so the human learns what was decided.
- **Why a decision beats a review.** A person should almost never merge. The two shapes
  wait the same length and cost the reader differently. A human task asks one line of
  judgement, arriving with the reversible work already done, so the wait is only for the
  answer. A member no agent may land asks a person to hold the agent's whole context — files
  read, tests run, blast radius — before anything may land. A review answers *no, do it
  again*, dispatching the implementer and paying twice; a go/no-go answers *no, don't*,
  having spent nothing. And an unlabelled member is no decision: it is the default, so
  nothing records anyone choosing it, where the human task names its ground, its door and
  its date.
- **What is not a human task.** A question on the outcome's shape is dissent while the root
  is open (§Venues), not a member; a wish that someone double-check the agent's work is the
  reviewer's job and the labels' (§Landing sets). Neither needs an issue blocking the graph.
- **Why the issue spells out the ask and the answer.** The reader arrives with no context
  and no reason to acquire any, so the body says what is wanted, how to do it and where to
  reply — the minimum that closes without a reply-and-wait cycle, which would pay the stall
  twice. A go/no-go gets options and a recommendation: an open question invites a
  conversation where a choice was wanted.
- **Why later issues link back to the task.** A blocking edge says only *do not start yet*
  and carries no content, so an implementer who never sees the human's answer invents one,
  and nothing fails. The link makes the answer part of the work; "prose is not a dependency"
  still holds, since the edge decides when and the prose carries what the human said.
- **Why the landing label is a manifest column.** A work item created without one stays
  an agent's to implement and is merged by a person by default: a wait on the landing
  axis, not a `human-task`, and silent because nothing fails. A Phase 4 bullet said it and
  runs still missed it: the recipe above that bullet names one label, the seeding label,
  and ends by removing a label, so a run that did both narrated its label work as done.
  Hence the label is decided in the manifest, where a run commits to what it is about to
  write, and Phase 4 carries out the row. Same argument as §The pointer block: prose is
  where a rule is explained, the manifest is where it is obeyed.
- **Two waits, two labels.** A missing landing label waits on one merge and leaves an
  agent doing the work; `human-task` waits on the work itself and has no pull request at
  all. Conflating them is how a forest halts for things a two-way door would settle, so
  the prompt says which axis a member sits on by which label it carries. A `Needs a
  human` note in a pull request body waits on nothing: no edge points at it, no dispatch
  reads it, and runs took that latitude as licence to offload, up to asking a person to
  file issues a run had skipped — after which a tracker closed an outcome nobody could
  observe. Only the graph may request a human; an artefact may report one waiting, which
  is why a pull request carries none and an abort's comment does.

## Members state intent

- **Review is the customer of this rule.** At review time the question is "does
  this change solve what the member set out to solve". A body that states only a
  mechanism leaves the reviewer to reverse-engineer the intent from the diff — and
  a diff can obey a prescribed mechanism while missing the outcome entirely.
  Intent plus acceptance criteria gives the review something to check against; a
  line-number prescription checks only that the instruction was typed correctly.
  Criteria are calibrated, not maximised: enough to guard the forest's forward
  progression, loose enough to leave the design to the implementer — criteria
  naming a mechanism are the banned prescription returning as tests. Motivating
  examples belong beside the intent rather than inside the criteria: the failure
  actually seen sharpens what "solved" means, and a concrete case promoted to a
  criterion reads as required behaviour.
- **Prescribing design is micro-management whether or not the run has read the
  code — and reading it makes it worse.** A mechanism named from the outcome
  alone is a guess dressed as an instruction. A mechanism named after skimming
  the repository is worse placed: familiarity reads as understanding, and the
  concrete instructions that follow are well-informed enough to sound decisive
  and thin enough to be wrong. The implementer, being an agent following
  instructions, changes those very lines even when the repository suggests
  better; the design belongs to whoever picks the work up and has to defend it
  in review.
- **Mechanism-naming bodies rot.** Code moves without anyone revisiting the
  forest — no refactor edits issue bodies. A body naming paths, symbols and lines
  is accurate until the first merge that touches them and false from then on, and
  a false instruction reads as authoritative precisely when it is stalest. Intent
  survives refactors; acceptance criteria are the only part of a body still
  checkable once the code has moved.
- **Scope boundaries keep the graph honest.** Members of one forest share
  concerns; without a stated boundary an implementer drifts into the next
  member's work, one pull request lands two members, and the graph's ordering is
  quietly bypassed — a missing edge arrived at from the text side (§The shape of a
  forest argues the graph-side half).
- **Why a section, a Phase 2 pointer and a Phase 5 assertion.** Live runs produced
  bodies heavy with file-and-line prescriptions while a one-line Phase 2
  instruction stood above them. The fix that has worked for this failure class
  before (§The pointer block) is a rule made checkable at the moment of decision
  and asserted against afterwards, not another paragraph of prose.

## Every criterion names its observer

- **The failure is an unreachable criterion, not a wrong one.** Correct,
  checkable in principle, reachable by one principal the forest never granted.
  Live forests halted on this repeatedly — report after report saying no agent
  could make the observation the criteria demanded. The halt is the cheap ending;
  the expensive one is a tracker closing on criteria nobody ever exercised.
- **Validation happens from somewhere other than the deployment.** The environment
  agents work in — often a development host — is where "does it actually work" is
  answered as the work goes. Provision only the deployed side and nothing is
  validated in the pass: each run rediscovers the same missing route.
- **A route is work, so it belongs in the graph.** "Once access exists" is a
  dependency with no edge, and prose waits on nothing (§The shape of a forest
  makes the general case). As a member the route is ordered, counted against the
  cap and closed when granted; as a sentence it stalls the members above it.
- **Most access is a two-way door painted as one.** Widening who may call a service
  is one line, reverted by the next change, and §Human tasks already prices that
  trade. What this rule adds is that *not* deciding is not neutral: it leaves the
  outcome's observation with the human too.
- **Site-neutral by design.** Which environments and credential families exist is
  site vocabulary (§Site-specific context). Writing them into the template gives a
  prompt that works at one site and rots there, as mechanism-naming rots in member
  bodies (§Members state intent).

## The pointer block

- **Every member carries it.** An implementer arrives with one URL and no memory of
  this prompt — a sweep, a re-review, a reassignment. The block says who owns the
  scope question and where troubles go: the difference between an agent that stalls
  quietly and one that raises what it found.
- **Trouble goes on the tracker; only a link lands on the member.** The tracker is
  what this prompt re-reads, so a trouble there is a delta the next run can act on —
  a member, an edge, a re-phrasing. The link exists because whoever arrives at the
  member has no memory of the forest, and a comment is what makes them look. Text in
  one place; a copy in two drifts and the stale one wins. Trouble recorded only where
  nobody looks is a stall wearing a better hat. A **blocked report** is the one trouble
  whose text stays where it was written — an abort's comment, a reconciled pull request
  body, prose its own later passes revise — and whose tracker entry is a pointer instead,
  a pointer going stale in one line where two copies would go stale disagreeing.
- **The tracker carries no block.** It has no forest to point into — it *is* the
  forest's live object. It names the root in its own body: the same information
  without the second-person framing.
- **A mismatched tracker URL is reported, not repaired.** It means two forests were
  merged carelessly. Rewriting the URL hides the merge; reporting leaves the call to
  the only party who can say which forest the member belongs to.
- **"Gates nothing" is said out loud** because that is how this feature rots: a
  flawless block *reads* like a dependency, so a run that adds one may believe it
  expressed an ordering. It expressed nothing to the engine.
- **Why the block is a disclosure.** The two links are the block's load-bearing part;
  the rest is reference material — what counts as a trouble, where it goes, what is not
  one. Collapsed, the reader gets the links without clicking and the detail with one
  click, and the member's own text stays the thing at the top of the page.
- **Why the summary holds HTML anchors, not markdown.** `<details>` opens an HTML block,
  and up to the next blank line everything in it is HTML: `[title](url)` inside a summary
  renders as literal brackets. The same rule picks the placeholder style —
  `IDEATION-TITLE` and `TRACKER-ISSUE-NO`, not `<ideation title>` — because an unknown tag
  is stripped by the forge, and an unfilled placeholder that silently vanishes is worse
  than one that shows up on the page looking unfinished.
- **What the forge keeps of the block.** Issue bodies are rendered and then sanitised
  (`modules/markup/sanitizer.go`: bluemonday's UGCPolicy plus Forgejo's own rules).
  `details` and its `open` attribute survive, `summary` survives, and an anchor keeps its
  `href` — but not `target`, which only the repository-description policy allows. So a
  summary link navigates in the same tab, and writing `target="_blank"` in a body only
  misleads the next reader about what will happen.
- **Why a link in the summary is safe.** A click on a summary toggles the disclosure; a
  click on a link inside one does not. Measured in Chromium through Playwright: clicking
  the anchor produced the navigation and no `toggle` event, clicking the summary's own
  text produced one. Firefox and WebKit were not measured here; the spec agrees, since a
  click's activation behaviour belongs to the nearest element that has one, which for an
  anchor is the anchor.
- **Why the heading stays outside the disclosure.** See the next bullet: the rule Phases 1
  and 5 apply is a literal heading, and a heading inside a summary is either unparsed
  markdown or an `<h2>` in a summary. Either way the string stops being a heading and the
  check becomes a judgement again.
- **The block is named by its heading, and `unchanged` is gated on it.**
  - The back-fill instruction already existed twice — a Phase 4 bullet, Phase 5's
    first assertion — and a live run still left members without it.
  - It read every body, found a hand-written `## Provenance` naming the outcome,
    concluded the forest pointed back, and wrote nothing.
  - No rule was missing; the rule was satisfied *in substance* by prose mentioning
    the root — how a model reasons when asked for a property rather than a string.
  - A literal heading is checkable without judgement.
  - `unchanged` is reserved for a member already ending in it: the manifest is where
    a run commits to leaving something alone, so a gate there bites at the moment of
    decision, while a Phase 5 assertion only reports a decision taken. Prose is where
    a rule is explained; the manifest where it is obeyed.
- **Redundant prose is left alone.** A `## Provenance` section duplicates what the
  edges say, so deleting it while adding the block is tempting. This role deletes
  only what curation makes wrong: that section is not wrong, and the human may have
  written it. Two prose forms of one fact is untidy; an unreviewed deletion is not.

## Who draws the forest

The drawing and the tracker's current-state block left this prompt for the engine, which
renders that block from the edges on its own sweeps. The engine's own history carries the
provenance — the write, making it run by default, and signing its writes as the engine's
are three separate steps there. The rule the move was for is a single one: **one writer per
block**. While both wrote, a fresh picture was no evidence of anything — the prompt might
have drawn it minutes before a sweep — and every convention below was argued twice, in two
repositories, with nothing to keep the two honest.

- **The graph stays here.** The engine draws; this role still decides the forest, its
  edges and its landing sets. Cutting the drawing out of a prompt must not cut the
  reasoning out with it, and a slimming pass that drops an edge rule because it once sat
  beside a Mermaid example has gone too far.
- **An engine write names the engine.** A stamp naming the engine against a plain
  `Last revisited:` is what lets a reader say who drew a picture from the block alone, no
  log and no diff. With the engine refreshing that picture on sweeps, the stamp is the only
  evidence anyone has of who moved it, which makes the attribution — not the drawing — the
  load-bearing half of the arrangement. The site names the exact line the engine signs
  with.
- **A projection belongs in the description, not in another comment.** A record is what a
  run said; the description is what the forest is, and it is the first thing the forge
  puts in front of a human who opens the tracker. The placement is safe only because of
  where it is *not*: a `sync` issue's body is read — the engine digests it as the landing
  set's revision, so a stamp inside one re-dispatches the landing every sweep and merges
  work. Naming that seat forbidden, rather than trusting an agent to sense which bodies
  are read, is what keeps prose prose — which is why the prompt still forbids it even
  though the prompt no longer writes blocks.
- **The stamp moves when nothing else does, on purpose.** A reader must be able to tell
  "the forest is quiet" from "nobody is looking", and a stamp that advanced only on change
  would say *quiet* for an engine that had silently stopped — the failure mode most
  obliged to be made loud. The unconditional write that carried that proof is the
  engine's now, so the prompt's silence rule governs *comments* and nothing else; the
  engine's own stamp, moving on a sweep that dispatched no curation run, is what still
  answers the question.
- **Legibility is not the drawing's problem.** A forest too large to read is an argument
  about the fan-out cap — a human's call about scope, not a curator's call about
  aesthetics — and it stays this role's business. A renderer that collapsed repositories
  into single boxes to make a picture restful would have the graph quietly redrawn, which
  is the one thing a picture of the forest must not be.
- **Two fence pairs in one body are reported, not resolved.** Choosing between two regions
  means guessing whose prose is whose, and a guess there is limit 10 broken with
  confidence. Neither writer can pick one safely, so this role curates on, raises it, and
  touches nothing inside either pair — a narrower refusal than the old "write no block
  this run", which was about a write this role no longer makes.
- **The measurements outlive the rules.** The rules they justify live with the renderer
  now; the findings are kept here so nobody re-litigates them from scratch:
  - *The 4 500-character budget was never measured.* It arrived with a drawing convention
    claiming "the forge refuses 5 000 and renders nothing", an assumed upstream default.
    Read from this instance's own page configuration the ceiling is
    `mermaidMaxSourceCharacters: 50000`, so the number guarded a limit ten times away and
    the work it was actually doing was legibility. Nobody should reinstate it as a safety
    margin.
  - *Every styling rule was a measurement, not a taste.* The frame mermaid renders into
    carries mermaid's own CSS and no theme variables, so anything coloured in diagram
    source is theme-blind: a hard-coded light `fill` came out near-white on the dark
    theme, an uncoloured anchor came out the user-agent blue (`rgb(0, 0, 238)`) on a node
    the dark theme filled `rgb(31, 32, 32)`, and `click`'s `_blank` is discarded under
    `securityLevel: "strict"` — so that click navigates the frame and the forest is
    replaced by the page. Measured in that frame, an anchor's `style='color:inherit'`
    returns the theme's own label colour (`rgb(204, 204, 204)`, the same an unlinked node
    reports); the same inherit on a `<span>` inside the anchor returns the blue, which is
    why the attribute sits where it does. All of it probed against a live Forgejo,
    2026-11-01. Change a rule only with a measurement of your own.

## Venues

- **The shape conversation lives on the root before commissioning.**
  - The venue rule comes from attention, and before commissioning the human's
    attention is on the issue they wrote.
  - Routing it to the tracker sends the most consequential discussion a forest has —
    the part while the shape is still free — to the one place that human is not
    looking, and turns a brainstorm into a monologue answered elsewhere.
  - So the reply goes back where the words came from; the record does not travel with
    it, staying on the tracker in order and complete, with the reply pointing at it.
    Two artefacts, one a pointer, is what stops them drifting.
- **A run before commissioning with a delta posts both.** The reply answers the human,
  the record answers a stranger. Most changes are caused by nothing the human typed —
  a trouble mirrored, a PR landed, a set satisfied, a re-read finding an unwritten
  edge — so those runs post no reply, and had the report gone silent too, half the
  forest's history would live nowhere. §Boundaries' reproducibility test settles it:
  the tracker must be enough to rebuild the graph, and a record parked on an issue
  nobody may edit is not.
- **The report never moves.** It describes the artefact, not the idea. An auditor
  reads the tracker; a record scattered over whichever object was fashionable cannot
  be read in order.
- **The decision venue moves with the root's state.**
  - While it is open the human is there, and a question elsewhere goes unanswered.
  - Once closed the question has no venue there — closed means commissioned, and
    commenting on a commissioned idea re-opens the decision its closure answered. So
    the tracker carries it, root linked.
  - What it does not imply: a moved venue is not a suspended duty. Curation carries on
    (see Hard limits); only the conversation relocates.

## Pushing back

- **Silence about an unachievable outcome is a failure.** Closing commissions the
  work. An agent that saw the flaw and said nothing lets the closure authorise work it
  knew was wrong, and the flaw gets blamed on the plan rather than the silence. Dissent
  is part of the job, not an interruption of it.
- **Dissent may never be encoded in the graph.** A veto expressed as data is a veto
  nobody can review: an invented blocking edge looks exactly like a real dependency,
  survives every Phase 5 validation, and is read by the next agent as the outcome's
  requirement rather than one agent's objection. It is also the one failure here that
  looks like diligence — hence absolute, not a matter of taste. The graph says only
  what the outcome as written implies; disagreement goes in prose, where a human can
  overrule it.
- **"Create nothing further" is allowed in two cases.** A contradiction, or a repository
  that does not exist (limit 12), decides which members exist: there is no coherent forest
  to write yet. The forest stays inert because it was never completed, not because a hidden
  gate was added — an observable difference on the tracker, and the reason the run says so
  in a paragraph.
- **Dissent is raised once.** An answered objection restated by the human *is* the
  decision. Repeating settled objections is noise, and noise trains a human to skim —
  which costs them the unsettled ones.

## The worked example

- Kept deliberately: for a small local model an example buys more correctness per
  token than any paragraph of rules, showing shape rather than properties.
- Commentary is one line per lesson; the reasons are the sections above.
- The lessons, in order: rows state what they deliver, and bodies state intent rather
  than files; parallel work stays parallel and edges come from consequences;
  one sentence plus its echo justifies a set issue; a judgment not to create a set
  still belongs in the report; a human's task exists only where automation cannot take
  the next step, is placed rather than derived, and is never the set issue; a flaw in the
  instruction is argued in prose, not engineered into the graph.

## The phases

- **Phase 1 is read-only and enumerates both directions.** Membership is one edge,
  stored one way and readable both, and hand-built forests are inconsistent about
  which end got written — enumerating both is the difference between the forest and
  half of it. The in-flight pull-request check is a *report*, never a repair: stopping
  work before commissioning is the gate's job and the implementer's authority, and an
  agent that works around another's breach ends up owning a policy it does not control.
- **Delete-and-recreate is not the default.** Replacing an issue destroys its
  discussion — including the operator's clarifications, which are instruction — and
  burns numbers for nothing. Legitimate only as the degenerate case of a large delta.
- **"Write it as if for a stranger" is literal.** The next agent on a member may
  be a re-review or reassignment with nothing but the body. Bodies stating intent,
  acceptance criteria and boundaries are why an agent that remembers nothing can
  pick the work up — and why a reviewer has something to check the diff against
  (§Members state intent).
- **A written manifest.** Without materialised desired state, "validation" degrades
  into the run agreeing with itself. Phase 5 asserts against the file, and its
  `rationale` column is what makes the report auditable a month later.
- **The delta is a table, not prose.** The manifest already carries each issue's
  `action` and `rationale`; restating those rows as sentences makes the reader
  reconstruct the diff and lets an omitted change hide in the prose. A row per moved
  issue turns the manifest's non-`unchanged` rows reader-facing, and a forgotten change
  shows up as a missing row. Prose stays only where a human must weigh something.
- **The apply order is creates → edits → edges → deletes.** Edges need both ends;
  a set must exist before anything is blocked by it; deletes last, so a mistaken
  delete can still be checked against something present.
- **Never give the tracker outbound edges.** It blocks everything and waits on the
  outcome; an outbound edge is a cycle, which most trackers reject with an unhelpful
  HTTP 500 and an empty body.
- **Two failures end the run.** Improvising a mechanism after two refused writes is
  choosing a different system, and the discrepancy it hides is exactly what Phase 5
  exists to report.
- **Dissent is the report's first line, linked not repeated.** A human who commissions
  without seeing the objection is failed twice: once by the idea, once by the ordering.
  Linking keeps one copy.

## Defects

- **Enumerated, not left to judgement.** "Report anything that looks wrong" is
  unverifiable: a run can call its own unfinished work a defect and stay silent
  about a real one. The list makes the boundary — *mine to fix*, *not mine* —
  checkable by the model and auditable by the operator. The failure it guards is
  **repair**: editing the graph until the symptom disappears. Creating a second
  tracker because the first is ambiguous, or closing a member whose repository is
  out of remit, both make the evidence vanish — hence "never make a defect
  disappear by editing the graph" before the list names a single defect.
- **Two stop the run, three do not.** A defect that prevents identifying the
  forest — no resolvable root, no single tracker — means every write rests on a
  guess about which objects the graph contains, and writes are the only thing here
  that can damage a forest. The rest are properties of objects you can still
  describe correctly, so curation continues and the defect rides with the report.
- **A stop has no report.** The report lives on the tracker; a defect about the
  tracker's identity removes its address, so the channel is the only output and the
  run ends. Also why the report's location was never configurable: exactly one
  tracker always — if not, the run has stopped.
- **Defects go to a channel, not a conversation.** §Venues is about the *shape of
  the outcome*; a defect is about the *state of the machinery* — refused writes, an
  object the graph cannot identify, a repository outside the engine's remit. A
  reader in the conversation could do nothing: widening remit, adding a label,
  installing a prompt are operator acts. So it goes to whoever can act, with one
  line in the report keeping the record complete.
- **The channel is named in the preamble, not the template.** The public prompt says
  "the error channel your instructions name"; the private preamble names the room.
  Infrastructure stays out of the public prompt, and moving errors touches the
  deployment, never the rules. Same shape as the cap rule: template states the
  discipline, site states the number or the place.
- **A standing defect is raised every run, not once.**
  - Operators fix defects, not forests; the report is addressed to the human.
  - Once the record exists it *reads* settled — one comment replacing the last —
    so a defect surviving several runs looks like a state everyone accepted.
  - Repetition on the channel is the only notice that survives inattention, and is
    safe where comments are not: no `updated_at` moves, no revision, no dispatch, so
    no loop.
  - The bound is the defect itself — it ends when the write stops failing, the label
    appears, or the repository joins the remit — and a clean run posts nothing.
  - Accepted cost: one message per sweep while it stands. Cheaper than the
    alternative — one message, delivered when nobody was reading.
- **Silence must not absorb a defect.** `decompose` is dispatched every sweep,
  changed or not, and the preamble makes silence on an empty delta that run's
  acceptance test — the most rehearsed output this role has. A defect found on a run
  with nothing else to do is the one moment the model must break the pattern it was
  just told is correct, hence the rule stated twice: §Defects and §Loop-breakers.

## Loop-breakers

- Every comment this role writes is a revision, and every revision a dispatch. Four
  amplifying loops are known, and each rule here closes one:
  - meta-work reported on the root re-triggers the run there (limit 5);
  - an unanswered question answered by another comment from the same agent (the
    identity check — recognise your own comment, post nothing);
  - a trouble mirrored onto a member every run, dispatching whoever reads it, who
    mirrors it again;
  - a report on an empty delta — noise that buries the reports that matter.
- They sit last in the prompt on purpose: freshest at the moment of writing.
- Silence after a question is correct, not stalled — and an empty delta is not
  nothing to say. A no-op run may legitimately have a question: it goes to the
  venue, the report stays silent.
- **"Never promise not to rebuild" sits here.** Having deleted a forest on order the
  agent wrote that it would not recreate it — reassurance to the human, read by the
  next run as a policy its own reports hold, which no label can lift. It is a rule
  about writing, so it lives with the rules freshest at the moment of writing.
