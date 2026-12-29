# Feedback, Vietnam Geo & Standalone Overlays (`fl_pi_feedback`, `fl_pi_geo`, `fl_pi_command`, `fl_pi_transfer`, `fl_pi_tour`)

All widgets below build directly on `package:flutter/widgets.dart` and read tokens via `context.piTheme`.

---

## `fl_pi_feedback` Widgets

Import `package:fl_pi_feedback/fl_pi_feedback.dart` (or `package:fl_pi/fl_pi.dart`).

### `PiAlert`
Inline status banner (`PiAlertType`: `info`, `success`, `warning`, `danger`) with `title`, `description`, `showIcon`, `icon`, `closable`, `onClose`, `banner`, `action`.

### `PiToast` & `PiNotification`
Imperative root-overlay toast & notification queue with auto-dismiss timers, pause-on-hover, and configurable `maxStack`.
- Enums: `PiToastType` (`info`, `success`, `warning`, `danger`, `loading`), `PiToastPlacement` (`top`, `topLeft`, `topRight`, `bottom`, `bottomLeft`, `bottomRight`).
- Methods: `PiToast.show(context, title:, ...)`, `PiToast.info(...)`, `PiToast.success(...)`, `PiToast.warning(...)`, `PiToast.danger(...)`, `PiToast.loading(...)`, `PiToast.dismiss(id)`, `PiToast.dismissAll()`.
- Rich notifications: `PiNotification.show(...)`, `PiNotification.info/success/warning/danger(...)`, `PiNotification.dismiss(id)`.

### `PiModal` / `PiDialog` & Helpers
`PiDialog` is a `typedef` for `PiModal`.
- `showPiDialog<T>(context:, builder:, barrierDismissible:)` / `showPiModal<T>(...)` — opens a centered modal route with backdrop scrim, focus trapping, and `Escape` dismissal.
- `showPiConfirmDialog(context:, title:, body:, confirmText:, cancelText:, danger:)` — returns `Future<bool?>`.

```dart
final bool? confirmed = await showPiConfirmDialog(
  context: context,
  title: 'Delete project?',
  body: const PiText('This action cannot be undone.'),
  confirmText: 'Delete',
  danger: true,
);
```

### `PiDrawer` & `showPiDrawer`
Slide-in edge panel (`PiDrawerPlacement`: `left`, `right`, `top`, `bottom`) with `title`, `body`, `extra`, `header`, `footer`, `extent`, `closable`, `onClose`. Open via `showPiDrawer<T>(context:, placement:, builder:)`.

### `PiProgress` & `PiPopconfirm`
- `PiProgress`: `percent` (`0..100`), `type` (`PiProgressType.linear` / `circular`), `status` (`PiProgressStatus.standard` / `success` / `warning` / `danger`), `size` (`sm`, `md`, `lg`), `indeterminate`, `showInfo`, `label`.
- `PiPopconfirm`: anchored confirmation popover around `child` with `title`, `description`, `okText`, `cancelText`, `danger`, `placement`, `onConfirm`, `onCancel`.

---

## `fl_pi_geo` Widgets (Vietnam 2-Tier & Legacy Converter)

Import `package:fl_pi_geo/fl_pi_geo.dart` (or `package:fl_pi/fl_pi.dart`).

### `PiAddressPicker`
Post-2025 Vietnam 2-tier administrative picker (`Province/City` → `Ward/Commune` + street line + live formatted preview).
- Locale (`PiGeoLocale`): `PiGeoLocale.vi` or `PiGeoLocale.en`.
- Value model: `PiAddressValue(countryCode: 'VN', provinceCode:, provinceName:, wardCode:, wardName:, street:)`.
- Dataset constant: `piVnNewProvinces` (`List<PiVnProvince>`).
- Helpers: `findPiVnProvince(code)`, `formatPiAddressValue(value, locale:)`.

```dart
PiAddressPicker(
  value: address,
  locale: PiGeoLocale.vi,
  showStreet: true,
  showFormattedPreview: true,
  onChanged: (PiAddressValue next) => setState(() => address = next),
)
```

### `PiVnAddressConverter`
Converts legacy 3-tier Vietnam addresses (`Province / District / Ward`, backed by `piVnOldProvinces` & `piVnAddressMappings`) into post-2025 2-tier `PiAddressValue` records.
- Props: `initialOldPath` (default `['79', '760', '26734']`), `locale`, `onConverted`.
- Helper: `findPiVnMapping(oldProvinceCode:, oldDistrictCode:, oldWardCode:)`.

### `PiCascader`
Generic multi-column cascading hierarchy selector backed by `PiOverlay`.
- Model: `PiCascaderOption(value:, label:, children:, disabled:)`
- Props: `options`, `valuePath`, `onChanged`, `label`, `placeholder`, `separator`, `allowClear`, `disabled`.

### `PiGeoPicker`
Interactive Vietnam WGS-84 coordinate (`PiGeoCoordinate(latitude:, longitude:)`) selector with crosshair grid and city presets (`provinces`, `locale`, `height`, `onCoordinateChanged`).
- Helpers: `formatPiCoordinate(coord)`, `projectPiGeoCoordinate(coord, size)`, `unprojectPiGeoOffset(offset, size)`.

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
