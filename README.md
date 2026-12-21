# architect-crew

A Claude Code plugin that makes big reading jobs cheaper. Your main session on Opus keeps the
thinking: planning, decisions and review. Reading, running and simple edits go to cheaper
helper models that send back only what matters.

<p align="center">
  <img src="docs/img/demo.gif" alt="Replay of a real session, sped up. Asked which HTTP headers Express reads or sets, Opus sends a scout on Haiku to read the code. Scout finishes after 14 searches and reads, Opus checks a sample of the line numbers, and lists each header with its file and line. It took 1 minute 18 seconds and cost 23 cents at list prices" width="820">
</p>

## Install

On Windows, install [Git for Windows](https://git-scm.com/download/win) first: the start-up rules
need it. Then, in Claude Code:

```text
/plugin marketplace add Strong-Force-Analytics/claude-plugins
/plugin install architect-crew@sfa-plugins
/reload-plugins
```

The install command opens a menu: choose **Install for you (user scope)**. If you leave the menu
without choosing, nothing is installed, and no error shows.

Nothing else to set up. Use Opus as your main model (`/model opus`), then work as usual.

To check that it works, ask: `Have runner run git --version`. Runner should come back with your
Git version.

## How it works

<p align="center">
  <img src="docs/img/how-it-works.png" alt="The main session on Opus hands decided tasks to four helpers, scout, runner, builder and reviewer, and each sends back a short result" width="820">
</p>

| Helper | Model | Give it | You get back |
|---|---|---|---|
| scout | Haiku | a big file or a wide search | the answer and where it is, never the file |
| runner | Haiku | a command to run | the exact output and numbers |
| builder | Sonnet | an edit that's already decided | a diff for you to check |
| reviewer | Haiku | a diff, branch or file | the problems it found, no fixes |

Reading big files, running noisy commands and going through diffs line by line is what uses up
a session's budget. The helpers read a lot and hand back a little.

## Measured results

### The whole session, with and without the plugin

We ran the same jobs in Claude Code with and without architect-crew 0.4.0, and counted everything:
the main session and the helpers. The first three only read; the last one changes code.

| Job | Without | With | Difference | Right answers |
|---|---|---|---|---|
| Large: find the mistakes in two long docs by checking them against the code | $1.72 | $1.06 | 39% less | 19 of 20 without, 20 of 20 with |
| Medium: list every setting and API call in 42 code files | $0.81 | $0.60 | 26% less | all 31 settings in every run |
| Tiny: one small question | $0.12 | $0.17 | 5 cents more | right in every run |
| Small code change: a feature, a bug fix and a rename in 4 files, with tests | $0.92 | $0.76 | no saving to claim, see below | 15 of 15 hidden checks in every run |

Average of two runs each, December 2026, one JavaScript repo, Opus 5.5 with Haiku 5.5 helpers, at
public list prices. We planted 10 mistakes in the docs for the large job, so 20 over two runs. The
helpers ask for "haiku" and "sonnet", so the exact version depends on your Claude Code and your
account: one teammate's runner used Haiku 4.5.

In the small code change, Opus did the work itself and no helper ran in either run. So the lower cost
there isn't the helpers' doing, and we don't count it as a saving. Scout is the only helper these
tests used. It's a small test: we haven't measured bigger code changes or long sessions yet.

### The helpers' work on its own

<p align="center">
  <img src="docs/img/results.png" alt="Measured results: 68% less session budget (649 vs 2,050 Opus-equivalent units), 18 times less text sent back to the main session, 84% of sessions used the crew; Haiku ran 79.5% of 1,515 helper tasks, Sonnet 19%, Opus 1.5%" width="820">
</p>

From 1,515 helper tasks across 167 sessions in two projects, August 2026. The 68% compares the
helpers' work with what the same work would have used on Opus. It isn't a before-and-after test of
whole sessions; the table above is. Budget is counted in Opus-equivalent units from public list
prices, not dollars.

## Use it

The plugin adds a short set of rules at the start of every session that tell the main session
when to hand work off. You can also ask directly:

```text
Use scout to find where the retry logic is defined and who calls it.
Have runner run the test suite and report the failing tests.
Have builder rename getUser to fetchUser everywhere, then show me the diff.
Have reviewer check this branch for defects.
```

To work without the helpers, say so in your message, for example "work without helpers". To turn
them off for good, uninstall the plugin (see [Update or remove](#update-or-remove)).

A few tips:

- **Hand over decisions, not problems.** "Rename X to Y in these files" works; "fix the login
  bug" stays with the main session.
- **Ask scout a specific question**, and say what you want back.
- **Check the diff, not the summary.** A helper can miss its own mistakes.

## Compared with other ways

Sending work to a cheaper model is often called model routing, and architect-crew isn't the only
way to do it in Claude Code.

| Option | What it does well | Pick architect-crew instead when |
|---|---|---|
| Claude Code on its own | Nothing to install. You can write your own subagent and set it to Haiku, and `opusplan` plans on Opus and codes on Sonnet | You want the helpers and the rules for using them ready-made. The main built-in subagents follow your session's model |
| [frugal](https://github.com/ThomasLangbroek/frugal) | Goes further: steps up to a stronger model when a check fails, blocks costly subagents by default, warns at a budget you set, and reports your costs | You want something small to read and trust: four helpers, one page of rules, and nothing that blocks your session |
| [claude-model-router](https://github.com/Manuele-T/claude-model-router) | Picks one of three ways to run each task, and publishes its test runs. Its checker shows which model did the work in your own sessions | You want helpers for edits, commands and review too, not one choice per task |
| [Navigator](https://github.com/qf-studio/navigator) | Saves space a different way: it sets up a docs folder in each project and loads those docs only when they're needed | Your sessions fill up with big files and long command output, rather than docs |

Small jobs may not need any of these: handing work over has a cost of its own.

<sub>From each project's README and code, read on 2026-12-13. We ran frugal and Navigator once each,
and only read claude-model-router. Something out of date?
[Open an issue](https://github.com/Strong-Force-Analytics/architect-crew/issues).</sub>

## Update or remove

To update, run these in a terminal, then start a new Claude Code session. Updating the list alone
doesn't update a plugin you already have:

```text
claude plugin marketplace update sfa-plugins
claude plugin update architect-crew@sfa-plugins
```

To remove it, in Claude Code:

```text
/plugin uninstall architect-crew@sfa-plugins
```

If the helpers don't show up, run `/reload-plugins` or start a new session.

## Credits

The method, the scout, runner and builder helpers, the rules and the measurements are by
[Brett Ragozzine](https://github.com/brag42). The reviewer was added by
[Strong Force Analytics](https://github.com/Strong-Force-Analytics). Changes are listed in
[CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE)
