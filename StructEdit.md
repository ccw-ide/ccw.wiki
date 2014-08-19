This document is a proposal for a more strict structedit. The term structedit is used instead of paredit because it does not try to emulate paredit.

In examples, vertical bars `|` are used to delimit selection, a double vertical bar `||` at one end of a selection indicates that the cursor is at this position.

An editor with structedit is modal: it's either in normal mode or in struct mode.

The transition from normal mode to struct mode happens when a command establishes a structural selection. For example, just typing an opening parentheses won't trigger struct mode but typing an open parenthesis to wrap the current selection will switch to struct mode (chances are that in that you are already in struct mode unless the selection has been done with the pointer or character by character).

The transition from struct mode to normal mode happens when the user enters text or performs a text-altering non-struct command (eg paste).

The biggest difference between normal mode and struct mode is the behaviour of the arrow keys. Here is how left works in struct mode.

# Without modifier keys
## Left/right: traversing leaves and insertion points

```
(a |b|| c) -(left)> (a ||b| c) -(left)> (a | b c) -(left)> (||a| b c)
-(left)> (| a b c) -(left)> | (a b c)
```

This sequence of lefts demonstrates several behaviours:
* `(a |b|| c) -(left)> (a ||b| c)` when the cursor is at the right end, it moves to the left end and the selection remains otherwise untouched,
* `(a ||b| c) -(left)> (a | b c)` the selection is collapsed and the cursor set at an *insertion point* between the two siblings
* `(a | b c) -(left)> (||a| b c)` the extra space previously inserted is removed and the next sibling is sleected with the cursor on the left end

right works in a symmetric manner.

## Ascending the hierarchy: up
up performs expand-up (which is usually mapped to `[CTRL/CMD][SHIFT][UP]`):

```
(a b| c) -(up)> (a |b|| c) -(up)> (|a b c||) -(up)> |(a b c)||
```
## TBD: down
down performs TBD (rewind selection history? select children?)

# With Shift
## Expand/shrink selection: left/right
## TBD: up/down

# With Cmd
## Move selected nodes: left/right
```
(a b ||c|) -> (a ||c| b) -> (||c| a b) -> ||c| (a b)
(a ||b c|) -> (||b c| a) -> ||b c| (a)
(a b) ||c| -> (a b ||c|) -> (a ||c| b) -> (||c| a b) -> ||c| (a b)
```


# ...
```
(|let [foo bar]|| (if a b c))
move-right (4x)
((if a b |let [foo bar]|| c))
expand-right
((if a b |let [foo bar] c||))
wrap-list
((if a b (|let [foo bar] c||)))
up (3x)
(|(if a b (let [foo bar] c))||)
raise
|(if a b (let [foo bar] c))||
```
