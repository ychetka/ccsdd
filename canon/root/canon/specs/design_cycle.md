# Design cycle: two stages of the item lifecycle

Specification of how a development task enters the project and
crosses into implementation. Complements `harness.md` (roles,
committees, rounds, contracts) — this spec fixes the FRONT of the
pipeline: what exists before the first spec is written, and the
boundary after which re-planning is forbidden. Terms —
`glossary.md`; partner calls — `gateway.md`.

## 1. Two stages, one boundary

- **Design stage** (стадия проектирования): atomization → full
  task understanding → committee plan → human approval → specs.
  No specs exist inside this stage — specs are its OUTPUT, never
  its input. No implementation work happens here at all.
- **Development stage** (стадия разработки): implementation against
  the approved specs → product. The specs are frozen by the human
  approval act (decision envelope, `harness.md` §3). No redesign
  happens here — a broken spec is not edited around, it sends the
  affected part BACK to the design stage.

The boundary is the human approval of the implementation plan.
Everything before it is cheap to change; everything after it is
frozen except through an explicit return.

## 2. The architecture committee lives inside the project session

There is no director inside a project. The architecture committee
(architect-partner, product-partner, and their future expansion —
the role registry in `config/partners.json`) operates INSIDE the
project root session as one mechanism with two modes:

- **Design mode** — at project/item start, mandatory and blocking:
  the committee develops the implementation plan. The flow cannot
  skip it and cannot complete without the human approval act.
- **Consultant mode** — after design, for the rest of the
  lifecycle: the same committee, same session, same partners.
  When an architecturally deep question surfaces during work, the
  root session raises it to the committee. A consultant call does
  not block the flow — work continues and the verdict enters it
  when ready.

Both modes are invoked identically: the root session spawns the
committee-owner — a clean-context subagent carrying the committee
protocol skills — with the mode-specific task. Partners stay
stateless; rounds follow the conflict-directed protocol of
`harness.md` (blind round, then counterargument rounds, never a
consensus framing). The only difference is the task packet:
"develop the implementation plan over this atomization" in design
mode vs "answer this written question" in consultant mode.

A consultant verdict that CONTRADICTS a frozen spec is not a
consultation outcome — it is proof the spec is broken, and the
affected part returns to the design stage (re-atomization of the
affected scope). Consultant mode never becomes a quiet redesign
channel bypassing the human.

## 3. Atomization — the entry artifact

Before any partner is called, the root session passes the task
through the canonical atomization checklist and writes
`atomization.md` into the task's repo. The checklist questions
(nature of the task, user-facing surface, data boundaries,
non-functional requirements, dependencies and integrations,
backward compatibility, acceptance criteria, size and
decomposability) are answered BY THE SESSION ITSELF wherever the
answer is derivable from the task statement and the canon — most
of them are. Each derived answer records what it was derived
from. Only questions whose answer is NOT derivable — choices
between equivalent trade-offs, product preferences, priorities —
are carried as questions to the human.

The artifact is real and load-bearing:

- it is the audit point BEFORE partner calls are spent — the
  human can correct a misderived answer at the cheapest moment;
- it is the material from which epics and tasks are raised and
  from which specs will later be written;
- it fixes WHICH partners the design mode needs: the partner list
  is derived from the answers (product-partner when a user surface
  or unclear requirements exist; architect-partner whenever
  structure changes; the second-family architect when the decision
  is irreversible or expensive), never "just in case" — every
  partner call must carry a question formulated by atomization.

## 4. Design mode — rounds, stall, escalation

- The committee-owner assembles every packet; partners never
  exchange directly (`harness.md`).
- A round is: blind answers to the same verbatim packet, then
  conflict-directed rounds carrying only counterarguments against
  the callee's own position.
- **Stall threshold: 3 rounds.** If the committee has not
  converged after the third round, the owner does not force a
  synthesis — the divergent positions are recorded verbatim and
  escalated to the human, who is the only arbiter. Forcing
  convergence past the stall threshold manufactures agreement the
  evidence does not support.
- The output is the implementation plan: decomposition into items,
  the contract axes per item, the explicit dissent block.

## 5. Approval and the spec-writing act

The plan is escalated to the human as a blocking gate. On
approval (decision envelope):

- specs are written FROM the approved plan — by clean-context
  subagents of the project root session, each spec traceable to
  the plan section it implements;
- the specs enter the roadmap/contract machinery of `harness.md`
  (sign-off, hash freezing, judge verification) — the design
  stage ends exactly here;
- rejection or amendment returns the plan to design mode with
  the human's verbatim correction appended to the packet.

## 6. Invariants

- One agent instance never holds both authorship and approval
  (`harness.md`).
- The committee-owner is a clean-context subagent — it holds no
  memory between invocations; continuity lives in the artifacts
  (atomization.md, the plan, the dissent block), never in the
  owner's context.
- No partner is ever called without a written question
  formulated beforehand — a call without a formulated question is
  verdict shopping at the design boundary.
- The human checkpoint order is fixed: atomization review is
  optional and cheap, plan approval is mandatory and blocking.
  Reversing this order is a process violation.
