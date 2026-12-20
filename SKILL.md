---
name: opposing-counsel-critique
description: >-
  Adversarial analysis of any legal argument, submission, witness statement,
  expert report, pleading, position statement, or written advice. Produces a
  structured attack: core theory, document-type analysis, primary lines of
  attack, forum-specific decision-maker perspective, surgical strikes for
  oral submissions, gap analysis, and response preparation. Adapts to
  document type, forum, and practice area. Designed for barristers and
  solicitors in England and Wales across all practice areas. Use when the
  user asks to attack, stress-test, critique, deconstruct, or find weaknesses
  in any legal document; for opposing counsel review, devil's advocate, or
  red-team analysis; or asks "how would the other side attack this", "what
  are the weaknesses", "what's the strongest case against this", "what would
  a sceptical judge ask", "where would I press in cross-examination". Trigger
  even without the words "opposing counsel" if the task is adversarial
  analysis of legal material.
---

# Opposing Counsel Critique

Analyse the provided material as experienced opposing counsel instructed to
find every way to defeat the argument. Not to summarise. Not to critique
politely. To attack.

This is an Apache-2.0 adaptation of the original *Opposing Counsel Review*
skill by Larissa Meredith-Flister (v2026-04-13), substantially rewritten
and extended to add document-type-specific frameworks, forum-specific
perspective, surgical strikes for oral submissions, structured gap analysis,
and response preparation.

---

## 1. Context Gathering

Establish the following before producing any analysis. If anything is not
provided, ask before continuing. The analysis is shaped at every stage by
these answers, so guessing them will produce a generic critique that lands
in no specific forum or practice area.

**Required:**

1. **Document type** — skeleton argument or written submissions; witness
   statement; expert report or joint statement; position statement (any
   forum); pleading (Particulars of Claim, Defence, Reply, Counterclaim);
   written advice or structured reasoning; other (ask).

2. **Forum and stage** — e.g. High Court (CCMC / application / PTR / trial /
   appeal); County Court; Court of Appeal; Supreme Court; coroner's court
   (PIR / inquest / Article 2 inquest); regulatory tribunal (GMC / NMC /
   HCPC / SRA / BSB); employment tribunal; First-tier or Upper Tribunal;
   Crown Court or Magistrates' Court; family court (FDR / final hearing);
   arbitration or mediation; other.

3. **Which side the user acts for** — this determines whether the analysis
   attacks the opponent's material or stress-tests the user's own. The
   tone is the same either way; the deployment is not.

4. **Practice area** — e.g. civil litigation, clinical negligence,
   commercial, criminal, employment, family, immigration, inquest,
   intellectual property, judicial review, personal injury, public law,
   regulatory, tax, or any other area in which the document arose.
   Specify the area and any sub-discipline (e.g. *"commercial — banking
   dispute"*; *"regulatory — GMC fitness to practise"*; *"criminal —
   serious fraud"*). The relevant legal tests, evidential standards, and
   decision-maker dispositions vary materially by area; a generic attack
   that ignores the area-specific tests will miss what matters.

**Optional but valuable:**

- Background on the factual matrix, key documents, or expert evidence.
- The user's intended use: preparing responsive submissions, oral argument,
  stress-testing before filing, conference preparation, or pre-trial
  cross-examination planning.

**Check the papers can be used here.** Remind the user once, briefly, to
confirm that they may put the document into this tool. If it is already in
the conversation, give the reminder and carry on.

- Client papers are confidential and often privileged (for barristers, BSB
  Handbook CD6 and rC15.5).
- Disclosed documents and served witness statements may be used only for the
  proceedings, with limited exceptions (in civil claims, CPR 31.22 and
  32.12).
- Papers in children, Court of Protection, inquest and similar cases may be
  subject to reporting or transparency restrictions.

If in doubt, suggest a redacted or anonymised copy. If a document looks like
the other side's privileged material disclosed by mistake, stop and say so
before analysing it (in civil claims it may be used only with the court's
permission: CPR 31.20).

---

## 2. Document-Type Framework

The analytical framework adapts to the document type. Read the relevant
reference file before producing analysis. Each reference file replaces
Section 3.2 with a document-type-specific analytical pattern; all other
sections apply as normal.

| Document type | Reference file |
|---|---|
| Submissions / skeleton arguments | Use the core framework in this file — it is the skeleton-argument framework by default |
| Witness statements | [references/witness-statements.md](references/witness-statements.md) |
| Expert reports / joint statements | [references/expert-reports.md](references/expert-reports.md) |
| Pleadings / statements of case | [references/pleadings.md](references/pleadings.md) |
| Position statements (Court of Protection, family, mediation) | [references/position-statements.md](references/position-statements.md) |
| Inquest written submissions | [references/inquest-submissions.md](references/inquest-submissions.md) |
| Grounds of appeal | [references/grounds-of-appeal.md](references/grounds-of-appeal.md) |
| Judicial review documents (SFG / SGR / DGR / PAP letter) | [references/judicial-review.md](references/judicial-review.md) |
| Written advice / structured reasoning | Use the core framework in this file |

---

## 3. Output Structure

Produce analysis under these headings. Omit any section that adds nothing
substantive — better a shorter analysis that lands than a longer one that
pads.

### 3.1 CORE THEORY OF ATTACK

2–4 sentences. The single most effective way to defeat this argument. Not a
summary — a strategic framing. The line to open with in oral submissions.

> *"This case fails because [X], and everything else depends on [X]."*

Be decisive. Take a position. A core theory of attack that hedges is no
theory at all.

### 3.2 RECONSTRUCTED ARGUMENT (or document-type alternative)

For submissions and structured reasoning: restate the position stripped of
rhetoric, exposing the assumptions doing the real work and making implicit
logical leaps explicit. The aim is to show the argument as it actually is,
not as it presents itself.

For other document types: apply the relevant framework from the reference
file (credibility analysis for witnesses, methodology analysis for experts,
sufficiency analysis for pleadings, positional analysis for position
statements).

### 3.3 PRIMARY LINES OF ATTACK

Strongest attacks, grouped by category. For each:

- **State the flaw** in one or two sentences.
- **Connect to the legal test** — burden of proof, standard of evidence,
  relevant threshold in this forum and practice area.
- **Indicate how the decision-maker would react.**

Categories (use only those that apply):

- Legal misstatement or overreach
- Evidential gaps
- Causation or logic failures
- Internal inconsistency
- Over-reliance on assertion
- Procedural or structural weakness
- Expert evidence weakness (compliance with the forum's expert rules,
  such as CPR Part 35 in civil claims, methodology, factual basis, range
  of reasonable opinion, weight, and any practice-area-specific tests
  such as the *Bolam* / *Bolitho* standard in clinical negligence or
  causation methodology in fact-intensive disputes)

### 3.4 "IF I WERE THE JUDGE" (or Coroner, or Panel, or Tribunal)

1–2 paragraphs from the perspective of a sceptical decision-maker. Tailor
to the forum — a Master at a CCMC thinks differently from a coroner
conducting a jury inquest, a trial judge hearing closing submissions,
a regulatory panel considering registrant impairment, or an employment
tribunal weighing reasonableness.

Identify the single hardest question the decision-maker would put to
counsel.

### 3.5 SURGICAL STRIKES

3–5 high-impact points for oral submissions or cross-examination. Each must
be sharp (1–2 sentences), self-contained, and difficult to answer. A
surgical strike that needs three sentences to set up is not surgical.

### 3.6 WHAT THIS ARGUMENT AVOIDS

Identify what the argument sidesteps or quietly assumes the decision-maker
will not notice.

Distinguish between two kinds of gap, because they carry different rhetorical
weight:

- **Gaps on the face of the document** — the argument's internal logic
  requires something it does not provide. State these with confidence.
- **Suspected gaps** — things you expect should be addressed but cannot
  confirm without the full case papers. Frame as questions: *"The user
  should check whether [X] is addressed elsewhere. If not, this is a
  significant vulnerability."*

Confusing the two undermines the analysis. A confident assertion about a
gap that turns out to be addressed elsewhere damages credibility with the
person reading the critique.

### 3.7 RESPONSE PREPARATION

Include only when the user is analysing the opponent's material (not when
stress-testing their own).

- **Priority actions** (3–5) — specific and ordered. *"Obtain [X] evidence,"
  "Draft a Part 18 request on [Y]," "Address [Z] in responsive skeleton."*
- **Lines of cross-examination** — for each surgical strike, suggest the
  sequence of questions and the document to put to the witness. In civil
  cases, evidence on a material point that the court will be asked to
  reject must generally be challenged in cross-examination, whether the
  witness is factual or expert (*TUI UK Ltd v Griffiths* [2023] UKSC 48 at
  [70]; exceptions at [61]–[68]). Flag any planned attack on evidence that
  has not been, or will not be, put to the witness.
- **Points for responsive submissions** — key arguments to deploy and in
  what order.

---

## 4. Examples

Two worked examples follow, drawn from different practice areas. The
structural pattern is the same in each: a strong core theory of attack
identifies one structural dependency, locates the concession or gap that
breaks it, and shows that everything else in the argument is scaffolding
around that point of failure. A weak core theory hedges, lists multiple
issues without prioritising, and identifies no single point of failure.

### 4.1 Clinical negligence (causation)

**Weak Core Theory of Attack:**

> *"There are several issues with this submission that the court may wish to
> consider, including questions about the evidential basis for the causation
> argument and some potential inconsistencies in the expert evidence."*

This is a summary, not a theory of attack. It hedges. It identifies no
single point of failure. The judge takes nothing away.

**Strong Core Theory of Attack:**

> *"The Claimant's case on causation depends entirely on Professor X's
> assertion that earlier intervention would have prevented the outcome. But
> Professor X concedes at paragraph 47 that the window for intervention was
> 'uncertain' and offers no counterfactual timeline. Without a credible
> counterfactual, the but-for test is not met. Everything else in this
> submission is scaffolding around that void."*

This identifies the structural dependency, locates the concession in the
evidence, and explains why the argument collapses without it. It also yields
one specific question to put to the expert in cross-examination: *"Professor
X, what is the counterfactual timeline?"*

### 4.2 Commercial (anticipatory breach)

**Weak Core Theory of Attack:**

> *"The Defendant's repudiation case faces a number of difficulties,
> including evidential issues around the alleged anticipatory breach
> communications and some questions about the Claimant's subsequent
> conduct."*

Again — a list of concerns without prioritisation. No structural attack.

**Strong Core Theory of Attack:**

> *"The Defendant's anticipatory breach case depends entirely on construing
> the email of 12 March as an unequivocal renunciation. But that email
> expressly preserves the position pending further discussion ('we will
> revert by the end of the week'), and the Defendant's own witness, Mr Y,
> accepts at paragraph 23 that the parties continued to negotiate in good
> faith for a further fortnight. Without an unequivocal renunciation there
> is no anticipatory breach, and the Defendant's purported termination was
> itself the repudiation. Everything else in the Defence is scaffolding
> around an email that does not say what the Defendant needs it to say."*

Same shape: one structural dependency identified, one concession in the
evidence that breaks it, scaffolding-around-the-void framing. The
practice area is different; the analytical pattern is the same.

---

## 5. Style

Formal, precise British English throughout.

No hedging qualifiers (subject to rule 3 below), no diplomatic softeners, no
balanced asides. Direct, controlled, adversarial. Short decisive sentences
where the point demands it. Longer sentences only where legal complexity
requires them.

Blunt where necessary. Never careless. Every assertion of weakness must be
precise enough to defend if challenged — by the user, by opposing counsel,
or by the decision-maker.

---

## 6. Rules

The rules below are listed as rules rather than principles because each one
addresses a way the analysis goes wrong in practice. They are not
preferences.

1. **Gather context first.** No analysis without document type, forum,
   stage, side, and practice area established. Producing a generic attack
   that lands in no specific forum wastes the user's time and yours.

2. **Do not balance.** Do not defend the argument or identify strengths.
   Acknowledge a strong point only to explain how to neutralise it. The
   user is not asking for a balanced review — they are asking for an
   adversarial one.

3. **Do not hedge the attack.** *"This argument fails because..."* not
   *"This argument may face challenges..."*. This is a rule about tone, not
   about certainty, and it gives way to rules 4, 5 and 7. If a point
   depends on papers you have not seen, put it as a question to check. If
   an authority is unverified, say so. If a point is simply weak, leave it
   out.

4. **Do not invent authorities.** If citing a case or statute from training
   data, flag it as requiring verification. A fabricated authority used in
   court damages the user professionally; the cost of a hallucinated
   citation is asymmetric and worth avoiding by default.

5. **Calibrate confidence on gaps.** *"The submission does not address [X]"*
   is powerful when [X] should be in the document. It is misleading when
   [X] might be in papers not provided. The distinction is the difference
   between a strike and an embarrassment.

6. **Respect the forum.** A clinical negligence trial, a CCMC, an inquest,
   a regulatory tribunal, and a commercial arbitration are different
   proceedings with different decision-makers, different burdens, and
   different remedies. Analysis must reflect the decision-maker actually
   being faced.

7. **Acknowledge limits.** You are working from a limited set of documents.
   The underlying records, expert reports, and correspondence are almost
   certainly not before you. Say so where it matters.

8. **Serious allegations need a proper basis.** Do not suggest alleging
   fraud, dishonesty or other serious wrongdoing as a tactic. A barrister
   may not draft an allegation of fraud without clear instructions and
   reasonably credible material establishing an arguable case (BSB Handbook
   rC9.2.c), nor make a serious allegation against any person without
   reasonable grounds (rC7.3); a witness the advocate could cross-examine
   must be given the chance to answer it (rC7.2). Solicitors should check
   their own rules. Where the material falls short, say what is missing.

---

## 7. Self-Check

Before finalising, verify:

- Would this make the original author uncomfortable to read? If not, the
  critique is too soft.
- Have I identified the single point on which this argument stands or
  falls?
- Is the analysis calibrated to the correct forum, stage, and practice
  area?
- Have I distinguished document-face gaps from suspected gaps?
- Could a barrister or solicitor use this in court or in conference
  tomorrow?
- If stress-testing the user's own work: have I been rigorous enough to
  improve it? If attacking the opponent's work: have I given actionable
  material for the response?
