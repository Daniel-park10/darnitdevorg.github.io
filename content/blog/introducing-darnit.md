---
title: "Introducing Darnit: Green Checks You Can Trust"
description: "Darnit checks a repository against a standard like the OpenSSF Baseline. A hands-on look at what it reports, why it would rather say \"we don't know\" than PASS, and how it tests its own checks."
date: 2026-12-08
author: "Damodar"
author_github: "Daniel-park10"
reading_time: 9
type: "blog"
layout: "single"
---

In version 0.1.1, Darnit said that 54 controls of the OpenSSF Baseline passed on
wtf-frontend, a real web project. One merge later, on the same checkout, it said 15.

The project had not changed. Darnit had. The README was still the unchanged Vue template,
and two files in `docs/` were empty templates too. The old checks saw that the files were
there and said PASS. The new ones did not
([#655](https://github.com/darnitdevorg/darnit/issues/655)).

That drop was good news, and this post explains why. It is also the first post on this
blog, so I'll start from the beginning.

## Start with a sock

To darn a sock is to fix a hole in it. Before you can darn it, you have to find the hole,
and you have to be sure it is a hole and not just a shadow.

Darnit does this for a software project. It checks a repository against a standard,
tells you where the holes are, helps you fix them, and can sign a record of what it
checked. The first standard it supports is the
[Open Source Project Security (OSPS) Baseline](https://baseline.openssf.org/), version
OSPS v2026.02.19 at the time of writing. Each standard is a plugin, and the repository
also ships Amber for scientific reproducibility, gittuf policy checks and the Community
Specification License.

## Try it on a repository

You need [uv](https://docs.astral.sh/uv/). Then:

```bash
uv tool install git+https://github.com/darnitdevorg/darnit
darnit audit /path/to/your/repo
```

The command line is meant for a quick look. The main way to use Darnit comes at the end.

To see what the output means, I made a tiny repository with three files: a README, a
`SECURITY.md` that only says "TODO: describe how to report a vulnerability", and one
GitHub workflow:

```yaml
on: pull_request_target
jobs:
  t:
    runs-on: ubuntu-latest
    steps:
      - run: echo "${{ github.head_ref }}"
```

I picked five controls with `--include` and got this (paths shortened):

```text
Total: 5 | Pass: 0 | Fail: 2 | Warn: 0 | N/A: 0 | Error: 1 | Pending: 2

--- Failures ---
  ✗ OSPS-BR-01.01: FAIL - expr does not hold: !output.json.exists(f, f.ident == "template-injection")
  ✗ OSPS-LE-03.01: FAIL - None of the required files found: ['LICENSE', 'LICENSE.md', ...]

--- Pending (2) ---
  ~ OSPS-DO-01.01: PENDING (awaiting a model judgment) - LLM consultation required
  ~ OSPS-VM-02.01: PENDING (awaiting a model judgment) - LLM consultation required

--- Errors (1) ---
  ! OSPS-AC-03.01: ERROR [unavailable] - handler github_branch_protection needs owner/repo,
    but no repository owner or name is known (no git remote, and none was given)
```

What each line means:

- **OSPS-BR-01.01 failed.** Darnit ran the [zizmor](https://github.com/zizmorcore/zizmor)
  workflow scanner, and it found a template injection: the branch name of a pull request
  goes straight into a shell command. Anyone who can open a pull request picks the branch
  name, so they can pick one that runs their own code. This is the same mistake that let
  an outsider into the release process of the Ultralytics Python package in December 2024.
- **OSPS-LE-03.01 failed.** There is no license file. That one is easy.
- **OSPS-VM-02.01 is pending.** `SECURITY.md` exists, but finding the file proves nothing
  about what is in it. Mine says TODO. So Darnit does not say PASS. The file goes to a
  model to read, and even a "yes" from the model would wait for a person.
- **OSPS-AC-03.01 is an error.** Branch protection lives on GitHub, not in the files. My
  test repository has no remote and I gave no token, so Darnit could not look. It says
  ERROR, not FAIL, because "I could not measure this" and "this is broken" are different
  answers.

## Five answers, not two

| Result | What it means | Counts as passing? |
|---|---|---|
| PASS | A step that is allowed to decide PASS measured it | Yes |
| FAIL | The hole is really there | No |
| WARN | No step could decide. "We don't know" | No |
| PENDING | Waiting for a model, or for a person to confirm | No |
| ERROR | The measurement itself broke: no token, API down, tool missing | No |

Only PASS counts. A level of the Baseline is complete only when every control in it is a
real PASS, or is not applicable to the project and that claim holds up. Darnit would rather report a false FAIL than a false PASS, because a false
FAIL costs you an hour, and a false PASS tells you to stop looking.

## Not every check is allowed to say yes

Each control lists a few steps, and each kind of step has a limit on what it may
conclude:

{{< sieve >}}

A file being there proves very little, so a file check can say FAIL but not PASS, unless
the rule really is just "have this file". The same goes for a pattern: finding the words
"licensed under" is a hint, not proof. A tool or the GitHub API reads the real thing,
so those can decide either way. The model is the most capable reader and has the least
power: its "yes" waits for a person, and the result is recorded as theirs, not as
measured.

When no step can decide, the evidence the steps found is still shown, so you can see
why.

## The AI suggests, a person decides

The same rule covers facts about your project. Who are the maintainers? Where should a
security report go? Darnit can propose an answer from the repository, but it labels it as
unconfirmed and never uses it until you confirm it. A guess with high confidence is still
a guess.

In practice that means the `/darnit-data` skill asks you a few questions, and your answers
are stored with who confirmed them and when. Until then, the controls that need those
answers stay non-compliant.

## How Darnit tests its own checks

This is the part I like most. How do you know a check is right?

Darnit keeps a corpus: a folder of small fake repositories, each with a `labels.toml`
that says what the right answer is for some controls, and why, written against the
standard's own text:

```toml
[fixture]
description = "AsciiDoc README.adoc holding all the documentation (#702)"

[labels."OSPS-DO-04.01"]
expected = "PASS"
why = "README.adoc states which releases are supported, for how long, and what support covers."
```

Some fixtures are good projects written in an unusual layout, like AsciiDoc or a
`.github/` folder. Others are traps: documents that are unfilled templates, a workflow
with every permission, recorded GitHub answers for a token that is not allowed to read
the setting, or a rate limit. The corpus runs offline. GitHub answers are recorded, no
token is used, and no model is called.

The runner audits every fixture and compares what each step said with the labels. A step
that gave a PASS where the label says it should not is a false PASS, and the test fails.
Known wrong answers are written down in `known_false_pass.toml`, and that list is only
allowed to get shorter.

The corpus also decides when a step may go past its limit. A pattern step that has never
given a wrong PASS on the corpus can be "promoted" to decide PASS, and the promotion
records which version of the corpus it was measured on. It is a count of real examples,
not a confidence score.

To run it yourself from a clone of the repository (on Linux or macOS):

```bash
uv sync
uv run pytest tests/darnit_baseline/corpus -v
uv run python scripts/corpus_report.py
```

The maintainers also test bigger changes on real projects, such as flask, requests and
wtf-frontend, at pinned commits. They use a copy with no git remote and a throwaway home
folder, so nothing can reach GitHub by accident, and compare the results before and after
the change.

## Fixing holes, carefully

Darnit can also fix many of the holes it finds, and it is careful about it:

- It shows you a preview first, and writes nothing until you approve.
- It never writes over a file you have changed and not committed.
- It never weakens a GitHub setting. If your branch protection is already stricter than
  the standard asks, it leaves it alone.
- It commits only the files it wrote.
- It says "fixed" only when the check runs again and passes.

For the workflow above, the fix comes from zizmor and moves the branch name out of the
command, into the environment variable GitHub already sets:

```yaml
      - run: echo "${GITHUB_HEAD_REF}"
```

The shell now treats the branch name as data, not as code.

## Use it from your coding agent

The main way to use Darnit is from a coding agent such as Claude Code, through its MCP
server and skills:

```bash
darnit install                    # Claude Code
darnit install --client cursor    # or codex, opencode, claude-desktop
```

It registers Darnit for your user, not inside the repository, so a repository you audit
cannot change how Darnit starts. Restart the client, and the skills show up as slash
commands:

| Skill | What it does |
|---|---|
| `/darnit-audit` | Runs an audit and gives you a report |
| `/darnit-data` | Asks for the project facts the audit needs |
| `/darnit-remediate` | Previews and applies fixes |
| `/darnit-comply` | All of the above, ending in a pull request |

You can narrow it down in plain words, like `/darnit-audit just level 1` or
`/darnit-audit access control only`.

## The big idea

A red X tells you where to work. A wrong green check tells you to stop looking, often
in the exact place an attacker would look first. That is why Darnit would rather say
"I don't know" than PASS, and why the drop from 54 to 15 on wtf-frontend was the right
answer.

## Get involved

Darnit is young, and there is a lot to do: more fixtures for the corpus, more plugins,
and better checks for the Baseline. Try it on your own repository and tell us where it
was wrong. Those are the most useful reports.

- Read the code and the issues on [GitHub](https://github.com/darnitdevorg/darnit).
- Join **#darnit** on the [OpenSSF Slack](https://openssf.slack.com/archives/C0BD6BQEEJJ).
- Come to the community meeting, every Tuesday at 9:00 ET.
- Want to check your own standard? Start from the `darnit-hello` plugin in the repository.
