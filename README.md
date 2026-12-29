# fl-pi-skills

Official AI Agent Skill for [**fl-pi**](https://fl-pi.tfe.id.vn) — the platform-independent Flutter Design System built directly on `package:flutter/widgets.dart` with **Modern** and **Pixel** presets, a strict `4px` density grid, and **10 modular `pub.dev` packages**.

## Installation

Install the skill into your coding agent workspace with the Skills CLI:

```bash
npx skills add thanhtung1010/fl-pi-skills
```

## Skill Structure (Progressive Disclosure)

- [`SKILL.md`](./SKILL.md) — Core `fl-pi` design system rules, anti-hallucination guardrails, 10-package matrix, and minimal `WidgetsApp` + `PiThemeScope` bootstrap.
- [`references/theme-and-presets.md`](./references/theme-and-presets.md) — `PiThemeData`/`PiTheme.fromSeed`, `PiThemeScope`, `PiLocalizations` (`en`/`vi`), `PiPreset.modern` vs `PiPreset.pixel`, `PiDensity` scales, `PiSpacing`, and `PiColorPalette` tokens.
- [`references/base-and-navigation.md`](./references/base-and-navigation.md) — `fl_pi_base` primitives and `fl_pi_navigation` widgets (`PiMenu`, `PiTabs`, `PiDropdown`, `PiBreadcrumb`, etc.).
- [`references/data-entry-and-display.md`](./references/data-entry-and-display.md) — `fl_pi_data_entry` (including `PiEditor`, `PiOtpInput`, `PiRate`) and `fl_pi_data_display` (including `PiTable`, `PiQr`, `PiSchedule`, `PiWatermark`).
- [`references/feedback-geo-overlays.md`](./references/feedback-geo-overlays.md) — `fl_pi_feedback`, `fl_pi_geo` (Vietnam 2-tier & legacy converter), `fl_pi_command`, `fl_pi_transfer`, and `fl_pi_tour`.

## 10-Package Architecture Overview

| Package | Description |
| :--- | :--- |
| `fl_pi` | Umbrella package re-exporting all 9 sub-packages below |
| `fl_pi_base` | Theme engine (`PiTheme`/`PiThemeData`, `PiThemeScope`), `PiLocalizations` (`en`/`vi`), 4px tokens, `PiButton`, `PiIcon`, `PiText`, `PiBadge`, `PiCard`, `PiDivider`, `PiSpace`, `PiFlex`, `PiGrid`, `PiOverlay`, `PiSkeleton`, `PiSpinner` |
| `fl_pi_navigation` | `PiMenu`, `PiTabs`, `PiBreadcrumb`, `PiDropdown`, `PiPageHeader`, `PiAnchor`, `PiFloatButton`, `PiFloatButtonGroup` |
| `fl_pi_data_entry` | `PiInput`, `PiTextarea`, `PiInputNumber`, `PiCurrencyInput`, `PiSelect`, `PiCheckbox`, `PiRadio`, `PiSwitch`, `PiSlider`, `PiSegmented`, `PiEditor`, `PiOtpInput`, `PiRate` |
| `fl_pi_data_display` | `PiAvatar`, `PiTag`, `PiTooltip`, `PiPopover`, `PiCollapse`, `PiTimeline`, `PiTable`, `PiEmpty`, `PiQr`, `PiSchedule`, `PiWatermark` |
| `fl_pi_feedback` | `PiAlert`, `PiToast`, `PiNotification`, `PiModal`/`PiDialog`, `PiDrawer`, `PiProgress`, `PiPopconfirm` |
| `fl_pi_geo` | Vietnam post-2025 2-tier `PiAddressPicker`, legacy 3-tier → 2-tier `PiVnAddressConverter`, `PiCascader`, `PiGeoPicker` |
| `fl_pi_command` | `Cmd+K` / `Ctrl+K` fuzzy-searchable `PiCommandPalette` & `PiCommandShortcut` |
| `fl_pi_transfer` | Dual-list searchable `PiTransfer` shuttle widget |
| `fl_pi_tour` | Spotlight cutout onboarding `PiTour` & `PiTourStep` |

## Links

- Interactive Documentation, Theme Builder & Templates: [https://fl-pi.tfe.id.vn](https://fl-pi.tfe.id.vn)
- Agentic Resource Discovery (`ard.json`): [https://fl-pi.tfe.id.vn/.well-known/ard.json](https://fl-pi.tfe.id.vn/.well-known/ard.json)
- LLM Documentation Index (`llms.txt`): [https://fl-pi.tfe.id.vn/llms.txt](https://fl-pi.tfe.id.vn/llms.txt)
- Source Repository: [https://github.com/thanhtung1010/fl-pi](https://github.com/thanhtung1010/fl-pi)
