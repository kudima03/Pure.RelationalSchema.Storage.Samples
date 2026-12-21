# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0-preview.2.0.0] - 2026-12-21

### Changed

- **Breaking:** looking up a column a row does not have, or a table a schema
  data set does not hold, now throws `KeyNotFoundException` instead of
  `NotSupportedException` (for example `new EmptySchemaDataSet()[table]`).
  `ContainsKey` and `TryGetValue` are unchanged.
- **Breaking:** a `StoredSchemaDataSet` given two data sets for one table now
  throws `ArgumentException` on first use instead of `NotSupportedException`.
- **Breaking:** `Equals` and `==` of `InvariantCell`, `InvariantCellText` and
  `StoredSchemaDataSet` now throw `NotSupportedException` instead of returning
  `false`, because the Pure primitives and hash-keyed dictionaries they hold
  throw from `Equals`. Compare samples by structural hash
  (`CellHash`, `StoredSchemaDataSetHash`, …) with `SequenceEqual`.
- **Breaking:** structural hashes of every sample change, because
  `Pure.RelationalSchema.HashCodes` 4.0.0 computes different values. Recompute
  any hash you persisted; PostgreSQL object names derived from them change.
- Bumped `Pure.Collections.Generic` to 0.1.0-preview.4.0.0, `Pure.Primitives`
  to 4.1.0, `Pure.RelationalSchema.HashCodes` to 4.0.0,
  `Pure.RelationalSchema.Samples` to 0.1.0-preview.2.0.0 and
  `Pure.RelationalSchema.Storage.Abstractions` to 0.1.0-preview.4.3.0.

No public API changed; package validation against 0.1.0-preview.1.4.0 stays
green.

## [0.1.0-preview.1.4.0] - 2026-12-17

### Added

- The NuGet package now ships `README.md` (`PackageReadmeFile`).

### Changed

- Bumped `Pure.RelationalSchema.Storage.Abstractions` to 0.1.0-preview.4.2.0.

### Fixed

- Applications that resolved `Pure.RelationalSchema.Storage.Abstractions`
  0.1.0-preview.4.2.0 failed with `FileNotFoundException` on the first sample
  they touched, because the package was built against 0.1.0-preview.4.1.0, whose
  assembly version (1.0.0.0) differs from the one 4.2.0 ships (0.0.0.0). The
  package now builds against 4.2.0 and its net11.0 asset.

No public API changed; package validation against 0.1.0-preview.1.3.0 stays
green.

## [0.1.0-preview.1.3.0] - 2026-11-11

### Added

- Support for .NET 11 (net11.0 target framework).

### Changed

- Bumped `Pure.Collections.Generic` to 0.1.0-preview.3.1.0, `Pure.Primitives` to 3.8.0, `Pure.RelationalSchema.HashCodes` to 3.4.0 and `Pure.RelationalSchema.Samples` to 0.1.0-preview.1.2.0.

No public API changed; package validation against 0.1.0-preview.1.2.0 stays
green.

## [0.1.0-preview.1.2.0] - 2026-10-22

### Changed

- Bumped `Pure.RelationalSchema.Samples` to 0.1.0-preview.1.1.0.

No public API changed; package validation against 0.1.0-preview.1.1.0 stays
green.

## [0.1.0-preview.1.1.0] - 2026-10-22

### Changed

- Bumped `Pure.Primitives` to 3.7.0.

No public API changed; package validation against 0.1.0-preview.1.0.0 stays
green.

## [0.1.0-preview.1.0.0] - 2026-09-21

### Added

- `InvariantCellText`, a public `IString` that renders a value as the canonical,
  culture-independent text a stored cell holds — `True`/`False`, invariant
  round-trippable doubles, `yyyy-MM-dd`, `yyyy-MM-ddTHH:mm:ss`, `HH:mm:ss`,
  lowercase uuids and the empty string for NULL. It accepts either a
  `Pure.Primitives` value or a plain .NET one, so a consumer can build an
  expected value exactly the way the stored one was built.
- `InvariantCell`, the `ICell` over `InvariantCellText`, with the same overloads.
- A query-grade row family with a distinct value per row: six users, six orders,
  four products, four order items, four employees, four logins and four
  statuses, with deterministic ids `new Guid(seed, 0, 0, new byte[8])`.
- `LoginsTableDataSet` and `StatusesTableDataSet` over the new `logins` and
  `statuses` relations, and `AuditSchemaDataSet` and `RefsSchemaDataSet` over the
  new `audit` and `refs` schemas — two foreign keys crossing a schema boundary in
  opposite directions, on a uuid key and on a string key.
- `EmptyCellsUsersTableDataSet`, a home for the all-NULL `EmptyCellsUserRow`.
- `SchemaDataSetWithAmbiguousIds`, with `AmbiguousIdTableDataSet` and
  `AmbiguousIdLookupTableDataSet` — two joined relations both carrying columns
  named `id` and `name`, for entity-qualification tests.
- `UuidCasingSchemaDataSet` and `UuidCasingTableDataSet`, storing one logical
  uuid twice, once lowercase-hex and once uppercase-hex.
- `StoredTableDataSet(ITable, IEnumerable<IRow>)` and
  `StoredSchemaDataSet(ISchema, IEnumerable<IStoredTableDataSet>)`, the two
  samples that are not named singletons, for shapes no singleton can produce —
  a deliberately malformed row, or two data sets sharing one schema name.
- `Pure.RelationalSchema.Storage.Samples.Records`: plain .NET ground-truth
  mirrors (`UserRecord`/`UserRecords`, `OrderRecord`/`OrderRecords`, …) of every
  query-grade relation, so a consumer can compute an expected result without
  re-deriving it from the code under test.

### Changed

- **Breaking.** `DateCell`, `TimeCell` and `DateTimeCell` now render invariant
  text: `1990-01-15`, `09:30:00` and `2024-01-15T09:30:00` instead of
  `1/15/1990`, `9:30:0.0.0` and `1/15/2024 9:30:0.0.0`. The old text was
  culture-dependent and, for time and datetime, unparsable by any `TryParse`
  reader. `DoubleCell`, `IntCell`, `LongCell`, `BoolCell` and `UuidCell` now
  render through `InvariantCellText` as well; their text is unchanged.
- **Breaking.** `UserRow`, `OrderRow`, `ProductRow`, `OrderItemRow`,
  `EmployeeRow` and `EmptyCellsUserRow` are retargeted to the renamed, prefixed
  columns of `Pure.RelationalSchema.Samples` 0.1.0-preview.1.0.0 (`user_id`,
  `order_total`, `item_qty`, `employee_manager_id`, …) and now hold the first
  row of their relation's values rather than one value per shape.
- **Breaking.** `UsersTableDataSet` holds the six user rows instead of
  `UserRow` and `EmptyCellsUserRow`; `OrdersTableDataSet`,
  `ProductsTableDataSet`, `OrderItemsTableDataSet` and `EmployeesTableDataSet`
  hold their full row sets.
- **Breaking.** `SchemaDataSetWithForeignKeys` holds five tables (was two) and
  `FullSchemaDataSet` thirteen (was eleven).
- Bumped `Pure.RelationalSchema.Samples` to 0.1.0-preview.1.0.0.

No public type was removed or renamed, so package validation against
0.1.0-preview.0.1.0 stays green. Every `CellHash`, `RowHash`,
`StoredTableDataSetHash` and `StoredSchemaDataSetHash` above changes; consumers
pinning hashes must retake them.

## [0.1.0-preview.0.1.0] - 2026-09-21

### Added

- Cell samples for every primitive shape: `EmptyCell`, `TextCell`, `UuidCell`,
  `IntCell`, `LongCell`, `DoubleCell`, `BoolCell`, `DateCell`, `TimeCell`,
  `DateTimeCell`, `WhitespaceCell`, `UnicodeCell`.
- Row samples shaped for each table from `Pure.RelationalSchema.Samples`.
- Table data set samples pairing a table schema with zero or more rows,
  including empty variants.
- Schema data set samples graded from `EmptySchemaDataSet` to
  `FullSchemaDataSet`.

[0.1.0-preview.1.2.0]: https://github.com/kudima03/Pure.RelationalSchema.Storage.Samples/releases/tag/0.1.0-preview.1.2.0
[0.1.0-preview.1.1.0]: https://github.com/kudima03/Pure.RelationalSchema.Storage.Samples/releases/tag/0.1.0-preview.1.1.0
[0.1.0-preview.1.0.0]: https://github.com/kudima03/Pure.RelationalSchema.Storage.Samples/releases/tag/0.1.0-preview.1.0.0
[0.1.0-preview.0.1.0]: https://github.com/kudima03/Pure.RelationalSchema.Storage.Samples/releases/tag/0.1.0-preview.0.1.0
