# Data Entry & Data Display (`fl_pi_data_entry`, `fl_pi_data_display`)

> **Important Consolidation Notice:**
> - `PiEditor`, `PiOtpInput`, and `PiRate` live in **`fl_pi_data_entry`** (NEVER import removed/deprecated `fl_pi_editor`, `fl_pi_otp_input`, or `fl_pi_rate`).
> - `PiQr`, `PiSchedule`, and `PiWatermark` live in **`fl_pi_data_display`** (NEVER import removed/deprecated `fl_pi_qr`, `fl_pi_schedule`, `fl_pi_watermark`, `fl_pi_calendar`, or `fl_pi_calculator`).

---

## `fl_pi_data_entry` Widgets

Import `package:fl_pi_data_entry/fl_pi_data_entry.dart` (or `package:fl_pi/fl_pi.dart`).

### `PiInput` & `PiTextarea`
- `PiInput`: Pure-Flutter text input built on `EditableText`.
  - Enums: `PiInputSize` (`sm`, `md`, `lg`), `PiInputVariant` (`outlined`, `filled`, `borderless`), `PiInputStatus` (`standard`, `error`, `warning`).
  - Props: `controller`, `focusNode`, `initialValue`, `onChanged`, `onSubmitted`, `label`, `placeholder`, `hintText`, `errorText`, `prefix`, `suffix`, `allowClear`, `obscureText`, `showPasswordToggle`, `maxLength`, `showCount`, `disabled`, `readOnly`.
- `PiTextarea`: Multi-line input with `minLines`, `maxLines`, `autoResize`, `showCount`, `maxLength`, `label`, `placeholder`, `hintText`, `errorText`.

### `PiInputNumber` & `PiCurrencyInput`
- `PiInputNumber`: Numeric stepper (`PiInputNumberControls.stacked` / `split` / `none`) with `value`, `onChanged`, `min`, `max`, `step`, `precision`, `size`, `prefix`, `suffix`.
- `PiCurrencyInput` & `PiCurrencyFormatter`: Locale-aware money input/formatter supporting built-in presets (`VND`, `USD`, `EUR`, `JPY`, `KRW`, etc. via `piCurrencyPresets`).
  - Enums: `PiCurrencyDisplay` (`symbol`, `narrowSymbol`, `code`, `name`, `none`), `PiCurrencyNotation` (`standard`, `compact`), `PiCurrencyFormatOn` (`input`, `blur`).

```dart
PiCurrencyInput(
  value: amount,
  currency: 'VND',
  formatOn: PiCurrencyFormatOn.input,
  onChanged: (double? next) => setState(() => amount = next),
)
```

### `PiSelect`
Searchable single or multi-select dropdown backed by `PiOverlay`.
- Model: `PiSelectOption<T>(value:, label:, group:, disabled:)`
- Single mode: `value`, `onChanged`. Multi mode: `multiple: true`, `values`, `onMultiChanged`.
- Props: `label`, `placeholder`, `hintText`, `errorText`, `searchable`, `allowClear`, `disabled`.

### `PiCheckbox`, `PiRadio`, `PiSwitch`, `PiSlider`, `PiSegmented`
- `PiCheckbox` (`checked`, `indeterminate`, `onChanged`, `label`, `description`, `size: PiCheckboxSize.sm/md`, `hasError`) & `PiCheckboxGroup<T>` (`options: List<PiCheckboxOption<T>>`, `values`, `onChanged`, `direction`).
- `PiRadio<T>` & `PiRadioGroup<T>` (`style: PiRadioGroupStyle.standard` or `PiRadioGroupStyle.button`, `options: List<PiRadioOption<T>>`, `value`, `onChanged`).
- `PiSwitch` (`checked`, `onChanged`, `size: PiSwitchSize.sm/md`, `label`, `description`, `checkedLabel`, `uncheckedLabel`, `loading`, `disabled`).
- `PiSlider` (single `value`/`onChanged` or dual-thumb `range: true` with `rangeValues: (double, double)`, `min`, `max`, `step`, `marks: List<PiSliderMark>`).
- `PiSegmented<T>` (`options: List<PiSegmentedOption<T>>`, `value`, `onChanged`, `size: PiSegmentedSize.sm/md/lg`, `expanded`, `block`). Also re-exported by `fl_pi_data_display`.

### `PiEditor` (Consolidated in `fl_pi_data_entry`)
Rich-text formatting editor with toolbar (bold, italic, underline, strikethrough, headings, lists, blockquote, code block, safe `http:`/`https:` link validation) and live Markdown / HTML / Block preview tabs (`PiEditorPreviewTab`: `write`, `html`, `blocks`).
- Props: `initialValue`, `onChanged`, `onHtmlChanged`, `onBlocksChanged`, `placeholder`, `minHeight`, `disabled`, `readOnly`, `showOutputTabs`, `errorText`.
- Utilities: `piEditorParseBlocks(text)` → `List<PiEditorBlock>`, `piEditorToHtml(text)`.

### `PiOtpInput` (Consolidated in `fl_pi_data_entry`)
Multi-box OTP/PIN verification input with auto-advance focus, backspace navigation, full-code clipboard paste splitting, and masking.
- Enums: `PiOtpInputType` (`numeric`, `alphanumeric`), `PiOtpInputSize` (`sm`, `md`, `lg`), `PiOtpInputStatus` (`standard`, `error`, `warning`).
- Props: `value`, `onChanged`, `onCompleted`, `length` (default `6`), `mask`, `separatorIndex`, `label`, `errorText`, `disabled`, `readOnly`.

```dart
PiOtpInput(
  length: 6,
  separatorIndex: 3,
  value: otp,
  onChanged: (String v) => setState(() => otp = v),
  onCompleted: (String code) => verifyCode(code),
)
```

### `PiRate` (Consolidated in `fl_pi_data_entry`)
Star/icon rating control with half-star precision, hover previews, tooltips, clear-on-reclick, and keyboard arrow support.
- Props: `value`, `onChanged`, `count` (default `5`), `allowHalf`, `allowClear`, `size` (`PiRateSize.sm/md/lg`), `icon` (default `PiIcons.star`), `readOnly`, `disabled`, `tooltips`, `showLabel`, `onHoverChanged`.

---

## `fl_pi_data_display` Widgets

Import `package:fl_pi_data_display/fl_pi_data_display.dart` (or `package:fl_pi/fl_pi.dart`).

### `PiTable<T>`
Typed data table with sortable columns, numeric right-alignment, striped/bordered styling, loading skeletons, `PiEmpty` empty state, and built-in pagination.
- Column model: `PiTableColumn<T>(key:, title:, cellBuilder:, sortable:, sortCompare:, flex:, isNumeric:, alignment:)`
- Table props: `columns`, `rows`, `striped`, `bordered`, `loading`, `showPagination`, `pageSize`, `emptyTitle`, `emptyDescription`, `onRowTap`.

### `PiAvatar` & `PiAvatarGroup`
- `PiAvatar`: `src`, `text` (auto-initials via `piAvatarInitials`), `icon`, `size` (`PiAvatarSize.sm/md/lg/xl`), `shape` (`circle`/`square`), `tone` (`standard`/`primary`/`success`/`warning`/`danger`/`info`), `status` (`online`/`busy`/`away`/`offline`).
- `PiAvatarGroup`: overlapping stack (`avatars`, `max`, `size`).

### `PiTag`, `PiTooltip`, `PiPopover`, `PiCollapse`, `PiTimeline`, `PiEmpty`
- `PiTag`: `label`, `variant` (`PiTagVariant`: `standard`, `primary`, `success`, `warning`, `danger`, `info`), `size` (`sm`, `md`), `bordered`, `icon`, `closable`, `onClose`, `checkable`, `checked`, `onCheckedChanged`.
- `PiTooltip`: `message`, `child`, `placement` (`PiOverlayPlacement`).
- `PiPopover`: `child`, `title`, `content`, `body`, `footer`, `placement`, `width`, `open`, `onOpenChanged`, `showCloseButton`.
- `PiCollapse`: `items: List<PiCollapseItem>`, `initialExpandedIds`, `expandedIds`, `accordion`, `ghost`, `showDividers`.
- `PiTimeline`: `items: List<PiTimelineItem>` with `PiTimelineTone` (`neutral`, `primary`, `success`, `warning`, `danger`) and `PiTimelineStatus` (`wait`, `process`, `finish`, `error`).
- `PiEmpty`: `title`, `description`, `icon`, `action`, `compact`.

### `PiQr` (QR Code — Consolidated in `fl_pi_data_display`)
Pure-Flutter ISO/IEC 18004 QR code renderer (class name is `PiQr`, NOT `PiQrCode`).
- Renders rounded modules in `PiPreset.modern` and crisp square modules in `PiPreset.pixel`.
- Automatically upgrades error correction to `PiQrErrorCorrection.high` when `centerBadge` is provided.
- Enums: `PiQrErrorCorrection` (`low`, `medium`, `quartile`, `high`), `PiQrStatus` (`active`, `loading`, `expired`, `scanned`).
- Props: `value`, `size`, `errorCorrection`, `quietZone`, `foregroundColor`, `backgroundColor`, `centerBadge`, `bordered`, `status`, `onRefresh`.

```dart
PiQr(
  value: 'https://fl-pi.tfe.id.vn',
  size: 180,
  errorCorrection: PiQrErrorCorrection.medium,
  status: PiQrStatus.active,
)
```

### `PiSchedule` (Consolidated in `fl_pi_data_display`)
Multi-view event scheduler (`PiScheduleView`: `day`, `week`, `month`, `agenda`) with overlapping column layout, all-day strips, and a live current-time line.
- Event model: `PiScheduleEvent(id:, title:, start:, end:, description:, allDay:, category:, tone: PiScheduleEventTone.primary/success/warning/danger/info)`
- Props: `events`, `initialDate`, `initialView`, `startHour`, `endHour`, `hourHeight`, `gridHeight`, `showCurrentTime`, `onEventTap`, `onSlotTap`.

### `PiWatermark` (Consolidated in `fl_pi_data_display`)
Click-through diagonal repeating `CustomPainter` watermark wrapped in `IgnorePointer` + `RepaintBoundary` with theme-aware ink color.
- Props: `child`, `lines` (default `['fl-pi Confidential']`), `angleDegrees`, `gapX`, `gapY`, `opacity`, `fontSize`, `fontWeight`, `color`.
