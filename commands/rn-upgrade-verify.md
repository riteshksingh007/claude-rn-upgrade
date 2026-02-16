# /rn-upgrade-verify

Verify that the React Native upgrade is correct and complete.

## Usage

```
/rn-upgrade-verify REPO_PATH
```

## Arguments

- `REPO_PATH` (required): Path to the React Native project root

## Instructions

When the user invokes `/rn-upgrade-verify`, execute the following read-only validation workflow. **Do NOT modify any project files.**

### Step 1: Validate Preconditions

```bash
ls "$REPO_PATH/package.json" || { echo "ERROR: No package.json found at $REPO_PATH"; exit 1; }
```

If `REPO_PATH` is not provided, use the current working directory.

### Step 2: Package Version Checks

```bash
cd "$REPO_PATH"
node -e "
const p = require('./package.json');
const d = { ...p.dependencies, ...p.devDependencies };

console.log('=== CORE VERSIONS ===');
['react', 'react-dom', 'react-native'].forEach(k => console.log(k + ':', d[k] || 'MISSING'));

console.log('\n=== NAVIGATION ===');
['@react-navigation/native', '@react-navigation/native-stack'].forEach(k => console.log(k + ':', d[k] || 'MISSING'));

console.log('\n=== RN COMMUNITY PACKAGES ===');
['react-native-screens', 'react-native-safe-area-context', 'react-native-gesture-handler',
 'react-native-svg', 'react-native-linear-gradient'].forEach(k => {
  if (d[k]) console.log(k + ':', d[k]);
});

console.log('\n=== RN TOOLING ===');
['@react-native/babel-preset', '@react-native/metro-config', '@react-native/typescript-config'].forEach(k => {
  if (d[k]) console.log(k + ':', d[k]);
});
"
```

### Step 3: Red Flag Scan — package.json (Must be 0)

```bash
cd "$REPO_PATH"
RED_FLAGS=0

# Old core versions
grep -q '"react-native": "0\.74' package.json && { echo '❌ RED FLAG: Old RN 0.74 in package.json'; RED_FLAGS=$((RED_FLAGS+1)); }
grep -q '"react": "18\.' package.json && { echo '❌ RED FLAG: React 18.x in package.json'; RED_FLAGS=$((RED_FLAGS+1)); }
grep -q '"@react-navigation/native": "6\.' package.json && { echo '❌ RED FLAG: React Navigation 6.x in package.json'; RED_FLAGS=$((RED_FLAGS+1)); }
grep -q '"@react-navigation/native-stack": "6\.' package.json && { echo '❌ RED FLAG: Navigation Stack 6.x in package.json'; RED_FLAGS=$((RED_FLAGS+1)); }
grep -q '"react-native-screens": "3\.' package.json && { echo '❌ RED FLAG: react-native-screens 3.x in package.json'; RED_FLAGS=$((RED_FLAGS+1)); }
grep -q '"react-native-safe-area-context": "4\.' package.json && { echo '❌ RED FLAG: safe-area-context 4.x in package.json'; RED_FLAGS=$((RED_FLAGS+1)); }
grep -q 'metro-react-native-babel-preset' package.json && { echo '❌ RED FLAG: Old babel preset in package.json'; RED_FLAGS=$((RED_FLAGS+1)); }

echo "Package.json Red Flags: $RED_FLAGS"
```

### Step 4: Red Flag Scan — Source Code (Must be 0)

```bash
cd "$REPO_PATH"
SRC_FLAGS=0

# enableScreens (not needed in screens v4)
COUNT=$(grep -rn "enableScreens" src/ 2>/dev/null | wc -l | tr -d ' ')
[ "$COUNT" -gt 0 ] && { echo "❌ SOURCE: enableScreens() still present ($COUNT occurrences):"; grep -rn "enableScreens" src/ 2>/dev/null; SRC_FLAGS=$((SRC_FLAGS+1)); }

# Old babel preset in config
grep -q "metro-react-native-babel-preset" babel.config.js 2>/dev/null && { echo '❌ SOURCE: Old babel preset in babel.config.js'; SRC_FLAGS=$((SRC_FLAGS+1)); }

# Old metro config
grep -q "require('metro-config')" metro.config.js 2>/dev/null && { echo '❌ SOURCE: Old metro-config import in metro.config.js'; SRC_FLAGS=$((SRC_FLAGS+1)); }

echo "Source Code Red Flags: $SRC_FLAGS"
```

### Step 5: Green Check Verification

```bash
cd "$REPO_PATH"
node -e "
const p = require('./package.json');
const d = { ...p.dependencies, ...p.devDependencies };
let pass = 0; let fail = 0;

function check(name, pkg, pattern) {
  const v = d[pkg];
  if (v && v.match(pattern)) { console.log('✅', name + ':', v); pass++; }
  else { console.log('❌ FAIL:', name, '-', v || 'MISSING'); fail++; }
}

check('react-native 0.80.x', 'react-native', /0\.80/);
check('react 19.x', 'react', /19\./);
check('react-dom 19.x', 'react-dom', /19\./);
check('Navigation native 7.x', '@react-navigation/native', /7\./);
check('Navigation stack 7.x', '@react-navigation/native-stack', /7\./);
check('RN Screens 4.x', 'react-native-screens', /4\./);
check('Safe Area 5.x', 'react-native-safe-area-context', /5\./);
check('@react-native/babel-preset 0.80.x', '@react-native/babel-preset', /0\.80/);
check('@react-native/metro-config 0.80.x', '@react-native/metro-config', /0\.80/);

console.log('\nGreen Checks: ' + pass + '/' + (pass + fail));
"
```

### Step 6: Build Validation

```bash
cd "$REPO_PATH"

echo "=== TypeScript ==="
npx tsc --noEmit 2>&1 | tail -20; TS_EXIT=$?

echo "=== ESLint ==="
npx eslint . 2>&1 | tail -20; LINT_EXIT=$?

echo "=== Tests ==="
npm test -- --watchAll=false 2>&1 | tail -30; TEST_EXIT=$?

echo ""
echo "=== Config Checks ==="
grep -q "metro-react-native-babel-preset" babel.config.js 2>/dev/null \
  && echo "❌ babel.config.js: old preset" || echo "✅ babel.config.js: OK"
grep -q "@react-native/metro-config" metro.config.js 2>/dev/null \
  && echo "✅ metro.config.js: OK" || echo "⚠️  metro.config.js: check format"

echo ""
echo "=== Summary ==="
[ $TS_EXIT -eq 0 ] && echo "TypeScript: ✅ PASS" || echo "TypeScript: ❌ FAIL"
[ $LINT_EXIT -eq 0 ] && echo "ESLint: ✅ PASS" || echo "ESLint: ❌ FAIL"
[ $TEST_EXIT -eq 0 ] && echo "Tests: ✅ PASS" || echo "Tests: ❌ FAIL"
```

### Step 7: Native Build Validation (Optional)

```bash
cd "$REPO_PATH"
if command -v xcodebuild &> /dev/null && [ -d "ios" ]; then
  cd ios && pod install 2>&1 | tail -5 && cd ..
  echo "iOS Pods: ✅ INSTALLED"
else
  echo "iOS: ⏭️ SKIPPED"
fi

if [ -d "android" ] && [ -f "android/gradlew" ]; then
  cd android && ./gradlew assembleDebug 2>&1 | tail -10 && cd ..
else
  echo "Android: ⏭️ SKIPPED"
fi
```

### Step 8: Generate Validation Report

Compile all results and save to `RN_UPGRADE_VALIDATION.md`:

```markdown
# RN Upgrade Validation Report

## Summary
- **Status:** ✅ PASS / ❌ FAIL
- **Date:** {timestamp}
- **Path:** 0.74.x → 0.80.1
- **Branch:** {current branch}

## Red Flags: {count}
{list or "None — all clear"}

## Source Red Flags: {count}
{list or "None — all clear"}

## Green Checks: {pass}/{total}
{list}

## Build Status
- TypeScript: ✅/❌
- ESLint: ✅/❌
- Tests: ✅/❌
- iOS Build: ✅/❌/⏭️ Skipped
- Android Build: ✅/❌/⏭️ Skipped

## Recommendations
{next steps}
```

### Step 9: Present Results

- Show overall PASS/FAIL prominently
- List any red flags requiring immediate attention
- Suggest creating a PR if all checks pass

## Notes

- This command is **read-only** — it does not modify project files except creating `RN_UPGRADE_VALIDATION.md`
- Can be run at any time during or after the upgrade
- Useful for CI/CD integration
