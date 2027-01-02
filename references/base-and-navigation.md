# Base Primitives & Navigation (`fl_pi_base`, `fl_pi_navigation`)

All widgets in both packages are built directly on `package:flutter/widgets.dart`.

---

## `fl_pi_base` Primitives

Import `package:fl_pi_base/fl_pi_base.dart` (or `package:fl_pi/fl_pi.dart`).

### `PiButton`
Interactive button with hover, tactile press, keyboard focus ring, `Enter`/`Space` activation, and inline `PiSpinner` loading state. Maximum height is strictly capped at `40.0` (`sm: 32.0`, `md: 36.0`, `lg: 40.0`).
- **Variants (`PiButtonVariant`):** `primary`, `secondary`, `outline`, `ghost`, `danger`, `dashed`, `link`
- **Sizes (`PiButtonSize`):** `sm`, `md`, `lg`
- **Shapes (`PiButtonShape`):** `standard`, `round`, `circle`
- **Key props:** `label`, `child`, `onPressed`, `leadingIcon`, `trailingIcon`, `danger`, `ghost`, `loading`, `disabled`, `expanded`, `focusNode`, `autofocus`, `semanticLabel`

```dart
PiButton(
  label: 'Save Changes',
  variant: PiButtonVariant.primary,
  size: PiButtonSize.md,
  leadingIcon: const PiIcon(PiIcons.check),
  onPressed: () {},
)
```

### `PiIcon` & `PiIcons`
Pure-Flutter `CustomPainter` vector icons with cached SVG path geometry and `RepaintBoundary` isolation.
- **Usage:** `const PiIcon(PiIcons.search, size: 16)` (props: `icon`, `size`, `color`, `strokeWidth`, `rotate`, `semanticLabel`).
- Custom icons can be defined with `PiIconData(name: ..., paths: [...], circles: [...], rects: [...])`.

### `PiText`
4px-grid typography widget supporting automatic Modern sans / Pixel monospace switching.
- **Variants (`PiTextVariant`):** `h1`, `h2`, `h3`, `h4`, `h5`, `s1`, `s2`, `s3`, `b1`, `b2`, `b3`, `c1`, `c2`, `body`, `caption`, `code`
- **Tones (`PiTextTone`):** `primary`, `secondary`, `muted`, `disabled`, `highlight`, `success`, `warning`, `danger`

### `PiBadge`
Standalone status pill, numeric overflow counter (`overflowCount: 99`), or corner badge attached to `child`.
- **Variants (`PiBadgeVariant`):** `standard`, `primary`, `success`, `warning`, `danger`, `outline`
- **Key props:** `label`, `count`, `overflowCount`, `showZero`, `dotOnly`, `showDot`, `child`

### `PiCard`
Structured surface container with `body` plus optional `cover`, `header`, `title`, `extra`, `footer`, `size` (`PiCardSize.sm` / `md`), `bordered`, `elevated`, `hoverable`, `onTap`, `padding`. Defaults to `EdgeInsets.all(12)` on header, body, and footer when `padding` is omitted.

### `PiDivider`
Horizontal or vertical separator (`PiDividerOrientation.horizontal` / `vertical`) with `PiDividerVariant` (`solid`, `dashed`, `dotted`), optional `label` / `labelWidget`, `labelAlignment` (`start`, `center`, `end`), `thickness`, `verticalLength`.

### Layout Primitives (`PiSpace`, `PiSpaceCompact`, `PiFlex`, `PiGrid`)
- `PiSpace`: density-scaled `gap` multiplier (default `2`), `direction`, `wrap`, `split` divider widget, `mainAxisAlignment`, `crossAxisAlignment`.
- `PiSpaceCompact`: joins adjacent controls seamlessly along `Axis.horizontal` or `Axis.vertical`.
- `PiFlex`: flex container with `direction`, `gap` (default `3`), `wrap`, `padding`, and alignment controls.
- `PiGrid`: responsive multi-column grid with `columns`, `smColumns`, `mdColumns`, `lgColumns`, `gap`, `runGap`.

```dart
PiGrid(
  columns: 1,
  smColumns: 2,
  lgColumns: 3,
  gap: 4,
  children: <Widget>[
    PiCard(title: 'Latency', body: const PiText('24 ms', variant: PiTextVariant.h3)),
    PiCard(title: 'Uptime', body: const PiText('99.98%', variant: PiTextVariant.h3)),
    PiCard(title: 'Error Rate', body: const PiText('0.02%', variant: PiTextVariant.h3)),
  ],
)
```

### `PiOverlay` & `PiPortal`
Anchored overlay positioning engine with automatic viewport clamping and collision flipping across 12 `PiOverlayPlacement` values (`top`, `topStart`, `topEnd`, `bottom`, `bottomStart`, `bottomEnd`, `left`, `leftStart`, `leftEnd`, `right`, `rightStart`, `rightEnd`).

### `PiSkeleton` & `PiSpinner` / `PiSpin`
- `PiSkeleton`: repaint-isolated shimmer placeholder (`PiSkeletonShape` variants, `width`, `height`, `animated`).
- `PiSpinner` (alias `PiSpin`): loading indicator (`PiSpinnerSize.sm` / `md` / `lg`, `tip`, `loading` / `spinning`, optional `child` overlay) with smooth `AnimatedOpacity` fade transition and zero layout shift when toggling `spinning`.

---

## `fl_pi_navigation` Widgets

Import `package:fl_pi_navigation/fl_pi_navigation.dart` (or `package:fl_pi/fl_pi.dart`).

### `PiMenu`
Collapsible sidebar/tree navigation menu with a smoothly gliding active indicator bar (`AnimatedPositioned` using `PiMotion.normal` & `PiMotion.easeStandard`), section groups, dividers, badges, and collapsed icon-rail mode.
- **Item types (`PiMenuItemType`):** `item`, `group`, `divider`
- **Item model:** `PiMenuItem(id:, label:, type:, icon:, badge:, disabled:, children:)`
- **Key props:** `items`, `selectedId`, `onSelect`, `collapsed`, `inline`, `expandedWidth`, `collapsedWidth`, `initialExpandedIds`, `expandedIds`, `onExpandedIdsChanged`, `onCollapsedParentTap`, `bordered`, `transparent`, `padding`

```dart
PiMenu(
  selectedId: activeId,
  onSelect: (String id) => setState(() => activeId = id),
  items: const <PiMenuItem>[
    PiMenuItem(id: 'overview', label: 'Overview', icon: PiIcons.home),
    PiMenuItem(
      id: 'settings',
      label: 'Settings',
      icon: PiIcons.sliders,
      children: <PiMenuItem>[
        PiMenuItem(id: 'profile', label: 'Profile'),
        PiMenuItem(id: 'billing', label: 'Billing', badge: 'Pro'),
      ],
    ),
  ],
)
```

### `PiTabs`
Horizontal or vertical tabbed interface with roving keyboard arrow navigation.
- **Variants (`PiTabsVariant`):** `underline`, `pill`
- **Sizes (`PiTabsSize`):** `sm`, `md`, `lg`
- **Item model:** `PiTabItem(id:, label:, icon:, badge:, disabled:, content:)`
- **Key props:** `items`, `activeId`, `onChanged`, `orientation`, `showTrackBorder`, `contentPadding`

### `PiBreadcrumb`
Hierarchical navigation trail with optional middle-item collapsing (`maxItems`).
- **Separators (`PiBreadcrumbSeparator`):** `chevron`, `slash` (or `customSeparator`)
- **Item model:** `PiBreadcrumbItem(label:, icon:, disabled:, onTap:)`

### `PiDropdown` & `PiContextMenu`
- `PiDropdown`: Anchored action menu powered by `PiOverlay` with symmetric float-in/float-out exit animation, multi-level cascading submenus via `PiDropdownItem.children`, shortcuts, icons, dividers, disabled items, and danger styling (`PiDropdownItem`, `PiDropdownChevron`).
  - **Cascading Submenus (`PiDropdownItem.children`):** Provide optional `children: List<PiDropdownItem>?` for arbitrary nesting depth. Parent rows render a trailing `PiIcons.chevronRight` indicator, open on `120ms` hover-intent or tap toggle, automatically flip left when overflowing viewport width, animate with `PiMotion`, ignore hover/tap/keyboard expansion when `disabled: true`, and support `ArrowRight` (open submenu), `ArrowLeft`/`Escape` (dismiss active submenu level), and `Enter`/tap on leaf items to invoke `onSelect` and close all overlay levels cleanly.

```dart
PiDropdown(
  onSelect: (PiDropdownItem item) {},
  items: const <PiDropdownItem>[
    PiDropdownItem(id: '1', label: '1st menu item'),
    PiDropdownItem(
      id: 'sub',
      label: 'sub menu',
      children: <PiDropdownItem>[
        PiDropdownItem(id: '3', label: '3rd menu item'),
        PiDropdownItem(id: '4', label: '4th menu item'),
      ],
    ),
    PiDropdownItem(
      id: 'disabled-sub',
      label: 'disabled sub menu',
      disabled: true,
      children: <PiDropdownItem>[
        PiDropdownItem(id: '5', label: '5th menu item'),
      ],
    ),
  ],
  child: PiButton(
    label: 'Cascading Menu',
    variant: PiButtonVariant.outline,
    trailingIcon: const PiDropdownChevron(),
    onPressed: () {},
  ),
)
```

- `PiContextMenu` & `showPiContextMenu`: Right-click / long-press floating context menu with symmetric float-in and float-out exit animation before removing the overlay entry.

### `PiPageHeader`
Structured page header with `title`, `subTitle`, `showBack`, `onBack`, `breadcrumb`, `tags`, `extra`, `footer`, `bordered`.

### `PiAnchor`
In-page section outline supporting `PiAnchorVariant.line`, `pill`, or `dot` with nested `PiAnchorItem(id:, title:, children:)` trees and `Axis.vertical` / `Axis.horizontal` direction.

### `PiFloatButton` & `PiFloatButtonGroup`
Floating action button (`PiFloatButtonType.standard` / `primary` / `sweet`, `PiFloatButtonShape.circle` / `square`, `PiFloatButtonSize.sm` / `md`, `badgeCount`, `showDot`, `tooltip`) and expandable speed-dial `PiFloatButtonGroup`.
