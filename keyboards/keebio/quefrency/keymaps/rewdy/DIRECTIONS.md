# Quefrency Keymap Directions

Keymap: `rewdy`

Keyboard: Keebio Quefrency 65% with left macro section

This keymap currently builds as `keebio/quefrency/rev3:rewdy`.

## Layers

The keyboard has two layers:

- **Base layer (`_BASE`)**: normal typing and shortcuts.
- **Function layer (`_FN1`)**: function keys, numpad keys, RGB controls, and alternate navigation.

The `TT(1)` key is on the right side of the Z row, beside the Up Arrow key.

- Hold it to use Layer 1 temporarily.
- Tap it repeatedly to toggle Layer 1 on or off.

The layer state returns to Base after the keyboard resets or loses power.

## Left Macro Section

The left macro section is the first two keys in each row of the keymap grid.

| Row | First key | Second key |
| --- | --- | --- |
| Top | Mute | Escape |
| Q row | Lock macOS | Brightness up |
| A row | Emoji picker | Brightness down |
| Z row | macOS Back | Page Up |
| Bottom | macOS Refresh | Page Down |

Shortcuts:

- **Lock macOS**: `Control + Command + Q`
- **Emoji picker**: `Control + Command + Space`
- **macOS Back**: `Command + [`
- **macOS Refresh**: `Command + R`

## Format Key

The bottom-row third key in the personal keymap grid is `FORMAT_KEY`.

- Tap: format using the currently selected editor shortcut.
- Hold for more than `200ms`: switch to the next editor shortcut without formatting.

The cycle is:

```text
Zed -> VS Code -> Atom -> Zed
```

The initial mode after a reset or power cycle is Zed.

Current shortcuts:

| Mode | Shortcut |
| --- | --- |
| Zed | `Command + Shift + I` |
| VS Code | `Shift + Option + F` |
| Atom | `Control + Option + B` |

## Tap Dance

The key on the Z row immediately after Page Up (left shift) is a tap-dance key:

- Single tap: Left Shift
- Double tap: Caps Lock

## Encoder

- Base layer, clockwise: Volume up
- Base layer, counterclockwise: Volume down
- Function layer, clockwise: RGB hue up
- Function layer, counterclockwise: RGB hue down

## Function Layer

The function layer includes:

- `F1` through `F8` in the left macro section.
- RGB underglow toggle, modes, hue, saturation, value, and mode navigation.
- Numpad keys arranged as `7 8 9`, `4 5 6`, `1 2 3`, with `0` and decimal.
- Arrow keys and alternate navigation keys.

## Build and Flash

From the QMK firmware folder, validate/build the keymap with:

```sh
qmk compile -kb keebio/quefrency/rev3 -km rewdy
```

The generated file is:

```text
keebio_quefrency_rev3_rewdy.hex
```

For QMK Toolbox:

1. Select `keebio_quefrency_rev3_rewdy.hex`.
2. Select the `ATmega32U4` MCU.
3. Connect one half over USB.
4. Reset that half when QMK Toolbox is ready.
5. Repeat for the other half using the same firmware.

Do not connect or disconnect the TRRS cable while either half is powered over USB.

If the PCB revision is not rev3, replace `rev3` in the build command and use the matching firmware file.
