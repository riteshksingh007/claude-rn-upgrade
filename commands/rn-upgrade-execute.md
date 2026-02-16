# /rn-upgrade-execute

Execute React Native upgrade following an existing plan.

## Usage

```
/rn-upgrade-execute REPO_PATH [--plan PLAN_PATH] [--phase NUMBER] [--jira JIRA_ID]
```

## Arguments

- `REPO_PATH` (required): Path to the React Native project root
- `--plan` (optional): Path to upgrade plan (defaults to `./RN_UPGRADE_PLAN.md`)
- `--phase` (optional): Start from specific phase (1-6, defaults to 1)
- `--jira` (optional): JIRA ticket ID for commit references (optional — uses generic message if omitted)

## Instructions

When the user invokes `/rn-upgrade-execute`, execute the following transformation workflow.

### Step 1: Parse Arguments and Validate

```bash
# Verify project and plan exist
ls "$REPO_PATH/package.json" || { echo "ERROR: No package.json found at $REPO_PATH"; exit 1; }
PLAN="${PLAN_PATH:-$REPO_PATH/RN_UPGRADE_PLAN.md}"
ls "$PLAN" || { echo "ERROR: No upgrade plan found at $PLAN. Run /rn-upgrade-plan first."; exit 1; }

# CRITICAL: Verify NOT on main/master
CURRENT_BRANCH=$(git -C "$REPO_PATH" branch --show-current)
if [ "$CURRENT_BRANCH" = "main" ] || [ "$CURRENT_BRANCH" = "master" ]; then
  echo "ERROR: Cannot execute upgrade on $CURRENT_BRANCH branch."
  echo "Create a feature branch first: git checkout -b feat/rn-upgrade/rn074-to-080"
  exit 1
fi

# Check for clean working tree
if [ -n "$(git -C "$REPO_PATH" status --porcelain)" ]; then
  echo "WARNING: Uncommitted changes detected. Commit or stash before proceeding."
fi
```

### Step 2: Read the Plan

Read `RN_UPGRADE_PLAN.md` and extract the phase details. If `--phase` is specified, skip to that phase (used for resuming interrupted upgrades).

### Step 3: Ask Interaction Mode (if not already set)

Use AskUserQuestion to ask:

**Option 1 — BIG CHANGE mode (Recommended):**
Up to 4 issues per phase, detailed tradeoff analysis, opinionated recommendations.

**Option 2 — SMALL CHANGE mode:**
1 question per phase, faster execution.

### Step 4: Execute Phases Sequentially

For each phase (starting from `--phase` or Phase 2 if plan already committed):

---

#### Phase 2: Core Dependencies Upgrade

**Execute:**
```bash
cd "$REPO_PATH"
npm install react@19.1.0 react-dom@19.1.0 react-native@0.80.1
npm install -D @react-native/babel-preset@0.80.x \
  @react-native/eslint-config@0.80.x \
  @react-native/metro-config@0.80.x \
  @react-native/typescript-config@0.80.x
```

**Validate:**
- `node -e "console.log(require('./package.json').dependencies['react-native'])"` → `0.80.1`
- `node -e "console.log(require('./package.json').dependencies.react)"` → `19.1.0`
- `npx tsc --noEmit 2>&1 | head -20` — document new vs pre-existing type errors

**On success:** Commit with `feat: upgrade core deps (react 19, react-native 0.80)`

---

#### Phase 3: Navigation Upgrade (React Navigation 6 → 7)

**Execute:**
```bash
cd "$REPO_PATH"
npm install @react-navigation/native@7.1.17 @react-navigation/native-stack@7.3.21
```

**Source code migrations:**
1. Find all `@react-navigation` imports: `grep -rn "from '@react-navigation" src/`
2. Add `type` keyword to type-only imports:
   ```typescript
   // Before
   import { NativeStackScreenProps } from '@react-navigation/native-stack';
   // After
   import type { NativeStackScreenProps } from '@react-navigation/native-stack';
   ```
3. Check for deprecated `screenOptions` patterns and update
4. Fix `useNavigation` type parameters if they changed in v7
5. Update `NavigationContainer` ref usage if needed

**Validate:**
- No TypeScript errors in navigation files
- `grep -rn '"@react-navigation/native": "6\.' package.json` → returns nothing

**On success:** Commit with `feat: migrate react-navigation from v6 to v7`

---

#### Phase 4: Third-Party Dependencies

**Execute:**
```bash
cd "$REPO_PATH"

# Major version upgrades (breaking — check plan for which apply)
npm install react-native-screens@4.11.1 \
  react-native-safe-area-context@5.4.0 \
  react-native-gesture-handler@2.27.2 \
  react-native-svg@15.12.0 \
  react-native-linear-gradient@2.8.3

# Minor upgrades (only for packages actually in the project)
# npm install @tanstack/react-query@^5.90.8 immer@^10.2.0 use-immer@^0.11.0
# npm install @react-native-clipboard/clipboard@^1.16.3
# npm install @shopify/flash-list@1.8.3

# New packages (only those in the plan)
# npm install zustand@^5.0.8 react-error-boundary@^6.0.0 ...

# Remove deprecated packages (only those in the plan with migrated usage)
# npm uninstall react-native-modalize react-native-mask-input ...
```

> Always check the plan before running npm install/uninstall. Only operate on packages actually present in the project.

**Source code migrations:**
1. Remove `enableScreens()` calls (enabled by default in screens v4):
   ```bash
   grep -rn "enableScreens" src/
   ```
2. Check `SafeAreaProvider` API for v5 compatibility
3. For each removed package in the plan: find all usages and migrate to the specified replacement

**Validate:**
- `grep -rn "enableScreens" src/` → returns nothing
- No imports of removed packages in source
- All updated packages at target versions

**On success:** Commit with `feat: upgrade third-party dependencies`

---

#### Phase 5: Native Code & Configuration

**Execute iOS:**
```bash
cd "$REPO_PATH/ios"
# Update Podfile minimum platform if needed:
# platform :ios, '14.0'  # Check RN 0.80 requirements
pod install --repo-update
cd ..
```

**Execute Android:**
Edit `android/app/build.gradle`:
```groovy
android {
    compileSdkVersion 34
    defaultConfig {
        minSdkVersion 24       // RN 0.75+ requires 24+
        targetSdkVersion 34
    }
}
```

**Execute Config Files:**

1. `babel.config.js`:
   ```javascript
   // Before: presets: ['module:metro-react-native-babel-preset']
   // After:
   module.exports = {
     presets: ['module:@react-native/babel-preset'],
   };
   ```

2. `metro.config.js`:
   ```javascript
   const { getDefaultConfig, mergeConfig } = require('@react-native/metro-config');
   const config = { /* your customizations */ };
   module.exports = mergeConfig(getDefaultConfig(__dirname), config);
   ```

3. `tsconfig.json`: ensure `"jsx": "react-jsx"`

4. `.eslintrc.*`: update extends to `@react-native/eslint-config` 0.80.x

**Validate:**
- iOS pod install succeeds (if applicable)
- `grep -n "metro-react-native-babel-preset" babel.config.js` → returns nothing
- Android Gradle sync succeeds (if applicable)

**On success:** Commit with `chore: update native code and build configuration`

---

#### Phase 6: Code Modernization

**Execute:**
1. **React 19 forwardRef migration:**
   ```bash
   grep -rn "forwardRef" src/
   ```
   Migrate to ref-as-prop pattern (or leave as-is — forwardRef still works, just deprecated):
   ```typescript
   // Before (React 18)
   const Comp = React.forwardRef<TextInput, Props>((props, ref) => <TextInput ref={ref} {...props} />);
   // After (React 19)
   const Comp = ({ ref, ...props }: Props & { ref?: React.Ref<TextInput> }) => <TextInput ref={ref} {...props} />;
   ```

2. **Remove unnecessary React imports** (files using only JSX):
   ```bash
   grep -rn "^import React from 'react'" src/
   ```

3. **Update test mocks:**
   - Navigation v7 mocks
   - Remove `enableScreens` mocks from screens
   - Update mocks for any new packages

4. **Fix remaining TypeScript errors:**
   ```bash
   npx tsc --noEmit 2>&1
   ```

5. **Lint and format:**
   ```bash
   npx eslint . --fix
   npx prettier --write "src/**/*.{ts,tsx}" 2>/dev/null || true
   ```

6. **Run tests:**
   ```bash
   npm test -- --watchAll=false
   ```

**Validate:**
- `npx tsc --noEmit` → 0 errors
- `npx eslint .` → 0 errors
- `npm test -- --watchAll=false` → all pass

**On success:** Commit with `refactor: modernize code and fix deprecated APIs`

---

### Step 5: Between Each Phase

After each phase commit:
1. Report what was done (files changed, packages updated)
2. Present top issues per the chosen interaction mode
3. For each issue: numbered issue, lettered options (A/B/C), opinionated recommendation
4. Ask if the user wants to: proceed to next phase, review changes, or pause

### Step 6: Phase Failure Handling

If validation fails after a phase:
1. Log the specific error with file and line reference
2. Present options via AskUserQuestion:
   - **Option A:** Fix the issue (describe the specific fix)
   - **Option B:** Skip and document in `RN_UPGRADE_ISSUES.md`
   - **Option C:** Rollback this phase (`git reset --hard HEAD~1`)
3. Ask the user to choose
4. Execute the chosen option, re-validate if fix applied
5. If skip: add to issues doc and continue to next phase
6. If rollback: stop (resume with `--phase N`)

### Step 7: Completion

After all phases:
- Report summary of all phases and commits
- Suggest running `/rn-upgrade-verify` for full validation
- List any issues in `RN_UPGRADE_ISSUES.md`

## Commit Format

```bash
git -C "$REPO_PATH" add -A
git -C "$REPO_PATH" commit -m "<type>: <description>" -m "" -m "Ref: ${JIRA_ID:-RN-UPGRADE}"
```

Phase commit messages:
- Phase 1: `docs: add RN upgrade plan for 0.74 to 0.80`
- Phase 2: `feat: upgrade core deps (react 19, react-native 0.80)`
- Phase 3: `feat: migrate react-navigation from v6 to v7`
- Phase 4: `feat: upgrade third-party dependencies`
- Phase 5: `chore: update native code and build configuration`
- Phase 6: `refactor: modernize code and fix deprecated APIs`
