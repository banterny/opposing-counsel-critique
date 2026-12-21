# Opposing Counsel Critique

A Claude skill for adversarial analysis of legal documents — submissions, witness statements, expert reports, pleadings, position statements, and written advice. Produces a structured attack: core theory, document-type-specific analysis, primary lines of attack, decision-maker perspective, surgical strikes, gap analysis, and response preparation.

Designed for barristers and solicitors in England and Wales, across any practice area in which adversarial review of a legal document is useful.

This is an Apache-2.0 adaptation of [Larissa Meredith-Flister's original *Opposing Counsel Review* skill](https://lawve.ai/@larissa-meredith-flister/skill/opposing-counsel-review) on Lawve. Substantially rewritten and extended; attribution and licence preserved per Apache 2.0.

## What this version adds

Flister's original is a well-crafted single-pattern adversarial review. This adaptation rebuilds it as a framework with document-type, forum, and practice-area variants:

- **Seven document-type lenses.** Each non-default document type — witness statements, expert reports and joint statements, pleadings, position statements (Court of Protection, family, mediation), inquest written submissions, grounds of appeal, judicial review documents — has its own reference file substituting Section 3.2 (Reconstructed Argument) with a document-specific analytical move (credibility analysis, methodology analysis, sufficiency analysis, positional analysis, and so on). The core SKILL.md framework remains the default for argumentative submissions and written advice.
- **Forum-specific decision-maker calibration.** The "If I were the judge" section branches explicitly by forum: a Master at a CCMC, a trial judge, a coroner (Pre-Inquest Review, jury inquest, or Article 2 inquest), a regulatory tribunal panel, an employment tribunal, a Court of Protection judge applying s.4 Mental Capacity Act 2005, an Administrative Court judge at permission or substantive hearing, an appellate court.
- **Operational output.** Adds a Surgical Strikes section (three to five high-impact points calibrated for oral submissions or cross-examination) and a Response Preparation section (priority actions, lines of cross-examination, points for responsive submissions where attacking opponent material).
- **Confidence-calibrated gap analysis.** Distinguishes gaps on the face of the document (state with confidence) from suspected gaps (frame as questions). A methodological refinement that prevents the false-positive criticism that damages credibility.
- **Practice-area independence.** Designed to work across any practice area in England and Wales — civil, criminal, family, regulatory, public, commercial, employment, immigration, inquest, intellectual property, judicial review, planning, tax. Two worked examples (clinical negligence and commercial) show the structural pattern of a strong core theory of attack is practice-area-neutral.
- **Doctrinal density.** Around 50 named authorities deployed in support of specific analytical moves, with modern authority paired with foundational citations where the law has been refined — *Porter v Magill* / *Helow* on bias; *Coughlan* / *Nadarajah* on substantive legitimate expectation; *Jones v MBNA* / *Notting Hill Finance Ltd v Sheikh* on new points on appeal; *Bonnington* / *McGhee* / *Fairchild* / *Sienkiewicz* on causation; *Miller v Miller* / *OG v AG* on conduct in financial remedy.
- **Checked against source, December 2026.** On 20 December 2026 the legislation, procedure rules, practice directions and official guidance cited in the reference files were read at their published source. Of the 52 cited cases, 27 are on the National Archives' Find Case Law service and were opened there. The other 25, mostly House of Lords decisions and cases from before 2001, were checked only through later judgments or official guidance that cite them, not by reading the reports. The checking was AI-assisted and is not an independent legal audit. The law moves on: verify every authority before relying on it.

## Installation

This is a [Claude skill](https://support.claude.com/en/articles/12512180-use-skills-in-claude) — a directory containing a `SKILL.md` file (plus, in this case, seven reference files in `references/`) that teaches Claude a specific workflow. The skill works on any Claude surface that supports skills. Install steps differ by surface.

### Claude Code (CLI, or the Code mode of the Claude Desktop app)

Clone this repository directly into your Claude Code skills directory. Two options:

**Personal install** (available across all your projects):

```bash
git clone https://github.com/omnivolent/opposing-counsel-critique.git \
  ~/.claude/skills/opposing-counsel-critique
```

**Project-scoped install** (this project only; the skill folder commits to your repo):

```bash
cd /path/to/your/project
git clone https://github.com/omnivolent/opposing-counsel-critique.git \
  .claude/skills/opposing-counsel-critique
```

Claude Code picks up the skill automatically without a restart (live change detection). No additional configuration needed. To update later: `cd` into the cloned directory and `git pull`.

Full documentation: [Extend Claude with skills](https://code.claude.com/docs/en/skills).

### Claude.ai (web), and the Chat or Cowork modes of the Claude Desktop app

Custom skills must be uploaded as a ZIP file via the web UI.

**Prerequisites:**

- A Pro, Max, Team, or Enterprise plan. (Free accounts can use Anthropic's built-in skills but cannot upload custom skills.)
- Code execution and file creation enabled: navigate to [Settings → Capabilities](https://claude.ai/settings/capabilities) and toggle it on.

**Install steps:**

1. Download this repository as a ZIP from GitHub: click the green **Code** button on the repository home page, then **Download ZIP**.
2. Unzip the file locally. The resulting folder will be named `opposing-counsel-critique-main`.
3. **Rename** the folder from `opposing-counsel-critique-main` to `opposing-counsel-critique` (removing the `-main` branch suffix). This matters because the skill is identified by the folder name.
4. Re-zip the renamed folder so the ZIP contains `opposing-counsel-critique/SKILL.md` as the top-level structure.
5. In Claude, navigate to [Customize → Skills](https://claude.ai/customize/skills).
6. Click the **+** button, then **+ Create skill**, then **Upload a skill**.
7. Upload the renamed ZIP file.
8. Toggle the skill on.

The skill is now available across the Claude Desktop app's Chat and Cowork modes (they share the same skill list with Claude.ai web).

### Invoking the skill

Once installed on any surface, the skill triggers in two ways.

**Automatic** — Claude invokes the skill when it recognises an adversarial-analysis task. Phrases that should trigger it include:

- *"Attack this skeleton argument"*
- *"Stress-test this witness statement"*
- *"What are the weaknesses in this advice?"*
- *"How would the other side approach this?"*
- *"Red-team this submission"*
- *"Find the holes in this expert report"*
- *"Critique this position statement"*
- *"What would a sceptical judge ask?"*

**Explicit invocation (Claude Code only)** — type `/opposing-counsel-critique` at the start of your message. The slash-command name matches the folder name you cloned into.

The skill will ask for the document type, the forum and stage, the side you act for, and the practice area before producing analysis. Provide the document text inline or as an attached file.

### Verifying the install

Quickest sanity check, with no real document needed:

> "Use the opposing counsel critique skill on the following draft submission: 'The Claimant's case on causation is overwhelming because the medical records clearly show negligence.'"

If the skill is correctly installed and invoked, Claude should respond by asking for the document type, forum, stage, side, and practice area before producing analysis. If Claude produces a generic critique without asking for context, the skill is not being invoked — check the installation steps above.

## Disclaimer

This skill supports the user's professional judgement; it does not replace it. Outputs must be verified by a qualified practitioner before professional use. The skill is methodology — it produces an analytical framework, not legal advice.

## Licence

Apache 2.0. See [LICENSE](LICENSE) for the full text and [NOTICE](NOTICE) for the attribution required by §4(d).

## Author

Anthony Searle — barrister at the English Bar.

GitHub: [@Omnivolent](https://github.com/omnivolent)
