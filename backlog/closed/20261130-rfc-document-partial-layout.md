# RFC: Document per-value layout on `set_indent_size()`

## Summary

`set_indent_size()` on a nested `json(|f| ...)` is the only way to lay out one
member or element differently from its siblings, and the crate documents it
nowhere. This RFC adds that pattern as an example on
`JsonFormatter::set_indent_size()`, where the setting is introduced. No other
doc entry changes and no API is added.

## Motivation

A caller asked how to write some object members on one line and the rest
indented. The answer is three lines of code with the existing API:

```rust
let out = nojson::json(|f| {
    f.set_indent_size(2);
    f.object(|f| {
        f.member("name", "Alice")?;
        f.member("tags", nojson::json(|f| {
            f.set_indent_size(0);
            f.value(["admin", "ops"])
        }))?;
        f.member("active", true)
    })
});
```

It was not written down, so the caller proposed new public methods for
changing the settings from inside an object callback, and the proposal was
written up as an RFC before the existing pattern was found. The search for
that pattern also turned up a real bug, which is fixed. What is left is that
a reader who wants this looks at the API and sees nothing about it.

`set_indent_size()`'s doc is one sentence of note -- "this setting only
affects the current and higher indentation levels" -- plus a paragraph about
very large values. That note reads as a restriction, which is what it is when
read from inside a running formatter, and not as the means to get a layout
for one value, which is what it means from outside one. The method says
nothing about the nested `json()` that can exercise it.

There is a test for the array half (`tests/test_format.rs`, "element"), so
the behavior is pinned. Only the documentation is missing, and a test is not
a place a user looks.

## Design

One added `# Examples` section on `JsonFormatter::set_indent_size()` in
`src/format.rs`.

### The example

The doctest is the snippet from the Motivation, with the output asserted. It
shows three things at once, and that is why it belongs on this method rather
than deeper down: the outer `set_indent_size(2)`, the nested `json()` whose
`set_indent_size(0)` applies to one value, and the members after it that keep
the outer setting. None of those can be shown by pointing at `member()`,
because the setting is changed on a formatter that `member()` never sees.

The example works because `value()` hands the value the same `JsonFormatter`
the object is using, so the nested `json()` starts with the outer indent size
and level and overrides only what it sets. Say that in the prose above the
code: it is the reason the nested call needs nothing but `set_indent_size(0)`
to produce a one-line value, and the reason the members after it need nothing
at all.

### The vocabulary

The module's existing examples use `"name": "Alice"` and `"active": true`,
so the section keeps them and adds one field for the value that gets its own
layout. That field holds a short list, so `"tags"` and a two-element array of
strings -- the house style for examples is ordinary data whose types are
obvious from the literal. `tests/test_format.rs`'s cases that cover the same
behavior use invented names (`classes`, `pixels`) from the bug report; they
change to the same three fields, so the test and the doc read as one example
rather than two.

### What is not changed

`JsonObjectFormatter::member()`, `JsonArrayFormatter::element()`,
`JsonFormatter::set_spacing()`, `README.md`, and `skills/nojson/SKILL.md` are
left alone. `member()` is where the question is asked, but the answer is a
call on a different type: linking from `member()` to `set_indent_size()` would
make `member()` point at something it does not do, and every collection method
would need its own copy of the same pointer. A user looking for a layout gets
there by reading the setters, which is where the setters' own doc takes them.

## Alternatives

Put the example on `JsonObjectFormatter::member()` instead. This is where a
caller asks the question, and it is the stronger location on that argument
alone. It reads wrong, though: `member()` takes the value and writes it, and
never touches the indent size, so an example that changes the settings is
showing something `member()` does not have. A reader who lands there looking
for how to control a value's layout is sent to another type either way, and
the setter is the one they will need to call.

Put the example on both `member()` and `element()` as well, copying it. This
puts the answer exactly where the question is asked. It also copies a 14-line
example three times, and the copies drift apart as soon as one is edited; the
crate doc already carries a paired example in `lib.rs` and `README.md` and
that pair is the thing to avoid repeating.

Put the example in the `format` module's documentation. This would give the
pattern a home that both `member()` and `element()` can link to without either
one hosting it. It is not possible as the crate stands: `src/lib.rs` declares
`mod format;`, not `pub mod format;`, so the module has no rendered docs at
all and nothing added to it reaches a reader.

Add a `docs/` Markdown guide and expose it as a `docs::*` module, the way
`../noprop` does with `include_str!`. noprop's `recipes.md` runs to 60 KB of
task-oriented material that has no single API home; nojson's individual types
and methods already carry their own documentation in detail, and this pattern
is the only composition found that is not written down anywhere. A guide
module would hold one example and one sentence about what a value inherits --
and that sentence belongs next to the setting it describes, where the reader
is already looking.

Add accessor methods that let a callback change the settings from inside the
object. Rejected already: the pattern needs no new API, and the earlier
proposal closed once the bug was identified as the real cause.

## Open questions

**Does the example need the output asserted?** The method's own doc has no
`# Examples` section today, and every other example in the module asserts its
output. Expected answer: yes, since the point of the example is that the
members after the nested one keep the outer indentation, and that is only
visible in the output. Settled by writing it and checking that
`cargo test --doc` runs it.

**Should `set_spacing()` get the same treatment?** It has the identical note
and the identical gap. Expected answer: no, for now. Spacing has no per-value
use case behind it, and adding one example per setter doubles the doc without
a reader having asked. Settled by leaving it and seeing whether the
`set_indent_size()` example needs to mention spacing to be correct -- if it
does, the sentence goes in and not a second example.

**Should the doc warn that `json(...).to_string()` formats from the default
settings, while a nested `json()` inherits the outer ones?** The two look
alike and the difference is easy to trip over, since `std::fmt::Display` on
the returned value builds a fresh `JsonFormatter` and the shared `self` in
`value()` does not. Expected answer: no, not here. The inheritance is what the
example and its sentence describe; the `Display` path is a different trait with
a different job, and explaining it under a setter would turn one method's doc
into a guide to which trait to use. If it turns out to mislead readers in
practice, it is a question about the crate doc, not about this method.

## Outcome

Accepted and implemented as designed in #55
(https://github.com/sile/nojson/pull/55), with one addition the design did not
plan for: the example calls `set_spacing(true)`, because the module's default
spacing is `false` and the output shown is the spaced style the rest of the
doc examples use. The open question about `set_spacing()` settled on the
"sentence, not a second example" branch -- it is a call inside the one
example, not a section of its own.

All three open questions closed as expected. The output is asserted and runs
under `cargo test --doc`; `set_spacing()` got no example of its own; the
`json(...).to_string()` difference is not mentioned.
