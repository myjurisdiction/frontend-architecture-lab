I read the [Lexical — History](https://lexical.dev/docs/concepts/history?utm_source=chatgpt.com) article.

For your senior frontend interviews, the most important concept is Undo Coalescing — how an editor decides which user actions should be grouped into a single undo operation.

The article focuses primarily on the UX and architectural decisions behind undo/redo, rather than the implementation APIs.

## 1. Important concepts to learn

| Concept                     | Priority   | What to understand                                   |
| --------------------------- | ---------- | ---------------------------------------------------- |
| Undo/redo history           | Must know  | How previous EditorState snapshots support undo/redo |
| Undo coalescing             | Must know  | Grouping multiple edits into one logical operation   |
| History boundaries          | Must know  | When to create a new undo entry                      |
| Selection and focus changes | Important  | Why cursor movement interrupts typing groups         |
| IME composition             | Important  | How intermediate character input is grouped          |
| Memory management           | Important  | History depth, snapshot sharing and merge delays     |
| Collaborative history       | Understand | How remote changes complicate undo/redo              |

## 2. Undo Coalescing — Most important

Imagine a user types:

`Hello World`

Without coalescing, every character could create a separate undo entry, requiring 11 undo operations.

With coalescing, continuous typing is grouped into a single logical history operation.

Example: Grouping typing into undo operations

Continuous typing

One undo entry

H

e

l

l

o

·

W

o

r

l

d

Ctrl+Z → Undo the whole grouped typing operation

The article identifies three operations that can be treated as continuous editing:

- Forward typing.
- Backspace deletion.
- Forward deletion.

Whether switching between these operations breaks the group is a UX decision.

Interview takeaway: Undo history should track meaningful editing operations, not blindly create a snapshot for every keystroke.

## 3. History boundaries — When should coalescing stop?

This is the most valuable part of the article.

| User action                    | Expected behavior                                    |
| ------------------------------ | ---------------------------------------------------- |
| Continuous typing              | Merge edits                                          |
| Brief pause between keystrokes | Usually continue merging within a configured window  |
| Long pause                     | Create a new history boundary                        |
| Press Enter                    | Usually end the current typing group                 |
| Shift+Enter                    | May preserve the typing group                        |
| Move cursor using arrow keys   | End the current group                                |
| Change selection               | End the current group                                |
| Paste text                     | Separate undoable operation                          |
| Move focus outside the editor  | End the current group                                |
| Autocorrect substitution       | Typically starts a new group                         |
| IME composition                | Group intermediate composition changes appropriately |

An interesting example: If you select `Hello` and type `World`, the replacement and subsequent continuous typing should generally belong to one undoable action. Undo should restore the original selected content.

The author also compares how Google Docs and Quip approach grouping, showing that there is no universally correct grouping policy.

## 4. IME composition and history

This connects to the IME concept you studied earlier.

Consider typing Japanese characters:

1. IME composition starts.
2. The user enters intermediate characters.
3. The IME repeatedly updates the composed text.
4. The user confirms the final characters.

Lexical needs to avoid creating an undo entry for every intermediate composition change.

The article recommends starting a new history grouping when composition begins, while coalescing intermediate replacements.

Whether the completed composition is grouped with subsequent typing depends on the editor's UX policy.

## 5. Memory optimization — Important for system design

Lexical's HistoryExtension stores EditorState snapshots for undo history.

The article highlights two settings.

| Setting    | Meaning                                               |
| ---------- | ----------------------------------------------------- |
| `maxDepth` | Maximum number of undo entries retained               |
| `delay`    | Time window during which eligible edits may be merged |

The current documented defaults are:

- `maxDepth: null` — Unbounded history.
- `delay: 300ms` — Default merge window.

For a long-running editor, the documentation suggests considering a finite limit such as 100 undo entries and a longer merge delay such as 500–1000 ms.

Why aren't snapshots prohibitively expensive?

Lexical uses immutable EditorState snapshots with copy-on-write structural sharing. Unchanged nodes can be shared across snapshots, which reduces memory usage compared with deep-copying the entire document for every edit.

However, every history entry still consumes some memory, so unbounded history can become expensive in long-lived editing sessions.

## 6. How Undo/Redo works conceptually

This is useful architectural background, although the article doesn't deeply explain the two-stack implementation.

A conventional editor history model maintains:

- Undo stack: Previous states or operations.
- Redo stack: States or operations that were undone.
- Current state: The active document state.

When the user performs an undo, the editor restores the previous logical state and makes the undone change available for redo.

When the user makes a new edit after undoing, the redo branch is generally cleared.

For Lexical, immutable EditorState snapshots make it possible to restore previous document states efficiently. History logic also needs to account for selection and grouping.

## 7. Final interview takeaway

Remember these five points:

1. Undo coalescing: Group related edits into meaningful operations.
2. History boundaries: Use typing continuity, time gaps, selection changes, focus changes and operation type to determine grouping.
3. IME support: Treat intermediate composition changes as part of a logical input operation.
4. Efficient history: Use immutable snapshots with structural sharing, and consider limiting history depth.
5. Collaborative editing: Undoing local changes without undoing remote users' edits requires more sophisticated history management.

### Likely senior-level interview question

"How would you implement undo/redo for a rich text editor, and how would you prevent every keystroke from becoming a separate history entry?"

A strong answer:

> I would maintain undo and redo history using document snapshots or reversible operations. For continuous typing, I would use an undo-coalescing algorithm to merge related changes based on operation type, elapsed time and cursor continuity.
>
> I would create new history boundaries for events such as paste, paragraph changes and selection movements. For efficient storage, I'd prefer structurally shared immutable snapshots and limit the history depth for long-running editing sessions.
>
> I'd also handle IME composition carefully so intermediate text replacements don't become separate undo operations.

My recommendation: You're ready to stop studying Lexical's core concepts. You now have the foundation to explain its document model, selection, state updates, commands, plugins, transforms and undo/redo.

The next productive step is to practice explaining the end-to-end architecture of a rich text editor, including autosave, copy-paste, custom nodes, performance and failure scenarios.

**Question** : What is copy-on-write ?

Copy-on-Write (CoW) is an optimization technique where multiple versions of data share the same objects until one of those objects needs to be modified.

Instead of copying the entire data structure, we only copy the parts that change.

## 1. Example: Lexical EditorState

Imagine your document contains three paragraphs:

State 1 — Before editing

All three nodes belong to the original immutable state.

State 2 — User edits Paragraph B

What happened?

1. Lexical starts with an immutable EditorState.
2. When the user edits Paragraph B, Lexical creates a pending state.
3. Unchanged nodes A and C are shared between the two states.
4. The modified node is cloned into a writable version.
5. Once committed, the pending state becomes the new immutable EditorState.

The old snapshot still contains the original Paragraph B.

## 2. Why is this useful for undo/redo?

Without Copy-on-Write:

- Every keystroke could require copying the entire document.
- A document with 10,000 nodes would be expensive to duplicate repeatedly.
- Maintaining hundreds of undo snapshots could consume substantial memory.

With Copy-on-Write:

- Unchanged nodes are shared across snapshots.
- Only modified nodes need new versions.
- Previous document states remain available for history.
- Memory consumption and copying overhead are reduced.

An important detail: Lexical also maintains state containers and bookkeeping, so the work isn't literally limited to copying one node. But it avoids deep-copying every document node.

## 3. How is it different from a normal deep copy?

| Deep copy                                          | Copy-on-Write                           |
| -------------------------------------------------- | --------------------------------------- |
| Copies all objects immediately                     | Copies objects only when modified       |
| More initial copying                               | Less unnecessary copying                |
| Every snapshot owns independent objects            | Snapshots share unchanged objects       |
| Higher memory usage for mostly unchanged documents | Efficient for versioned document states |

## Final interview takeaway

Copy-on-Write allows Lexical to maintain multiple immutable EditorState snapshots efficiently by sharing unchanged nodes and cloning only the nodes that need modification.

This makes its architecture particularly suitable for undo/redo, because previous document states can remain intact without requiring a complete deep copy after every edit.

One distinction worth remembering: Copy-on-Write is a memory-sharing strategy, while immutability is the guarantee that previously committed snapshots won't change. Lexical uses them together.
