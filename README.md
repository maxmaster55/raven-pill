# raven-pill

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2-7F52FF.svg)](https://kotlinlang.org)
[![API](https://img.shields.io/badge/Android_API-26%2B-3DDC84.svg)](https://developer.android.com)

**Optical padding for fully rounded pills in Jetpack Compose** — buttons, chips, and text fields whose round ends never steal room from text or push icons off-centre. Inspired by Ariakit's pill-button geometry.

<p align="center">
  <img src="docs/img/hero-comparison.png" width="840" alt="Naive symmetric padding vs raven-pill optical padding">
</p>

<p align="center">
  <img src="docs/img/optical-shift.gif" width="840" alt="Animated toggle between naive padding and optical pill padding">
</p>

## Why optical padding?

A pill of height `h` has a real corner radius `r = h / 2` (never a CSS-style `999dp`).

| Edge element | Formula | Visual result |
|---|---|---|
| **Text at an end** | `padding + r * (1 - π/4)` | Compensates for the `r² - πr²/4` area clipped from each rounded corner (~`+3.4 dp` on a `32 dp` pill) |
| **Icon at an end** | `(h - iconSize) / 2` | Sits strictly concentric with the semicircular cap (equal margin top, bottom, and side) |
| **Icon-only pill** | `width = height` | Collapses cleanly into a circle with the icon centred |

Each child owns its own edge room, applied to the first and last child. Leading icon, trailing icon, both, or icon-only all work automatically — including right-to-left (RTL) layouts and dynamic height changes. `PillMath` holds the pure-Kotlin formulas; `PillDefaults` exposes the `Dp` forms.

## Quick Examples

### Buttons & Chips

```kotlin
// Material 3 Button / OutlinedButton / TextButton with optical padding.
// Mark edge icons with Modifier.pillIcon().
PillButton(onClick = review) {
    Icon(Icons.Filled.Check, contentDescription = null, Modifier.size(ButtonDefaults.IconSize).pillIcon())
    Text("Review Changes")
}

PillOutlinedButton(onClick = share) {
    Text("Share")
    Icon(Icons.Filled.Share, contentDescription = null, Modifier.size(ButtonDefaults.IconSize).pillIcon())
}

PillTextButton(onClick = cancel) { Text("Cancel") }

// Material 3 AssistChip, fully rounded with concentric leading icon.
PillChip(
    onClick = {},
    label = { Text("Tailnet") },
    leadingIcon = { Icon(icon, contentDescription = null, Modifier.size(18.dp)) }
)
```

### Pill Text Field

```kotlin
// Single-line Material 3 text field as a pill (BasicTextField + DecorationBox).
// Set size with `height`, not Modifier.height, so radius and icon insets derive from it.
PillTextField(
    value = query,
    onValueChange = { query = it },
    placeholder = { Text("Ask Raven anything...") },
    trailingIcon = { SendButton() },
    height = 52.dp
)

// Password & error states work identically to Material's TextField:
PillTextField(
    value = pin,
    onValueChange = onPin,
    visualTransformation = PasswordVisualTransformation(),
    isError = wrong,
    height = 48.dp
)
```

### Custom Pill Containers

```kotlin
// Use PillContent inside any pill-shaped Surface:
Surface(shape = CircleShape) {
    PillContent(height = 32.dp, padding = 16.dp) {
        Icon(Icons.Filled.Star, contentDescription = null, Modifier.pillIcon())
        Text("Featured")
    }
}

// Or pull an icon in a Material-managed slot concentric with the round end:
Modifier.pillEdgeIcon(pillHeight = 56.dp, side = PillSide.End, hostInset = 0.dp)
```

All wrappers keep Material 3's colours, elevation, ripple, and `48 dp` touch target — only horizontal content padding is replaced. Motion inside the pill (spinners, morphing send buttons) animates untouched.

## Install (git submodule + `includeBuild`)

There is no Maven Central artifact yet; pin the repository as a git submodule:

```bash
git submodule add https://github.com/maxmaster55/raven-pill libs/raven-pill
git submodule update --init --recursive
```

```kotlin
// settings.gradle.kts (recommended)
includeBuild("libs/raven-pill")

// app/build.gradle.kts
dependencies {
    implementation("dev.ravenos.pill:pill")
}
```

Alternatively, include the module directly under your own plugins (`pill/build.gradle.kts` applies plugins without versions):

```kotlin
include(":pill")
project(":pill").projectDir = file("libs/raven-pill/pill")
```

> With `includeBuild`, the consuming app must use the same AGP (`8.11.1`) and Kotlin (`2.2.0`) versions as this build.

## Build & Test

```bash
./gradlew :pill:build                                 # library, unit tests, lint
./gradlew -p sample assembleDebug                     # sample via includeBuild("..")
./gradlew -p sample -Ppill.include=true assembleDebug # sample via include() of pill/
```

- **`PillMathTest`** verifies the geometry formulas (`r(1 - π/4)`, icon-only circle, start/end/both).
- **`PillRenderTest`** renders every component under Robolectric (native graphics, xxhdpi) and asserts concentric icon margins and exact optical text insets, including RTL and password transformation.
- **`sample/`** displays each component side-by-side (naive vs optical) with round-end circle guides drawn live.

## Support

| | |
|---|---|
| **Min SDK** | 26 (sample app: 29) |
| **ABIs** | Pure Kotlin (no native code) |
| **Toolchain** | JDK 17+, Android SDK (`compileSdk 36`), Kotlin 2.2+ |
| **Status** | `0.1.0` (pre-1.0, API may change) |

## License

Apache-2.0 — see [LICENSE](LICENSE), [NOTICE](NOTICE), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).
