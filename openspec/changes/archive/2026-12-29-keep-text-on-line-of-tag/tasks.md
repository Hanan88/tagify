# Tasks

- [x] 1. Reproduce #1809 in the three engines, and type before an element in a plain `contenteditable`, with `<br>` and `\n`, with and without a zero-width space.
- [x] 2. Run 39 key sequences on the code before and after the fix, in the three engines, and read every difference.
- [x] 3. Blind outline by an agent that saw only the issue and the old code: the same two changes.
- [x] 4. Write the tests, and see them fail on the code before the fix (the one that loads `one\n[[a]] two` with the focus passes there: it guards what the fix would have changed).
- [x] 5. Fix `fixCaretBetweenTags()`, Enter in `onKeydown()`, and `onInputDOMChange()`.
- [x] 6. Correct `.agents/skills/tagify-internals/MIX-MODE.md`. The README describes none of this.
- [x] 7. First review, an agent with `tagify-review` and the ponytail review: a tag chosen from the list on a line that starts after a `\n` got no space, one test could not fail before the fix, and a limit in `design.md` was wrong. Fixed.
