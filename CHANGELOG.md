## 0.12.0

- **New**: Bump `hegeltest` dependency to `^0.12.0`, bringing engine-guided `recursive()` and lazy `deferred()` generators (with depth/leaf limits, subtree-replacement shrinking, cycle detection, and retry rollback) to Flutter via `package:hegeltest_flutter/hegeltest_flutter.dart` and `package:hegeltest_flutter/generators.dart`.

## 0.11.0

- **Engine Upgrade**: Bump `hegeltest` dependency to `^0.11.0`, bringing `libhegel 0.53.2` (faster mutation shrinking) and compound span labels (`hegel_label_combine`) across nested collections, combinators, and composed Flutter generators.
- **Quality**: Remove package-wide `deprecated_member_use: ignore` from `analysis_options.yaml` in favor of line-level ignores on `package:flutter/material.dart` imports, minimize `material.dart` usage in `lib/src/` (`ThemeMode`, `MaterialApp`/`Material`/`ThemeData`), and update the `hegelFlutterWidgetTest` dartdoc snippet to `text()` and `package:flutter/widgets.dart`.

## 0.10.0

- **Engine Upgrade**: Upgraded `hegeltest` dependency to `^0.10.0` (`libhegel 0.53.1` with `@Native` code assets), bringing `durations()`, `tc.note()`, `RunErrorKind`, `StateRule.weight`, `StateInvariant.alwaysCheck`, `StateMachine.stepCount`, and clean 2-arg `runStateMachine(tc, machine)`.
- **Native Assets**: Removed the `.dart_tool/lib/` binary staging workaround (`ensureFlutterNativeAssets()`) and internal `implementation_imports`; `flutter test` now resolves `@Native` code assets out-of-the-box without requiring `HEGEL_LIBHEGEL_PATH`.
- **New**: Added 12 Flutter value generators (`colors()`, `offsets()`, `sizes()`, `edgeInsets()`, `boxConstraints()`, `borderRadii()`, `locales()`, `textDirections()`, `brightnesses()`, `themeModes()`, `textScalers()`, `alignments()`) and sub-path export `package:hegeltest_flutter/generators.dart`.
- **New**: Added stateful Flutter widget property testing (`WidgetStateMachine`, `WidgetStateRule`, `WidgetStateInvariant`, `hegelFlutterStatefulWidgetTest()`, `runHegelFlutterStatefulWidgetTest()`) with automatic step trace notes (`tc.note()`), widget tree isolation, framework exception capture, and pool support.
- **New**: Added accessibility guideline verification (`checkAccessibilityGuidelines()`, `kDefaultA11yGuidelines`, `AccessibilityViolationException`) and integrated optional `accessibilityGuidelines` checks into `hegelFlutterLayoutSweepTest()` and `hegelFlutterMonkeyTest()`.

## 0.9.1

- **New**: Add `runHegelFlutterWidgetTest()` standalone widget property runner returning a `RunResult`.
- **New**: Add `LayoutSweepConfig.validate()` to fail fast with `ArgumentError` on non-positive, non-finite, inverted, or empty sweep bounds and option lists.
- **New**: Add optional `Generator<String>? textGenerator` parameter to `hegelFlutterMonkeyTest()` for customizing `SemanticsAction.setText` inputs.
- **Fix**: Isolate widget `Element`, `State`, and `RenderObject` trees across property and shrinking iterations using `KeyedSubtree(key: UniqueKey())` in `hegelFlutterMonkeyTest()` and `hegelFlutterLayoutSweepTest()`, and `SizedBox.shrink(key: UniqueKey())` before each iteration in `hegelFlutterWidgetTest()`.
- **Fix**: Capture pending Flutter framework exceptions (`tester.takeException()`) in `hegelFlutterWidgetTest()` and after invariant callbacks in `hegelFlutterMonkeyTest()` and `hegelFlutterLayoutSweepTest()` so framework errors trigger property shrinking, and drain remaining exceptions in `finally`.
- **Fix**: Inject `MediaQuery` and `Directionality` inside `MaterialApp.builder` in `hegelFlutterLayoutSweepTest()` so routes, dialogs, and overlays inherit swept viewport sizes, text scales, brightness, and keyboard insets instead of being overwritten by `MaterialApp`'s root view query.
- **Fix**: Synchronize `tester.view.viewInsets` and `tester.platformDispatcher` overrides in `hegelFlutterLayoutSweepTest()` and reset all view/dispatcher overrides on teardown.
- **Fix**: Validate `steps >= 0` and check `tester.takeException()` immediately after the initial `pumpWidget` in `hegelFlutterMonkeyTest()`.
- **Fix**: Propagate `machine.tearDown()` failures in `hegelFlutterStatefulTest()` when the test body succeeded, and validate `HEGEL_SEED` as an integer.
- **Fix**: Automatically stage the bundled `libhegel` binary into `.dart_tool/lib/` atomically under `flutter test` so tests run out-of-the-box without requiring `HEGEL_LIBHEGEL_PATH`.

## 0.9.0

- **New**: Bump `hegeltest` dependency to `^0.9.0`, bringing `tc.classify()`, `tc.cover()`, `sampledWeighted()`, and `oneOfWeighted()` to Flutter
- **New**: Minimum distribution coverage assertions via `tc.cover()` with `InsufficientCoverageException` in Flutter tests
- **New**: Direct weighted sampling with `sampledWeighted()` and `oneOfWeighted()` combinators

## 0.8.0

- **New**: `hegelFlutterMonkeyTest()` — Accessibility/Semantics monkey fuzzing for Flutter widgets and entire apps
  - Traverses the active `SemanticsOwner` tree and discovers interactive accessibility nodes
  - Dispatches fuzzed actions (`tap`, `longPress`, `scroll`, `setText`, `increase`/`decrease`, `dismiss`)
  - Automatically shrinks failing action sequences to minimal reproducing steps with trace logs
  - Supports `allowedActions` filtering, `stepInvariant`, and `invariant` callbacks
- **New**: `hegelFlutterLayoutSweepTest()` — Comprehensive screen size and layout invariant sweep testing
  - Sweeps viewports across logical widths, heights, dynamic `TextScaler` font scales, LTR/RTL text directions, device pixel ratios, and keyboard insets
  - Automatically detects `RenderFlex overflowed` and framework layout errors
  - Shrinks breaking viewports and font scales to find minimal boundary failure conditions
  - Provides `LayoutSweepConfig`, `LayoutSample`, and `LayoutOverflowException` with automatic view size cleanup
- **New**: Re-export `SemanticsAction` from `package:flutter/rendering.dart` in barrel file

## 0.7.0

- **New**: Bump `hegeltest` dependency to `^0.8.0`, bringing persistent counterexample database caching to Flutter
- **New**: Automatic `.hegel/examples/` caching of failing counterexamples with instant replay on iteration 1
- **New**: Auto-derived `databaseKey` scoped to test descriptions across unit, widget, and stateful test runners
- **New**: Support `database: false` opt-out, `HEGEL_DATABASE=0` env var, and custom `databasePath` directory
- **Docs**: Comprehensive database documentation and CI caching configuration in README

## 0.6.0

- **New**: Bump `hegeltest` dependency to `^0.7.0`, bringing `tc.collect()` observation statistics API to Flutter
- **Example**: Update `example/main.dart` demonstrating `tc.collect()` in unit tests, widget configuration sweeps, and standalone runners
- **Docs**: Expand README with `tc.collect()` statistics distribution guidance and programmatic runner usage

## 0.5.1

- **New**: `example/main.dart` — complete examples for unit, widget, and stateful property testing
- **Docs**: Fix `strings()` generator typo to `text()` in README widget test example
- **Docs**: Add complete self-contained `CounterMachine` implementation in README
- **Docs**: Document `runHegelFlutterTest()` standalone runner in README

## 0.5.0

- **New**: `runHegelFlutterTest()` — standalone property runner returning `RunResult` without `test()` wrapper
- Bump `hegeltest` dependency to `^0.6.1`
- **Docs**: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, issue/PR templates

## 0.4.0

- **New**: `hegelFlutterWidgetTest()` — property-based testing for Flutter widgets

## 0.3.0

- **Breaking**: Minimum Dart SDK bumped to `>=3.10.0`, Flutter `>=3.38.0`
- Bump `hegeltest` dependency to `^0.5.0` (Native Assets integration)
- Native library now auto-resolved via Dart Build Hooks — no manual setup needed

## 0.2.0

- **New**: `hegelFlutterStatefulTest()` — stateful testing compatible with `flutter_test`
- Bump `hegeltest` dependency to `^0.4.0`
- Re-exports `StateMachine`, `StateRule`, `StateInvariant`, `Pool<T>` from hegeltest

## 0.1.0

- Initial release
- `hegelFlutterTest()` — property-based testing compatible with `flutter_test`
- Re-exports all generators and types from `package:hegeltest` v0.2.0
- Supported platforms: macOS arm64, Linux x64/arm64, Windows x64/arm64
