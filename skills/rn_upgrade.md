# rn_upgrade

Complete React Native upgrade reference guide for version 0.74.x → 0.80.x.

## Dependency Version Map

### Core Dependencies

| Package | 0.74 Version | 0.80 Version | Notes |
|---------|-------------|-------------|-------|
| react | 18.2.0 | 19.1.0 | Major — new JSX transform, ref changes |
| react-dom | 18.2.0 | 19.1.0 | Major — same as react |
| react-native | 0.74.x | 0.80.1 | Major — new architecture default on |

### React Navigation

| Package | 0.74 Version | 0.80 Version | Notes |
|---------|-------------|-------------|-------|
| @react-navigation/native | 6.1.6 | 7.1.17 | Major — static API, type changes |
| @react-navigation/native-stack | 6.9.12 | 7.3.21 | Major — follows navigation/native |

### RN Tooling (devDependencies)

| Package | 0.74 Version | 0.80 Version | Notes |
|---------|-------------|-------------|-------|
| @react-native/babel-preset | 0.74.x | 0.80.x | Replaces metro-react-native-babel-preset |
| @react-native/eslint-config | 0.74.x | 0.80.x | Updated rules |
| @react-native/metro-config | 0.74.x | 0.80.x | mergeConfig pattern |
| @react-native/typescript-config | 0.74.x | 0.80.x | React 19 JSX transform |

### Community Packages — Breaking

| Package | 0.74 Version | 0.80 Version | Notes |
|---------|-------------|-------------|-------|
| react-native-screens | 3.34.0 | 4.11.1 | enableScreens() removed (on by default) |
| react-native-safe-area-context | 4.10.8 | 5.4.0 | Provider API minor changes |

### Community Packages — Minor Updates

| Package | 0.74 Version | 0.80 Version | Notes |
|---------|-------------|-------------|-------|
| react-native-gesture-handler | 2.20.0 | 2.27.2 | Minor update |
| react-native-svg | 15.4.0 | 15.12.0 | Minor update |
| @shopify/flash-list | 1.7.1 | 1.8.3 | Minor update |
| @tanstack/react-query | ^5.85.6 | ^5.90.8 | Minor update |
| react-native-linear-gradient | ^2.8.3 | 2.8.3 | Pin version |
| immer | ^10.1.1 | ^10.2.0 | Minor update |
| use-immer | ^0.9.0 | ^0.11.0 | Minor update |
| @react-native-clipboard/clipboard | 1.13.2 | ^1.16.3 | Minor update |

### New Dependencies (Commonly Added in 0.80 projects)

| Package | Version | Purpose |
|---------|---------|---------|
| zustand | ^5.0.8 | Lightweight state management |
| react-error-boundary | ^6.0.0 | Error boundary components |
| react-native-share | ^12.2.1 | Native share sheet |
| react-native-keyboard-aware-scroll-view | ^0.9.5 | Keyboard avoidance |
| react-native-view-shot | ^4.0.3 | Screenshot/view capture |
| @react-native-async-storage/async-storage | ^2.2.0 | Persistent storage |
| @types/uuid | ^10.0.0 | TypeScript UUID types |

### Commonly Deprecated/Removed

| Package | Was Version | Reason | Alternative |
|---------|-------------|--------|-------------|
| react-native-modalize | ^2.1.1 | Unmaintained | @gorhom/bottom-sheet or custom |
| react-native-mask-input | ^1.2.3 | Prefer maintained alternatives | react-native-input-mask |
| react-native-video | ^6.x | Project-specific removal | react-native-video still active in open source |
| react-native-volume-manager | ^2.x | Project-specific removal | — |

---

## React 18 → 19 Migration Patterns

### New JSX Transform

React 19 requires the new JSX transform. The `import React from 'react'` is no longer needed for JSX.

```typescript
// ❌ Old (still works but unnecessary in files that only use JSX)
import React from 'react';
const App = () => <View />;

// ✅ New — only import what you use
import { useState, useEffect } from 'react';
const App = () => <View />;
```

**tsconfig.json must have:**
```json
{
  "compilerOptions": {
    "jsx": "react-jsx"
  }
}
```

### Ref Changes (React 19)

React 19 allows `ref` to be passed as a regular prop. `forwardRef` still works but is optional.

```typescript
// ❌ Old — forwardRef pattern (React 18)
const MyInput = React.forwardRef<TextInput, InputProps>((props, ref) => {
  return <TextInput ref={ref} {...props} />;
});
MyInput.displayName = 'MyInput';

// ✅ New — ref as a regular prop (React 19)
type MyInputProps = InputProps & { ref?: React.Ref<TextInput> };
const MyInput = ({ ref, ...props }: MyInputProps) => {
  return <TextInput ref={ref} {...props} />;
};
```

### use() API (Optional)

```typescript
// React 19 adds use() — optional alternative to useContext
// Old
const theme = useContext(ThemeContext);
// New (optional)
const theme = use(ThemeContext);
```

### Concurrent Features

React 19 stabilizes `useTransition`, `useDeferredValue`, and Suspense for data fetching.

```typescript
// useTransition for non-urgent updates
const [isPending, startTransition] = useTransition();
startTransition(() => {
  setFilter(input);
});
```

---

## React Navigation 6 → 7 Migration

### Package Updates

```bash
npm install @react-navigation/native@^7.0.0 @react-navigation/native-stack@^7.0.0
```

### Key Changes in v7

#### Type Imports — Use `import type`

```typescript
// ❌ v6
import { NativeStackScreenProps } from '@react-navigation/native-stack';
import { NavigationProp } from '@react-navigation/native';

// ✅ v7 — type-only imports
import type { NativeStackScreenProps } from '@react-navigation/native-stack';
import type { NavigationProp } from '@react-navigation/native';
```

#### Static Navigation API (v7)

v7 introduces a new static navigation API. The dynamic API still works.

```typescript
// v7 Static API (new)
const Stack = createNativeStackNavigator({
  screens: {
    Home: HomeScreen,
    Profile: ProfileScreen,
  },
});

// v6/v7 Dynamic API (still works)
const Stack = createNativeStackNavigator<RootStackParamList>();
<Stack.Navigator>
  <Stack.Screen name="Home" component={HomeScreen} />
</Stack.Navigator>
```

#### Screen Options

```typescript
// v6 and v7 — mostly same syntax
<Stack.Screen
  name="Home"
  component={HomeScreen}
  options={{ headerShown: false, title: 'Home' }}
/>
```

#### NavigationContainer

```typescript
// v7 — same usage, ensure ref type is up to date
import { NavigationContainer } from '@react-navigation/native';
import type { NavigationContainerRef } from '@react-navigation/native';

const navigationRef = useRef<NavigationContainerRef<RootParamList>>(null);
<NavigationContainer ref={navigationRef}>
  {/* ... */}
</NavigationContainer>
```

#### useNavigation Type

```typescript
// v6
const navigation = useNavigation<NativeStackNavigationProp<RootParamList, 'Home'>>();

// v7 — same, but check for any renamed types
const navigation = useNavigation<NativeStackNavigationProp<RootParamList, 'Home'>>();
```

---

## react-native-screens 3.x → 4.x

### enableScreens Removed

```typescript
// ❌ v3 — explicit call required
import { enableScreens } from 'react-native-screens';
enableScreens();

// ✅ v4 — enabled by default, remove the call entirely
// No enableScreens() needed — just use the library
```

### Test Cleanup

Remove `enableScreens` mocks from test setup files:
```typescript
// Remove from jest.setup.js / setupTests.ts:
jest.mock('react-native-screens', () => ({
  enableScreens: jest.fn(),  // ← remove this
}));
```

---

## react-native-safe-area-context 4.x → 5.x

```typescript
// API mostly backward compatible
// Check for any SafeAreaProvider props that changed
import { SafeAreaProvider, useSafeAreaInsets } from 'react-native-safe-area-context';
```

---

## Native Code Updates

### iOS Podfile (RN 0.80)

```ruby
# Check minimum iOS version requirement
platform :ios, '13.4'  # RN 0.74 minimum
# RN 0.80 may require iOS 14+ — check release notes

# Run after any changes
pod install --repo-update
```

### Android build.gradle

```groovy
// android/build.gradle or android/app/build.gradle
android {
  compileSdkVersion 34  // Was 33 in RN 0.74

  defaultConfig {
    minSdkVersion 24      // RN 0.75+ dropped support for < 24
    targetSdkVersion 34
  }
}
```

**Note:** React Native 0.75 dropped support for Android minSdkVersion < 24 (Android 7.0). If your project still targets Android 5/6, you must stay on RN < 0.75.

### Kotlin Version

```groovy
// android/build.gradle
buildscript {
  ext {
    kotlinVersion = "1.9.x"  // Update as needed for RN 0.80
  }
}
```

### Metro Config (RN 0.80)

```javascript
// ❌ Old metro.config.js (RN 0.74)
const { getDefaultConfig } = require('metro-config');
module.exports = (async () => {
  const config = await getDefaultConfig();
  return config;
})();

// ✅ New metro.config.js (RN 0.80)
const { getDefaultConfig, mergeConfig } = require('@react-native/metro-config');

const config = {
  // your customizations here
};

module.exports = mergeConfig(getDefaultConfig(__dirname), config);
```

### Babel Config (RN 0.80)

```javascript
// ❌ Old babel.config.js (RN 0.74)
module.exports = {
  presets: ['module:metro-react-native-babel-preset'],
};

// ✅ New babel.config.js (RN 0.80)
module.exports = {
  presets: ['module:@react-native/babel-preset'],
};
```

### TypeScript Config

```json
// tsconfig.json
{
  "extends": "@react-native/typescript-config/react-native.json",
  "compilerOptions": {
    "jsx": "react-jsx",
    "strict": true
  }
}
```

---

## Common Issues and Solutions

### Issue: Peer dependency conflicts during npm install
**Solution:**
```bash
npm install --legacy-peer-deps
# or resolve conflicts manually in package.json
```

### Issue: Metro bundler crashes after upgrade
**Solution:** Clear all caches:
```bash
npx react-native start --reset-cache
# or
rm -rf node_modules/.cache
```

### Issue: Pods not resolving after iOS upgrade
**Solution:**
```bash
cd ios
pod deintegrate
pod install --repo-update
```

### Issue: Android build fails with SDK version errors
**Solution:** Update `compileSdkVersion` and `targetSdkVersion` to 34+ in `android/app/build.gradle`

### Issue: TypeScript errors after React 19 upgrade
**Solution:**
```bash
npm install --save-dev @types/react@latest @types/react-native@latest
```

### Issue: `forwardRef` TypeScript errors
**Solution:** Either migrate to React 19 ref-as-prop pattern, or keep `forwardRef` (still works in React 19, just deprecated).

### Issue: Navigation type errors after v7 upgrade
**Solution:** Add `type` keyword to navigation type imports and check for renamed types in the v7 changelog.

### Issue: `enableScreens is not a function` after screens v4
**Solution:** Remove all `enableScreens()` calls — screens v4 enables natively by default.

### Issue: Tests failing with "navigation context not found"
**Solution:** Update test navigation mocks for v7:
```typescript
// jest.setup.ts or individual test
jest.mock('@react-navigation/native', () => ({
  ...jest.requireActual('@react-navigation/native'),
  useNavigation: () => ({
    navigate: jest.fn(),
    goBack: jest.fn(),
  }),
}));
```

### Issue: Android minSdkVersion < 24 compile error
**Solution:** RN 0.75+ requires minSdkVersion 24. Update `android/app/build.gradle`:
```groovy
minSdkVersion = 24
```
Or stay on RN 0.74.x if you need Android 5/6 support.

---

## Validation Rules

### Red Flags (Must be 0)

- ❌ Old RN version (0.74.x) in package.json
- ❌ React 18.x still referenced
- ❌ React Navigation 6.x packages remain
- ❌ react-native-screens 3.x remains
- ❌ react-native-safe-area-context 4.x remains
- ❌ `enableScreens()` calls in source
- ❌ `metro-react-native-babel-preset` in babel.config.js
- ❌ Old metro-config import in metro.config.js
- ❌ Build failures
- ❌ Test failures

### Green Checks (Must be present)

- ✅ react-native 0.80.1
- ✅ react 19.1.0
- ✅ @react-navigation 7.x
- ✅ react-native-screens 4.x
- ✅ react-native-safe-area-context 5.x
- ✅ @react-native/babel-preset 0.80.x
- ✅ @react-native/metro-config 0.80.x
- ✅ TypeScript compiles clean
- ✅ ESLint passes
- ✅ Tests pass
- ✅ Native builds succeed (iOS + Android)
