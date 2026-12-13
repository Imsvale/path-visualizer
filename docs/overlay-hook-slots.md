# Overlay subscription takes other recipes' hook slots (fixed, 2026-12-13)

Found in the Ruler, which copied path-visualizer's overlay pattern. The same flaw is in
`path_visualizer_replace.script.lua` and `path_visualizer_overlay.lua`.

## The flaw

The ActionDescriptor wrapper calls `overlay.subscribe()`, and that declares
`react.useState(state.version)` (plus `onEvent` and `onStep`) in whatever recipe is running
when the descriptor is built.

react keeps state and ref hooks by position within a recipe, and a slot keeps its value
whatever declares it next. A descriptor is usually built partway through an action function,
and often in one branch only. The hooks declared there then take slots that the same recipe
uses for different hooks in its other branch.

## How it showed in the Ruler

The construction menu's action function (`gui/construction/construction.tl`, around line 4420)
declares two hooks, then draws one of two things:

- **An item is chosen:** its own `ActionDescriptor`. The wrapper's `useState` takes the third
  slot.
- **Nothing is chosen** (a search in the menu clears the choice):
  `selector_react_util.makeDefaultSelectorActionIfMouse(...)()`. Its first hook, also the third
  slot, is `selectedEntityRef`, the entity ref of the game's hover tooltip.

After a search, the tooltip's ref held the Ruler's state value, and `DefaultEntityToolTip`
(`gui/main/game_tooltips.tl` line 154) failed in `api.engine.entityExists`:

```
Error decoding argument #2: The lua object can't be cast to desired type
```

The Ruler's value was a string. path-visualizer's is `state.version`, a number, so there is
probably no error: the tooltip gets a wrong entity id instead (whatever entity has that number,
or none). It would show as a hover tooltip for the wrong thing, or a missing one, in the
construction menu after a search. Not observed; worked out from the code.

## The fix (as done in the Ruler)

Every action function runs in `builtin.ActionFn` (`gui/main/builtin.lua`:
`afnParams.fn()` inside the ActionFn recipe). Wrap `builtin.ActionFn` in the
`react-replacement-config` too, chained like the other wrappers. Replace `params.fn` with a
function that declares the hooks first and then calls the original. Keep one wrapper per
original function (a weak-keyed table), so its identity stays the same from render to render.

The hooks then always take the first slots of every action's recipe, whichever branch the
action draws. Declare exactly the same hooks every time: no early return, no `pcall` around
them that could stop partway. The ActionDescriptor wrapper keeps adding the lines, with no hooks.

Reference: the Ruler's `mod/content/gui/ruler/ruler_replace.script.lua` (ActionFn wrapper,
header) and `ruler_overlay.lua` (`overlay.key()`).

For path-visualizer the per-step work in `subscribe()` (`onProposalApply`, `overlay.poll()`)
moves into the same wrapper.

## Done (2026-12-13)

`path_visualizer_replace.script.lua` wraps `builtin.ActionFn` as above and calls
`overlay.subscribe()` (`onEvent`, `useState`, `onStep`, unchanged) at the start of every action
function; the ActionDescriptor wrapper no longer calls it. Without the ActionFn the overlay
stays off (nothing would poll the trains).
