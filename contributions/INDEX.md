# OSS Contributions Index

> Canonical navigation layer for Joel Jigo's open-source engineering record.

## Contribution lifecycle

| Layer | Meaning | Location |
|---|---|---|
| **Merged upstream** | Accepted by an upstream repository | `contributions/merged/` |
| **Active upstream** | Open PRs against upstream projects | `contributions/open/` |
| **Fork-side active** | Open work in personal forks | `contributions/open/` |
| **Closed / historical** | Closed without merge | `contributions/closed/` |
| **Review / architecture** | Reviews, issue analysis, design feedback | `research/` |
| **Discussions** | Technical community discussions | `research/` |
| **Non-PR external work** | QA, technical evaluations, support-submitted patches, research participation, external adoption, and project engagements | [Non-PR work ledger](../research/2026-11-28-non-pr-external-work.md) |
| **Case studies** | Deep evidence-backed narratives | `case-studies/` |
| **Learnings** | Reusable engineering lessons | `learnings/` |

## Non-PR external work

The [email-verified non-PR ledger](../research/2026-11-28-non-pr-external-work.md) records work that does not belong in the authored-PR totals. It separates completed technical deliverables from submitted/pending work, external adoption, research participation, and proposals that never became deliverables.

## Featured merged work

- [adityamallia7/sawaari #1](https://github.com/adityamallia7/sawaari/pull/1) — non-destructive, rerunnable database setup; **merged upstream · December 23, 2026**.
- [adityamallia7/sawaari #2](https://github.com/adityamallia7/sawaari/pull/2) — mocked map-helper regression tests and GitHub Actions CI; **merged upstream · December 23, 2026**.
- [adityamallia7/sawaari #3](https://github.com/adityamallia7/sawaari/pull/3) — receipt and vehicle-asset regression tests; **merged upstream · December 23, 2026**.
- [adityamallia7/GoalAI-Score-predictor-26 #1](https://github.com/adityamallia7/GoalAI-Score-predictor-26/pull/1) — reproducible Prediction Intelligence Lab with seeded Monte Carlo analysis, model invariants, Wilson intervals, sensitivity scenarios and stability diagnostics; **merged upstream · December 23, 2026**.

- [nishant-Tiwari24/notype #14](https://github.com/nishant-Tiwari24/notype/pull/14) — maintainer-verified Run Log retention note, README co-author credit and contributor listing; **merged upstream · December 22, 2026**.\n- [nishant-Tiwari24/notype #2](https://github.com/nishant-Tiwari24/notype/pull/2) — older branch superseded by #14; **closed without merge · December 22, 2026**.

- [tysoncung/ai-platform-aws #4](https://github.com/tysoncung/ai-platform-aws/pull/4) — provider routing specificity: direct Anthropic model matches now take precedence over generic Bedrock Claude routing, with regression coverage; **merged upstream · December 15, 2026**.

- [pcqpcq/open-source-android-apps #649](https://github.com/pcqpcq/open-source-android-apps/pull/649) — added Pipo to the curated Android app directory's Games category; **merged upstream · December 13, 2026**.

- [intellij-powershell #506](https://github.com/intellij-powershell/intellij-powershell/pull/506) — PowerShell executable reparse-point and app execution-alias resolution, with regression coverage; **merged upstream · December 1, 2026**.

- [Microsoft PyRIT #3885](https://github.com/microsoft/PyRIT/pull/3885) — **merged upstream · November 14, 2026** — rejects failed media attachment downloads; adds HTTP status handling and retryable inline errors, with regression coverage for 404 then successful retry.

- [RajX-dev/N3MO #39](https://github.com/RajX-dev/N3MO/pull/39) — Ruby/Kotlin language routing regression coverage; **merged upstream · October 31, 2026**
- [aios #2457](https://github.com/eumemic/aios/pull/2457) — preserve streaming `finish_reason="length"`
- [aios #2458](https://github.com/eumemic/aios/pull/2458) — record streaming length as truncated output
- [Microsoft PyRIT #2762](https://github.com/microsoft/PyRIT/pull/2762) — Dataset Summary API
- [aios #2460](https://github.com/eumemic/aios/pull/2460) — preserve LiteLLM parameter translation
- [github-profile-analyzer #30](https://github.com/0xarchit/github-profile-analyzer/pull/30) — evidence-weighted impact scoring
- [gh-ops #1](https://github.com/aspire488/gh-ops/pull/1) — GitHub Actions CI validation

## Official release recognition

- **Microsoft PyRIT v1.2.0 (13 November 2026):** the release's **New Contributors** section explicitly names [@aspire488](https://github.com/aspire488) and links [#2762 — Dataset Summary API](https://github.com/microsoft/PyRIT/pull/2762). [Official release notes](https://github.com/microsoft/PyRIT/releases/tag/v1.2.0) · [evidence record](../research/2026-11-30-pyrit-v1.2.0-release-credit.md).

## Featured active work

- [Hermes Agent #134658](https://github.com/NousResearch/hermes-agent/pull/134658) — **open upstream** — fixes type-only imports for session source types under `verbatimModuleSyntax`.
- [Microsoft PyRIT #3429](https://github.com/microsoft/PyRIT/pull/3429) — **merged upstream · October 26, 2026** — adds XXE output-scorer detection for external XInclude resources. Merge commit [`0735f4c1`](https://github.com/microsoft/PyRIT/commit/0735f4c1077db4b3042495bb821fa33a625482a5); full suite was not run locally.
- [cmux #21749](https://github.com/manaflow-ai/cmux/pull/21749) — **open upstream** — OpenCode database snapshot sidecar/missing-file tests; native macOS/Xcode validation pending.
- [Inspect AI #5675](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5675) — **open upstream · draft** — preserve eval-level errors during streamed log conversion; maintainer requires local `make check`, `make test`, and independent agent-review disclosure
- [Inspect AI #5670](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5670) — **merged upstream · October 4, 2026**
- [Inspect AI #5671](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5671) — **open upstream · draft**; local checks and agent-review disclosure pending
- [Inspect AI #5672](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5672) — **open upstream · draft**; narrowed to cached-read token accounting after maintainer feedback; local checks and agent-review disclosure pending
- [Microsoft PyRIT #2976](https://github.com/microsoft/PyRIT/pull/2976) — **merged upstream · October 6, 2026** — preserves word-selection parameters in `StringJoinConverter` identifiers.
- [NousResearch Hermes Agent #127233](https://github.com/NousResearch/hermes-agent/pull/127233) — **closed without merge** (duplicate of #122824)
- [Hermes Agent #135229](https://github.com/NousResearch/hermes-agent/pull/135229) — **closed without merge**

## Prepared fork-side work (excluded from external totals)

- [PyRIT fork PR #5](https://github.com/aspire488/PyRIT/pull/5) — **draft · November 5, 2026** — targets upstream issue [microsoft/PyRIT #3839](https://github.com/microsoft/PyRIT/issues/3839); adds response-handler replay configuration to both general scorer identifiers and regression coverage for all five output keys. Tests have not yet been run. This is a personal-fork PR, **not an upstream submission**, and is excluded from the external PR ledger counts. [Technical note](../research/2026-11-05-pyrit-scorer-identifier.md).

## Recently closed / superseded

- [Microsoft PyRIT #3558](https://github.com/microsoft/PyRIT/pull/3558) — closed without merge on October 27, 2026; superseded by #3557, which was merged from another contributor's branch.
- [Microsoft PyRIT #3335](https://github.com/microsoft/PyRIT/pull/3335) — closed without merge on October 19, 2026.
- [Microsoft PyRIT #3309](https://github.com/microsoft/PyRIT/pull/3309) — closed without merge on October 20, 2026; the requested 50-run comparison was not completed.
- [Kestra #21225](https://github.com/kestra-io/kestra/pull/21225) — closed without merge on October 21, 2026; required Vitest evidence was not recorded.

### AI / security / agent tooling
- [Microsoft PyRIT #2762](https://github.com/microsoft/PyRIT/pull/2762) — merged upstream
- [Microsoft PyRIT #2885](https://github.com/microsoft/PyRIT/pull/2885) — **closed as duplicate/superseded** by #2838.
- [TopoCore #1](https://github.com/KARAN-D05/TopoCore/pull/1) — upstream, open
- [garak #1](https://github.com/aspire488/garak/pull/1) — fork-side, open
- [Inspect AI #1](https://github.com/aspire488/inspect_ai/pull/1) — fork-side, open
- [RAMPART #1](https://github.com/aspire488/RAMPART/pull/1) — fork-side, open
- [PyRIT fork #1](https://github.com/aspire488/PyRIT/pull/1) — fork-side, open

### Systems / infrastructure / developer tooling
- [aios #2458](https://github.com/eumemic/aios/pull/2458) — merged upstream
- [aios #2459](https://github.com/eumemic/aios/pull/2459)
- [llama_index #23201](https://github.com/run-llama/llama_index/pull/23201)
- [quiche #2756](https://github.com/cloudflare/quiche/pull/2756)
- [quiche #2758](https://github.com/cloudflare/quiche/pull/2758)
- [quiche #2759](https://github.com/cloudflare/quiche/pull/2759)
- [OpenHands #17579](https://github.com/OpenHands/OpenHands/pull/17579) — open; latest CI passed after review fixes
- [opentelemetry-erlang-contrib #822](https://github.com/open-telemetry/opentelemetry-erlang-contrib/pull/822)
- [RisingWave #27181](https://github.com/risingwavelabs/risingwave/pull/27181)
- [Coder #29668](https://github.com/coder/coder/pull/29668)

## Full history

[ALL_PR_HISTORY.md](ALL_PR_HISTORY.md) is the exhaustive authored-PR archive. Non-PR work is documented separately in the [email-verified non-PR ledger](../research/2026-11-28-non-pr-external-work.md).

## Rule

Highlighting is navigation, **not a quality ranking**. No open PR is described as successful until upstream evidence shows it.
