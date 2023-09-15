## Default `View` role

### iOS

|Element|Traits|Label|Screen Reader|
|-------|------|-----|-------------|
| `<View accessible />` | (empty) | (none) | ... |
| `<View accessible accessibilityRole="none" />` | (empty) | Hello | ... |
| `<Text accessibilityRole="none" />` | (empty) | Hello | ... |
| `<Text />` | Static Text | (empty string) | ... |


### Android

|Element|Screen Reader|
|-------|-------------|
| `<View accessible />` | ... |
| `<View accessible accessibilityRole="none" />` | ... |
| `<Text accessibilityRole="none">Hello</Text>` | ... |

## Default `Text` role

### iOS

|Element|Traits|Label|Screen Reader|
|-------|------|-----|-------------|
| `<Text>Hello</Text>` | Static Text | Hello | ... |
| `<Text accessibilityRole="text">Hello</Text>` | Static Text | Hello | ... |
| `<View accessible accessibilityRole="text" accessibilityLabel="Hello" />` | Static Text | Hello | ... |
| `<View accessible accessibilityLabel="Hello" />` | (empty) | (none) | ... |

### Android

|Element|Screen Reader|
|-------|-------------|
| `<Text>Hello</Text>` | ... |
| `<Text accessibilityRole="text">Hello</Text>` | ... |
| `<View accessible accessibilityLabel="Hello" />` | (none) |
| `<View accessible accessibilityRole="text" accessibilityLabel="Hello" />` | ... |

