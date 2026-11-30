# Bug: A member's value changes the indentation of the members after it

## Summary

A value written through `JsonObjectFormatter::member()` can change the
formatter settings for the rest of the object. The value receives the same
`JsonFormatter` the object is using, so a nested `json(|f| ...)` that lowers
the indent size leaves it lowered once the value is done, and every member
after it is written at the wrong indentation. This answers
[20261130-feedback-172718](../closed/20261130-feedback-172718.md), which ran
into the same cause from another direction.

`JsonFormatter::array()` already guards against this, saving and restoring
both settings around its callback. `member()` does not.

## Reproduction

```rust
let out = nojson::json(|f| {
    f.set_indent_size(2);
    f.set_spacing(true);
    f.object(|f| {
        f.member("name", "cat")?;
        f.member(
            "classes",
            nojson::json(|f| {
                f.set_indent_size(0);
                f.value(["body", "tail"])
            }),
        )?;
        f.member("pixels", ["x"])
    })
});
println!("{out}");
```

The nested `json()` is the documented way to give one value a layout of its
own; the array side shows exactly this pattern working.

## Observed behavior

```text
{
  "name": "cat",
  "classes": ["body", "tail"], "pixels": ["x"]
}
```

`pixels` is written on the same line as `classes`, with a single space
after the comma, because the indent size is still 0 when `member()` writes
it. The closing brace is correct, since `object()` restores the settings
itself before writing it.

The same snippet with a value that does not touch the settings produces all
three members on their own lines, so the cause is the value's call and not
the surrounding object.

The settings are also what `member()` reads for its own line: it calls
`indent()` before writing the name, so a leaked indent size moves the
following member's line as well as its contents.

## Expected behavior

The value changes only the value. Its own output may be laid out any way it
likes -- that is what `set_indent_size()` on a nested formatter is for --
and the object continues at the indentation it had.

The documented contract says so in two places. `JsonFormatter::set_indent_size()`
notes that "this setting only affects the current and higher indentation
levels", and the sibling case in the same module, `JsonFormatter::array()`,
restores the saved settings after its callback:

```rust
let indent_size = self.indent_size;
let spacing = self.spacing;
self.level += 1;
let mut array = JsonArrayFormatter { fmt: self, empty: true };
f(&mut array)?;
let empty = array.empty;
self.level -= 1;
self.indent_size = indent_size;
self.spacing = spacing;
```

An array element cannot change the settings of the elements after it, and
an object member should not be able to either.

## Notes

The fix belongs in `member()`, next to the `self.fmt.value(value)?` call: save
`indent_size` and `spacing` before it and restore both after, the way `array()`
does. `members()` needs nothing of its own, since it goes through `member()`.

Restoring only `indent_size` is not enough. `spacing` has the same leak, and a
value that turns it on leaves spaces after every later comma.

A caller could save and restore the settings itself around the `member()` call,
but the settings are not reachable from inside an object callback, which is why
the leak cannot be worked around from the outside. Making them reachable would
be new public API and is not what this report is about: `member()` already
promises to write one member, and the leak is a break of that promise.

A change that let a member choose its own line indentation would be a different
contract and so an `rfc`, not this bug. The report behind this one was opened
as such a proposal and the cause turned out to be here instead; that proposal
is closed as no longer needed.

## Outcome

<!-- NOKORI_TODO: the one section written later, when `nokori close` moves
this file. It stays empty while the bug is open, this comment and all, and
the comment is deleted in the same edit that writes the section -- which is
the close, since `close` refuses a file whose outcome is still empty.

The sections above are written before the item moves: by the time `nokori
close` moves this file, they are written and their comments are gone.

Those sections may be rewritten as long as the item is open, as often as the
understanding changes. What they may not become is a description of work
already done.

Say what actually happened, and name the change that fixed it; link the
commit or pull request when there is one.

To refer to another item, link it:
[20261114-bug-empty-input](../closed/20261114-bug-empty-input.md). Link only an item
that is already closed: never link one that is still open, not even as
background. The rule is about this section and not the file: a closed item
may not cite an open one, while an open item may cite either, so a section
above this one may link an open item. Run `nokori explain references` for the
paths and the rule.

When the fix differs from what the sections above expected, say so here rather
than editing them: those sections record what was thought while the bug was
open, and rewriting them erases the very difference that is worth knowing.

Once this section is written, treat the file as closed: do not
edit any part of it again, and append nothing later. If something turns up
later -- most of all, if this turns out not to have been a bug -- leave the
file as it is and open a new item (an RFC or another bug) that cites this one
and acts on it.

Delete this comment in the same edit that writes the section, and commit both
together with the move. -->
