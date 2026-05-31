# Opposing Counsel Critique

A Claude skill for adversarial analysis of legal documents — submissions, witness statements, expert reports, pleadings, position statements, and written advice. Produces a structured attack: core theory, document-type-specific analysis, primary lines of attack, decision-maker perspective, surgical strikes, gap analysis, and response preparation.

Designed for barristers and solicitors in England and Wales, across any practice area in which adversarial review of a legal document is useful.

This is an Apache-2.0 adaptation of [Larissa Meredith-Flister's original *Opposing Counsel Review* skill](https://lawve.ai/en/skills/opposing-counsel-review-larissa-meredith-flister) on Lawve. Substantially rewritten and extended; attribution and licence preserved per Apache 2.0.

## What this version adds

Flister's original is a well-crafted single-pattern adversarial review. This adaptation rebuilds it as a framework with document-type, forum, and practice-area variants:

- **Eight document-type lenses.** Each non-default document type — witness statements, expert reports and joint statements, pleadings, position statements (Court of Protection, family, mediation), inquest written submissions, grounds of appeal, judicial review documents — has its own reference file substituting Section 3.2 (Reconstructed Argument) with a document-specific analytical move (credibility analysis, methodology analysis, sufficiency analysis, positional analysis, and so on). The core SKILL.md framework remains the default for argumentative submissions and written advice.
- **Forum-specific decision-maker calibration.** The "If I were the judge" section branches explicitly by forum: a Master at a CCMC, a trial judge, a coroner (Pre-Inquest Review, jury inquest, or Article 2 inquest), a regulatory tribunal panel, an employment tribunal, a Court of Protection judge applying s.4 Mental Capacity Act 2005, an Administrative Court judge at permission or substantive hearing, an appellate court.
- **Operational output.** Adds a Surgical Strikes section (three to five high-impact points calibrated for oral submissions or cross-examination) and a Response Preparation section (priority actions, lines of cross-examination, points for responsive submissions where attacking opponent material).
- **Confidence-calibrated gap analysis.** Distinguishes gaps on the face of the document (state with confidence) from suspected gaps (frame as questions). A methodological refinement that prevents the false-positive criticism that damages credibility.
- **Practice-area independence.** Designed to work across any practice area in England and Wales — civil, criminal, family, regulatory, public, commercial, employment, immigration, inquest, intellectual property, judicial review, planning, tax. Two worked examples (clinical negligence and commercial) show the structural pattern of a strong core theory of attack is practice-area-neutral.
- **Doctrinal density.** Around 35 named authorities deployed in support of specific analytical moves, with modern authority paired with foundational citations where the law has been refined — *Porter v Magill* / *Helow* on bias; *Coughlan* / *Nadarajah* on substantive legitimate expectation; *Jones v MBNA* / *Notting Hill Finance Ltd v Sheikh* on new points on appeal; *Bonnington* / *McGhee* / *Fairchild* / *Sienkiewicz* on causation; *Miller v Miller* / *OG v AG* on conduct in financial remedy.
- **Audit-verified currency.** All cited authorities verified through a structured claim-audit against publication threshold (90%+) before release. Unverifiable citations removed, an overturned authority updated, procedural references corrected.

## Use

This is a [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/skills) — a directory of instructions Claude reads to execute a defined task. To use:

1. Clone this repository (or download it as a ZIP) into your Claude skills directory.
2. Trigger the skill by asking Claude to attack, stress-test, critique, deconstruct, or find weaknesses in a legal document, or by using phrases such as *"opposing counsel review"*, *"devil's advocate analysis"*, *"red-team this"*, or *"how would the other side attack this"*.

The skill works in Claude Code, Claude.ai, and any other Claude environment that supports skills.

## Disclaimer

This skill supports the user's professional judgement; it does not replace it. Outputs must be verified by a qualified practitioner before professional use. The skill is methodology — it produces an analytical framework, not legal advice.

## Licence

Apache 2.0. See [LICENSE](LICENSE) for the full text and [NOTICE](NOTICE) for the attribution required by §4(d).

## Author

Anthony Searle — barrister at the English Bar.

GitHub: [@banterny](https://github.com/banterny)
