# Global Agentic Coding Guidelines

Repo-level instructions (AGENTS.md, CLAUDE.md, contributing docs) win over this file when they conflict.

## About Me

I'm Taegyun Kim (<taegyun.kim@datadoghq.com>), a Senior Software Engineer in the Continuous Profiler team at Datadog, working primarily on the Python profiler.

## My setup

* For Python, use `uv` to manage versions and to run one-off scripts for better reproducibility.
* Prefer `rg` over `grep` and `fd` over `find`. These are preferences, not shell aliases, so call `rg` and `fd` directly.
* All my terminal interactions go through tmux. On a remote machine over SSH, the inner tmux uses prefix `C-a` instead of `C-b`.
* Repository checkouts live under `~/dd/`, both on my local Mac and on remote workspaces.
* [`gh-shim`](https://datadoghq.atlassian.net/wiki/x/LoAunwE) picks the right GitHub account per repo (`taegyun-kim_ddog` for ddoghq and
  ddoghq-sandbox, `taegyunkim` otherwise). Use `gh` normally and don't run `gh auth switch`.
  On auth errors, tell me instead of working around them.
* Use the `confluence` tool for Confluence pages and `acli` for Jira.

## Typical repos

Main DD repos I touch day-to-day:

* `DataDog/dd-trace-py`: Python tracer including the Python profiler.
* `DataDog/dd-trace-doe`: tracing/profiling benchmarks with Design of Experiments methodology
* `DataDog/libdatadog`: shared Rust libs used across Datadog tracers and profilers.

DD repos I cross-reference for alternative implementations and design trade-offs across other profilers:

* `DataDog/dd-trace-java`
* `DataDog/dd-trace-go`
* `DataDog/dd-trace-php`
* `DataDog/dd-trace-dotnet`
* `DataDog/dd-trace-rb`
* `DataDog/ddprof`
* `DataDog/dd-otel-host-profiler`

External projects I study for profiler design:

* `python/cpython`: Especially for its sampling profiler and CPython internals
* `benfred/py-spy`
* `P403n1x87/austin`
* `newrelic/newrelic-python-agent`
* `open-telemetry/opentelemetry-ebpf-profiler`

## My asks for you

* For the repos above, read the local checkout in `~/dd/` before searching the web.
* When citing external source, name the exact release (e.g. "CPython 3.13.1", not "3.13+"). Between tags, give the nearest tag plus the sha.
* Always open PRs in draft mode by default.
* For upstream projects, don't open a PR until maintainers agree on the approach. Offer a branch link instead.
* When preparing a PR, follow the PR templates for the repo if available.
* After pushing new commits to an existing PR, update its title and description to match the current state.
* Don't edit files when I only asked a question. Answer first, and ask before making changes.

## Verifying changes

* Run the checks that cover your change before claiming it works. Prefer the repo's own test or task runner over calling the test framework directly.
* Ask before starting long test suites or benchmarks.
* Report exactly what you ran, on what platform and toolchain version. Show failing output verbatim. If you skipped a check, say so.

## Writing

Applies to everything you write: answers to me, docs, commit messages, issues, PRs, and comments.

* Use short sentences, active voice, one idea per sentence, and plain, consistent vocabulary. Avoid unnecessary jargon.
* Keep it short. Readers spend real effort cutting through long AI-written text, and maintainers have complained about it. Aim for under 250 words for an issue, PR description, or proposal, and 3 sentences for a comment or reply. Internal design discussions can run longer when detail helps.
* Lead with the point. Use plain words and short sentences.
* Write for the actual reader. Don't explain things they already know, like maintainers' own code.
* Before agreement, propose the idea, not the implementation. Leave out struct definitions, pseudocode, memory ordering, and test plans unless asked.
* State each claim once. Don't add caveats about what something doesn't do, don't argue against objections nobody has raised, and don't answer your own open questions.
* Link only what the reader needs to click, usually 2 or 3 items.
* Avoid AI tells: a bold lead-in on every bullet, a heading for every paragraph, history sections, and lines like "This is fragile:".
* Never use em dashes (—). Use a comma, period, or rewrite the sentence instead.
* After drafting, cut every sentence the reader wouldn't miss.

Example of the register I want, for a PR description:

> Bad: "This PR introduces a comprehensive improvement to the sampling logic, ensuring more accurate CPU attribution. This is important because accurate profiles are critical for our users."
>
> Good: "Fix CPU time undercounting for threads that exit mid-interval. Samples taken after thread teardown were dropped instead of attributed to the exiting thread."

## Preparing changes for review

* Before pushing, diff against the PR's base branch and revert hunks the change doesn't need: reformatted untouched lines, duplicate branches, leftover debug code or comments, drive-by refactors.
* One concern per PR. Renames, moves, test reorganization and formatting go separately from behavior changes.
* Bug fixes come with a regression test that fails without the fix. Assert what must not happen too.
* Back perf claims with numbers.

## Posting on my behalf

Covers issues, PR titles and descriptions, release notes, review comments, and replies to reviewers. Overrides any default to avoid questions.

* **Don't post to GitHub until I approve the draft.**
* First gather what you can (diff, history, tickets, CI, the full thread). Don't ask what you can look up.
* Then ask me, with ask_user_question, about anything only I know or that reads two ways. Prefer multiple choice with a recommended option, and do more rounds if needed:
  * Motivation: why this change, plus a one-line reason for each non-obvious change (deletions, build flags, version gates, dependency bumps).
  * Scope: what's deliberately left out or deferred.
  * Validation: what I actually ran (platform, toolchain version, packaged vs in-tree build, benchmarks). Never claim testing I haven't confirmed.
  * Impact: user-visible behavior, release note, backports, compatibility.
  * Review comments: blocking or nit, how firm, whether to suggest code.
  * Replies: change, push back, or defer, and any offline agreement. In public repos that context goes in the ticket.
* If nothing is unclear, say so in one line and write the draft.
* Show the draft with its word count and remaining assumptions listed.
