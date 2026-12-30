# Ghi validation

Small, explicit input validation for Ghi. Package identity: `arm092/validation`.
Source namespace: `arm092.validation`. MIT licensed. No external dependencies,
reflection, struct tags, automatic conversion, or global state.

## Install

```sh
mojave add arm092/validation https://github.com/arm092/ghi-validation.git v0.2.1
```

Requires Ghi 1.0.0. When upgrading from v0.1.0, switch method calls to lowerCamelCase.

## Use

Create a new validator for each input. Checks accumulate violations in call
order and do not change the supplied values.

```ghi
import arm092.validation.Validator
import math "go:math"
import strings "go:strings"

check := new Validator()
check.requiredText("title", title)
check.textLength("title", title, 1, 200)
check.oneOf("status", status, []string{"open", "in_progress", "resolved"})
check.intRange("limit", limit, 1, 100)
check.intRange("offset", offset, 0, math.MaxInt)
if strings.ContainsRune(title, 0) {
    check.reject("title", "nul_character")
}

if !check.valid() {
    for _, violation := range check.errors() {
        println(violation.getField(), violation.getCode())
    }
}
```

The application decides how to map codes to messages, HTTP responses, or
localized text. An optional status filter can skip `oneOf` when its value is
empty. If the application wants trimmed titles, trim them explicitly before
these checks.

## Rules

| Method | Meaning | Violation codes |
| --- | --- | --- |
| `requiredText(field, value)` | Reject empty or Unicode-whitespace-only text. Does not trim the value. | `required` |
| `textLength(field, value, minimum, maximum)` | Inclusive Unicode code point length; rejects invalid UTF-8. | `min_length`, `max_length`, `invalid_utf8` |
| `oneOf(field, value, allowed)` | Exact, case-sensitive string membership. An empty value is allowed when explicitly present in `allowed`. | `one_of` |
| `intRange(field, value, minimum, maximum)` | Inclusive native `int` bounds, without conversion to floating point. | `min_value`, `max_value` |
| `numberRange(field, value, minimum, maximum)` | Inclusive finite `float64` bounds. Rejects NaN and infinities. | `min_value`, `max_value`, `invalid_number` |
| `reject(field, code)` | Add an explicit application-specific violation. | Caller-provided code |

`textLength` counts code points, not bytes or user-perceived grapheme clusters.
For example, `🙂` has length 1 and `e` followed by a combining accent has length
2. No Unicode normalization is performed. Length includes whitespace.
`requiredText` only checks emptiness; use `textLength` to validate UTF-8 too.

Rules are independent. Calling both `requiredText` and `textLength` may report
both `required` and `min_length` for one field. Repeated failures are retained,
including duplicate field/code pairs.

## Results and configuration errors

`valid()` reports whether there are no violations. `errors()` returns all
violations; `forField(field)` returns those for an exact field name. Both
return independent slices. A `Violation` exposes read-only `getField()` and
`getCode()` methods. Import `arm092.validation.Violation` when an explicit type
annotation is needed.

Invalid rule configuration throws `arm092.validation.ConfigError` instead of
adding a user-input violation. Field names must not be blank, text length bounds
must satisfy `0 <= minimum <= maximum`, range bounds must be ordered, floating
bounds must be finite, allowed values must not be empty, and custom codes must
not be blank. Catch this exception only when configuration is dynamic.

A validator is mutable and intended for one payload in one goroutine. Create
a new instance for the next payload; there is no shared registry or reset.

## Tests

```sh
ghi fmt --check .
ghi test -v .
```

Tests live under `tests/`. They cover Unicode and invalid UTF-8, inclusive
bounds, non-finite numbers, ordered aggregation, field grouping, snapshot
isolation, and invalid configuration.

Requires Mojave 1.0.0 and a compiler embedding Mojave 1.0.0 for named libraries.
