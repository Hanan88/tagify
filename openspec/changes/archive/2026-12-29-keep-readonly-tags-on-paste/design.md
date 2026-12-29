# Design

## Cause

`injectAtCaret()` in `helpers.js` deletes the range. The method of the same name then rebuilds `value` from the DOM, so `onMixTagsInput()`, which puts deleted readonly tags back, finds none missing.

## Decision

- The helper takes the content out with `extractContents()` in the place of `deleteContents()`, and puts the readonly tags among it back after the new content: the same elements, with their data. Every insert goes through this helper, also a paste whose `beforePaste` resolves after the focus moved.
- `onPaste()` leaves a tag that the range starts or ends in out of it, with the code that Enter had for this (#1805), now `getRangeBetweenTags()` in `helpers.js`. It returns a new range: in Firefox, a copy of the selection still deletes the text inside the tag after its end was moved before the tag.

An independent outline, made from the issue alone, came to the same change of the helper and of `pasteAsTags`. The first version here moved the tags out of the range before the deletion, in twice the lines. `getRangeBetweenTags()` is not in the outline: without it the pasted text is lost in WebKit.

The readonly tag that stays is right after the caret, where the next key went wrong. `placeCaretAfterInsert()` now handles both cases, also for a paste right before any other tag:

- The caret goes in the inserted text, not between it and the tag: there, Backspace in Firefox deleted the tag, not the last letter.
- When the inserted text ends with a line break, a zero-width space follows it. Without one, the next letter landed on the line before in Chromium and WebKit, and with the caret in the text Chromium lost it.

A refused readonly tag is not in `value` and goes, as when typing over it.

## Rejected

- Not rebuilding `value` in the method `injectAtCaret()`, so that `onMixTagsInput()` puts the tags back: a program's call and `addTags()` would leave `value` wrong, a paste over other tags would fire `remove`, and `pasteAsTags` and a late `beforePaste` would still lose the tag.
- `execCommand`, as Enter does: undo would bring the text back, but undo after a paste is off today, since a script inserts the text. The issue does not ask for it.

## Limits

- Several readonly tags end up together after the pasted text, as after typing.
- After pasted text that ends with a line break, right before a tag, the first Backspace only takes the zero-width space, as between two tags.
- A program that injects a `<br>` node over a selection with a readonly tag gets the caret before the line break, not after it: `onInputDOMChange()` puts a text in the place of the `<br>`. A string with `\n` works.
- `addTags()` and `injectAtCaret()` over a selection that ends inside a tag still take a part of its shown text, as before.
