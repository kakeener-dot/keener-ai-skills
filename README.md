# keener-ai-skills
Skills for Claude
# AI Collaboration Skills

Two Claude skills that ask a person what they want to keep human *before* they
start prompting. Both are reflection and planning tools rather than production
tools: neither writes the user's finished work, and both are built so that the
more relational the writing is, the less the model contributes. I built them in
[month–month] 2026 and revised them based on watching students, educators, and
friends use them.

These have been tested informally, not studied. I designed the skills, ran the
sessions, and gathered the feedback myself, with no control group and no measure
of whether a decision made during a session changed what anyone actually did
afterward. Building the instrument that would answer that question is the work
I'm interested in doing next.

**`before-you-write/`** — Asks five questions about audience and intent, locates
the piece on a transactional-to-relational spectrum, then branches: transactional
work gets a complete draft, relational work gets an outline and a set of questions
and no prose at all.

**`ai-collaboration-planner/`** — Walks a student through three diligence
questions before any delegation question on a specific assignment, and produces a
collaboration plan and a disclosure note. It will not write the graded work.
