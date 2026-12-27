<p align="center">
  <img src="assets/brand/cover.svg" alt="OSS Atlas — Work worth keeping. Evidence worth checking." width="100%">
</p>

<p align="center">
  <a href="https://github.com/aspire488/oss-atlas/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/aspire488/oss-atlas/ci.yml?branch=main&label=BUILD&style=flat-square&logo=githubactions&logoColor=white" alt="Build status"></a>
  <a href="https://github.com/aspire488/oss-atlas/actions/workflows/atlas-audit.yml"><img src="https://img.shields.io/github/actions/workflow/status/aspire488/oss-atlas/atlas-audit.yml?branch=main&label=LEDGER%20AUDIT&style=flat-square" alt="Ledger audit"></a>
  <img src="https://img.shields.io/badge/RECORDS-76-171715?style=flat-square" alt="76 tracked records">
</p>

<p align="center">
  <strong>AN OPEN-SOURCE ENGINEERING JOURNAL</strong><br>
  <sub>Contributions, investigations, reviews, and the engineering lessons behind them.</sub>
</p>

<br>

## 00 — The ledger

OSS Atlas is a living, evidence-first record of engineering work across external open-source projects.

It follows work beyond the commit: the original problem, implementation, regression coverage, maintainer feedback, upstream outcome, and what can be learned from it. It records unsuccessful attempts with the same factual discipline as merged work.

### Contribution dashboard

<table>
  <tr>
    <th colspan="4" align="left">AUTHORED UPSTREAM PULL REQUESTS</th>
  </tr>
  <tr>
    <td align="center" width="25%"><sub>TOTAL</sub><br><strong><samp>76</samp></strong></td>
    <td align="center" width="25%"><sub>MERGED</sub><br><strong><samp>24</samp></strong></td>
    <td align="center" width="25%"><sub>OPEN</sub><br><strong><samp>21</samp></strong></td>
    <td align="center" width="25%"><sub>CLOSED</sub><br><strong><samp>31</samp></strong></td>
  </tr>
  <tr>
    <td colspan="4"><sub>Snapshot: 27 December 2026 · Personal-fork PRs excluded · Counts sourced from the canonical PR ledger</sub></td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2" align="left">OTHER EXTERNAL CONTRIBUTIONS · 28 NOVEMBER 2026</th>
  </tr>
  <tr>
    <td width="38%"><strong>Technical evaluation</strong></td>
    <td>Reader-1 API QA completed; structured findings delivered to XERJ</td>
  </tr>
  <tr>
    <td><strong>Patch submitted for review</strong></td>
    <td>OpenAI Agents Python SDK #4864 · support handoff; upstream acceptance not confirmed</td>
  </tr>
  <tr>
    <td><strong>External adoption</strong></td>
    <td>Pipo 3D-world selected and published by XERJ Corpus Hub with attribution</td>
  </tr>
  <tr>
    <td><strong>Research participation</strong></td>
    <td>Beihang University OSS and generative-AI survey submitted</td>
  </tr>
</table>

<p align="center"><sub>Separate ledgers, separate definitions: non-PR engagements never inflate authored-PR totals. Active evaluations and proposals are documented separately and are not counted as completed work.</sub></p>

---

## 01 — Release recognition

**Microsoft PyRIT v1.2.0 · officially credited contributor** — Microsoft's [13 November 2026 release notes](https://github.com/microsoft/PyRIT/releases/tag/v1.2.0) list **@aspire488** in **New Contributors**, linked to [PR #2762 — Dataset Summary API](https://github.com/microsoft/PyRIT/pull/2762). This is explicit upstream release-note attribution, not just a merged-PR listing. [Read the evidence record](research/2026-11-30-pyrit-v1.2.0-release-credit.md).

---

## 01 — Selected work

**Inspect AI · cached prompt-token accounting** — [UKGovernmentBEIS/inspect_ai #5672](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5672) merged on 27 December 2026 after approval by @dragonstyle; fixes cached-input token reporting across the OpenAI Responses and Gemini bridges, with focused regression coverage and a passing full-build workflow on the contributor fork.

**icalendar · recurrence intervals** — [PyCalendar/icalendar #2066](https://github.com/PyCalendar/icalendar/pull/2066) merged on 26 December 2026; adds an `interval` property to `vRecur` recurrence rules, with regression tests.

**Sawaari · three upstream merges** — [#1](https://github.com/adityamallia7/sawaari/pull/1) made database setup non-destructive; [#2](https://github.com/adityamallia7/sawaari/pull/2) added mocked map-helper tests and CI; [#3](https://github.com/adityamallia7/sawaari/pull/3) added receipt and vehicle-asset regression tests. All three merged on 23 December 2026.

**GoalAI · Prediction Intelligence Lab** — [adityamallia7/GoalAI-Score-predictor-26 #1](https://github.com/adityamallia7/GoalAI-Score-predictor-26/pull/1) merged on 23 December 2026; added seeded Monte Carlo analysis, model invariant checks, confidence intervals, sensitivity scenarios and stability diagnostics on top of the existing Poisson + Dixon-Coles predictor.

**Provider routing · AWS AI platform** — [tysoncung/ai-platform-aws #4](https://github.com/tysoncung/ai-platform-aws/pull/4) merged on 15 December 2026, fixing provider precedence so explicit Anthropic Claude models route to Anthropic while generic Claude models remain on Bedrock; regression coverage added.

**Notype · contributor credit and local Run Log documentation** — the maintainer's own [nishant-Tiwari24/notype #14](https://github.com/nishant-Tiwari24/notype/pull/14), with @aspire488 as co-author, merged into `develop` on 22 December 2026, so it is not in the authored-PR totals; the maintainer verified the Run Log note against `PipelineHistoryStore` and the 500-run cap; the README credits @aspire488 as co-author and lists them under Contributors. PR #2 was closed because its older base would have restored the obsolete download waitlist. This is documentation and contributor-recognition work.

**Pipo · curated Android app directory** — [pcqpcq/open-source-android-apps #649](https://github.com/pcqpcq/open-source-android-apps/pull/649) merged on 13 December 2026, adding Pipo to the repository's Games category. This is a project-discovery listing, not a code contribution to Pipo itself.


<sub>A FEW UPSTREAM OUTCOMES · THE FULL RECORD IS LINKED BELOW</sub>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>MICROSOFT / PyRIT</strong><br>
      <sub>AI RED-TEAMING FRAMEWORK</sub>
      <br><br>
      <a href="https://github.com/microsoft/PyRIT/pull/2762">Dataset Summary API</a><br>
      <a href="https://github.com/microsoft/PyRIT/pull/2823">HarmBench context preservation</a><br>
      <a href="https://github.com/microsoft/PyRIT/pull/2882">ExactTextMatching empty-target fix</a><br>
      <a href="https://github.com/microsoft/PyRIT/pull/2976">StringJoinConverter identifier fix</a><br>
      <a href="https://github.com/microsoft/PyRIT/pull/3429">XXE XInclude resource detection</a><br>
      <a href="https://github.com/microsoft/PyRIT/pull/3885">Failed media download handling</a>
      <br><br>
      <sub>6 FEATURED MERGED CONTRIBUTIONS</sub>
    </td>
    <td width="50%" valign="top">
      <strong>OTHER PROJECTS</strong><br>
      <sub>TOOLS · SYSTEMS · DEVELOPER EXPERIENCE</sub>
      <br><br>
      <a href="https://github.com/RajX-dev/N3MO/pull/39">N3MO — Ruby/Kotlin routing regression coverage</a><br>
      <a href="https://github.com/eumemic/aios/pull/2457">aios — streaming termination semantics</a><br>
      <a href="https://github.com/eumemic/aios/pull/2460">aios — LiteLLM parameter translation</a><br>
      <a href="https://github.com/0xarchit/github-profile-analyzer/pull/30">Profile Analyzer — evidence-weighted impact</a><br>
      <a href="https://github.com/PicadoLabs/agent-bench/pull/8">Agent-Bench — global command palette</a>
      <br><br>
      <sub>SELECTED CROSS-PROJECT WORK</sub>
    </td>
  </tr>
</table>

<p align="right"><a href="contributions/INDEX.md"><strong>OPEN THE CONTRIBUTION INDEX ↗</strong></a></p>

---

## 02 — First-party engineering systems

These projects are tracked separately from upstream contributions: they are original systems, not external PRs.

| Project | Current evidence | Next proof point |
|---|---|---|
| [Universal Engineering Augmentation](https://github.com/aspire488/Universal-Engineering-Augmentation) | Public alpha; `uea-verify` CLI and reproducible benchmark harness. Release workflow now builds and smoke-tests a wheel, then publishes via PyPI Trusted Publishing; PR checks passed. | Configure the PyPI Trusted Publisher and publish the first tagged distribution; provide multi-run benchmark artifacts; do not claim token savings without host telemetry. |
| [AURA](https://github.com/aspire488/AURA) | Active branch is `integration-validation`; backend, API, extension and integration test code are present. Merged deterministic extractor tests and Python 3.14 CI; the new unit-test job passed. | Run the Docker-backed end-to-end integration suite, publish its results and complete the full verification report. |

**Verification boundary:** repository structure and test files prove implementation exists; they do not prove that the complete system runs successfully. See [AURA verification issue #2](https://github.com/aspire488/AURA/issues/2) and [UEA package publication issue #34](https://github.com/aspire488/Universal-Engineering-Augmentation/issues/34).

---

## 02 — Explore the archive

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>01 / CONTRIBUTIONS</sub>
      <h3>What shipped. What didn't.</h3>
      The complete lifecycle of authored external OSS work.
      <br><br>
      → <a href="contributions/INDEX.md">Curated index</a><br>
      → <a href="contributions/ALL_PR_HISTORY.md">Complete PR history</a><br>
      → <a href="data/contributions.json">Machine-readable ledger</a>
    </td>
    <td width="50%" valign="top">
      <sub>02 / INVESTIGATION</sub>
      <h3>Reasoning behind the work.</h3>
      Issue analysis, technical notes, reviewer feedback, and deep dives.
      <br><br>
      → <a href="research/README.md">Research library</a><br>
      → <a href="research/2026-11-28-non-pr-external-work.md">Non-PR external work ledger</a><br>
      → <a href="case-studies/README.md">Case studies</a><br>
      → <a href="learnings/README.md">Engineering learnings</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>03 / EVIDENCE</sub>
      <h3>Claims with receipts.</h3>
      Structured evidence and the rules used to interpret it.
      <br><br>
      → <a href="data/skills.json">Evidence-derived skill map</a><br>
      → <a href="data/reviews.json">Review metadata</a><br>
      → <a href="docs/OPERATING_MODEL.md">Operating model</a>
    </td>
    <td width="50%" valign="top">
      <sub>04 / INFRASTRUCTURE</sub>
      <h3>A ledger that checks itself.</h3>
      Validation, drift detection, and the system that maintains the archive.
      <br><br>
      → <a href="docs/AUTOMATION.md">Automation contract</a><br>
      → <a href="docs/ROADMAP.md">Roadmap</a><br>
      → <a href=".github/workflows/ci.yml">CI workflow</a>
    </td>
  </tr>
</table>

---

## 03 — The method

```text
  UPSTREAM ISSUE / DISCUSSION
             │
             ▼
       INVESTIGATION
             │
             ▼
      IMPLEMENTATION
             │
             ▼
    TESTS & VERIFICATION
             │
             ▼
     MAINTAINER REVIEW
             │
             ▼
      UPSTREAM OUTCOME
             │
             ▼
     CASE STUDY / LEARNING
```

The canonical source is `data/contributions.json`. GitHub Actions checks repository structure, metadata consistency, internal links, and contribution-state drift.

### Editorial rules

- **Evidence over assertion.** Upstream GitHub state determines contribution status.
- **Precision over theatre.** Test claims state exactly what ran; no targeted test is dressed up as a full-suite pass.
- **Clean boundaries.** Personal-fork proposals never inflate external OSS totals.
- **History over vanity.** Closed and superseded work remains visible.
- **No invented impact scores.** The ledger records verifiable activity, not subjective rankings.

---

<p align="center">
  <strong>OBSERVE → BUILD → VERIFY → DOCUMENT</strong><br><br>
  <sub>Maintained by <a href="https://github.com/aspire488">aspire488</a></sub><br>
  <sub><a href="contributions/INDEX.md">CONTRIBUTIONS</a> &nbsp;·&nbsp; <a href="research/README.md">RESEARCH</a> &nbsp;·&nbsp; <a href="docs/OPERATING_MODEL.md">METHOD</a></sub>
</p>