# RFC: Let an object member choose its own indentation

## Summary

`JsonObjectFormatter` gains the same indentation accessors that
`JsonFormatter` already has, so a member can be written at an indentation of
its own without leaving the object callback. Nothing that works today changes:
the new methods only add a way to reach settings the callback could not reach
before, and every existing call site keeps its current meaning. This answers
[20261130-feedback-172718](../closed/20261130-feedback-172718.md).

## Motivation

An array can already write one of its elements on a single line while the
rest stay indented. The pattern is to hand that element a formatter of its
own that sets a different indent size:

```rust
f.set_indent_size(2);
f.set_spacing(true);
f.value([
    &vec![1] as &dyn nojson::DisplayJson,
    &nojson::json(|f| {
        f.set_indent_size(0);
        f.value(vec![2, 3])
    }),
]);
// [
//   [
//     1
//   ],
//   [2, 3]
// ]
```

This is a documented behavior with a regression test behind it. The same
trick does not exist for an object, because the callback of
`JsonFormatter::object()` receives a `JsonObjectFormatter` and that struct
exposes only `member()` and `members()`. Its `fmt` field holds the
`JsonFormatter`, but the field is private, so the callback has no handle on
the indent size, the spacing, or the inner formatter. The outer
`JsonFormatter` is borrowed for the duration of the callback, so it cannot be
reached from outside either.

The result is that one short member in an object cannot be written compactly
while its neighbours stay indented, and there is no way to fix it from inside
the callback. The author's only recourse is to abandon `object()` and write
the whole object through `inner_mut()`, managing commas and newlines by hand --
which throws away the thing the formatter exists for.

The asymmetry is the point: a reader who has written the array version above
reasonably expects the object version to work, and the library gives no hint
that it will not until the output comes out wrong.

## Design

`JsonObjectFormatter` gets the accessors `JsonArrayFormatter` and
`JsonFormatter` already imply, with the same names and signatures as on
`JsonFormatter`:

```rust
impl JsonObjectFormatter<'_, '_, '_> {
    pub fn get_indent_size(&self) -> usize;
    pub fn set_indent_size(&mut self, size: usize);
    pub fn get_spacing(&self) -> bool;
    pub fn set_spacing(&mut self, enable: bool);
    pub fn inner_mut(&mut self) -> &mut core::fmt::Formatter<'_>;
}
```

Each forwards to the wrapped `JsonFormatter`. `member()` needs no change: it
reads `self.fmt.indent_size` when it is called, so a callback that lowers the
size before a member and raises it after already writes that member at the
chosen indentation, with every later member back at the object's own.

The intended use is the one the array pattern already shows:

```rust
f.object(|f| {
    f.member("name", "cat")?;
    let indent = f.get_indent_size();
    f.set_indent_size(0);
    f.member("classes", ["body", "tail"])?;
    f.set_indent_size(indent);
    f.member("pixels", ["⬛⬜"])
})
```

`JsonArrayFormatter` deliberately does not get the same methods here. An
array element is written by `element()`, which indents before it writes the
value and nothing after, so a nested `json(|f| f.set_indent_size(0))` value
already reaches the formatter the element needs; an object member has the
same shape, but reaching its formatter meant leaving the object callback,
which is what these methods remove. Whether the array formatter should match
is left open below.

## Alternatives

**Keep the value-side pattern and document it.** The obvious answer is that
the array trick already covers objects, since `member()` takes any
`DisplayJson` and a `json(|f| f.set_indent_size(0))` value can be passed as
one. It does not cover the case: the value formatter changes the indent of
the value's own contents, while the indentation of the member's line -- the
newline and the spaces before the name -- is written by `member()` from the
object's settings. A short array passed this way is compact on the inside but
still starts on a line of its own, which is not what the request asks for.

**Make `member()` take an indent override.** A variant such as
`member_with_indent(name, value, indent)` states the intent at the call site
and needs no save-and-restore. It also makes the indent part of the member's
signature rather than a mode the callback is in, which is easy to lose track
of across several members. It is rejected because it duplicates every method
that takes a value (`member`, and later anything built on it) for one
parameter, while the settings-based form composes with the rest of the
formatter, including a caller that wants to change spacing at the same time.

**Let the callback take `&mut JsonFormatter` directly.** Passing the outer
formatter to the object callback would expose the settings without new
methods. It is rejected because the callback would then be able to write
outside its own object, and the type would no longer express that an object
callback writes members.

## Open questions

- Should `JsonArrayFormatter` get the same accessors, for symmetry? Nothing
  needs them today, since an element can already reach a formatter through a
  value. The answer that settles it is whether a caller turns up who wants to
  change spacing or indent for an element without wrapping the value -- if
  one does, the same five methods apply unchanged.
- Should `inner_mut()` be exposed on `JsonObjectFormatter` at all? It is the
  most dangerous of the five, since what it writes is unvalidated. It is
  included because `JsonFormatter::inner_mut()` already exists with the same
  caveat, and withholding it on the nested type would be an inconsistency a
  caller would hit. A reason to drop it would be a caller who used it to
  write malformed JSON; none is known.

## Outcome

<!-- NOKORI_TODO: the one section written later, when `nokori close` moves
this file. It stays empty while the RFC is open, this comment and all, and
the comment is deleted in the same edit that writes the section -- which is
the close, since `close` refuses a file whose outcome is still empty.

The sections above are written before the item moves: by the time `nokori
close` moves this file, they are written and their comments are gone.

Those sections may be rewritten as long as the item is open, as often as the
understanding changes. What they may not become is a description of work
already done.

Say whether the RFC was accepted or rejected, and why. When it is accepted,
name the change that implements it, or the item that does, if the work happens
somewhere else.

To refer to another item, link it:
[20261114-bug-empty-input](../closed/20261114-bug-empty-input.md). Link only an item
that is already closed: never link one that is still open, not even as
background. The rule is about this section and not the file: a closed item
may not cite an open one, while an open item may cite either, so a section
above this one may link an open item. Run `nokori explain references` for the
paths and the rule.

An accepted RFC can still be overturned later. Say so in the later item and
cite this one; do not edit this file afterwards to follow it.

Once this section is written, treat the file as closed: do not
edit any part of it again, and append nothing later. If something turns up
later, leave the file as it is and open a new item that cites this one and
acts on it.

Delete this comment in the same edit that writes the section, and commit both
together with the move. -->
