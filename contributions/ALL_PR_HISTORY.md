# Complete External OSS PR History

> Historical index of authored pull requests against **external open-source repositories**, based on GitHub state refreshed on December 27, 2026.

This archive intentionally excludes PRs in repositories owned by `aspire488`. Those belong to the engineering portfolio, not the external OSS contribution ledger.

## Summary

| Status | Count |
|---|---:|
| Merged upstream | 24 |
| Open upstream | 21 |
| Open fork-side | 0 |
| Closed without merge | 31 |
| **External OSS PRs** | **76** |

## Merged upstream
- [UKGovernmentBEIS/inspect_ai #5672 — count cached prompt tokens in Responses and Gemini usage](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5672) — approved by @dragonstyle and merged into `main` on 2026-12-27; fixes cached-input token accounting in both provider bridges, adds regression coverage, and passed the full-build workflow on the contributor fork.
- [adityamallia7/sawaari #1 — Make database setup non-destructive](https://github.com/adityamallia7/sawaari/pull/1) — merged 2026-12-23; prevents destructive database resets and makes setup rerunnable.
- [adityamallia7/sawaari #2 — Test/maps helper ci](https://github.com/adityamallia7/sawaari/pull/2) — merged 2026-12-23; adds mocked map-helper tests and GitHub Actions CI.
- [adityamallia7/sawaari #3 — Test/receipt and asset regressions](https://github.com/adityamallia7/sawaari/pull/3) — merged 2026-12-23; adds receipt and vehicle-asset regression tests.
- [adityamallia7/GoalAI-Score-predictor-26 #1 — Prediction Intelligence Lab with reproducible Monte Carlo analysis](https://github.com/adityamallia7/GoalAI-Score-predictor-26/pull/1) — merged 2026-12-23; adds deterministic seeded Monte Carlo analysis on the existing Poisson + Dixon-Coles model, outcome and scoreline distributions, expected goals, variance, entropy, invariant checks, 95% Wilson intervals, sensitivity scenarios and stability diagnostics; 13 commits, 8 files, 638 additions and 2 deletions.
- [tysoncung/ai-platform-aws #4 — provider routing specificity](https://github.com/tysoncung/ai-platform-aws/pull/4) — merged 2026-12-15; moves explicit Anthropic model matches ahead of generic Bedrock Claude routing and adds regression coverage.
- [pcqpcq/open-source-android-apps #649 — Add Pipo to Games](https://github.com/pcqpcq/open-source-android-apps/pull/649) — merged 2026-12-13; Pipo added to the curated open-source Android apps directory.
- [intellij-powershell/intellij-powershell #506 — Fix/431 resolve pwsh reparse point](https://github.com/intellij-powershell/intellij-powershell/pull/506) — merged 2026-12-01 after maintainer approval; resolves PowerShell executable reparse points and app execution aliases, with regression coverage.
- [RajX-dev/N3MO #39 — Ruby/Kotlin language routing regression coverage](https://github.com/RajX-dev/N3MO/pull/39) — merged 2026-10-31; maintainer Raj Shekhar confirmed merge into `main`.
- [microsoft/PyRIT #3429 — detect external XInclude resources in XXE output scoring](https://github.com/microsoft/PyRIT/pull/3429) — merged 2026-10-26 (merge commit `0735f4c1077db4b3042495bb821fa33a625482a5`); full PyRIT suite was not run locally.
- [0xarchit/github-profile-analyzer #30 — Fix/impact score evidence](https://github.com/0xarchit/github-profile-analyzer/pull/30) — merged 2026-09-23
- [eumemic/aios #2460 — preserve LiteLLM parameter translation](https://github.com/eumemic/aios/pull/2460) — merged 2026-09-23
- [eumemic/aios #2457 — preserve length finish reason across streaming trailers](https://github.com/eumemic/aios/pull/2457) — merged 2026-09-23
- [eumemic/aios #2459 — preserve timeout bound in child outcome](https://github.com/eumemic/aios/pull/2459) — merged 2026-09-24
- [microsoft/PyRIT #2762 — Dataset Summary API](https://github.com/microsoft/PyRIT/pull/2762) — merged 2026-09-24; later explicitly credited in Microsoft's [PyRIT v1.2.0 release notes](https://github.com/microsoft/PyRIT/releases/tag/v1.2.0) under **New Contributors**.
- [eumemic/aios #2458 — record streaming length as truncated output](https://github.com/eumemic/aios/pull/2458) — merged 2026-09-24 (merge commit `fe051b2c`)
- [microsoft/PyRIT #2823 — preserve HarmBench context string](https://github.com/microsoft/PyRIT/pull/2823) — merged 2026-09-25 (merge commit `940a8efabb404d80f6a716c5e641d81809d8972a`)
- [PicadoLabs/agent-bench #8 — global command palette](https://github.com/PicadoLabs/agent-bench/pull/8) — merged 2026-09-26 (merge commit `2d95c522d95705d332f2e6ddc5929c281e2886b3`)
- [Agent-Field/agentfield #1073 — Go harness factory tests](https://github.com/Agent-Field/agentfield/pull/1073) — merged 2026-09-26 (merge commit `13b44603e2fb09a5d1817e8d2d0f64f3a40041fa`)
- [UKGovernmentBEIS/inspect_ai #5670 — prefer explicit API keys over ambient ADC](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5670) — merged 2026-10-04
- [microsoft/PyRIT #2976 — preserve word-selection parameters in StringJoinConverter identifiers](https://github.com/microsoft/PyRIT/pull/2976)
- [microsoft/PyRIT #2882 — Fix/exact text matching empty target](https://github.com/microsoft/PyRIT/pull/2882) — merged 2026-09-28 (merge commit `dff83aaab767f9b2b0aee68a20ab277de7e9d289`)

- [microsoft/PyRIT #3885 — reject failed media attachment downloads](https://github.com/microsoft/PyRIT/pull/3885) — merged 2026-11-14 (merge commit `c33dc503dac92256834ee8aa7331876c3dfdbbce`); fixes #3852. Added HTTP status validation, retryable inline download errors, and regression coverage for HTTP 404 followed by a successful retry. 190 additions and 18 deletions across 3 files; tests were not run locally.
- [PyCalendar/icalendar #2066 — feat(recur): add interval property accessor](https://github.com/PyCalendar/icalendar/pull/2066) — merged 2026-12-26; adds an `interval` property to `vRecur` recurrence rules.

## Open upstream


- [manaflow-ai/cmux #21749 — OpenCode database snapshot sidecar tests](https://github.com/manaflow-ai/cmux/pull/21749) — open upstream PR; native macOS/Xcode tests and requested CLA signature remain pending.
- [NousResearch/hermes-agent #134658 — use type-only imports for session source types](https://github.com/NousResearch/hermes-agent/pull/134658) — fixes #134632.

- [NousResearch/hermes-agent #123846 — fix(batch): accept Fire tuple args and numeric run names](https://github.com/NousResearch/hermes-agent/pull/123846)
- [NousResearch/hermes-agent #123850 — fix(batch): keep tool-search bridge trajectories](https://github.com/NousResearch/hermes-agent/pull/123850)
- [Younesfdj/gitfut #125 — Fix/active years from contributions](https://github.com/Younesfdj/gitfut/pull/125)
- [PyCalendar/icalendar #1835 — Fix/start end duration mismatch](https://github.com/PyCalendar/icalendar/pull/1835) — open; latest `main` merged in on 2026-12-26; requested `normalize_pytz` change made; awaiting re-review.
- [cloudflare/quiche #2759 — ignore ACKs for non-in-flight packets](https://github.com/cloudflare/quiche/pull/2759)
- [cloudflare/quiche #2758 — verify peers with a custom CA](https://github.com/cloudflare/quiche/pull/2758)
- [risingwavelabs/risingwave #27181 — inspect correlated refs in LogicalValues](https://github.com/risingwavelabs/risingwave/pull/27181)
- [mvt-project/mvt #939 — STIX indicator equals](https://github.com/mvt-project/mvt/pull/939)
- [OpenHands/OpenHands #17579 — align condenser max size with agent-server minimum](https://github.com/OpenHands/OpenHands/pull/17579) — still open; latest CI passed after review fixes
- [NousResearch/hermes-agent #148890 — fix(doctor): avoid false dead-IPv6 diagnosis behind HTTPS proxies](https://github.com/NousResearch/hermes-agent/pull/148890) — opened 2026-11-04.
- [NousResearch/hermes-agent #149418 — fix(mcp): align hosted OAuth client metadata origins](https://github.com/NousResearch/hermes-agent/pull/149418) — opened 2026-11-05.
- [cloudflare/quiche #2867 — fix(http09): resume partially written request lines](https://github.com/cloudflare/quiche/pull/2867) — opened 2026-11-04.
- [firecrawl/firecrawl #5603 — feat(python-sdk): optionally raise on failed crawl and batch jobs](https://github.com/firecrawl/firecrawl/pull/5603) — opened 2026-11-06.
- [firecrawl/firecrawl #5631 — feat(map): make sitemap file limit configurable](https://github.com/firecrawl/firecrawl/pull/5631) — opened 2026-11-07; draft.
- [firecrawl/firecrawl #5632 — fix(search): preserve news dates with excludeDomains](https://github.com/firecrawl/firecrawl/pull/5632) — opened 2026-11-07.
- [firecrawl/firecrawl #5803 — fix(python-sdk): align async batch errors and cancellation](https://github.com/firecrawl/firecrawl/pull/5803) — opened 2026-11-17.
- [Heapy/awesome-kotlin #1294 — Add Pipo to Android Projects](https://github.com/Heapy/awesome-kotlin/pull/1294) — opened 2026-12-13.
- [abhisheknaiidu/awesome-github-profile-readme #1950 — Add GitHub Wrapped to Tools](https://github.com/abhisheknaiidu/awesome-github-profile-readme/pull/1950) — opened 2026-12-11.
- [jetpack-compose/jetpack-compose-awesome #125 — Add Pipo to App Projects](https://github.com/jetpack-compose/jetpack-compose-awesome/pull/125) — opened 2026-12-13.

## Open fork-side OSS work

No open fork-side PRs against external repositories are recorded in this snapshot.


## Closed without merge

- [nishant-Tiwari24/notype #2 — clarify local Run Log data retention](https://github.com/nishant-Tiwari24/notype/pull/2) — closed without merge 2026-12-22; superseded by the maintainer-verified documentation in #14 because the branch was based on an older `main` and would have restored the obsolete download waitlist.
- [microsoft/PyRIT #3824 — Fix/audio frequency aliasing 3715](https://github.com/microsoft/PyRIT/pull/3824) — closed without merge on 2026-11-05.
- [topoteretes/cognee #6595 — Fix/sqlite conflict edge UUID bindings v2](https://github.com/topoteretes/cognee/pull/6595) — closed without merge on 2026-11-06.
- [coder/coder #29668 — deduplicate Unknown AI Gateway clients](https://github.com/coder/coder/pull/29668) — closed without merge on 2026-10-28 (state verified 2026-11-09).
- [microsoft/PyRIT #3558 — assign user roles to social-bias multi-turn seeds](https://github.com/microsoft/PyRIT/pull/3558) — closed without merge on 2026-10-27; superseded by #3557, merged from another contributor's branch.
- [microsoft/PyRIT #3335 — AzureML extra-parameter identifier fix](https://github.com/microsoft/PyRIT/pull/3335) — closed without merge (state verified 2026-10-27).
- [microsoft/PyRIT #2885 — preserve text after Prompt Shield document tags](https://github.com/microsoft/PyRIT/pull/2885) — closed 2026-09-28; duplicate/superseded by earlier #2838 — closed without merge (state verified 2026-10-27).
- [run-llama/llama_index #23260 — fix(postprocessor): preserve retrieved scores during prev/next expansion](https://github.com/run-llama/llama_index/pull/23260) — closed without merge (state verified 2026-10-27).
- [run-llama/llama_index #23201 — preserve retrieved scores during prev-next expansion](https://github.com/run-llama/llama_index/pull/23201) — closed without merge (state verified 2026-10-27).
- [NousResearch/hermes-agent #121771 — desktop gateway stale-ref recovery](https://github.com/NousResearch/hermes-agent/pull/121771) — closed as superseded after #126144 incorporated the fix
- [open-telemetry/opentelemetry-erlang-contrib #822 — isolate spans across retries and redirects](https://github.com/open-telemetry/opentelemetry-erlang-contrib/pull/822) — closed without merge (state verified 2026-10-27).
- [microsoft/PyRIT #3309 — prevent role-play prompt preambles](https://github.com/microsoft/PyRIT/pull/3309) — closed without merge (state verified 2026-10-27); the planned 50-run comparison was not completed.
- [kestra-io/kestra #21225 — editor content-widget lifecycle tests](https://github.com/kestra-io/kestra/pull/21225) — closed without merge (state verified 2026-10-27); focused Vitest evidence was not recorded.
- [NousResearch/hermes-agent #135229 — update lock custodian partner v2](https://github.com/NousResearch/hermes-agent/pull/135229) — closed without merge (state observed 2026-10-21).
- [NousResearch/hermes-agent #127233 — MCP prompt rendering fix](https://github.com/NousResearch/hermes-agent/pull/127233) — closed 2026-10-01 without merge (duplicate of #122824)
- [microsoft/PyRIT #2919 — inverted score metadata](https://github.com/microsoft/PyRIT/pull/2919) — closed 2026-10-01 without merge
- [pydantic/pydantic-ai #8823 — perf: avoid redundant RunContext copy when validation context is unset](https://github.com/pydantic/pydantic-ai/pull/8823) — closed without merge (state verified 2026-10-27).
- [kirodotdev/KiroCrew #12861 — restore PDF search behind bounded extraction](https://github.com/kirodotdev/KiroCrew/pull/12861) — closed 2026-09-25; superseded by #12925 — closed without merge (state verified 2026-10-27).
- [uutils/coreutils #14812 — preserve canonical quoting style in dired metadata](https://github.com/uutils/coreutils/pull/14812) — closed without merge (state verified 2026-10-27).
- [microsoft/PyRIT #2743 — garak exploitation scenario](https://github.com/microsoft/PyRIT/pull/2743) — closed without merge (state verified 2026-10-27).
- [akitaonrails/ai-memory #828 — expand agent-memory comparison coverage](https://github.com/akitaonrails/ai-memory/pull/828) — closed without merge (state verified 2026-10-27).
- [github-linguist/linguist #8220 — add Salam language support](https://github.com/github-linguist/linguist/pull/8220) — closed without merge (state verified 2026-10-27).
- [daniel5151/clicky #72 — revamp contributor quickstart](https://github.com/daniel5151/clicky/pull/72) — closed without merge (state verified 2026-10-27).
- [cloudflare/quiche #2756 — unify PTO-based timer duration](https://github.com/cloudflare/quiche/pull/2756) — closed without merge on 2026-11-11.
- [PyCalendar/icalendar #2099 — Fix/2076 tuple parameter serialization](https://github.com/PyCalendar/icalendar/pull/2099) — closed without merge on 2026-11-12.
- [PyCalendar/icalendar #2100 — Fix/2087 reject zero length periods](https://github.com/PyCalendar/icalendar/pull/2100) — closed without merge on 2026-11-12.
- [Shizoqua/PyRIT #1 — Fix Hugging Face truncation metadata and EOS handling](https://github.com/Shizoqua/PyRIT/pull/1) — closed without merge on 2026-11-15.
- [microsoft/PyRIT #4373 — Fix/morse percent encoding 4336](https://github.com/microsoft/PyRIT/pull/4373) — closed without merge on 2026-11-18.
- [NVIDIA/garak #2234 — Fix/paraphrase transformers compat](https://github.com/NVIDIA/garak/pull/2234) — closed without merge on 2026-12-26.
- [UKGovernmentBEIS/inspect_ai #5675 — preserve eval-level error during stream conversion](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5675) — closed without merge on 2026-12-26; superseded by upstream #5704, already in `main`.
- [UKGovernmentBEIS/inspect_ai #5671 — convert structured validation failures to parsing errors](https://github.com/UKGovernmentBEIS/inspect_ai/pull/5671) — closed without merge on 2026-12-26; superseded by upstream #5652, already in `main`.

## Status rules

- **Merged upstream** means GitHub reports a non-null merge timestamp.
- **Open upstream** means the PR is open and the destination repository is not `aspire488/*`.
- **Open fork-side** means the PR is open in an `aspire488/*` repository.
- **Closed without merge** means GitHub reports closed with no merge timestamp.
- This archive is historical and does not rank contribution quality.
