# Proposal

## Why

In mix mode, a paste over a selection deleted the readonly tags in it, so the saved value lost them (#1797). Deleting, cutting or typing over the same selection keeps them.

## What Changes

- The selected readonly tags stay, right after the pasted text, where typed text leaves them too. The same for `addTags()` and `injectAtCaret()` over a selection.
- With `pasteAsTags`, such a tag counts for `maxTags` and for duplicates.
- A tag that the selection starts or ends in, as the mouse makes it, stays whole, and the pasted text goes beside it. Until now the tag lost a part of its shown text, and in WebKit the pasted text went into the tag and was not saved.
- After a paste right before a tag, Backspace in Firefox deletes the last pasted letter, not the tag, and a letter typed after a pasted line break stays on its line.

It works when the tests "#1797 ..." in `tests/mix-mode.spec.js` pass in the three engines. No mark is removed: none recorded this.

## Breaking changes

None.
