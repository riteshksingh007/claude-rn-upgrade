# rn-upgrade

React Native Version Upgrade Plugin. Automate React Native version upgrades from 0.74 → 0.80 with intelligent dependency resolution, breaking change detection, and phased migration.

## Overview

The RN Upgrade Plugin provides automated tooling to upgrade React Native projects through major version bumps. It handles:

- **Dependencies**: Package.json dependency version upgrades with conflict resolution
- **Native Code**: iOS (Podfile, AppDelegate) and Android (build.gradle, MainApplication) changes
- **Breaking Changes**: Detect and resolve API deprecations and breaking changes
- **Configuration**: Metro, Babel, TypeScript, and ESLint config updates
- **Interactive Review**: Garry Tan's Plan Mode — present issues, options, and tradeoffs before each change

## Supported Upgrade Path: 0.74 → 0.80

### Key Dependency Changes

| Package | From (0.74) | To (0.80) | Breaking |
|---------|-------------|-----------|----------|
| react | 18.2.0 | 19.1.0 | ⚠️ Yes |
| react-dom | 18.2.0 | 19.1.0 | ⚠️ Yes |
| react-native | 0.74.x | 0.80.1 | ⚠️ Yes |
| @react-navigation/native | 6.1.6 | 7.1.17 | ⚠️ Yes |
| @react-navigation/native-stack | 6.9.12 | 7.3.21 | ⚠️ Yes |
| react-native-screens | 3.34.0 | 4.11.1 | ⚠️ Yes |
| react-native-safe-area-context | 4.10.8 | 5.4.0 | ⚠️ Yes |
| react-native-gesture-handler | 2.20.0 | 2.27.2 | Minor |
| react-native-svg | 15.4.0 | 15.12.0 | Minor |
| @shopify/flash-list | 1.7.1 | 1.8.3 | Minor |
| @tanstack/react-query | ^5.85.6 | ^5.90.8 | Minor |
| immer | ^10.1.1 | ^10.2.0 | Minor |
| use-immer | ^0.9.0 | ^0.11.0 | Minor |
| react-native-linear-gradient | ^2.8.3 | 2.8.3 | None |

### New Dependencies (Commonly Added in 0.80 Projects)
| Package | Version | Purpose |
|---------|---------|---------|
| zustand | ^5.0.8 | State management |
| react-error-boundary | ^6.0.0 | Error handling |
| react-native-share | ^12.2.1 | Share functionality |
| react-native-keyboard-aware-scroll-view | ^0.9.5 | Keyboard handling |
| react-native-view-shot | ^4.0.3 | View capture |
| @react-native-async-storage/async-storage | ^2.2.0 | Persistent storage |
| @types/uuid | ^10.0.0 | UUID types |

### Commonly Deprecated
| Package | Reason | Alternative |
|---------|--------|-------------|
| react-native-modalize | Unmaintained | @gorhom/bottom-sheet |
| react-native-mask-input | Prefer maintained alternatives | react-native-input-mask |

## Commands

### /rn-upgrade

Complete end-to-end upgrade workflow (plan → execute → verify).

```
/rn-upgrade REPO_PATH [--from 0.74] [--to 0.80] [--jira JIRA_ID]
```

**Example:**
```
/rn-upgrade /workspace/my-rn-app --jira PROJ-123
```

### /rn-upgrade-plan

Generate a detailed upgrade plan and save to RN_UPGRADE_PLAN.md.

```
/rn-upgrade-plan REPO_PATH [--from 0.74] [--to 0.80]
```

### /rn-upgrade-execute

Execute upgrade following the plan with phased validation.

```
/rn-upgrade-execute REPO_PATH [--plan PLAN_PATH] [--phase NUMBER] [--jira JIRA_ID]
```

**Resume from phase 4:**
```
/rn-upgrade-execute /workspace/my-rn-app --phase 4
```

### /rn-upgrade-verify

Verify that the upgrade is correct and complete.

```
/rn-upgrade-verify REPO_PATH
```

## How It Works

The transformation is executed in **6 phases** with validation checkpoints:

### Phase 1: Dependency Analysis & Planning
- Parse current package.json
- Map all dependencies to target versions
- Scan source code for deprecated API usage
- Assess risk per phase
- Generate RN_UPGRADE_PLAN.md

### Phase 2: Core Dependencies Upgrade
- Update react → 19.1.0, react-native → 0.80.1
- Update @react-native/* tooling packages
- Validate: Metro bundler starts, TypeScript compiles

### Phase 3: Navigation Upgrade (React Navigation 6 → 7)
- Update navigation packages
- Migrate type imports (`import type`)
- Fix deprecated patterns
- Validate: Navigation flows work

### Phase 4: Third-Party Dependencies
- Update react-native-screens (3.x → 4.x)
- Update react-native-safe-area-context (4.x → 5.x)
- Update gesture-handler, svg, flash-list, etc.
- Add new dependencies per project needs
- Remove deprecated dependencies with migrated usage
- Validate: No import errors, screens render

### Phase 5: Native Code & Configuration
- Update iOS Podfile, run `pod install`
- Update Android build.gradle (compileSdk, targetSdk, minSdk)
- Update babel.config.js, metro.config.js, tsconfig.json
- Validate: Native builds succeed

### Phase 6: Code Modernization & Cleanup
- Migrate React.forwardRef → ref-as-prop (React 19)
- Remove unnecessary `import React from 'react'`
- Update test mocks for v7 navigation, screens v4
- Fix remaining TypeScript errors
- Lint and format pass
- Validate: All tests pass, no lint errors

## Agents

### rn-upgrade-planning-agent (Sonnet)

Analyzes React Native projects, identifies current versions, breaking changes, and generates comprehensive upgrade plans.

**Tools:** Bash, Read, Glob, Grep, Write, TodoWrite

### rn-upgrade-transformation-agent (Sonnet)

Executes phased upgrade transformations following the plan with validation checkpoints between each phase.

**Tools:** Bash, Task, Read, Glob, Grep, Write, Edit, TodoWrite

### rn-upgrade-validation-agent (Haiku)

Fast validation specialist that verifies upgrade correctness — builds compile, tests pass, no deprecated APIs remain.

**Tools:** Bash, Read, Glob, Grep (read-only)

## Skills

### rn_upgrade

Complete React Native upgrade guide covering:
- Dependency version mapping (0.74 → 0.80)
- React 18 → 19 migration patterns (forwardRef, JSX transform, use())
- React Navigation 6 → 7 migration
- react-native-screens 3.x → 4.x (enableScreens removal)
- Native code update patterns (Podfile, build.gradle, babel, metro)
- Validation rules and red flags
- Common issues and solutions

## Validation Strategy

### Red Flags (Must be 0)
- ❌ Old React Native 0.74.x in package.json
- ❌ React 18.x still referenced
- ❌ React Navigation 6.x packages remain
- ❌ react-native-screens 3.x remains
- ❌ react-native-safe-area-context 4.x remains
- ❌ `enableScreens()` calls in source
- ❌ `metro-react-native-babel-preset` in babel.config.js
- ❌ Build failures
- ❌ Test failures

### Green Checks (Must be present)
- ✅ react-native 0.80.1
- ✅ react 19.1.0
- ✅ React Navigation 7.x
- ✅ react-native-screens 4.x
- ✅ react-native-safe-area-context 5.x
- ✅ @react-native/babel-preset 0.80.x
- ✅ Native builds succeed (iOS + Android)
- ✅ All tests pass
- ✅ No lint errors
- ✅ TypeScript compiles without errors

## Git Workflow

### Branch Creation
```bash
git checkout -b feat/rn-upgrade/rn074-to-080
# or with JIRA ID:
git checkout -b feat/rn-upgrade/PROJ-123-rn074-to-080
```

### Commit Format
```bash
git commit -m "<type>: <description>" -m "" -m "Ref: PROJ-123"
```

**Per-phase commits:**
- Phase 1: `docs: add RN upgrade plan for 0.74 to 0.80`
- Phase 2: `feat: upgrade core deps (react 19, react-native 0.80)`
- Phase 3: `feat: migrate react-navigation from v6 to v7`
- Phase 4: `feat: upgrade third-party dependencies`
- Phase 5: `chore: update native code and build configuration`
- Phase 6: `refactor: modernize code and fix deprecated APIs`

### Rollback Strategy

```bash
# Rollback to last successful phase
git log --oneline -10
git reset --hard <commit-hash>

# Full rollback
git checkout main
git branch -D feat/rn-upgrade/rn074-to-080
```

## Interactive Review (Garry Tan's Plan Mode)

The plugin integrates interactive review at every phase:

- **Before starting**: Choose BIG CHANGE or SMALL CHANGE mode
- **BIG CHANGE**: Up to 4 issues per phase with numbered issues and lettered options
- **SMALL CHANGE**: 1 question per phase, faster execution
- **Per issue**: Describe with file:line references, 2-3 options, opinionated recommendation
- **Never assume** priorities on timeline or scope — always ask before proceeding

### Engineering Preferences

- DRY is important — flag repetition aggressively
- Well-tested code is non-negotiable
- "Engineered enough" — not fragile, not over-abstracted
- Handle edge cases — err on the side of more handling
- Bias toward explicit over clever

## Installation

From Claude Code:
```
/plugin
# Select "Browse and Install plugins"
# Choose "rn-upgrade"
```

## Requirements

- React Native project (bare RN or Expo)
- package.json present
- Node.js 18+ installed
- iOS: Xcode 15+ with CocoaPods (for iOS native build validation)
- Android: Android Studio with SDK 34+ (for Android build validation)

## Version

1.0.0

## Author

Ritesh Kumar Singh

## License

MIT
