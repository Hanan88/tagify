# Design

## Cause

The browsers' own fault. In a plain `contenteditable` with a line break (`<br>` or `\n`) right before an element that cannot be edited, there is no text for the caret to stand in. Chromium and WebKit put typed text before the line break, or Chromium loses it. Firefox replaces the line break. With a zero-width space before the element, all three put the text on its line.

## Decision

Tagify already keeps such a space before a first tag and between tags. Now also before a tag that starts a line:

- `fixCaretBetweenTags()`, which runs after a load and after each edit, also looks for a `\n` before the tag. `onInputDOMChange()` calls it for each tag that is added, instead of its own copy of the check, so a tag chosen from the list on such a line gets the space too.
- Enter calls `keepPlaceBeforeTag()`, as Enter over a selection does (#1805). The caret stays before the space, so one Backspace takes the line break back.

`fixCaretBetweenTags()` no longer moves the caret. It did so for a load while the field has the focus, and with this change the caret would have jumped to the last line that starts with a tag. The caret works before the space, so nothing needs the move.

## Rejected

- Adding the space only when text is typed (`beforeinput`): WebKit has by then moved the caret to the line before, and nothing tells the two places apart.
- `execCommand('insertLineBreak')` for every Enter: undo would then take back a plain Enter too, which `undo-and-redo` settles otherwise.

## Limits

- With the caret between the space and the tag (after a click or ArrowLeft there), the first Backspace only passes the space, and the second one removes the line break. The same happens before a first tag and between two tags. Before this change that Backspace deleted the last letter of the line above in Chromium and WebKit, and the line break in Firefox.
- After a line break is pasted right before a tag, WebKit still puts the next letter on the line before: the caret is placed before the tag gets its space. The change for #1797 (PR #1824) covers it in `placeCaretAfterInsert()`.
- A `<br>` that a program puts before a tag that is already there, as with `injectAtCaret()`, gets no space. A `\n` gets it at the next edit.
