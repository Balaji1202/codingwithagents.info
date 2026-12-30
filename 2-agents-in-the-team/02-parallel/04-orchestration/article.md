deep: true

---

# Orchestrating many agents

This deep dive builds on [Git worktrees](info:worktrees), [Running several sessions](info:parallel-sessions) and [Subagents](info:subagents). It shows how to run many agents on one large job with a script, and what that costs. Most day-to-day work never needs it; you can skip it and come back when you face a job with dozens of similar pieces.

Picture the bookmarks repo a year from now: forty source classes, most without good tests, and a decision to add characterization tests to all of them before a big refactor ([Legacy code](info:legacy-code)). Each class is a separate, similar job: probe it, pin its behavior, add one test file. Doing them one session at a time takes weeks of evenings. Starting forty sessions by hand and reviewing them as they finish is chaos.

**Orchestration** is the structured version: a program (often a short shell script) that splits the job into units, starts one agent per unit with the same brief template, checks every result automatically, and hands you only what passed. The pattern has three steps: **fan out, verify, merge**.

## When a job fits

Orchestration pays off only when the job has a specific shape:

- **Many units.** Ten or more. For three, run three sessions yourself.
- **Independent units.** Each unit can be done without seeing the others' results, and they touch different files. One test file per class: yes. "Refactor the service layer": no.
- **The same brief fits every unit**, with a placeholder for the unit's name.
- **Results can be checked by a program.** Builds, tests pass, only allowed files changed, a linter is happy. If the only way to judge a result is to read it carefully, the bottleneck is your reading, and fanning out just builds a queue in front of you.

Typical good fits: per-module test backfills, mechanical API migrations across many call sites, adding a missing log field in every handler, translating many small files, auditing every endpoint against a checklist (read-only). Typical bad fits: anything where the units depend on a design that isn't settled yet.

## Fan out

Here's a small orchestrator for the characterization-test job. It takes class names, creates a worktree and a test database name per class, fills in a brief template, and runs all agents in parallel:

```bash
#!/usr/bin/env bash
# Fan out one brief per source class, each in its own worktree, then verify.
# Usage: ./fan-out.sh Urls Json BookmarkStore
set -uo pipefail

REPO=$(git rev-parse --show-toplevel)
cd "$REPO"
LOGS=$(cd .. && pwd)/fan-out-logs      # briefs and logs live outside every worktree
mkdir -p "$LOGS"

run_agent() {   # runs in the worktree; $1 = brief file, $2 = log file
    echo "replace run_agent with your agent tool's headless command" >&2
    return 1
}

verify() {      # $1 = worktree dir, $2 = class name
    local dir=$1 class=$2 test="test/bookmarks/${class}CharacterizationTest.java"
    # 1. Only the one new test file may change.
    local changed
    changed=$(git -C "$dir" status --porcelain | awk '{print $2}' | paste -sd' ' -)
    [ "$changed" = "$test" ] || { echo "touched other files: $changed"; return 1; }
    # 2. It must build and pass against the unchanged code.
    (cd "$dir" && ./build.sh && java -cp "out:lib/*" "bookmarks.${class}CharacterizationTest") \
        || { echo "build or test failed"; return 1; }
}

for class in "$@"; do
    dir="../bookmarks-char-$class"
    git worktree add -q "$dir" -b "char-$class" || continue
    sed "s/{CLASS}/$class/g" docs/briefs/characterize.md > "$LOGS/$class.brief.md"
    (
        cd "$dir"
        export BOOKMARKS_TEST_DB_URL="jdbc:postgresql://localhost:5432/bookmarks_test_$(echo "$class" | tr 'A-Z' 'a-z')"
        run_agent "$LOGS/$class.brief.md" "$LOGS/$class.log"
    ) &
done
wait

for class in "$@"; do
    dir="../bookmarks-char-$class"
    if out=$(verify "$dir" "$class" 2>&1); then
        echo "PASS $class"
    else
        echo "FAIL $class: $(echo "$out" | tail -1)"
    fi
done
```

And the brief template, kept in the repo at `docs/briefs/characterize.md` so it's reviewed like code:

```markdown
Write characterization tests for src/bookmarks/{CLASS}.java.

- Create exactly one file: test/bookmarks/{CLASS}CharacterizationTest.java,
  a main-method test using Check, ending with Check.done("{CLASS}CharacterizationTest").
- Record what the code does now, including surprising behavior. Mark
  surprising checks with: // current behavior, not necessarily desired
- Don't change any other file. Don't fix anything.
- Done when: the new test passes against the unchanged code.
```

Notice what the script settles before any agent starts: each agent has its own folder, branch, test database, brief file and log. Nothing is shared except the repository history, which git protects. Those are the lessons from [Running several sessions](info:parallel-sessions), written down so a script can apply them forty times without forgetting one.

`run_agent` is deliberately left as a stub: it's the only tool-specific line. Most agent tools have a **headless mode** that takes a prompt, runs the loop without asking questions, and exits. What to put there is in the "Today's tools" callout below.

```warn header="Limit what each agent may do"
A headless agent can't ask you before running a command. Give it only the tools the job needs: here, read and write files and run the build. No network, no `git push`, no access to anything outside its worktree. [Permissions, approvals and sandboxes](info:permissions-sandboxes) covers the options; for many agents at once, running each in a container is worth the setup.
```

## Verify: the program checks first

The `verify` function is the most important part of the script. It runs two checks that need no human:

1. **Scope:** the only changed file is the one new test. An agent that "helpfully" fixed a bug in `Json.java` fails here, however good the fix.
2. **Behavior:** the project builds, and the new test passes against unchanged code, which is the definition of a characterization test.

A run with three classes, where one agent edited a source file and another wrote a test that fails, looks like this:

```
PASS Urls
FAIL Json: touched other files: src/bookmarks/Json.java test/bookmarks/JsonCharacterizationTest.java
FAIL Bookmark: build or test failed
```

Each failure has a cheap next step: look at the log, fix the brief if the failure is systematic, and rerun that one unit. Failures you can't explain by reading one log are a sign the unit wasn't as independent as it looked.

Automated checks can't tell you whether the tests are *good*. A test file with one trivial assertion passes both checks. So add cheap quality checks where you can (a minimum number of checks per file, a mutation run like the one in [Getting tests written](info:writing-tests)), and then **review a sample yourself**. Read three or four results closely, chosen at random, not the first ones that finished. If they're good, skim the rest. If one is bad, assume the problem is in the brief and read more.

```smart header="A reviewer agent as a second check"
Between the program's checks and your review, you can add a reviewer agent per unit with a fixed checklist: "Does each check record observed behavior? Are surprising behaviors marked? Is anything asserted that the code doesn't do?" It catches some problems before you see them. It doesn't replace your sample review: two agents with the same blind spot agree with each other ([Subagents](info:subagents) covers why reports need spot-checks).
```

## Merge

Passing units are merged one at a time. Because each unit added one new file, these merges don't conflict. For jobs where units edit existing files (a migration across many classes), merge in small batches and run the full test suite after each batch, since two clean merges can still break each other.

Then clean up: remove the worktrees, delete merged branches, drop the per-unit test databases. A script that creates forty worktrees should have a matching script that removes them.

## What it costs

Orchestration multiplies everything, not only output.

- **Tokens and money.** Forty agents use roughly forty times the tokens of one, plus retries. Set a budget per agent (most headless modes can cap turns or spend) and a total budget for the run. Run three units first to measure the cost per unit before launching forty.
- **Correlated mistakes.** Every agent gets the same brief. A gap in it (it forgot to say "don't fix anything") produces the same wrong result forty times. Piloting on a few units first is the cheapest protection.
- **Review load.** Even with automatic checks and sampling, forty results need your attention. If you wouldn't have time to review forty pull requests from a colleague this week, you don't have time to review forty from agents.
- **Machine resources.** Forty builds and forty test runs at once can exhaust memory, database connections or API rate limits. Limit how many agents run at once (`xargs -P 4` or a small semaphore in the script) rather than starting all of them.
- **Complexity.** The orchestrator is code. It has bugs, needs maintenance, and needs a cleanup path. Keep it as short as the one above for as long as you can.

```warn header="Don't let the orchestrator merge"
It's tempting to finish the script with "if PASS, merge to main". Don't, at least not to a shared branch. Automatic checks prove a result is in scope and builds; they don't prove it's right. Merge into an integration branch if you like, and open one pull request for a human to review, with the sample results linked. The same rule applies to agents in CI ([Agents in CI](info:agents-in-ci)).
```

## A practical order of work

1. **Write the brief template** and run it by hand on one unit. Fix the brief until that result is good.
2. **Write `verify`** and check that it fails on bad results (break a result on purpose).
3. **Pilot on three units** with the script. Measure time and cost per unit. Read all three results.
4. **Run the rest** with a concurrency limit and a budget.
5. **Review** failures by log, passes by sample, then merge in batches.
6. **Clean up** worktrees, branches and databases.

Steps 1 to 3 usually take longer than step 4, and they're where the quality comes from.

```smart header="Today's tools"
Claude Code's headless mode is `claude -p "<prompt>"`. It can restrict tools (`--allowedTools`), cap the number of turns (`--max-turns`) and the estimated spend (`--max-budget-usd`), and print a JSON result (`--output-format json`). A `run_agent` for the script above could be:

    claude -p "$(cat "$1")" --allowedTools "Read,Write,Edit,Bash(./build.sh)" --max-turns 30 --max-budget-usd 2 --output-format json > "$2"

Pick the budget from your pilot run, not from this example. Codex CLI, Aider and other tools have comparable non-interactive modes; check their documentation for the exact options. Some products also run fan-out jobs as hosted background agents, each in its own container. The same three steps apply: a tested brief, automated verification, and a human merge.
```

## Summary

- Orchestration runs one agent per unit of a large job with a script: fan out, verify, merge.
- It fits only when units are many, independent, use one brief template, and can be checked by a program.
- Give every unit its own worktree, branch, database, brief and log, and restrict what each agent may do.
- Verify automatically (scope, build, tests, cheap quality checks), then review a random sample yourself.
- Costs multiply: tokens, correlated mistakes, review load, machine resources and the orchestrator's own complexity.
- Pilot on a few units before running all, cap concurrency and budget, and never let the orchestrator merge to a shared branch.
