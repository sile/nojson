# Bug: An array element's value changes the indentation of the elements after it

## Summary

A value written through `JsonArrayFormatter::element()` can change the formatter
settings for the rest of the array. The element is indented by `indent()` and
then given the same `JsonFormatter` the array is using, so a nested
`json(|f| ...)` that sets `indent_size` to `0` leaves it at `0` once the value
is done, and every element after it is written without its line break. This
answers [20261221-feedback-233730](../closed/20261221-feedback-233730.md).

`JsonObjectFormatter::member()` already guards against this: it saves and
restores both settings around the value it writes. `element()` does not.

## Reproduction

```rust
let rows = [["a", "b"], ["c", "d"]];
let out = nojson::json(|f| {
    f.set_indent_size(2);
    f.set_spacing(true);
    f.object(|f| {
        f.member("rows", nojson::array(|f| {
            for row in &rows {
                f.element(nojson::json(|f| {
                    f.set_indent_size(0);
                    f.value(row)
                }))?;
            }
            Ok(())
        }))?;
        f.member("after", 1)
    })
});
println!("{out}");
```

## Observed behavior

```text
{
  "rows": [
    ["a", "b"], ["c", "d"]
  ],
  "after": 1
}
```

The line break after `],` is gone. The first row is indented, because
`element()` calls `indent()` before it writes the value and the setting is
still 2 at that point. The second row is written by an `element()` that reads
the setting the first row's value left behind, so no newline is written and
the rows share a line. The `after` member is right, because `member()` restores
what is around its value.

## Expected behavior

The value changes only the value. Its own output may be laid out any way it
likes -- that is what `set_indent_size()` on a nested formatter is for -- and
the array continues at the indentation it had. The reported output is the one
the doc example promises:

```text
{
  "rows": [
    ["a", "b"],
    ["c", "d"]
  ],
  "after": 1
}
```

## Notes

The fix belongs in `element()`, next to the `self.fmt.value(element)?` call:
save `indent_size` and `spacing` before it and restore both after, the way
`member()` does. `elements()` needs nothing of its own, since it goes through
`element()`.

Spacing leaks by the same route: a value that turns it on leaves spaces after
every later comma inside the array, because the comma and its space are written
by the next `element()` call from the array's settings.

`array()` and `object()` restore the settings around their callback, but that
is too late for the separators: the next element is written before the callback
returns. The restoration has to be in `element()` itself.

Nothing public changes; the settings are restored the same way `member()`
already does it.
