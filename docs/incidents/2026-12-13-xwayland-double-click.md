# Bitwig Studio double clicks lost under native XWayland

Reported 2026-12-13. Component: Aizome's pointer focus (`aizome-comp-core`),
with native Smithay XWayland (the `proto/smithay-xwayland` branch, PR
[#485](https://github.com/bitemyapp/sekka/pull/485)). Fix:
[raptros/sekka#1](https://github.com/raptros/sekka/pull/1), against
`proto/smithay-xwayland`.

## Report

On a laptop running the `proto/smithay-xwayland` build, double clicks did
not reach Bitwig Studio 6.1.10's UI (an X11 client). The example given was
a double click on a mixer volume label, expected to open a text field. On
that label Bitwig's status bar actually maps double-click to "Set to
default" and triple-click (or Ctrl+click) to "Type value", so the
observable effect of a recognised double click there is the level jumping
to 0.0 dB. The input was a mouse. Single clicks worked.

## Evidence

Recorded on the live session while the person double-clicked the volume
label. Nothing was injected; both recorders only listened:

- `xinput test-xi2 --root` on `:0` (XI2 raw and slave-device events reach
  the root whatever the client selects).
- A core-protocol client that selected enter/leave, focus, motion,
  structure and property events on Bitwig's toplevel.

Xwayland's devices on that server:

| id | device |
| --- | --- |
| 2 | Virtual core pointer (master) |
| 6 | `xwayland-pointer` |
| 7 | `xwayland-relative-pointer` |
| 8 | `xwayland-pointer-gestures` |

What came through:

- 10 presses and 10 releases, all from device 7. The presses of one double
  click were 183 ms apart (server times 701787598 and 701787781), well
  inside any double-click interval. The clicks reached the X server on time
  and at the same spot.
- Ordinary pointer motion all came from device 7 (154 raw motions).
  Exactly 10 motions came from device 6, one right before each press.
- The master pointer had 10 `XI_DeviceChanged` events to source 6 and 10
  back to source 7: two slave switches per click.
- The core-protocol recorder got Bitwig's `EnterNotify`, `FocusIn` and
  `FocusOut`, but **no** `MotionNotify` at all. Bitwig selects XI2 pointer
  events on its window. The X server then sends that window XI2 events
  instead of core ones, so other clients' core selections on it hear no
  pointer motion. Use the XI2 root recorder, not core selections, to watch
  an XI2 client's input.
- Bitwig's toplevel (`com.bitwig.BitwigStudio`) has no `WM_HINTS`.
  `WM_PROTOCOLS` lists `WM_DELETE_WINDOW` and `_NET_WM_PING`, with no
  `WM_TAKE_FOCUS`. It has no child windows.

The same sequence reproduces headless. In the
`aizome-comp/tests/xwayland.rs` harness, a focused X11 window under a still
pointer got `MotionNotify` (same coordinates) → `ButtonPress` →
`ButtonRelease` for each click. No focus, configure or stacking traffic
came between the clicks, whether or not the window had the focus before
the first click.

## Cause

`State::pointer_button` (`aizome-comp-core/src/input.rs`, from e58aa459
"Refresh pointer focus before presses on recreated surfaces") runs
`pointer_motion_absolute` at the pointer's current position before every
press that isn't under a grab or constraint. That catches surfaces that
appeared or moved under a still pointer. Smithay's `PointerHandle::motion`
forwards a `wl_pointer.motion` to the focused surface even when neither the
focus nor the surface-local position changed. So every press was preceded
by a motion with no relative motion beside it.

Xwayland routes a pointer frame through its relative-pointer device (7)
when the frame carries a `zwp_relative_pointer_v1.relative_motion`, through
its absolute device (6) when it doesn't, and sends buttons through the
relative device. In Xwayland's `hw/xwayland/xwayland-input.c`,
`dispatch_absolute_motion` picks `xwl_seat->relative_pointer` only when
`pending_pointer_event.has_relative` is set and `xwl_seat->pointer`
otherwise, while `pointer_handle_button` uses `get_pointer_device`, which
returns `relative_pointer` whenever it exists. The recording shows the
same thing. Each press therefore switched the master's slave from 7 to 6
and back. XI2 clients see `XI_DeviceChanged` (reason `SlaveSwitch`) and a
source change between the two clicks of a double click.

Bitwig's own code wasn't inspected. What's established is that with the
switch between clicks Bitwig missed double clicks, and without it (the
fix, below) Bitwig recognises them; its X input goes through XI2
(`libbitwig-jni.so` calls `xcb_input_xi_select_events`).

Why this showed up with native XWayland: the refresh before each press
predates the branch, and with xwayland-satellite Xwayland got its Wayland
input from the satellite, not from Aizome. Native XWayland exposes
Aizome's `wl_pointer` and relative-pointer events to Xwayland directly.
That part is inferred; satellite wasn't re-tested.

## Fix

`impl PointerTarget for Focus` (`aizome-comp-core/src/focus.rs`) keeps the
surface the pointer last told about and the surface-local position it
sent (`Aizome::pointer_sent`). It is set on `enter`, updated on `motion`,
and cleared on that surface's `leave`. A motion that changes neither is
not forwarded. The refresh before each press still runs, so a surface that
appeared or moved under the pointer still gets its enter and new
coordinates before the button. This applies to Wayland and X11 targets
alike; a motion that changes nothing for the client was never useful to
either.

The `pointer.frame` after a skipped motion still goes out as an empty
`wl_pointer.frame`. Xwayland dispatches nothing on an empty frame; the
regression test covers that.

## Checks

- New `x11_presses_under_a_still_pointer_send_no_motion`
  (`aizome-comp/tests/xwayland.rs`): two clicks under a still pointer reach
  the X11 window with no `MotionNotify` around them, and a real 5-point
  move is still delivered.
- Negative control: with `focus.rs` reverted, the test fails on the
  `MotionNotify` before the first press.
- The `focus`, `recovery` and `xwayland` integration test files pass. They
  include e58aa459's tests for presses on surfaces recreated under a still
  pointer.
- On hardware (`sekka-01`, Xwayland 24.1.15, Bitwig Studio 6.1.10), with
  the fix cherry-picked onto the then-running sekka rev `280c448f` and the
  session restarted. Input came from `aizomectl input motion`/`click`
  (through the compositor's real input path), recorded with `xinput
  test-xi2 --root`:
  - Volume label double clicks at 63 ms and 314 ms between presses: both
    recognised ("Set to default": −10.0 → 0.0 dB, then undone).
  - Volume label triple click (~118 ms gaps): opened the "Type value"
    field.
  - File Browser, lower pane: double clicks on a folder at ~136 ms and
    ~318 ms both entered the folder ("Activate item").
  - Across all six press-to-press gaps inside those multi-clicks: zero
    `DeviceChanged`. The only switches (8) were one pair per
    `aizomectl input motion`, before the first click, as expected for an
    absolute-only motion (see leads).

Afterwards, on the same build, the person who reported it double-clicked
with every physical mouse on the machine; Bitwig behaved as expected with
each.

Unverified: the satellite baseline.

## Leads for related issues

- Any other absolute-only `wl_pointer.motion` toward an X11 client causes
  the same slave switch: IPC `input motion`, the pointer warp after a
  pointer lock ends, a window moved under a still pointer, and tablet or
  touch input. Those are real position changes, so the fix doesn't stop
  them. An XI2 client that is in the middle of a multi-click when one
  arrives can still lose it.
- Other XI2 clients likely to be sensitive the same way: plugin editors
  hosted by Bitwig's plugin host (JUCE, VSTGUI), GTK3 and Qt apps running
  under X11. Not tested.
- To check a client: run `xinput test-xi2 --root` on the session's
  `DISPLAY` and look for `DeviceChanged` on device 2 between a button's
  release and the next press.
