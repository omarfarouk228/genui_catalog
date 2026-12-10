# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.0] - 2026-12-10

Migration from the discontinued [`genui`](https://pub.dev/packages/genui) to its replacement,
[`a2ui_flutter`](https://pub.dev/packages/a2ui_flutter) `^0.6.0` + [`a2ui_core`](https://pub.dev/packages/a2ui_core)
`^0.10.0` (A2UI protocol v1.0). `genui` pins `a2ui_core` to `^0.1.0`, so the two cannot be used
together: this release is breaking. See "Migrating from 0.5 (genui)" in the README.

### Changed (breaking)

- **Dependencies:** `genui` is replaced by `a2ui_core` and `a2ui_flutter`. Flutter `>=3.47.0` (Dart `>=3.13.0`).
- **Components** are `ComponentImplementation`s (was `CatalogItem`) and catalogs are
  `CatalogImplementation`s (was `Catalog`), for a `MessageProcessor` next to `basicCatalog()`.
  `GenUICatalog.allItems` / `findItem` return `ComponentImplementation`s.
- **Catalog ids** are URIs: `GenUICatalog.catalogId`, `DataCatalog.catalogId`, … (were
  `genui_catalog`, `genui_catalog/data`, …).
- **Prompt fragments:** `systemPromptFragments` is replaced by each catalog's `instructions`,
  which `a2ui_agent` puts in its prompt snippet.
- `DataContext` is no longer exported.
- **Strict validation:** a component missing a required property is now rejected by the
  `MessageProcessor` (it used to render with defaults).

### Unchanged

- **Event names and contexts:** components send the same `CatalogEvents` names with the same
  context, now as `A2uiRendererAction`s on `processor.model.onAction`.

### Added

- **Data model bindings:** text properties accept `{"@path": ...}`. Inputs write the user's
  input to the path their value is bound to: `RatingInput.value` (two-way), `SearchBar.value`,
  `SelectInput.value`, `CheckboxGroup.values`, `SwitchGroup.values`, `ActionForm.values`.
- **Declared actions:** `ActionForm`, `SearchBar`, `RatingInput` and `EmptyState` take an A2UI
  `action`, which runs instead of their default event.
- **Example:** the demo app uses `a2ui_agent` to build the Gemini prompt from the catalogs and to
  parse its streamed replies, and sends user actions back to the model.

### Fixed

- **SearchBar** now sends the query: `search_query` carries `{query}`. It used to send the event
  name only.

---

## [0.5.0] - 2026-09-25

Fixes found while building [Lébénam Triage](https://github.com/omarfarouk228/lebenam_triage),
a GenUI app that composes 16 of these components. Every new property is optional: existing
apps and prompts keep working unchanged.

### Added

- **CheckboxGroup / SwitchGroup: `submitLabel`.** When set, checking or flipping stays local
  and a button dispatches the selection once (`<event>:<comma-separated values>`). Without it,
  every change still dispatches immediately. With an LLM behind the events, this turns one
  model call per toggle into one per answer.
- **Translatable labels** for text that was hard-coded in English:
  `ActionForm.requiredErrorText` (`{label}` placeholder), `StepperCard.previousLabel` /
  `nextLabel`, `RatingInput.noRatingLabel` / `outOfLabel` (screen readers).
- **StepperCard:** tapping a step indicator shows that step. Local only: no event is dispatched.

### Fixed

- **RatingInput** now sends the rating: `rating_submitted` carries `{rating, maxStars}` in its
  event context. It used to send the event name only, so the agent never knew the score.
- **DataTable:** the table fills the width of its card (it hugged its columns) and still
  scrolls horizontally when the columns need more room.
- **README:** the StepperCard example used `initialStep`; the schema property is `currentStep`.

---

## [0.4.1] - 2026-09-25

### Fixed

- **README** — the "Getting started" and "Listening to events" snippets now compile with
  genui 0.10: `PromptBuilder.chat` takes `systemPromptFragments` (not `instructions`), and
  events are read from `SurfaceController.onSubmit` (there is no `controller.on<UserActionEvent>`).
  Added how to render a `Surface` and how to plug an LLM through `A2uiTransportAdapter`.
- **README** — `DataCatalog` also lists `Column` / `Row`; the example section mentions all 17
  components (was 12).
- **`CatalogEvents` dartdoc** — points to `SurfaceController.onSubmit`.

---

## [0.4.0] - 2026-09-25

### Changed

- **Requires `genui` `^0.10.3`** (was `^0.8.0`). genui 0.10 moved its A2UI protocol
  layer onto `package:a2ui_core`; the catalog-widget authoring API is unchanged, so
  every `CatalogItem` in this package works without modification.
- **Requires `json_schema_builder` `^0.1.7`** (was `^0.1.3`). genui 0.10 relies on
  `SchemaRegistry`, which older resolved versions did not provide, causing compile
  errors in apps with an existing lockfile.

### Fixed

- **Example `AiService`** no longer forwards `transport.incomingMessages` to
  `SurfaceController.handleMessage` a second time (`Conversation` already does it).
  Since genui 0.10 a duplicate `createSurface` for an active surface is an error.

---

## [0.3.0] - 2026-05-17

### Changed

- **`ActionFormWidget.dispatchEvent`** — signature changed from `void Function(String)` to
  `void Function(String, Map<String, String>)` so form field values are forwarded alongside
  the event name on submit.

---

## [0.2.2] - 2026-04-03

### Changed

- Adding the link of demo app to the README.md file.

## [0.2.1] - 2026-04-03

### Changed

- **`AiService` JSON parsing** — replaced the multi-strategy extraction pipeline
  (5 fallback strategies, 7 helper methods) with a single `_extractJsonObjectsFromContent`
  call using brace-counting. Validation now also checks for `createSurface` or
  `updateComponents` keys so non-A2UI JSON objects are silently skipped without
  extra repair attempts.
- **`AiService` truncation repair** — added trailing-brace repair inside
  `_extractJsonObjectsFromContent` so LLM-truncated JSON (unclosed `}`) is
  recovered gracefully before being dispatched to the transport.

### Fixed

- **`CHANGELOG.md` formatting** — corrected list marker from `+` to `-` in the
  `RatingInputWidget` half-star detection entry.

---

## [0.2.0] - 2026-04-03

### Added

- **`ListCard`** (`DataCatalog`) — a card containing a list of tappable rows with optional
  icon, subtitle, trailing text, dividers, and destructive flag (`red` error color).
- **`EmptyState`** (`DataCatalog`) — a centered empty-state view with title, description,
  icon, and an optional call-to-action button that dispatches a configurable event.
- **`SelectInput`** (`FormCatalog`) — a labelled dropdown for single-value selection;
  dispatches `<event>:<value>` on change.
- **`CheckboxGroup`** (`FormCatalog`) — a labeled multi-select checkbox list; dispatches
  `<event>:<csv_values>` on every change.
- **`SwitchGroup`** (`FormCatalog`) — a labeled list of on/off toggles with optional
  subtitles; dispatches `<event>:<value>:<on|off>` per toggle.
- **`CatalogEvents` additions** — `listItemTapped`, `emptyStateAction`,
  `optionSelected`, `selectionChanged`, `switchChanged` constants.
- **30 new widget tests** across 5 focused files for all new components.

---

## [0.1.0] - 2026-04-03

### Added

- **`CatalogEvents`** — typed constants for all widget-dispatched event names
  (`formSubmit`, `ratingSubmitted`, `searchQuery`, `stepNext`, `stepPrev`).
- **`GenUICatalog.itemNames`** — dynamic list of all registered component names.
- **`GenUICatalog.findItem(String name)`** — null-safe lookup of a `CatalogItem` by name.
- **System prompt auto-generation** — each sub-catalog now generates its
  `systemPromptFragments` from the live item list; adding a component updates
  the prompt automatically.
- **Truncation indicators** — `DataTableWidget` shows "Showing X of Y rows"
  when the 100-row limit is exceeded; `ChartCardWidget` shows "Showing X of Y
  datasets" when the 6-dataset limit is exceeded.
- **`totalRowCount` / `totalDatasetCount`** optional parameters on
  `DataTableWidget` and `ChartCardWidget` to drive the truncation indicator.
- **Accessibility (`Semantics`)** — all 12 widgets now carry meaningful screen-reader
  labels: KpiCard (metric + trend), StatusBadge (status text), RatingInput
  (slider with increment/decrement), StepperCard (step X of N), TimelineCard
  (per-event label), DataTable (table region), StatRow (value + label per card),
  ProfileCard (name + role + details), MediaCard (title + content + tags).
- **`parseHexColor` `fallback` parameter** — callers can now pass a theme-aware
  color (e.g. `Theme.of(context).colorScheme.primary`) instead of falling back to
  the hardcoded `Colors.blue`.
- **`itemNames` getter** on each sub-catalog (`DataCatalog`, `WorkflowCatalog`,
  `FormCatalog`, `MediaCatalog`).
- **76 widget and utility tests** split across 15 focused files under
  `test/utils/`, `test/widgets/`, and `test/items/`, with shared helpers in
  `test/helpers.dart`.

### Changed

- **Dark/light mode** — replaced all hardcoded `Colors.grey[X]` and `Colors.white`
  usages with `ColorScheme` semantic tokens (`onSurfaceVariant`, `outlineVariant`,
  `onPrimary`, `surfaceContainerHighest`, `primaryContainer`, `onPrimaryContainer`).
- **`icon_utils.dart`** — expanded from ~25 to 200+ icon mappings across
  categories: trends, people, finance, commerce, analytics, communication,
  navigation, status, actions, files, location, time, tech, settings, health,
  and more. Unknown names now fall back to `Icons.label_outline` instead of
  `Icons.circle`.
- **`ChartCardWidget._defaultColors`** is now `static const` — allocated once
  instead of on every build.
- **`StatRowWidget._limit`** is now a named constant; the `.take(4)` truncation
  moved from the item into the widget and produces a debug `assert` with an
  explanatory message.
- **`RatingInputWidget` half-star detection** — rewrote using per-star `SizedBox`
  - `Stack` with two transparent `GestureDetector` halves, replacing the broken
    `findRenderObject()` approximation.
- **`RatingInputWidget` keyboard/accessibility** — added `Semantics(slider: true)`
  with `onIncrease` / `onDecrease` callbacks so assistive technologies can
  increment and decrement the rating.
- **Sub-catalog system prompts** now include constraint details (row limits,
  dataset limits, accepted enum values) and are generated from live metadata
  rather than hardcoded strings.
- `pubspec.yaml` version corrected from `0.0.1` to `0.1.0`.

### Fixed

- `RatingInputWidget`: half-star gesture used the parent widget's `RenderBox`
  instead of the individual star's, causing incorrect star selection.
- `color_utils.dart`: fallback was always `Colors.blue` regardless of the app
  theme; callers can now provide a context-appropriate fallback.

## [0.0.1] - 2026-04-02

### Added

- Initial release of `genui_catalog`:
  - `DataCatalog`: KpiCard, DataTable, ChartCard, StatRow, Column, Row
  - `WorkflowCatalog`: TimelineCard, StatusBadge, StepperCard
  - `FormCatalog`: ActionForm, SearchBar, RatingInput
  - `MediaCatalog`: ProfileCard, MediaCard
- Utilities: `parseHexColor()`, `parseIconName()`
- Root helper: `GenUICatalog.all` and sub-catalog `asCatalog()` methods
- `CatalogItemContext` API compatibility with `genui ^0.8.0`
- Initial unit tests for `StatusBadge` and `ActionForm`
