# filter-go

A small Mongo-style JSON filter language for Go. A filter is a JSON object that
maps field names to operator objects, for example `{"guest_id": {"$eq": "5"}}`.
One parser drives two backends: in-memory matching of Go values and SQL `WHERE`
generation. The package is standard-library only.

## Install

```sh
go get github.com/Eun/filter-go
```

```go
import filter "github.com/Eun/filter-go"
```

## Filter syntax

A filter is a JSON object whose keys are field names and whose values are
operator objects.

Comparison operators match a field against a scalar (string, number or
boolean): `$eq`, `$ieq` (case-insensitive equal), `$contains`, `$icontains`,
`$startswith`, `$endswith`.

Logical operators combine conditions on the same field: `$and`, `$or`, `$nor`
(each takes an array of operator objects) and `$not` (takes one operator
object). Several operators on one field, and several fields, are ANDed.

```json
{"guest_id": {"$eq": "5"}}
{"name": {"$startswith": "web-", "$endswith": "-01"}}
{"status": {"$or": [{"$eq": "running"}, {"$eq": "paused"}]}}
{"type": {"$not": {"$eq": "ct"}}}
```

## Backends

Both backends take a `FieldSpecMap`, which lists the filterable fields. Each
`FieldSpec` names the column (SQL) or JSON field (in-memory) and may restrict
the allowed operators (`AllowedOps`; empty means all). A filter that is
malformed, names an unknown field or uses a disallowed operator returns an
error wrapping `filter.ErrInvalidFilter`.

### `Match`: in-memory

`Match` filters a slice of any JSON-serializable values. Rows are rendered to
their JSON form, so filter field names match the JSON field names.

```go
fields := filter.FieldSpecMap{
    "status": {Column: "status"},
    "name":   {Column: "name"},
}
raw := `{"status": {"$eq": "running"}}`
rows, err := filter.Match(&raw, guests, fields)
```

### `BuildWhere`: SQL

`BuildWhere` returns a `WHERE` fragment (without the `WHERE` keyword) with `?`
placeholders and the matching bound arguments. Values are never interpolated
into the SQL.

```go
fields := filter.FieldSpecMap{
    "guest_id": filter.OnlyEq("guest_id"),
}
raw := `{"guest_id": {"$eq": "5"}}`
where, args, err := filter.BuildWhere(&raw, fields)
// where == "(guest_id = ?)", args == []any{"5"}
```

Lower-level pieces (`Tokenize`, `Walk`, `FieldMapper`, `Combiner`) are exported
if you want to build a backend of your own.

## Related

- [Eun/filter-js](https://github.com/Eun/filter-js): the JavaScript
  implementation of the same syntax. It documents its deliberate differences:
  an unknown operator is an error, validation happens before rows are
  evaluated, dotted paths are supported, and allow-lists are optional.

## Releases

Merged pull requests are categorised by label: `feat` (features), `fix` (bug
fixes) and `chore` (maintenance), plus `breaking` for breaking changes. Labels
are applied automatically from the pull request title prefix (`feat:`, `fix:`,
`chore:`) and can be set manually. [release-drafter](https://github.com/release-drafter/release-drafter)
keeps a draft release up to date with these changes and picks the next version.
Publishing a release is a manual step.

## License

[MIT](LICENSE)
