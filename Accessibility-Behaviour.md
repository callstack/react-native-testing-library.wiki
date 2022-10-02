Methods of testing:
* iOS: using Accessibility Inspector (in iOS mode!) on iOS simulator
* Android: using TalkBack on Android emulator

# `<Text>` component

## `<Text>` behaviour in iOS

| Component     | Screen reader | Label | Value | Traits | Identifier | Hint | User Input Label |
| ------------- | ------------- | ----- | ----- | ------ | ---------- | ---- | ---------------- |
| `<Text >Hello!</Text>` | Hello! | Hello ! | (none) | Static Text | (none) | (none) | Hello ! |
| `<Text accessible accessiblilityRole="text">Hello!</Text>` | Hello! | Hello ! | (none) | Static Text | (none) | (none) | Hello ! |
| `<Text accessible={true}>Hello!</Text>` | Hello! | Hello ! | (none) | Static Text | (none) | (none) | Hello ! |
| `<Text accessible={false}>Hello!</Text>` | (ignored) | (none) | (none) | (none) | (none) | (none) | (none) |
| `<Text accessiblilityRole="text">Hello!</Text>` | Hello! | Hello ! | (none) | Static Text | (none) | (none) | Hello ! |
| `<Text accessiblilityRole="none">Hello!</Text>` | Hello! | Hello ! | (none) | (none) | (none) | (none) | Hello ! |

Findings:
* default `accessible` prop value is `true`
* default `accessibilityRole` is `"text"`
* changing `accessible` to `false` makes screen reader ignore the view
* changing `accessibilityRole` to `"none"` removes Static Text trait, but view is still readable by screen reader

## `<Text>` behaviour in Android

| Component     | Screen reader |
| ------------- | ------------- |
| `<Text >Hello!</Text>` | Hello! |
| `<Text accessible accessiblilityRole="text">Hello!</Text>` | Hello! |
| `<Text accessible={true}>Hello!</Text>` | Hello! |
| `<Text accessible={false}>Hello!</Text>` | Hello! |
| `<Text accessiblilityRole="text">Hello!</Text>` | Hello! |
| `<Text accessiblilityRole="none">Hello!</Text>` | Hello! |
| `<Text importantForAccessibility="no">Hello!</Text>` | (ignored) |
| `<Text importantForAccessibility="no-hide-descendants">Hello!</Text>` | (ignored) |

Findings:
* Android `accessible` props does not affect TalkBack screen reader behaviour
* Android `accessibilityRole` props does not affect TalkBack screen reader behaviour
* Android ignores element if `importantForAccessibility` value `"no"` or `"no-hide-descendants"`

## Recommendations for `<Text>` handling
* assume default `accessible` value of `true`
* assume default `accessibilityRole` of `text`
* assume no role when `accessible={false}` or `accessibilityRole="none"` (based on iOS semantics)
* assume no role when `importantForAccessibility="no"` or `importantForAccessibility="no-hide-descendants"` (based on Android semantics)
