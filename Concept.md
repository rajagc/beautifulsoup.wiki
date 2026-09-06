concept

The stack, not the pipeline
What you're building is a three-layer operating model, and the lifecycle stages run horizontally across all three:
Decision layer (you). Owns intent, trade-offs, and gates. Irreducible.
Judgment layer (human SME). Domain expertise that challenges the AI's output. Rotates by stage — a behavioural designer at concept, a security architect at build, a growth lead at launch.
Production layer (AI companion). Drafts, researches, synthesises, monitors. Fast, tireless, confidently wrong in ways only the SME will catch.
The rule that makes it work: AI drafts, SME challenges, PO decides. Three roles, never collapsed into two. The moment AI drafts and PO decides with no SME in between, you've built a very fast way to be wrong.
The thing that makes it a companion rather than eight tools
This is the piece most people miss, and it's the actual architectural decision in front of you.
If each stage uses AI independently, you don't have a companion — you have eight disconnected AI usages that each forget everything. The design AI doesn't know what the concept AI assumed. The marketing AI invents positioning that contradicts the FSD.
What you need is a product context spine: a single, version-controlled knowledge base that every stage's AI reads from and writes back to. Practically, a repo containing your concept note, reward economy model, personas with evidence sources, FSD with requirement IDs, ADRs, design tokens, GTM positioning, and the decision log. Every AI interaction at every stage starts by loading relevant context from it and ends by committing what changed.
This is what turns "we use AI a lot" into an operating model. Build it in week one, before the FSD.
Stage by stage
1. Conceptualize
 PO question: what behaviour are we changing, and for whom?
 SME: behavioural design / domain expert
 AI: market landscape, academic synthesis on motivation, analogous product teardowns
 Gate evidence: concept note + reward economy model with anti-gaming rules
2. Evaluate (business case)
 PO question: is this worth building, and can it make money?
 SME: finance / commercial
 AI: TAM sizing with sources, unit economics model, sensitivity analysis, competitor pricing
 Gate evidence: business case with named assumptions and kill criteria. This is the gate most solo POs skip and most regret.
3. Define
 PO question: what exactly are we shipping, and what are we not?
 SME: product manager
 AI: personas, user stories, edge cases, NFRs, traceability matrix
 Gate evidence: FSD v1.0, every requirement carrying an ID
4. Design
 PO question: does the experience deliver the intended behaviour?
 SME: UX designer + accessibility
 AI: component specs, flow variants, copy, WCAG audit
 Gate evidence: tested prototype with real users, not just an approved Figma file
5. Develop
 PO question: are we building it right?
 SME: lead engineer / architect
 AI: this is where AI-DLC or Spec Kit lives — implementation against spec
 Gate evidence: feature complete against requirement IDs, ADR log current
6. Test
 PO question: does it work under real conditions?
 SME: QA lead + security
 AI: test generation, load scripts, exploratory bug hunting, threat modelling
 Gate evidence: coverage against every ID, zero open P1s, security sign-off
7. Deploy
 PO question: can we ship, and can we roll back?
 SME: DevOps / SRE
 AI: pipeline config, IaC, runbook generation, release-note drafting
 Gate evidence: rollback tested, observability live, event schema emitting
8. Market
 PO question: will the right people find and adopt this?
 SME: growth / brand
 AI: creative variants, segmentation, channel research, performance analysis
 Gate evidence: CAC and activation inside modelled range
9. Operate
 PO question: is the business healthy and improving?
 SME: you, plus support lead
 AI: your AIOps layer — anomaly detection, cohort health, tier-1 support, fraud signals on scoring behaviour
 Gate evidence: weekly benefit-realisation review against the business case from stage 2
Where enterprise discipline actually lives
Your "without compromising" constraint comes down to one line: AI can produce the artifact, but AI must never be the evidence.
An AI-generated persona is a hypothesis. A persona backed by eight real user interviews is evidence. An AI-projected TAM is a starting number. A TAM triangulated from named public sources is a business case. Enterprise PDLC rigor is fundamentally an evidence chain, and that chain has to trace to something real at every link.
So the discipline is: keep the evidence chain human and real, let AI do everything around it. Four registers make that auditable — decision log, requirement traceability matrix, risk register, and AI provenance log (which artifacts were machine-generated, reviewed by whom).
Your three lenses map cleanly onto this. Customer-centricity is enforced at gates 1, 4, 6, 9 by requiring real user evidence. Business viability is enforced by the stage-2 business case being re-tested at every subsequent gate rather than filed away. Efficiency is what the AI layer buys you, and it's the output of the model, not a design goal you optimise directly.
The honest gap in your setup
You have interns and freelancers. You do not, as described, have SMEs. Interns plus AI is not a substitute for an SME — it's two confident non-experts agreeing with each other, which is worse than one non-expert working alone.
You don't need SMEs at all nine stages. You need them at the three where being wrong is expensive and discovered late: reward economy design (stage 1), security and data privacy (stages 3 and 6), and GTM positioning (stage 8). Buy fractional or advisory time for those. Everywhere else, interns with AI and your review is genuinely fine.


