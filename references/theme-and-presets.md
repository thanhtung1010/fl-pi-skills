# Theme, Presets, Density & Design Tokens (`fl_pi_base`)

Import `package:fl_pi_base/fl_pi_base.dart` (or `package:fl_pi/fl_pi.dart`). Never import `package:flutter/material.dart` unless you explicitly bridge `PiTheme` into an existing `MaterialApp` via `ThemeExtension<PiTheme>`.

## Providing & Reading `PiTheme`

### Pure `WidgetsApp` (Recommended)

Wrap your application subtree with `PiThemeScope`:

```dart
PiThemeScope(
  theme: PiTheme.light(
    preset: PiPreset.modern,
    density: PiDensity.standard,
  ),
  child: child,
)
```

Read tokens inside any widget `build(BuildContext context)` via the `BuildContext` extension:

```dart
final PiTheme theme = context.piTheme;
final PiColorPalette colors = theme.colors;
final double gap = theme.spacing(2); // spacingUnit * 2
```

- `PiThemeScope.of(context)` checks `PiThemeScope` first, falls back to `Theme.of(context).extension<PiTheme>()`, and finally defaults to `PiTheme.light()`.
- `PiThemeScope.maybeOf(context)` returns `null` when no `PiThemeScope` ancestor is present.
- `PiTheme` supports `copyWith(...)`, `lerp(...)`, and full value equality (`==` / `hashCode`).

### Optional `MaterialApp` Interop

Because `PiTheme extends ThemeExtension<PiTheme>`, existing Material apps can attach it without rewriting their root app:

```dart
ThemeData(
  extensions: <ThemeExtension<dynamic>>[
    PiTheme.dark(preset: PiPreset.pixel, density: PiDensity.compact),
  ],
)
```

## Presets (`PiPreset`)

| Preset | Radii (`xs..xl`) | Borders (`thin` / `strong`) | Shadows | Typography | Motion |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PiPreset.modern` | `4, 6, 8, 10, 14`, `full: 9999` | `1.0px` / `1.5px` | Soft diffused shadows (`piModernLightShadows` / `piModernDarkShadows`) | `Inter` sans + `JetBrains Mono` code | `140ms / 200ms / 280ms`, `Curves.easeOutCubic`, `buttonPressScale: 0.98` |
| `PiPreset.pixel` | `0px` everywhere (sharp edges) | `2.0px` / `2.0px` crisp ink | Hard `0`-blur offset shadows (`2x2`, `3x3`, `4x4`) | `JetBrains Mono` everywhere | `70ms / 110ms / 150ms`, `pixelPressOffset: Offset(2, 2)` |

Check active mode with `theme.isDark` and `theme.isPixel`.

## Density Scales (`PiDensity`)

`PiDensity` scales the `4px` base unit and synchronizes heights across buttons, inputs, selects, and tabs:

| Enum Value | Label | `spacingUnit` | `controlSm` | `controlMd` / `inputHeight` | `controlLg` | `cardPadding` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `PiDensity.compact` | Compact | `3.5px` | `28px` | `32px` | `36px` | `14px` |
| `PiDensity.standard` | Default | `4.0px` | `32px` | `40px` | `48px` | `20px` |
| `PiDensity.comfortable` | Comfortable | `4.5px` | `40px` | `48px` | `56px` | `24px` |

> **Note:** The default density enum value is `PiDensity.standard` (because `default` is a reserved keyword in Dart).

## Canonical 4px Spacing (`PiSpacing`)

```dart
PiSpacing.none // 0
PiSpacing.xs   // 4
PiSpacing.sm   // 8
PiSpacing.md   // 12
PiSpacing.lg   // 16
PiSpacing.x20  // 20
PiSpacing.xl   // 24
PiSpacing.xxl  // 32
PiSpacing.x40  // 40
PiSpacing.x48  // 48
PiSpacing.x64  // 64
```

For density-responsive spacing, prefer `theme.spacing(multiplier)` (`densityMetrics.spacingUnit * multiplier`).

## Semantic Color Tokens (`PiColorPalette`)

Never hardcode raw hex `Color(...)` values in widget `build()` methods. Always map to `context.piTheme.colors`:

- **Surfaces & Backgrounds:** `bg`, `surface`, `bgSubtle`, `bgMuted`, `surfaceHover`, `bgSelected`, `bgPressed`, `bgDisabled`, `scrim`
- **Brand & Interactive Accent:** `primary`, `primaryHover`, `primaryActive`, `primarySubtle`, `primaryFg`, `sweet`, `sweetHover`, `sweetPressed`, `sweetBorder`, `onSweet`, `highlight`
- **Text Hierarchy:** `text`, `textSecondary`, `textMuted`, `textDisabled`
- **Borders:** `border`, `borderStrong`, `borderHover`, `borderSubtle`
- **Status Palettes:**
  - `success`, `successText`, `successBg`, `successBorder`
  - `warning`, `warningText`, `warningBg`, `warningBorder`
  - `error`, `errorHover`, `errorActive`, `errorText`, `errorBg`, `errorBorder`
  - `info`, `infoText`, `infoBg`, `infoBorder`
- **Overlays & Loaders:** `tooltipBg`, `tooltipFg`, `skeletonBase`, `skeletonHighlight`

Prebuilt palettes: `piLightModernColors`, `piDarkModernColors`, `piLightPixelColors`, `piDarkPixelColors`.

## Typography & Text Alignment

- `theme.typography` exposes `h1` (36/44), `h2` (28/36), `h3` (20/28), `body` (14/20), `caption` (12/16), and `code` (12/16 mono).
- Use `piNormalizedTextHeightBehavior` (applied automatically by `PiText`) to eliminate vertical ascent/descent drift when aligning icons and labels on the `4px` grid.

## Customizing Seed Colors & Corner Radii (`PiThemeData` / Theme Builder)

`PiThemeData` is a type alias for `PiTheme`. Derive a custom palette and proportional radius scale cleanly with `PiThemeData.fromSeed(...)`, `PiColorPalette.withSeed(...)`, and `PiRadii.scaled(...)`:

```dart
final PiThemeData theme = PiThemeData.fromSeed(
  brightness: Brightness.light,
  preset: PiPreset.modern,
  density: PiDensity.standard,
  primaryColor: const Color(0xFF0284C7),
  surfaceColor: const Color(0xFFFFFFFF),
  borderRadius: 10,
);
```

Try live presets and copy generated `PiThemeData(...)` snippets in the interactive **Theme Builder** (`https://fl-pi.tfe.id.vn/docs/theme-builder`).

## Localization (`PiLocalizations`)

`fl_pi_base` exports `PiLocalizations` and `PiLocalizations.delegate` with built-in English (`en`) and Vietnamese (`vi`) strings covering `PiTable` pagination, `PiEmpty` states, `PiTransfer` dual lists, `PiSchedule` views/weekdays, `PiCommandPalette` hints, `PiTour` step controls, and `PiGeo` address/coordinate placeholders.

```dart
WidgetsApp(
  supportedLocales: PiLocalizations.supportedLocales,
  localizationsDelegates: const <LocalizationsDelegate<dynamic>>[
    PiLocalizations.delegate,
    DefaultWidgetsLocalizations.delegate,
  ],
  // ...
)
```

Read active strings via `PiLocalizations.of(context)` or `context.piL10n`. If an app does not register `PiLocalizations.delegate`, `PiLocalizations.of(context)` falls back gracefully to English (`PiLocalizations.en`).
