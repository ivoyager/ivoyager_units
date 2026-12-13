# Changelog

This file documents changes to [ivoyager_units](https://github.com/ivoyager/ivoyager_units).

File format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [v0.2.3] - 2026-12-13

Released using Godot 4.8.

### Added
* The IVUnits template declares, in `AUTOMATION_USER_PROPERTIES`, the unit constants an automation client, a user's assistant included, reads to convert to and from internal units.
* German translation: a `de` column in `units_numbers_text.csv`.
* IVQFormat.metric_number() formats a unitless number with an SI prefix ("55.5k", "999µ"), skipping "m" by default.

### Changed
* Rewrote IVQFormat.number(), now ~20% faster; it rounds half away from zero and shows digits past 17 as zeros.

### Removed
* Unused text keys `TXT_DEG`, `TXT_DEG_C`, `TXT_DEG_F`, `TXT_DEG_PER_CENTURY`, `TXT_DEG_PER_DAY`, `TXT_DEG_PER_YEAR` and `TXT_ROLL` from `units_numbers_text.csv`.

### Fixed
* IVQFormat.number() no longer leaves a trailing "." ("100.", "1000."), returns "INF" or "-INF" for infinite x, and no longer shows very small MIN_PRECISION or PRECISION numbers as all zeros.
* IVQFormat.prefixed_unit() and named_number() move to the next prefix or name whenever the number would show as 1000 at the given precision ("1000.0 W" is now "1.0000 kW", and "0.9996 Billion" is "999.6 Million"), and show infinite x as "INF".
* IVQFormat's class doc misnamed the plugin's English translation file, `text/units_numbers_text.en.translation`.
* English text for `TXT_DEGREES_PER_CENTURY` read "Per Century" and for `TXT_MILIMETERS` "Milimeters".


## [v0.1.2] - 2025-06-29

Released using Godot 4.7.

### Added
* Degree (°) symbol for angle and temperature units.

### Changed
* Completed doc comments in all files.


## [v0.1.1] - 2026-02-09

Released using Godot 4.6.

### Added
* IVQFormat.separate_thousands()


## [v0.1] - 2025-12-13

Beta release!

Released using Godot 4.5.1.

### Added
* New units to unit_multipliers, including percent (displays as x%), ppm and ppb.
* New NumberType formats MIN_PRECISION and DYNAMIC_PRECISION.

### Changed
* [API breaking] Reworked dynamic_unit() so that projects can add new dynamic Callables.
* [API breaking] Extensive changes to API in IVQConvert and IVQFormat.
* Most IVQFormat functions return "NAN" when x arg is NAN.

### Fixed
* Fixed some cases of IVQFormat over-precision display due to base-10 calculation imprecisions and rounding.

## [v0.0.4] - 2025-06-12

Released using Godot 4.4.1.

### Changed
* Display approximate value with prepend "~" when precision == 0. E.g., "~1 km".

### Fixed
* Scientific notation exponent no longer shows ".0". This was causeded by Godot str(float) change.

## [v0.0.3] - 2025-03-31

Released using Godot 4.4.

### Changed
* File comments/class docs.

## [v0.0.2] - 2025-03-20

Released using Godot 4.4.

### Changed
* [API breaking] Typed all dictionaries.

## v0.0.1 - 2025-01-07

Released using Godot 4.3.

This plugin resulted from splitting the now-depreciated [Table Importer](https://github.com/ivoyager/ivoyager_table_importer) (v0.0.9) into two plugins: [Tables](https://github.com/ivoyager/ivoyager_tables) (v0.0.1) and [Units](https://github.com/ivoyager/ivoyager_units) (v0.0.1).

[v0.2.3]: https://github.com/ivoyager/ivoyager_units/compare/v0.1.2...v0.2.3
[v0.1.2]: https://github.com/ivoyager/ivoyager_units/compare/v0.1.1...v0.1.2
[v0.1.1]: https://github.com/ivoyager/ivoyager_units/compare/v0.1...v0.1.1
[v0.1]: https://github.com/ivoyager/ivoyager_units/compare/v0.0.4...v0.1
[v0.0.4]: https://github.com/ivoyager/ivoyager_units/compare/v0.0.3...v0.0.4
[v0.0.3]: https://github.com/ivoyager/ivoyager_units/compare/v0.0.2...v0.0.3
[v0.0.2]: https://github.com/ivoyager/ivoyager_units/compare/v0.0.1...v0.0.2
