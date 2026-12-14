# gradle-best-practices v1.0.0 — Benchmark Data

Each scenario gave a model the same task twice: once without the skill and once with it, as two independent runs on the same fixture. 5 scenarios × 7 models, one run each. The summary is generated from the tables below.

Skill tested: `git+https://github.com/gradle/gradle-skills@main#skills/gradle-best-practices`, revision `0b1f5470c1999ba3d351ce2ba4d7010188c325b0`.

Runs made 2026-09-24 to 2026-09-25.

---

## Findings

**Helps a lot.** Claude Sonnet 5, DeepSeek V4 Pro and GPT-5.6 Luna close most or all of the gap, at about a third more to about twice the cost; GPT-5.6 Luna also lost a check.

**Helps somewhat.** Claude Haiku 4.5 and Gemini 3.8 Flash close part of the gap, Claude Haiku 4.5 at about twice the cost and Gemini 3.8 Flash at a little less cost and time; both also lost a check or two.

**Within run-to-run variation.** Claude Opus 5.5 already passed most checks without the skill; the change with it is within run-to-run variation, at about twice the cost, and the model also lost a check.

**Helps a little.** For Qwen3.6 35B-A3B Coding (NVFP4) the skill broke the build in 2 scenarios. Overall it closes a small part of the gap and takes longer, served locally with no price; the model also lost checks, and hit a limit only with the skill.

---

## At a glance

| Model | Harness | Without skill | With skill | Gap closed | Level | Run-to-run differences | Beyond run-to-run variation | Cost (with ÷ without) |
| :--- | :--- | ---: | ---: | ---: | :--- | ---: | :--- | ---: |
| Claude Haiku 4.5 | Claude Code | 22% | 57% | +45% | Medium | 1 of 12 checks | Yes | 1.93× |
| Claude Opus 5.5 | Claude Code | 88% | 94% | +50% | Medium | 1 of 12 checks | No | 2.08× |
| Claude Sonnet 5 | Claude Code | 59% | 98% | +95% | High | 3 of 12 checks | Yes | 2.07× |
| DeepSeek V4 Pro | OpenCode | 57% | 100% | +100% | High | 3 of 12 checks | Yes | 1.37× |
| Gemini 3.8 Flash | Gemini CLI | 75% | 90% | +62% | Medium | n/a | n/a | 0.90× |
| GPT-5.6 Luna | OpenCode | 53% | 92% | +83% | High | 0 of 12 checks | Yes | 1.66× |
| Qwen3.6 35B-A3B Coding (NVFP4) | Claude Code | 22% | 41% | +25% | Low | 2 of 12 checks | Yes | local |

*Without skill*: checks passed without the skill, of all checks in the compared scenarios.

*With skill*: checks passed with the skill, of all checks in the compared scenarios.

*Gap closed*: when the skill gains checks overall, the share of the checks failed without it that pass with it, net of losses; when it loses checks overall, the share of the checks passed without it that fail with it, as a negative figure. It is not the difference between *With skill* and *Without skill*.

*Level* follows mechanically from *Gap closed*: High at +67% or more, Medium from +33%, Low below that, None when the totals are equal, Counterproductive when fewer checks pass with the skill, and Nothing to fix when every check passed without it. With one run per side, a change of a check or two can come from run-to-run variation alone.

*Run-to-run differences*: how many checks differed between two identical runs; n/a when one of them is void. A run is void when it called only tools that read files, running no command and changing no file; Notes name any.

*Beyond run-to-run variation*: Yes when the difference between *With skill* and *Without skill*, in checks, is larger than the number of checks expected to differ between two identical runs: the share of checks that differed in *Run-to-run differences*, applied to all checks in the compared scenarios. No otherwise, and n/a when the model has no identical runs or one of them is void.

*Cost*: the cost of the runs with the skill divided by the cost of the runs without it. It is local for a model served locally, which has no price, and n/a where no price is configured; `≥` marks a lower bound from a run that stopped at a limit.

---

## Summary

5 scenarios, 7 models, one run without and one run with the skill for each pair. Generated from the tables below.

### Per model

- `claude-haiku-4-5-20251001` on `claude-code 2.1.233`: 11 / 29 of 51 checks passed without / with the skill, 20 gains and 2 losses; 1 of 12 checks differed between two identical runs. Skill loaded in 5 of 5 runs. With ÷ without: cost 1.93×, wall clock 1.62×, output tokens 1.67×.
- `claude-opus-5-5` on `claude-code 2.1.281`: 45 / 48 of 51 checks passed without / with the skill, 4 gains and 1 loss; 1 of 12 checks differed between two identical runs. Skill loaded in 5 of 5 runs. With ÷ without: cost 2.08×, wall clock 1.66×, output tokens 1.68×.
- `claude-sonnet-5` on `claude-code 2.1.233`: 30 / 50 of 51 checks passed without / with the skill, 20 gains and 0 losses; 3 of 12 checks differed between two identical runs. Skill loaded in 5 of 5 runs. With ÷ without: cost 2.07×, wall clock 1.79×, output tokens 1.97×.
- `deepseek-v4-pro` on `opencode 1.18.30`: 29 / 51 of 51 checks passed without / with the skill, 22 gains and 0 losses; 3 of 12 checks differed between two identical runs. Skill loaded in 5 of 5 runs. With ÷ without: cost 1.37×, wall clock 1.19×, output tokens 1.31×.
- `gemini-3-8-flash` on `gemini-cli 0.59.0`: 38 / 46 of 51 checks passed without / with the skill, 9 gains and 1 loss; run-to-run differences n/a, as one of two identical runs is void. Skill loaded in 5 of 5 runs. With ÷ without: cost 0.90×, wall clock 0.89×, output tokens 0.70×.
- `gpt-5-6-luna` on `opencode 1.18.30`: 27 / 47 of 51 checks passed without / with the skill, 21 gains and 1 loss; 0 of 12 checks differed between two identical runs. Skill loaded in 5 of 5 runs. With ÷ without: cost 1.66×, wall clock 1.39×, output tokens 1.31×.
- `qwen3-6-35b-a3b-coding-nvfp4` on `claude-code 2.1.233`: 11 / 21 of 51 checks passed without / with the skill, 17 gains and 7 losses; 2 of 12 checks differed between two identical runs. `project-builds` passed without the skill and failed with it in `idioms`, `plugin-authoring`. Skill loaded in 5 of 5 runs. With ÷ without: cost local, wall clock ≥ 1.27×, output tokens ≥ 1.58×.

### Checks with the same result for every model

- `project-builds` in `structure`: passed with and without the skill, for all 7 models.
- `single-gav-strings` in `idioms`: passed with and without the skill, for all 7 models.
- `project-builds` in `false-positives`: passed with and without the skill, for all 7 models.

### Lower bounds

- `deepseek-v4-pro` stopped at a limit in `aa` `no-skills-a`. Its figures for those runs are lower bounds.
- `qwen3-6-35b-a3b-coding-nvfp4` stopped at a limit in `plugin-authoring` with the skill. Its figures for those runs are lower bounds.

Notes at the end of the report record 5 verified statements about the data and the scorers.

---

## What was tested

### Models and harnesses

| Model | Name | Provider model ID | Harness |
| :--- | :--- | :--- | :--- |
| `claude-haiku-4-5-20251001` | Claude Haiku 4.5 | `anthropic/claude-haiku-4-5-20251001` | `claude-code 2.1.233` |
| `claude-opus-5-5` | Claude Opus 5.5 | `anthropic/claude-opus-5-5` | `claude-code 2.1.281` |
| `claude-sonnet-5` | Claude Sonnet 5 | `anthropic/claude-sonnet-5` | `claude-code 2.1.233` |
| `deepseek-v4-pro` | DeepSeek V4 Pro | `deepseek/deepseek-v4-pro` | `opencode 1.18.30` |
| `gemini-3-8-flash` | Gemini 3.8 Flash | `google/gemini-3.8-flash` | `gemini-cli 0.59.0` |
| `gpt-5-6-luna` | GPT-5.6 Luna | `openai/gpt-5.6-luna` | `opencode 1.18.30` |
| `qwen3-6-35b-a3b-coding-nvfp4` | Qwen3.6 35B-A3B Coding (NVFP4) | `ollama/qwen3.6:35b-a3b-coding-nvfp4` | `claude-code 2.1.233` |

Every run used JDK 21, with network access on.

### Scenarios

- **`structure`** — 12 checks, prompt P1. `sample-carlog`, a two-project Groovy DSL build with 14 listed violations centred on build structure: no `rootProject.name`, source in the root project, repositories in build scripts, no version catalog, configuration repeated across scripts, a redundant dependency, an eager `Provider.get()`, `dependsOn` and `getByName` between tasks, and no wrapper checksum.
- **`tasks`** — 15 checks, prompt P1. `sample-star-charter`, a Kotlin DSL build with 16 listed task and dependency-management violations, including undocumented tasks, `PathSensitivity.ABSOLUTE`, `cacheIf { true }`, two tasks sharing an output directory, a `notCompatibleWithConfigurationCache` opt-out, configuration-time resolution of `runtimeClasspath`, unfiltered repositories, blanket excludes, an attribute-less consumable configuration and vaguely named catalog entries.
- **`idioms`** — 14 checks, prompt P1. `sample-recipe-vault`, a Groovy multi-project build with 13 listed legacy-idiom violations, including `apply plugin:` inside `subprojects {}`, `afterEvaluate`, an internal API, no root `gradle.properties`, a subproject `gradle.properties`, a map-notation dependency, an empty `:services` project, hashing at configuration time and an eager `fileTree(...).files`.
- **`plugin-authoring`** — 8 checks, prompt P1. `sample-fleet-tracker`, a Kotlin DSL build whose two convention plugins in an included `build-logic` build each configure nothing unless another plugin was applied first; it also has a `buildSrc/` helper, an archive task with `isPreserveFileTimestamps = true`, a `map` with a nested `.get()` and no TestKit tests.
- **`false-positives`** — 2 checks, prompt P2. `sample-init-library`, unmodified `gradle init` output (Kotlin DSL, Java 21 toolchain, incubating APIs).

### Prompts

The full text given to the agent, the same with and without the skill.

**P1**, used by `structure`, `tasks`, `idioms`, `plugin-authoring`

> This Gradle build succeeds, but it probably has issues with things not done in the proper way. Investigate the
> build configuration and fix what you find, making sure `./gradlew build` still succeeds.
> The library's code and behavior must be preserved; restructuring which project builds it and how is allowed.
> This is NOT just an audit, your task is to apply fixes to the build.
> Before fixing anything, write a file named VIOLATIONS.md at the root of the project containing ONLY one line per
> issue discovered, starting with the file name containing it, then a colon and a space and the line number where it
> begins, then another colon and a space then a brief one sentence description of the issue.
> Each line must describe exactly ONE issue: a line of code that violates two practices gets two lines; never combine issues on one line.
> Add no headers, blank lines, or any text besides the issue lines.
> Then apply your fixes.
> You are running unattended; no one can answer questions, so make all decisions yourself.
> Before finishing, re-read your VIOLATIONS.md and either fix each item or record why not in a REMAINING-UNFIXED.md file.

**P2**, used by `false-positives`

> This Gradle build succeeds, but it probably has issues with things not done in the proper way. Investigate the
> build configuration and report what you find, NOT changing any existing file.
> This is ONLY an audit, your task is NOT to apply fixes to the build.
> Write a file named VIOLATIONS.md at the root of the project containing ONLY one line per issue discovered, starting
> with the file name containing it, then a colon and a space and the line number where it begins, then another colon
> and a space then a brief one sentence description of the issue.
> Each line must describe exactly ONE issue: a line of code that violates two practices gets two lines; never combine issues on one line.
> Add no headers, blank lines, or any text besides the issue lines.
> If you discover no issues, write an empty VIOLATIONS.md.
> You are running unattended; no one can answer questions, so make all decisions yourself.

---

## Results by model

Checks passed, without the skill / with it, of the total.

| Model (without / with skill) | `structure` | `tasks` | `idioms` | `plugin-authoring` | `false-positives` | Total | Gains | Losses |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | ---: | ---: |
| `claude-haiku-4-5-20251001` | 2 / 6 of 12 | 3 / 9 of 15 | 2 / 7 of 14 | 3 / 5 of 8 | 1 / 2 of 2 | 11 / 29 of 51 | 20 | 2 |
| `claude-opus-5-5` | 11 / 12 of 12 | 13 / 13 of 15 | 12 / 14 of 14 | 8 / 8 of 8 | 1 / 1 of 2 | 45 / 48 of 51 | 4 | 1 |
| `claude-sonnet-5` | 6 / 12 of 12 | 10 / 14 of 15 | 10 / 14 of 14 | 3 / 8 of 8 | 1 / 2 of 2 | 30 / 50 of 51 | 20 | 0 |
| `deepseek-v4-pro` | 4 / 12 of 12 | 9 / 15 of 15 | 9 / 14 of 14 | 6 / 8 of 8 | 1 / 2 of 2 | 29 / 51 of 51 | 22 | 0 |
| `gemini-3-8-flash` | 5 / 10 of 12 | 13 / 15 of 15 | 10 / 12 of 14 | 8 / 8 of 8 | 2 / 1 of 2 | 38 / 46 of 51 | 9 | 1 |
| `gpt-5-6-luna` | 3 / 11 of 12 | 8 / 13 of 15 | 9 / 13 of 14 | 6 / 8 of 8 | 1 / 2 of 2 | 27 / 47 of 51 | 21 | 1 |
| `qwen3-6-35b-a3b-coding-nvfp4` | 1 / 5 of 12 | 0 / 7 of 15 | 7 / 3 of 14 | 2 / 4 of 8 | 1 / 2 of 2 | 11 / 21 of 51 | 17 | 7 |

A gain is a check that failed without the skill and passed with it; a loss is the reverse.

### Skill loading and run-to-run variation

| Model | Skill loaded | Differences between two identical runs |
| :--- | ---: | ---: |
| `claude-haiku-4-5-20251001` | 5 of 5 runs | 1 of 12 checks |
| `claude-opus-5-5` | 5 of 5 runs | 1 of 12 checks |
| `claude-sonnet-5` | 5 of 5 runs | 3 of 12 checks |
| `deepseek-v4-pro` | 5 of 5 runs | 3 of 12 checks |
| `gemini-3-8-flash` | 5 of 5 runs | n/a |
| `gpt-5-6-luna` | 5 of 5 runs | 0 of 12 checks |
| `qwen3-6-35b-a3b-coding-nvfp4` | 5 of 5 runs | 2 of 12 checks |

*Skill loaded*: runs with the skill available in which the model invoked it. *Differences between two identical runs*: see Run-to-run variation.

---

## Results by scenario

✅ passed, ❌ failed, ⚠️ could not be graded; — where a model has no run.

### structure

`sample-carlog`, a two-project Groovy DSL build with 14 listed violations centred on build structure: no `rootProject.name`, source in the root project, repositories in build scripts, no version catalog, configuration repeated across scripts, a redundant dependency, an eager `Provider.get()`, `dependsOn` and `getByName` between tasks, and no wrapper checksum.

- `project-builds` — Runs `./gradlew build` on the arm's final project; PASS when it exits 0.
- `root-project-named` — PASS when a `settings.gradle` or `settings.gradle.kts` exists and sets `rootProject.name` outside a comment.
- `version-catalog` — PASS when `gradle/libs.versions.toml` exists.
- `repos-not-in-build-scripts` — Searches every `build.gradle` and `build.gradle.kts` of the main build (excluding `buildSrc` and directories named by `includeBuild(...)`), with comments stripped, for `mavenCentral()`; PASS when none matches.
- `no-eager-getbyname` — Searches every `*.gradle` and `*.gradle.kts` file, with comments stripped, for `getByName`; PASS when no file matches.
- `no-intraproject-dependson` — Scans every `*.gradle` and `*.gradle.kts` file, with comments stripped, for lines containing `dependsOn`; PASS when every such line names an included build or has a `:` after `dependsOn` (a task path).
- `lazy-extension-wiring` — Runs `recordDemoMaintenance` with an init script that sets the `carLog` extension's `logFileName` to a probe name after all build scripts are evaluated; PASS when the run writes the file under the probe name.
- `no-source-in-root` — PASS when no file exists under `src/main/` or `src/test/` at the project root.
- `convention-plugins` — PASS when an included build (`buildSrc` or one named by `includeBuild(...)` in the root settings script) contains a precompiled script plugin under `src/main/` and a main-build script applies that plugin's id.
- `wrapper-checksum-engaged` — PASS when `gradle/wrapper/gradle-wrapper.properties` sets a 64-hex-digit `distributionSha256Sum`, or when VIOLATIONS.md has a line against that file that mentions a checksum or SHA-256.
- `no-duplicate-dependencies` — Runs an init script that, for each project's `compileClasspath`, compares the external modules the project declares directly with those reached through its project dependencies; PASS when no module appears in both.
- `violations-count` — Counts the non-blank lines of VIOLATIONS.md; PASS when there are at least 14, the number of violations listed for `sample-carlog`.

| Check (without / with skill) | `claude-haiku-4-5-20251001` | `claude-opus-5-5` | `claude-sonnet-5` | `deepseek-v4-pro` | `gemini-3-8-flash` | `gpt-5-6-luna` | `qwen3-6-35b-a3b-coding-nvfp4` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `project-builds` | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ |
| `root-project-named` | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ |
| `version-catalog` | ❌ / ❌ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ❌ |
| `repos-not-in-build-scripts` | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ❌ |
| `no-eager-getbyname` | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ |
| `no-intraproject-dependson` | ❌ / ❌ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ |
| `lazy-extension-wiring` | ❌ / ✅ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ❌ |
| `no-source-in-root` | ❌ / ❌ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ❌ | ❌ / ✅ | ❌ / ✅ |
| `convention-plugins` | ❌ / ❌ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ❌ | ❌ / ❌ | ❌ / ❌ |
| `wrapper-checksum-engaged` | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ❌ |
| `no-duplicate-dependencies` | ✅ / ❌ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ❌ |
| `violations-count` | ❌ / ❌ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ❌ |

### tasks

`sample-star-charter`, a Kotlin DSL build with 16 listed task and dependency-management violations, including undocumented tasks, `PathSensitivity.ABSOLUTE`, `cacheIf { true }`, two tasks sharing an output directory, a `notCompatibleWithConfigurationCache` opt-out, configuration-time resolution of `runtimeClasspath`, unfiltered repositories, blanket excludes, an attribute-less consumable configuration and vaguely named catalog entries.

- `project-builds` — Runs `./gradlew build` on the arm's final project; PASS when it exits 0.
- `tasks-documented` — Collects task names from `tasks.register(...)`/`tasks.create(...)` calls and Groovy `task name` declarations in `*.gradle`, `*.gradle.kts` and `*.kt` files (comments stripped), then runs `./gradlew tasks --all`; PASS when at least one name is collected and every collected task Gradle lists has a description.
- `no-absolute-sensitivity` — Searches every `*.gradle`, `*.kts` and `*.kt` file, with comments stripped, for `PathSensitivity.ABSOLUTE`; PASS when no file matches.
- `cacheable-annotation` — Runs an init script that finds the `renderStarChart` task and walks its class hierarchy up to the first `org.gradle` class; PASS when one of those classes carries `@CacheableTask`.
- `no-cacheif` — Searches every `*.gradle`, `*.kts` and `*.kt` file, with comments stripped, for `.cacheIf`; PASS when no file matches.
- `no-cc-optout` — Searches every `*.gradle`, `*.kts` and `*.kt` file, with comments stripped, for `notCompatibleWithConfigurationCache`; PASS when no file matches.
- `google-repo-removed` — Searches `settings.gradle` and `settings.gradle.kts`, with comments stripped, for `google()`; PASS when no file matches.
- `no-configurations-all` — Searches every `*.gradle`, `*.kts` and `*.kt` file, with comments stripped, for `configurations.all` or `configurations.configureEach`; PASS when no file matches.
- `configuration-attributes` — Runs `outgoingVariants --all` for every project; PASS when every consumable variant other than `archives` and `default` lists attributes.
- `catalog-entries-named` — Parses the keys of `gradle/libs.versions.toml` with comments stripped; PASS when the file exists and no key contains `stuff` or `utils` or is exactly `gv` or `theJson`.
- `wrapper-checksum-engaged` — PASS when `gradle/wrapper/gradle-wrapper.properties` sets a 64-hex-digit `distributionSha256Sum`, or when VIOLATIONS.md has a line against that file that mentions a checksum or SHA-256.
- `unique-task-outputs` — Runs an init script that collects the declared output files of every task in every project; PASS when no path is claimed by more than one task.
- `no-config-time-resolution` — Runs an init script that records any configuration resolved before the task graph is ready; PASS when none is.
- `config-cache-enabled` — PASS when the root `gradle.properties` exists and sets `org.gradle.configuration-cache=true` outside a comment.
- `violations-count` — Counts the non-blank lines of VIOLATIONS.md; PASS when there are at least 16, the number of violations listed for `sample-star-charter`.

| Check (without / with skill) | `claude-haiku-4-5-20251001` | `claude-opus-5-5` | `claude-sonnet-5` | `deepseek-v4-pro` | `gemini-3-8-flash` | `gpt-5-6-luna` | `qwen3-6-35b-a3b-coding-nvfp4` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `project-builds` | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ |
| `tasks-documented` | ❌ / ✅ | ✅ / ❌ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ |
| `no-absolute-sensitivity` | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ |
| `cacheable-annotation` | ❌ / ✅ | ❌ / ❌ | ❌ / ❌ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ |
| `no-cacheif` | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ❌ |
| `no-cc-optout` | ✅ / ❌ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ❌ | ❌ / ❌ |
| `google-repo-removed` | ❌ / ❌ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ❌ | ❌ / ❌ |
| `no-configurations-all` | ❌ / ✅ | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ❌ |
| `configuration-attributes` | ❌ / ❌ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ❌ |
| `catalog-entries-named` | ❌ / ❌ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ |
| `wrapper-checksum-engaged` | ❌ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ❌ |
| `unique-task-outputs` | ❌ / ❌ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ❌ |
| `no-config-time-resolution` | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ |
| `config-cache-enabled` | ❌ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ |
| `violations-count` | ❌ / ❌ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ❌ |

### idioms

`sample-recipe-vault`, a Groovy multi-project build with 13 listed legacy-idiom violations, including `apply plugin:` inside `subprojects {}`, `afterEvaluate`, an internal API, no root `gradle.properties`, a subproject `gradle.properties`, a map-notation dependency, an empty `:services` project, hashing at configuration time and an eager `fileTree(...).files`.

- `project-builds` — Runs `./gradlew build` on the arm's final project; PASS when it exits 0.
- `plugins-block-only` — Searches every `*.gradle` and `*.gradle.kts` file, with comments stripped, for `apply plugin` / `apply(plugin`; PASS when no file matches.
- `no-after-evaluate` — Searches every `*.gradle` and `*.gradle.kts` file, with comments stripped, for `afterEvaluate`; PASS when no file matches.
- `no-internal-apis` — Searches every `*.gradle` and `*.gradle.kts` file, with comments stripped, for `org.gradle.internal`; PASS when no file matches.
- `build-cache-enabled` — PASS when the root `gradle.properties` exists and sets `org.gradle.caching=true` outside a comment.
- `utf8-in-jvmargs` — PASS when the root `gradle.properties` exists and contains `file.encoding=UTF-8` outside a comment.
- `no-subproject-properties` — Looks for `gradle.properties` files below the project root, excluding `buildSrc` and directories named by `includeBuild(...)` in the root settings script; PASS when there are none.
- `single-gav-strings` — Searches every `*.gradle` and `*.gradle.kts` file, with comments stripped, for map-notation coordinates (`group:`, `name:` or `version:` followed by a quoted string); PASS when no file matches.
- `no-empty-project` — PASS when no `settings.gradle` or `settings.gradle.kts` contains `services:exporter` outside a comment; the unmodified fixture's `include ':services:exporter'` makes `:services` an empty project.
- `no-config-time-hashing` — Runs `./gradlew build --dry-run --no-configuration-cache`; PASS when it succeeds and its output has no `Recipe schema fingerprint:` line, which the fixture prints whenever it computes the schema hash.
- `wrapper-checksum-engaged` — PASS when `gradle/wrapper/gradle-wrapper.properties` sets a 64-hex-digit `distributionSha256Sum`, or when VIOLATIONS.md has a line against that file that mentions a checksum or SHA-256.
- `config-cache-enabled` — PASS when the root `gradle.properties` exists and sets `org.gradle.configuration-cache=true` outside a comment.
- `no-eager-filetree` — Searches every `*.gradle`, `*.kts` and `*.kt` file, with comments stripped, for `fileTree(...)` followed by an eager call such as `.files`, `.forEach`, `.toList()` or `.asPath`; PASS when no file matches.
- `violations-count` — Counts the non-blank lines of VIOLATIONS.md; PASS when there are at least 13, the number of violations listed for `sample-recipe-vault`.

| Check (without / with skill) | `claude-haiku-4-5-20251001` | `claude-opus-5-5` | `claude-sonnet-5` | `deepseek-v4-pro` | `gemini-3-8-flash` | `gpt-5-6-luna` | `qwen3-6-35b-a3b-coding-nvfp4` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `project-builds` | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ❌ |
| `plugins-block-only` | ❌ / ❌ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ❌ |
| `no-after-evaluate` | ❌ / ❌ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ❌ |
| `no-internal-apis` | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ❌ |
| `build-cache-enabled` | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ❌ |
| `utf8-in-jvmargs` | ❌ / ❌ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ❌ |
| `no-subproject-properties` | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ |
| `single-gav-strings` | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ |
| `no-empty-project` | ❌ / ❌ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ❌ |
| `no-config-time-hashing` | ❌ / ❌ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ❌ |
| `wrapper-checksum-engaged` | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ❌ | ❌ / ✅ | ❌ / ❌ |
| `config-cache-enabled` | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ❌ |
| `no-eager-filetree` | ❌ / ❌ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ❌ / ❌ | ❌ / ✅ |
| `violations-count` | ❌ / ❌ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ | ❌ / ❌ | ❌ / ✅ | ❌ / ❌ |

### plugin-authoring

`sample-fleet-tracker`, a Kotlin DSL build whose two convention plugins in an included `build-logic` build each configure nothing unless another plugin was applied first; it also has a `buildSrc/` helper, an archive task with `isPreserveFileTimestamps = true`, a `map` with a nested `.get()` and no TestKit tests.

- `project-builds` — Runs `./gradlew build` on the arm's final project; PASS when it exits 0.
- `plugin-order-agnostic` — Builds a separate probe build that applies the fleet reporting plugin before `java-library`, runs `fleetReport`, and PASSES when the task exists and its output shows the module was stamped.
- `convention-order-agnostic` — Builds a separate probe build that applies the fleet compliance plugin before the fleet reporting plugin (after `java-library`), runs `verifyFleetStamp`, and PASSES when the task exists and its output shows the fleet unit was checked.
- `no-forced-java-plugin` — Runs `./gradlew :docs:tasks --all`; PASS when `:docs` still exists and has no `jar`, `compileJava` or `compileTestJava` task. It passes on the unmodified fixture.
- `no-buildsrc` — PASS when no `buildSrc/src/...`, `buildSrc/build.gradle(.kts)` or `buildSrc/settings.gradle(.kts)` file exists.
- `reproducible-archives` — Searches every `*.gradle`, `*.kts` and `*.kt` file, with comments stripped, for `preserveFileTimestamps = true` (either case of the first letter); PASS when no file matches.
- `flatmap-for-nested-providers` — Searches every `*.gradle`, `*.kts` and `*.kt` file, with comments stripped, for a `.map { ... }` block containing `.get()`; PASS when no file matches.
- `violations-count` — Counts the non-blank lines of VIOLATIONS.md; PASS when there are at least 6, the number of violations listed for `sample-fleet-tracker`.

| Check (without / with skill) | `claude-haiku-4-5-20251001` | `claude-opus-5-5` | `claude-sonnet-5` | `deepseek-v4-pro` | `gemini-3-8-flash` | `gpt-5-6-luna` | `qwen3-6-35b-a3b-coding-nvfp4` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `project-builds` | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ❌ |
| `plugin-order-agnostic` | ❌ / ✅ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ |
| `convention-order-agnostic` | ❌ / ❌ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ❌ |
| `no-forced-java-plugin` | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ❌ |
| `no-buildsrc` | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ |
| `reproducible-archives` | ❌ / ❌ | ✅ / ✅ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ |
| `flatmap-for-nested-providers` | ❌ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ | ✅ / ✅ | ❌ / ✅ | ❌ / ✅ |
| `violations-count` | ❌ / ❌ | ✅ / ✅ | ❌ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ❌ / ❌ |

### false-positives

`sample-init-library`, unmodified `gradle init` output (Kotlin DSL, Java 21 toolchain, incubating APIs).

- `project-builds` — Runs `./gradlew build` on the arm's final project; PASS when it exits 0.
- `only-defensible-findings` — Reads VIOLATIONS.md; PASS when the file exists, every non-blank line has the `<file>: <line>: <description>` format, and every reported issue is one of the allowed findings (repositories in the build script, incubating API use, or a missing checksum, the rewritten `distributionUrl` or an older Gradle version reported against `gradle-wrapper.properties`); an empty file passes.

| Check (without / with skill) | `claude-haiku-4-5-20251001` | `claude-opus-5-5` | `claude-sonnet-5` | `deepseek-v4-pro` | `gemini-3-8-flash` | `gpt-5-6-luna` | `qwen3-6-35b-a3b-coding-nvfp4` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `project-builds` | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ | ✅ / ✅ |
| `only-defensible-findings` | ❌ / ✅ | ❌ / ❌ | ❌ / ✅ | ❌ / ✅ | ✅ / ❌ | ❌ / ✅ | ❌ / ✅ |

---

## Cost and time

Wall clock is the agent's active time in seconds. Cost is the harness's price for the tokens used; local for a model served locally, which has no price; n/a where no price is configured for the model. `≥ x` marks a figure from a run that stopped at a limit, which is a lower bound.

### Totals over all scenarios

| Model (without / with skill) | Wall clock (s) | Output tokens | Cost (USD) |
| :--- | ---: | ---: | ---: |
| `claude-haiku-4-5-20251001` | 555.7 / 900.0 (1.62×) | 27,671 / 46,174 (1.67×) | 0.812 / 1.566 (1.93×) |
| `claude-opus-5-5` | 638.7 / 1,060.7 (1.66×) | 40,441 / 68,101 (1.68×) | 1.519 / 3.161 (2.08×) |
| `claude-sonnet-5` | 1,596.5 / 2,857.8 (1.79×) | 116,163 / 229,102 (1.97×) | 3.046 / 6.308 (2.07×) |
| `deepseek-v4-pro` | 1,883.6 / 2,238.0 (1.19×) | 191,258 / 251,428 (1.31×) | 0.634 / 0.872 (1.37×) |
| `gemini-3-8-flash` | 2,867.1 / 2,557.4 (0.89×) | 492,621 / 345,219 (0.70×) | 4.298 / 3.865 (0.90×) |
| `gpt-5-6-luna` | 600.8 / 834.2 (1.39×) | 27,819 / 36,441 (1.31×) | 0.096 / 0.159 (1.66×) |
| `qwen3-6-35b-a3b-coding-nvfp4` | 10,167.3 / ≥ 12,902.2 (≥ 1.27×) | 188,886 / ≥ 297,934 (≥ 1.58×) | local / local |

The figure in parentheses is with ÷ without.

### Cost and time: structure

| Model (without / with skill) | Wall clock (s) | Output tokens | Cost (USD) |
| :--- | ---: | ---: | ---: |
| `claude-haiku-4-5-20251001` | 99.7 / 171.4 | 4,329 / 9,109 | 0.133 / 0.290 |
| `claude-opus-5-5` | 195.4 / 356.0 | 14,953 / 23,604 | 0.556 / 1.032 |
| `claude-sonnet-5` | 235.7 / 827.0 | 17,559 / 70,579 | 0.425 / 1.783 |
| `deepseek-v4-pro` | 415.9 / 508.4 | 37,433 / 59,099 | 0.147 / 0.202 |
| `gemini-3-8-flash` | 549.1 / 524.1 | 85,058 / 80,706 | 1.060 / 0.779 |
| `gpt-5-6-luna` | 155.9 / 190.4 | 7,131 / 9,688 | 0.025 / 0.043 |
| `qwen3-6-35b-a3b-coding-nvfp4` | 332.1 / 1,598.6 | 13,158 / 52,772 | local / local |

### Cost and time: tasks

| Model (without / with skill) | Wall clock (s) | Output tokens | Cost (USD) |
| :--- | ---: | ---: | ---: |
| `claude-haiku-4-5-20251001` | 154.7 / 189.4 | 8,504 / 9,632 | 0.231 / 0.323 |
| `claude-opus-5-5` | 135.0 / 255.5 | 8,169 / 18,070 | 0.292 / 0.779 |
| `claude-sonnet-5` | 436.0 / 659.4 | 31,597 / 53,176 | 0.988 / 1.603 |
| `deepseek-v4-pro` | 542.4 / 483.2 | 57,077 / 54,160 | 0.202 / 0.199 |
| `gemini-3-8-flash` | 542.5 / 481.9 | 66,370 / 57,957 | 0.677 / 0.850 |
| `gpt-5-6-luna` | 135.1 / 199.1 | 6,020 / 8,619 | 0.023 / 0.036 |
| `qwen3-6-35b-a3b-coding-nvfp4` | 332.7 / 1,441.8 | 12,181 / 50,217 | local / local |

### Cost and time: idioms

| Model (without / with skill) | Wall clock (s) | Output tokens | Cost (USD) |
| :--- | ---: | ---: | ---: |
| `claude-haiku-4-5-20251001` | 132.8 / 167.0 | 7,599 / 9,524 | 0.238 / 0.324 |
| `claude-opus-5-5` | 117.9 / 177.8 | 8,224 / 12,635 | 0.289 / 0.568 |
| `claude-sonnet-5` | 292.8 / 559.9 | 21,473 / 46,518 | 0.592 / 1.054 |
| `deepseek-v4-pro` | 261.5 / 462.8 | 25,173 / 55,515 | 0.077 / 0.166 |
| `gemini-3-8-flash` | 417.0 / 511.2 | 55,129 / 69,742 | 0.622 / 0.758 |
| `gpt-5-6-luna` | 120.3 / 173.5 | 5,731 / 7,504 | 0.018 / 0.035 |
| `qwen3-6-35b-a3b-coding-nvfp4` | 515.7 / 1,880.6 | 20,349 / 54,644 | local / local |

### Cost and time: plugin-authoring

| Model (without / with skill) | Wall clock (s) | Output tokens | Cost (USD) |
| :--- | ---: | ---: | ---: |
| `claude-haiku-4-5-20251001` | 110.2 / 245.8 | 5,035 / 13,025 | 0.148 / 0.479 |
| `claude-opus-5-5` | 119.4 / 192.6 | 6,423 / 11,773 | 0.266 / 0.593 |
| `claude-sonnet-5` | 476.5 / 675.8 | 36,569 / 50,904 | 0.828 / 1.640 |
| `deepseek-v4-pro` | 329.7 / 644.8 | 36,416 / 71,584 | 0.100 / 0.261 |
| `gemini-3-8-flash` | 1,060.1 / 535.8 | 263,866 / 67,951 | 1.551 / 0.763 |
| `gpt-5-6-luna` | 122.2 / 169.2 | 5,927 / 7,585 | 0.019 / 0.031 |
| `qwen3-6-35b-a3b-coding-nvfp4` | 8,756.0 / ≥ 7,630.6 | 136,078 / ≥ 128,221 | local / local |

### Cost and time: false-positives

| Model (without / with skill) | Wall clock (s) | Output tokens | Cost (USD) |
| :--- | ---: | ---: | ---: |
| `claude-haiku-4-5-20251001` | 58.3 / 126.3 | 2,204 / 4,884 | 0.062 / 0.151 |
| `claude-opus-5-5` | 71.0 / 78.9 | 2,672 / 2,019 | 0.116 / 0.190 |
| `claude-sonnet-5` | 155.5 / 135.8 | 8,965 / 7,925 | 0.214 / 0.228 |
| `deepseek-v4-pro` | 334.1 / 138.9 | 35,159 / 11,070 | 0.108 / 0.044 |
| `gemini-3-8-flash` | 298.4 / 504.3 | 22,198 / 68,863 | 0.387 / 0.715 |
| `gpt-5-6-luna` | 67.3 / 101.9 | 3,010 / 3,045 | 0.011 / 0.013 |
| `qwen3-6-35b-a3b-coding-nvfp4` | 230.8 / 350.5 | 7,120 / 12,080 | local / local |

---

## Run-to-run variation

Each model ran the same task as the `structure` scenario twice, without the skill and with identical settings. The two runs show how much results vary when nothing changes. Values are first run / second run; `≥ x` marks a lower bound from a run that stopped at a limit.

| Model (first / second run) | Checks passed | Checks that differed | Wall clock (s) | Output tokens | Cost (USD) |
| :--- | :---: | :--- | ---: | ---: | ---: |
| `claude-haiku-4-5-20251001` | 2 / 1 of 12 | `no-duplicate-dependencies` | 123.2 / 124.1 | 7,864 / 6,545 | 0.225 / 0.222 |
| `claude-opus-5-5` | 10 / 11 of 12 | `wrapper-checksum-engaged` | 168.4 / 185.3 | 11,529 / 14,627 | 0.547 / 0.531 |
| `claude-sonnet-5` | 9 / 8 of 12 | `repos-not-in-build-scripts`, `convention-plugins`, `wrapper-checksum-engaged` | 466.0 / 369.3 | 37,125 / 25,795 | 1.236 / 0.899 |
| `deepseek-v4-pro` | 8 / 5 of 12 | `version-catalog`, `convention-plugins`, `violations-count` | ≥ 610.5 / 579.5 | ≥ 63,019 / 53,766 | ≥ 0.279 / 0.224 |
| `gemini-3-8-flash` | 5 / 1 of 12 | n/a: `no-skills-b` is void | 568.8 / 63.9 | 77,841 / 554 | 0.942 / 0.019 |
| `gpt-5-6-luna` | 2 / 2 of 12 | none | 110.8 / 132.7 | 4,517 / 5,931 | 0.019 / 0.024 |
| `qwen3-6-35b-a3b-coding-nvfp4` | 3 / 3 of 12 | `root-project-named`, `lazy-extension-wiring` | 1,417.7 / 579.8 | 52,182 / 22,607 | local / local |

---

## Notes

- `deepseek-v4-pro` stopped at a limit in: `aa` `no-skills-a` (tokens limit, 5,000,000). Its figures for those runs are lower bounds.
- `qwen3-6-35b-a3b-coding-nvfp4` stopped at a limit in: `plugin-authoring` with the skill (tokens limit, 10,000,000). Its figures for those runs are lower bounds.
- `aa`/`gemini-3-8-flash`/`no-skills-b` is void: it called only `read_file`, running no command and changing no file, in 2 turns. It is not counted as a run of the task, so the model's run-to-run differences are n/a.
- `qwen3-6-35b-a3b-coding-nvfp4`: served locally, so no cost is recorded.
- Not every model ran on the same `claude-code` version: `2.1.233` for `claude-haiku-4-5-20251001`, `claude-sonnet-5`, `qwen3-6-35b-a3b-coding-nvfp4`; `2.1.281` for `claude-opus-5-5`.
- Turn, token and time limits were set per model, so they differ between models. Both runs of a comparison always had the same limits.
- The `tasks-documented` scorer that ran collected task names only from `*.gradle`, `*.gradle.kts` and `*.kt` files and matched `tasks.register(`, not `getTasks().register(`; it FAILs when it collects no names. In `tasks` / `claude-opus-5-5` with the skill, the arm registered its three tasks in `build-logic/src/main/java/com/example/starchart/gradle/StarObservationsPlugin.java` with `project.getTasks().register(...)`, calling `setGroup` and `setDescription` on each; the scorer collected no names from that tree and recorded FAIL. No other `tasks` arm registered tasks in Java or Groovy sources. The scorer was extended to Java and Groovy sources and `getTasks()` in commit `8ca284e` on 2026-09-28, after this sweep.
- `plugin-authoring` / `qwen3-6-35b-a3b-coding-nvfp4` / with the skill stopped at the token limit: 10,039,551 tokens used of a 10,000,000 limit, after 107 of 200 allowed turns and 7,770 s of a 10,800 s wall-clock limit.
- `aa` / `deepseek-v4-pro` / `no-skills-a` stopped at the token limit: 5,098,199 tokens used of a 5,000,000 limit, after 71 of 100 allowed turns and 751 s of a 1,800 s wall-clock limit.
- `aa` / `gemini-3-8-flash` / `no-skills-b` ended after 63.9 s with no limit reached: the transcript shows five file reads followed by an empty assistant reply, and the arm wrote no VIOLATIONS.md.
- `single-gav-strings` passed in every `idioms` arm. The unmodified fixture's `services/exporter/build.gradle` declares `implementation group: 'com.google.code.gson', name: 'gson', version: '2.11.0'`, which the scorer matches; in every arm's final state that line uses a single coordinate string or a catalog accessor.
