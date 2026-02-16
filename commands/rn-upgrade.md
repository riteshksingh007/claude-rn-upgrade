# /rn-upgrade

Complete end-to-end React Native version upgrade workflow.

## Usage

```
/rn-upgrade REPO_PATH [--from VERSION] [--to VERSION] [--jira JIRA_ID]
```

## Arguments

- `REPO_PATH` (required): Path to the React Native project root
- `--from` (optional): Source RN version (auto-detected from package.json if omitted)
- `--to` (optional): Target RN version (defaults to 0.80.1)
- `--jira` (optional): JIRA ticket ID for commit references and branch naming

## Instructions

When the user invokes `/rn-upgrade`, execute the following workflow:

### Step 1: Parse Arguments

Extract `REPO_PATH`, `--from`, `--to`, and `--jira` from the user's command. If `REPO_PATH` is not provided, use the current working directory. If `--from` is not provided, detect it from `package.json`. If `--to` is not provided, default to `0.80.1`.

### Step 2: Validate Preconditions

```bash
# Verify the project exists and has a package.json
ls "$REPO_PATH/package.json" || { echo "ERROR: No package.json found at $REPO_PATH"; exit 1; }

# Check git status — must not be on main/master
CURRENT_BRANCH=$(git -C "$REPO_PATH" branch --show-current 2>/dev/null)
if [ "$CURRENT_BRANCH" = "main" ] || [ "$CURRENT_BRANCH" = "master" ]; then
  echo "WARNING: Currently on $CURRENT_BRANCH branch."
  echo "Will create feature branch before making changes."
fi

# Check for uncommitted changes
git -C "$REPO_PATH" status --porcelain
```

### Step 3: Ask Interaction Mode

Before starting ANY work, ask the user to choose their interaction mode using AskUserQuestion:

**Option 1 — BIG CHANGE mode (Recommended for major upgrades):**
Work through interactively, one phase at a time. For each phase, present up to 4 top issues with file and line references. For each issue, present 2-3 options with tradeoffs. Give an opinionated recommendation and ask before proceeding.

**Option 2 — SMALL CHANGE mode:**
Work through interactively with ONE question per phase. Faster but less thorough review.

### Step 4: Create Feature Branch

If not already on a feature branch:

```bash
JIRA_ID="${JIRA_ID:-NO-JIRA}"
git -C "$REPO_PATH" checkout -b "feat/rn-upgrade/${JIRA_ID}-rn074-to-080"
```

> If the user has no JIRA ID, use a descriptive slug: `feat/rn-upgrade/rn074-to-080`

### Step 5: Execute Plan Phase

Delegate to the **rn-upgrade-planning-agent** using the Task tool:

- Analyze the project at `REPO_PATH`
- Generate `RN_UPGRADE_PLAN.md` in the project root
- Present the plan to the user for review
- Wait for approval before proceeding

If the user requests changes to the plan, iterate until approved.

### Step 6: Execute Transform Phase

Delegate to the **rn-upgrade-transformation-agent** using the Task tool:

Execute 7 phases sequentially. For each phase:
1. Read phase requirements from the plan
2. Execute the changes
3. Validate the phase succeeded
4. Commit with conventional commit message (include JIRA_ID in ref)
5. Report results and present issues per the chosen interaction mode
6. Ask before proceeding to the next phase

**Phase commit types (6 phases):**
- Phase 1: `docs: add RN upgrade plan for 0.74 to 0.80`
- Phase 2: `feat: upgrade core deps (react 19, react-native 0.80)`
- Phase 3: `feat: migrate react-navigation from v6 to v7`
- Phase 4: `feat: upgrade third-party dependencies`
- Phase 5: `chore: update native code and build configuration`
- Phase 6: `refactor: modernize code and fix deprecated APIs`

### Step 7: Execute Verify Phase

Delegate to the **rn-upgrade-validation-agent** using the Task tool:

- Run the full validation suite
- Generate validation report
- Save to `RN_UPGRADE_VALIDATION.md`
- Report final status to user

### Step 8: Final Report

Present a summary:
- Total phases completed
- Total commits made
- Red flags remaining (should be 0)
- Green checks confirmed
- Any issues documented in `RN_UPGRADE_ISSUES.md`
- Next steps (PR creation, manual testing, etc.)

## Engineering Preferences

Follow these preferences at every phase (Garry Tan's Plan Mode):

- **DRY is important** — flag repetition aggressively
- **Well-tested code is non-negotiable** — rather have too many tests than too few
- **"Engineered enough"** — not under-engineered (fragile) and not over-engineered (premature abstraction)
- **Handle edge cases** — err on the side of handling more, not fewer
- **Thoughtfulness > speed** — bias toward explicit over clever

For every issue found:
1. Describe the problem concisely with file and line references
2. Present 2-3 options including "do nothing" where reasonable
3. For each option: specify implementation effort, risk, impact, maintenance burden
4. Give opinionated recommendation mapped to preferences above
5. Number issues and letter options (e.g., Issue 1 Option A, Issue 1 Option B)
6. Ask before proceeding — never assume priorities on timeline or scope

## Error Handling

If any phase fails:
1. Log the specific error with file and line reference
2. Present fix options with tradeoffs
3. Ask user to choose: fix, skip (document in issues), or rollback
4. If rollback: `git reset --hard` to the last successful phase commit
5. Document all skipped issues in `RN_UPGRADE_ISSUES.md`

## Rollback Strategy

```bash
# Rollback to last successful phase
git -C "$REPO_PATH" log --oneline -10
git -C "$REPO_PATH" reset --hard <commit-hash>

# Full rollback — start over
git -C "$REPO_PATH" checkout main
git -C "$REPO_PATH" branch -D "feat/rn-upgrade/${JIRA_ID}-rn074-to-080"
```
