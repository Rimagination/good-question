<p align="center">
<picture>
  <source srcset="assets/good-question-integrated-banner-1280.webp" type="image/webp">
  <img src="assets/good-question-integrated-banner-1280.png" alt="Good Question hero" width="920">
</picture>
</p>

<div align="center">

# Good Question

[简体中文](./README.md) · **English**

**Turn a research idea into a testable question.**<br>
For example, if urban parks are cooler, what observations would distinguish shade from transpiration? Ask Good Question to compare the hypotheses and propose a first test.

[Quick start](#quick-start) · [Examples](#examples) · [Limits](#limits) · [References](#references)

<p align="center">
  <img alt="License MIT" src="https://img.shields.io/badge/License-MIT-1F5E4A?style=for-the-badge">
  <img alt="Hosts Codex and Claude Code" src="https://img.shields.io/badge/Hosts-Codex%20%7C%20Claude%20Code-D9A441?style=for-the-badge">
  <img alt="Status Active Development" src="https://img.shields.io/badge/Status-Active%20Development-6B8F71?style=for-the-badge">
</p>

</div>

## From a Topic to a Test

When two mechanisms fit the same temperature map, look for an observation that could separate them. Start with competing predictions and use the gaps to decide what to measure next.

## Quick Start

### Installation

Codex:

```bash
git clone https://github.com/Rimagination/good-question.git ~/.codex/skills/good-question
```

Claude Code:

```bash
git clone https://github.com/Rimagination/good-question.git ~/.claude/skills/good-question
```

Other agents can use `SKILL.md` as the main workflow and `references/` as on-demand method cards.

Try this example without uploading any files.

```text
Use $good-question to turn “urban parks are cooler” into a testable question.
I can measure surface temperature and canopy cover. Compare shade and transpiration,
identify missing observations and propose a two-week pilot.
```

**What to check** Look for a focused question, predictions for both explanations and a minimal plan to collect discriminating evidence. Check whether the proposed measurements can actually separate the mechanisms.

## Examples

### What It Helps With

| Your situation | What it helps you do |
|---|---|
| Broad interest | Turn it into comparable candidate questions |
| Literature gap | Decide whether the gap has real theoretical or practical value |
| Early idea | Test importance, feasibility, falsifiability, and a two-week pilot |
| Mechanism question | Build rival hypotheses and discriminating tests |
| Proposal or grant | Find reviewer objections and repair the weak points |
| Field depends on recent work | Build a public-source domain brief before question generation |
| Stalled project | Reframe through boundaries, failure signals, and changed conditions |

Basic use:

```text
Use $good-question to sharpen this rough idea into a strong research question:
[your idea]
```

Better input:

```text
Field:
Current idea or confusion:
Available data / methods / resources:
Time constraint:
Target: paper / thesis proposal / grant / pilot / rebuttal
My biggest concern:
```

Other useful prompts:

```text
Use $good-question to stress-test this proposal and identify the objections reviewers are most likely to raise:
[proposal summary]
```

```text
Use $good-question to turn this literature gap into a question with stronger theoretical contribution:
[gap description]
```

```text
Use $good-question to first build a public-source domain brief, then generate candidate questions:
[field or direction]
```

```text
Use $good-question to run a Source Audit before accepting this literature gap and contribution claim:
[your gap / key claims / source list]
```

### Field Playbooks

If you work in ecology, remote sensing, AI4Science, social science, biomedicine, humanities, or engineering systems, start with [`docs/field-playbooks.md`](docs/field-playbooks.md).

It is a human-facing guide, not an agent method card. It shows what context to provide, common weak questions in each field, what stronger questions usually look like, likely reviewer objections, and which mode to choose.

## What You Get

The usual output is one or more `Good Question Card`s:

```markdown
**Working title:** ...
**Research question:** ...
**Why it matters:** ...
**Core assumption challenged:** ...
**Competing hypotheses:** ...
**Discriminating observation or experiment:** ...
**What would falsify it:** ...
**Two-week pilot:** ...
**Strongest reviewer objection:** ...
**Best next action:** ...
```

The goal is not prettier wording. The goal is a better decision about whether the question deserves your time.

## Limits

`good-question` can make a question sharper, but it is not an omniscient encyclopedia and should not invent field consensus. When current field context matters or local knowledge is insufficient, it should explicitly enter enhanced retrieval, build a public-source brief first, and label what is evidence versus inference.
It should not turn "I did not find work on X" into "nobody has studied X", and it should not assert a literature gap, consensus, or latest trend without sources.

It also should not make every idea look viable. If a candidate is only novel, has no audience, cannot fail, or teaches nothing when negative, it should be rewritten, parked, or discarded.

## Advanced Usage

### How It Works

The workflow is simple, but strict:

1. Diagnose the starting point: broad interest, gap, idea, proposal, or stalled project.
2. Infer the working mode: mentor, reviewer, collaborator, or grant.
3. If field context matters, build a compact domain brief and label claims as source-backed, inference, or unknown.
4. Load a lightweight domain adapter when ecology, remote sensing, AI4Science, social science, or biomedicine evidence norms matter.
5. If the user asks for first principles or rule conflicts, use first principles as a calibration layer: check stakes, assumptions, rivals, falsifiers, and evidence boundaries without bypassing source audit, field evidence, or competing hypotheses.
6. Generate candidates with structured lenses, but do not treat raw ideas as answers.
7. Converge using importance, feasibility, falsifiability, evidence leverage, and downside learning.
8. Rewrite weak forms such as topics, methods, benchmarks, and gaps into actual questions.
9. Run an editor-desk reject gate before recommending finalists.

### What Counts As A Good Question

In this project, a good question should pass at least seven checks:

1. **It matters.** Answering it changes theory, method, practice, policy, or the next research step.
2. **It is specific.** It is not just a broad topic; evidence can touch it.
3. **It has rivals.** At least two plausible explanations could compete.
4. **It can fail.** Some result could weaken, revise, or kill the idea.
5. **It is feasible enough.** A credible pilot can start under real constraints.
6. **It teaches even when negative.** Failure still clarifies a boundary, mechanism, or method.
7. **It is grounded when context matters.** If the question depends on the current state of a field, it traces back to public sources or is clearly labeled as inference.

### How First Principles Helps The Project

In `good-question`, first-principles thinking is not a new master rule. It helps users reduce a research idea to the basic judgments that matter: why it is worth doing, which claims are assumptions, which claims have evidence, what would overturn the idea, and what the smallest useful next test would be.

It helps the project in three practical ways:

- **Keeps questions lean:** turns broad directions into specific questions evidence can touch.
- **Exposes hidden assumptions:** separates real constraints, contestable assumptions, and source-backed claims.
- **Preserves alternatives:** keeps rival explanations and falsifying tests in view instead of producing one elegant answer.

This fits the existing system: first principles vary across scientific fields [11][12], and principle-based reasoning still needs fallibilism and empirical checks [13]. So this project uses first principles alongside strong inference, problematization, and source audit, not as a replacement for them [4][5][14].

### Method Sources

This is not just a prompt bundle. It turns research-method advice from reliable sources into reusable agent workflow:

| Source line | What this project uses |
|---|---|
| Alon, Fischbach, Stanford Engineering [1][2][3] | Problem choice is trainable: compare questions, surface traps, and avoid method-first projects |
| Platt [4] | Strong questions create rival hypotheses and discriminating tests |
| Alvesson & Sandberg [5] | Move beyond gap-spotting by challenging assumptions |
| Heilmeier Catechism [6] | Proposals need clear goals, audience, risks, success criteria, and failure criteria |
| Hamming, Nielsen [7][8] | Research taste comes from important-problems lists and attackable openings |
| Peters [9] | Good questions often emerge through iterative rewriting of literature, uncertainty, and constraints |
| Orchestra Research [10] | Diverge with structured lenses, then converge with strict standards |
| First-principles literature [11][12][13][14] | Return to basic constraints, clarify key assumptions, and test research judgments against evidence, disciplinary norms, and competing explanations |

<a id="references--参考文献"></a>

## References

These sources inform the methods used by this skill.

1. Alon, U. (2009). How to choose a good scientific problem. *Molecular Cell, 35*(6), 726-728. https://doi.org/10.1016/j.molcel.2009.09.013
2. Fischbach, M. A. (2024). Problem choice and decision trees in science and engineering. *Cell, 187*(10), 2363-2367. https://doi.org/10.1016/j.cell.2024.03.012
3. Stanford Engineering. (2024, October 23). How to pick and solve the next great problem. https://engineering.stanford.edu/news/how-pick-and-solve-next-great-problem
4. Platt, J. R. (1964). Strong inference. *Science, 146*(3642), 347-353. https://doi.org/10.1126/science.146.3642.347
5. Alvesson, M., & Sandberg, J. (2011). Generating research questions through problematization. *Academy of Management Review, 36*(2), 247-271. https://doi.org/10.5465/amr.2009.0188
6. DARPA. (n.d.). The Heilmeier Catechism. Retrieved June 1, 2026, from https://www.darpa.mil/about/heilmeier-catechism
7. Hamming, R. W. (1986). You and your research. Bell Communications Research colloquium. https://www.cs.virginia.edu/~robins/YouAndYourResearch.html
8. Nielsen, M. (2004). Principles of effective research. https://michaelnielsen.org/blog/principles-of-effective-research/
9. Peters, M. A. K. (2025). How to develop good research questions. *Nature Human Behaviour*. https://doi.org/10.1038/s41562-025-02292-5
10. Orchestra Research. (n.d.). Research Idea Brainstorming. *AI-Research-SKILLs*. Retrieved June 1, 2026, from https://github.com/Orchestra-Research/AI-Research-SKILLs/blob/main/21-research-ideation/brainstorming-research-ideas/SKILL.md
11. Herfeld, C., & Ivanova, M. (2021). Introduction: first principles in science-their status and justification. *Synthese, 198*, 3297-3308. https://doi.org/10.1007/s11229-020-02801-1
12. Hendry, R. F. (2021). Elements and (first) principles in chemistry. *Synthese, 198*, 3391-3411. https://doi.org/10.1007/s11229-019-02312-8
13. Hoover, K. D. (2021). First principles, fallibilism, and economics. *Synthese, 198*, 3309-3327. https://doi.org/10.1007/s11229-018-02021-8
14. Tan, J., & Xiao, X. (2025). Harness first-principles thinking in problem-based learning for chemical education. *Journal of Chemical Education, 102*(2), 943-947. https://doi.org/10.1021/acs.jchemed.4c01178

<p align="right"><a href="#good-question">Back to top</a></p>

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fgood-question&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fgood-question&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fgood-question&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/good-question">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fgood-question&type=date&legend=top-left)
