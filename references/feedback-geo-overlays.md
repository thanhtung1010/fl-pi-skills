# Feedback, Vietnam Geo & Standalone Overlays (`fl_pi_feedback`, `fl_pi_geo`, `fl_pi_command`, `fl_pi_transfer`, `fl_pi_tour`)

All widgets below build directly on `package:flutter/widgets.dart` and read tokens via `context.piTheme`.

---

## `fl_pi_feedback` Widgets

Import `package:fl_pi_feedback/fl_pi_feedback.dart` (or `package:fl_pi/fl_pi.dart`).

### `PiAlert`
Inline status banner (`PiAlertType`: `info`, `success`, `warning`, `danger`) with `title`, `description`, `showIcon`, `icon`, `closable`, `onClose`, `banner`, `action`.

### `PiToast`, `PiMessage` & `PiNotification`
Imperative root-overlay (`Overlay.maybeOf(context, rootOverlay: true)`) feedback queue rendering above sticky headers and app bars with clean `PiMotion` enter/exit animations, auto-dismiss timers, pause-on-hover, and configurable `maxStack`.
- Enums: `PiToastType` (`info`, `success`, `warning`, `danger`, `loading`), `PiToastPlacement` (`top`, `topLeft`, `topRight`, `bottom`, `bottomLeft`, `bottomRight`).
- `PiMessage`: lightweight top-anchored messages (`PiMessage.info/success/warning/error/loading`, `dismiss`, `dismissAll`).
- `PiToast`: `show`, `info`, `success`, `warning`, `danger`, `loading`, `dismiss`, `dismissAll`.
- `PiNotification`: rich notifications with description & action button (`show`, `info`, `success`, `warning`, `danger`, `dismiss`).

### `PiModal` / `PiDialog` & Helpers
`PiDialog` is a `typedef` for `PiModal`.
- `PiModal.maskClosable` (`bool`, default `true`): controls whether clicking the backdrop dismisses the modal.
- `showPiDialog<T>(context:, builder:, maskClosable:, barrierDismissible:)` / `showPiModal<T>(...)` — opens a centered modal route with synchronized backdrop + panel animation, focus trapping, and `Escape` dismissal.
- `showPiConfirmDialog(context:, title:, body:, confirmText:, cancelText:, danger:, maskClosable:)` — returns `Future<bool?>`.

### `PiDrawer` & `showPiDrawer`
Slide-in edge panel (`PiDrawerPlacement`: `left`, `right`, `top`, `bottom`) with synchronized backdrop + panel enter/exit animation (zero screen flash), `maskClosable` (default `true`), `title`, `body`, `extra`, `header`, `footer`, `extent`, `closable`, `onClose`. Open via `showPiDrawer<T>(context:, placement:, maskClosable:, builder:)`.

### `PiProgress` & `PiPopconfirm`
- `PiProgress`: `percent` (`0..100`), `type` (`PiProgressType.linear` / `circular`), `status` (`PiProgressStatus.standard` / `success` / `warning` / `danger`), `size` (`sm`, `md`, `lg`), `indeterminate`, `showInfo`, `label`.
- `PiPopconfirm`: anchored confirmation popover around `child` with `title`, `description`, `okText`, `cancelText`, `danger`, `placement`, `onConfirm`, `onCancel`.

---

## `fl_pi_geo` Widgets (Zero-Config Built-In Datasets, Optional `null` Overrides & `PiSelect` Reuse)

Import `package:fl_pi_geo/fl_pi_geo.dart` (or `package:fl_pi/fl_pi.dart`).

All 5 geo widgets are **zero-config by default** — instantiate them with zero dataset arguments (`PiCountrySelect()`, `PiNationalitySelect()`, `PiPhoneInput()`, `PiAddressInput()`, `PiVnAddressConverter()`) and they resolve the full pure-Dart built-in datasets automatically (zero stubs, zero external HTTP/JSON asset dependencies):
- **249** ISO-3166-1 countries (`piCountries`, **243** selectable nationalities via `getPiNationalities()`, EN/VI names & demonyms, dial codes, Unicode flags) + offline phone formatting/validation rules (`piPhoneRulesByCountry`).
- **34** Vietnam post-2025 provinces/cities & **3,321** wards/communes/special zones (`piVnNewProvinces`, EN/VI).
- **63** legacy provinces, **696** legacy districts, & **10,035** legacy-to-2025 mappings (`piVnOldProvinces`, `piVnAddressMappings`), supporting both ward-level and district-level fallback conversion via `convertPiVnOldToNew(...)`.

Every widget also accepts **optional `null`-defaulted custom dataset overrides** so consumers can filter or inject custom lists whenever needed (passing `null` or omitting them falls back to the full built-in dataset). All 5 widgets reuse `PiSelect` (`searchable: true`, full trigger-width dropdown alignment, `40.0` option row height, exact `40.0` `md` trigger height) and expose `loading: bool` (default `false`) rendering an inline spinner inside the `40.0` trigger:

1. **`PiCountrySelect`:** `value`, `onChanged`, `countries: List<PiCountry>?` (`null` → 249 built-in countries), `preferredCountries`, `locale`, `showFlag`, `showDialCode`, `clearable`, `loading`, `size`, `status`, `disabled`, `readOnly`.
2. **`PiNationalitySelect`:** `value`, `onChanged`, `countries: List<PiCountry>?`, `nationalities: List<PiNationality>?` (`PiNationality` is a `typedef` for `PiCountry`; `nationalities ?? countries ?? piCountries`, filtered to `isNationality == true` → 243 built-in nationalities when `null`), `useAlpha3`, `preferredCountries`, `locale`, `showFlag`, `clearable`, `loading`, `size`, `status`, `disabled`, `readOnly`.
3. **`PiPhoneInput`:** composite dial-code `PiSelect` + offline `AsYouType` / E.164 phone field (`value`, `onChanged`, `onPhoneMetaChanged: ValueChanged<PiPhoneValue>`, `onCountryChanged`, `defaultCountry`, `countries: List<PiCountry>?` (`null` → 249 built-in countries + offline phone rules), `showFlag`, `allowClear`, `loading`, `size`, `status`).
4. **`PiAddressInput` (alias `PiAddress`) & `PiAddressPicker`:** Vietnam post-2025 2-tier Province + Ward + Street (+ optional `showCountry` international City/State/Postal mode), `value`, `onChanged`, `countries: List<PiCountry>?`, `provinces: List<PiVnProvince>?`, `wards: List<PiVnWard>?` (`null` → 249 countries, 34 post-2025 provinces, 3,321 wards), `loading`, `onFormattedAddressChanged`.
5. **`PiVnAddressConverter`:** Side-by-side 2-column layout (`>= 768px`, stacking cleanly below `768px`) with Left editable 3-tier selects + Street + bottom `Convert` button (enabled when at least Province & District are selected), Center row-aligned arrows (`Province → Province`, converging `District + Ward → Ward`, `Street → Street`), Right readonly post-2025 2-tier fields + formatted address card + Copy & optional Apply actions, `oldProvinces: List<PiVnOldProvince>?`, `provinces: List<PiVnProvince>?`, `wards: List<PiVnWard>?`, `mappings: List<PiVnAddressMapping>?` (`null` → 63 legacy provinces, 696 districts, 34 new provinces, 3,321 wards, 10,035 mappings), `showDefaultResult` (default `false`), `loading`, and smooth conversion transition.

### `PiCascader` & `PiGeoPicker`
- `PiCascader`: Multi-column cascading hierarchy selector (`40.0` `md` height, `loading`, `options`, `valuePath`, `onChanged`).
- `PiGeoPicker`: Interactive Vietnam WGS-84 coordinate (`PiGeoCoordinate`) selector across all 34 post-2025 provinces.

---

## Standalone Overlay & Utility Packages

### `fl_pi_command` (`Cmd+K` / `Ctrl+K` Command Palette)
Import `package:fl_pi_command/fl_pi_command.dart` (or `package:fl_pi/fl_pi.dart`).
- `PiCommandShortcut(onTrigger:, child:, enabled:)` — binds global `Meta+K` / `Ctrl+K`.
- `showPiCommandPalette(context:, items:, onSelect:, placeholder:, emptyText:)` — opens a fuzzy-searchable modal palette.
- `PiCommandPalette` — embeddable command list widget.
- `PiCommandItem(id:, label:, description:, icon:, shortcut:, group:, keywords:, disabled:, onSelect:)`.

### `fl_pi_transfer` (Dual-List Transfer)
Import `package:fl_pi_transfer/fl_pi_transfer.dart` (or `package:fl_pi/fl_pi.dart`).
- `PiTransfer(dataSource:, targetKeys:, onChanged:, sourceTitle:, targetTitle:, searchable:, showSelectAll:, oneWay:, disabled:, listHeight:)`.
- `PiTransferItem(key:, title:, description:, disabled:)`.

### `fl_pi_tour` (Spotlight Onboarding Tour)
Import `package:fl_pi_tour/fl_pi_tour.dart` (or `package:fl_pi/fl_pi.dart`).
- `PiTour(open:, steps:, child:, currentStep:, onStepChanged:, onClose:, onFinish:, spotlightPadding:, mask:, closable:, keyboard:, maskClosable:)`.
- `PiTourStep(title:, description:, targetKey:, placement:, prevText:, nextText:)`.
- Attach `GlobalKey`s to target widgets and pass them via `PiTourStep.targetKey` to highlight each element with a smooth cutout mask.
