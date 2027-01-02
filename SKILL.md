---
name: fl-pi
description: Build and style platform-independent Flutter UIs with the fl-pi design system (10 modular pub.dev packages). Use when creating, editing, or reviewing Flutter widgets using fl_pi, PiThemeScope, Modern or Pixel presets, 4px density scaling, rich forms (PiInput, PiEditor, PiOtpInput, PiRate), data displays (PiTable, PiQr, PiSchedule, PiWatermark), overlays (PiCommandPalette, PiTour, PiTransfer), or Vietnamese 2-tier/3-tier geographic pickers (fl_pi_geo).
---

# fl-pi — Flutter Design System Skill

`fl-pi` is a platform-independent Flutter UI widget library (`10` modular packages on `pub.dev`) built directly on `package:flutter/widgets.dart` with zero Material/Cupertino lock-in, a strict `4px` density grid, and dual **Modern** / **Pixel** visual presets across Light and Dark modes.

## Non-Negotiable Rules (Anti-Hallucination Guardrails)

1. **Always use Flutter-idiomatic `Widget` terminology.**
   - Refer to UI building blocks as **widgets** (`StatelessWidget`, `StatefulWidget`, `BuildContext`, `InheritedWidget`). Never use Angular/web terminology ("component", "directive", "signal", "CSS class").
2. **Never import `package:flutter/material.dart` for `fl-pi` widgets.**
   - All `fl-pi` primitives render directly on `package:flutter/widgets.dart` inside `WidgetsApp` + `PiThemeScope`. Only import `package:flutter/widgets.dart` and `package:fl_pi/...` (or the specific `fl_pi_*` package).
3. **Never import removed or deprecated standalone packages.**
   - **Removed packages (do NOT exist):** `fl_pi_calculator`, `fl_pi_calendar`.
   - **Deprecated/consolidated standalone packages (do NOT import):** `fl_pi_qr`, `fl_pi_editor`, `fl_pi_otp_input`, `fl_pi_rate`, `fl_pi_watermark`, `fl_pi_schedule`.
   - Use their consolidated homes instead:
     - `PiEditor`, `PiOtpInput`, `PiRate` → `package:fl_pi_data_entry/fl_pi_data_entry.dart`
     - `PiQr`, `PiSchedule`, `PiWatermark` → `package:fl_pi_data_display/fl_pi_data_display.dart`
     - Or import the umbrella package `package:fl_pi/fl_pi.dart`.
4. **Use exact public Dart identifiers.**
   - The QR Code widget is `PiQr` (not `PiQrCode`).
   - Default density is `PiDensity.standard` (not `PiDensity.default`).
   - Always resolve colors, radii, borders, shadows, spacing, motion, and typography via `context.piTheme` — never hardcode `Color(0xFF...)` inside widget `build()` methods.
5. **Maintain performance & disposal hygiene.**
   - Prefer `const` constructors and `const` collections.
   - Dispose every `AnimationController`, `FocusNode`, `TextEditingController`, `ScrollController`, `Timer`, and `StreamSubscription` in `State.dispose()`.

## The 10 Official Packages

| Package | Role | Depends On |
| :--- | :--- | :--- |
| `fl_pi` | Umbrella re-export of all 9 packages below | All 9 packages |
| `fl_pi_base` | `PiTheme`/`PiThemeData`, `PiThemeScope`, `PiMotion`, `PiLocalizations` (`en`/`vi`), ISO 8601 date-time utils (`PiDateValueFormat`, `formatIsoWithOffset`, `formatDateValue`, `parseIsoOrDate`), `PiButton` (max `40px`), `PiIcon`, `PiText`, `PiBadge`, `PiCard` (default `12px` padding), `PiDivider`, `PiSpace`, `PiFlex`, `PiGrid`, `PiOverlay`, `PiSkeleton`, `PiSpinner`/`PiSpin` | none |
| `fl_pi_navigation` | `PiMenu` (gliding indicator), `PiTabs`, `PiBreadcrumb`, `PiDropdown`, `PiContextMenu`, `PiPageHeader`, `PiAnchor`, `PiFloatButton`, `PiFloatButtonGroup` | `fl_pi_base` |
| `fl_pi_data_entry` | `PiInput`, `PiTextarea`, `PiInputNumber`, `PiCurrencyInput`, `PiSelect` (`loading`, `40px` rows), `PiAutocomplete`, `PiDatePicker`, `PiDateRangePicker`, `PiTimePicker`, `PiTreeSelect` (`allowSelectParent`), `PiColorPicker`, `PiTagInput`, `PiCheckbox`, `PiRadio`, `PiSwitch`, `PiSlider`, `PiSegmented`, `PiEditor`, `PiOtpInput`, `PiRate` | `fl_pi_base` |
| `fl_pi_data_display` | `PiAvatar`, `PiTag`, `PiTooltip`, `PiPopover`, `PiCollapse`, `PiTimeline`, `PiTable`, `PiPagination`, `PiCarousel` (`450ms`), `PiTree`, `PiEmpty`, `PiSegmented`, `PiQr`, `PiSchedule` (ISO 8601), `PiWatermark` | `fl_pi_base`, `fl_pi_data_entry` |
| `fl_pi_feedback` | `PiAlert`, `PiToast`, `PiMessage`, `PiNotification`, `PiModal`/`PiDialog` (`maskClosable`), `PiDrawer`, `PiProgress`, `PiPopconfirm` | `fl_pi_base` |
| `fl_pi_geo` | `PiCountrySelect` (249), `PiNationalitySelect` (243), `PiPhoneInput` (offline E.164/AsYouType), `PiAddress`/`PiAddressInput` (34 VN provinces / 3,321 wards), `PiVnAddressConverter` (63/696/10,035 side-by-side), `PiAddressPicker`, `PiCascader`, `PiGeoPicker` | `fl_pi_base`, `fl_pi_data_entry` |
| `fl_pi_command` | `PiCommandPalette`, `PiCommandShortcut`, `showPiCommandPalette` (`Cmd+K` / `Ctrl+K`) | `fl_pi_base`, `fl_pi_data_entry` |
| `fl_pi_transfer` | `PiTransfer` dual-list shuttle widget | `fl_pi_base`, `fl_pi_data_entry` |
| `fl_pi_tour` | `PiTour`, `PiTourStep` spotlight onboarding overlay | `fl_pi_base` |

## Minimal App Bootstrap

```dart
import 'package:fl_pi/fl_pi.dart';
import 'package:flutter/widgets.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    final PiThemeData theme = PiThemeData.light(
      preset: PiPreset.modern, // or PiPreset.pixel
      density: PiDensity.standard, // compact | standard | comfortable
    );
    return WidgetsApp(
      title: 'fl-pi App',
      color: theme.colors.primary,
      supportedLocales: PiLocalizations.supportedLocales,
      localizationsDelegates: const <LocalizationsDelegate<dynamic>>[
        PiLocalizations.delegate,
        DefaultWidgetsLocalizations.delegate,
      ],
      pageRouteBuilder: <T>(RouteSettings settings, WidgetBuilder builder) =>
          PageRouteBuilder<T>(
            settings: settings,
            pageBuilder: (_, __, ___) => builder(context),
          ),
      builder: (BuildContext context, Widget? child) => PiThemeScope(
        theme: theme,
        child: DefaultTextStyle(
          style: theme.typography.body.copyWith(color: theme.colors.text),
          child: ColoredBox(
            color: theme.colors.bg,
            child: child ?? const SizedBox.shrink(),
          ),
        ),
      ),
      home: const HomePage(),
    );
  }
}
```

## Progressive Disclosure References

Load only the reference file relevant to the current task:

- **Theme engine, presets, seed customization, `PiLocalizations`, density, and tokens:** read `references/theme-and-presets.md`
- **Base primitives, layout, icons, and navigation (`fl_pi_base`, `fl_pi_navigation`):** read `references/base-and-navigation.md`
- **Form inputs, rich controls, and data displays (`fl_pi_data_entry`, `fl_pi_data_display`):** read `references/data-entry-and-display.md`
- **Feedback overlays, Vietnam geo pickers, and standalone packages (`fl_pi_feedback`, `fl_pi_geo`, `fl_pi_command`, `fl_pi_transfer`, `fl_pi_tour`):** read `references/feedback-geo-overlays.md`

## Interactive Docs, Theme Builder & Screen Templates

- **Theme Builder:** Customize `PiPreset`, `PiDensity`, primary/surface seed colors (`PiColorPalette.withSeed`), and corner radii (`PiRadii.scaled`) live at `https://fl-pi.tfe.id.vn/docs/theme-builder` and copy ready-to-paste `PiThemeData(...)` Dart snippets.
- **Screen Templates:** Multi-package recipes (`Admin Dashboard`, `Mobile Checkout with PiGeo`, and `Onboarding Flow with PiTour`) at `https://fl-pi.tfe.id.vn/docs/templates`.
