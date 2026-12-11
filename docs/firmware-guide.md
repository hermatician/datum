# datum — firmware guide

---

## Overview

datum uses ZMK firmware. The keyboard presents as the Cradio shield to ZMK.

Firmware is built automatically via GitHub Actions whenever you push changes to `config/`. No local toolchain needed — the `.uf2` files are downloadable directly from the Actions tab.

The base layer is **Danish QWERTY**. The OS keyboard layout must be set to **Danish** (`kb_layout = dk` in Hyprland), because the symbol keycodes are chosen for the Danish layout.

---

## Getting the firmware

1. Push your changes to `config/` and wait for the GitHub Actions build to go green
2. Download the **firmware** artifact from the latest successful run, either from the **Actions** tab or with the GitHub CLI:
   ```
   gh run download -R hermatician/datum -n firmware -D ~/Downloads/datum-fw
   ```
3. You will get two files:
   - `cradio_left-nice_nano-zmk.uf2`
   - `cradio_right-nice_nano-zmk.uf2`

---

## Flashing (Linux)

Flash each half separately with its own file.

1. Plug the half in via USB-C and run `sudo dmesg -w` in a terminal
2. Enter the bootloader (see below). A removable disk called **NICENANO** appears in dmesg, usually `/dev/sda` — confirm with `lsblk`
3. Copy the firmware:
   ```
   sudo cp ~/Downloads/cradio_left-nice_nano-zmk.uf2 /dev/sda && sync
   ```
   Expected speed is slow, around **415 kB/s**. If it's hundreds of MB/s, it did **not** flash.
4. Unplug the half
5. Repeat for the right half with `cradio_right-nice_nano-zmk.uf2`
6. Power on the **right half first, then the left** — it reconnects without re-pairing

### Entering the bootloader

- **From the keyboard:** hold Esc + Space (SETTINGS layer), then press the top-left key (left half) or top-right key (right half). Both halves must be on and connected.
- **Reset button:** double-tap it.
- **Broken reset button:** short the RST and GND pads twice quickly with tweezers.

### Lessons learned

- Use `cp`/`mv`, never `dd`
- `error -71` in dmesg means try a different USB cable or port
- Always confirm the device really is the NICENANO drive before writing to `/dev/sdX`

---

## Modifying the keymap

The keymap lives at `config/cradio.keymap` in the datum repo. Edit it and push — GitHub Actions will build new firmware automatically. Flash **both** halves after a change, since behaviours like the home row mods run on each half.

---

## Layer design

Key positions (Cradio 34):

```
 0  1  2  3  4  |  5  6  7  8  9
10 11 12 13 14  | 15 16 17 18 19
20 21 22 23 24  | 25 26 27 28 29
         30 31  | 32 33
```

### BASE — Danish QWERTY

```
q   w   e   r   t   |  y   u   i   o   p
a   s   d   f   g   |  h   j   k   l   å
z   x   c   v   b   |  n   m   æ   ø   ,
        esc spc     |  bspc ent
```

Thumbs (tap / hold):

| Key | Tap | Hold |
|---|---|---|
| Left outer | Esc | SYM |
| Left inner | Space | NAV |
| Right inner | Backspace | EXT |
| Right outer | Enter | MEDIA |

### NAV — Navigation + numbers (hold Space)

```
1    2    3    4    5     |  6     7     8     9     0
TAB  HOME UP   END  PGUP  |  BSPC  LEFT  DOWN  RIGHT DEL
ESC  —    —    —    PGDN  |  —     —     ^     —     RET
```

### SYM — Symbols (hold Esc)

```
!   "   #   $   %   |  &   /   (   )   =
`   -   +   [   {   |  }   ]   _   |   *
~   \   <   >   ?   |  '   :   ;   .   @
```

### EXT — Extended navigation + one-shot mods (hold Backspace)

```
ESC   —     —     —     —      |  PGUP  HOME  UP    END   CAPS
ALT*  GUI*  SHFT* CTRL* AltGr  |  PGDN  LEFT  DOWN  RIGHT DEL
—     —     —     TAB   —      |  —     BSPC  —     —     —
            —     CTRL         |  —     —
```

`*` = sticky (one-shot) modifier: tap it, then the next key gets the modifier.

### FN — Function keys (combo: Space + Backspace)

```
F1   F2   F3   F4   F5    |  F6   F7    F8    F9    F10
F11  F12  —    —    CAPS  |  —    MUTE  VOL-  VOL+  —
```

### MEDIA — Media controls (hold Enter)

```
—    —     —     —     —   |  —   —     —     —     —
—    PREV  PLAY  NEXT  —   |  —   —     —     —     —
—    —     —     —     —   |  —   MUTE  VOL-  VOL+  —
```

### SETTINGS — Bluetooth + bootloader (combo: Esc + Space)

```
BOOT  —  —  BT_CLR  BT0  |  BT3  —  UNSTICK  —  BOOT
—     —  —  —       BT1  |  BT4  —  —        —  —
—     —  —  —       BT2  |  BT5  —  —        —  —
```

- **BOOT** — puts that half into the bootloader for flashing
- **BT_CLR** — clears the bond on the current profile (use when pairing loops or fails)
- **UNSTICK** — taps every modifier to release any that got stuck

---

## Home row mods

Modifiers live on the home row as tap-hold keys:

```
Left hand:   s=GUI  d=ALT  f=SHIFT  g=CTRL
Right hand:  h=CTRL j=SHIFT k=ALT   l=GUI
```

datum uses **positional ("timeless") home row mods** — two behaviours, `hml` and `hmr`:

```
flavor: balanced
tapping-term-ms: 280
quick-tap-ms: 175
require-prior-idle-ms: 150
hold-trigger-key-positions: opposite hand + thumbs
hold-trigger-on-release
```

How it behaves:

- **Fast typing is instant.** If a home row key is pressed within 150 ms of the previous key, it's always a letter, with no delay.
- **Same-hand rolls are letters.** A left-hand mod only becomes a modifier when combined with a right-hand key or a thumb (and vice versa), so rolling `s → d` types `sd` straight away.
- **Isolated taps after a pause** still appear on key release rather than key press — that small delay is inherent to tap-hold keys.

If the home row feels laggy mid-word, raise `require-prior-idle-ms` to 175–200 in both behaviours.

---

## Dead keys (` ~ ^)

On the Danish layout, `` ` ``, `~` and `^` are dead keys: the OS waits for the next key to build an accented letter. datum sends each one as a macro (dead key + Space), so the character appears immediately:

| Macro | Character | Keycode | Location |
|---|---|---|---|
| `dk_grave` | `` ` `` | `LS(EQUAL)` | SYM, home row left outer |
| `dk_tilde` | `~` | `RA(RBKT)` | SYM, bottom row left outer |
| `dk_caret` | `^` | `LS(RBKT)` | NAV, bottom row under K |

Trade-off: these keys can no longer build accented letters (e.g. `~` + `n` → `ñ`).

Alternative: set `kb_variant = nodeadkeys` in Hyprland instead. That makes all dead keys instant system-wide (including ´ and ¨) — but then revert the three macros, or every `` ` ~ ^ `` will add an extra space.

---

## Combos

| Keys | Positions | Result |
|---|---|---|
| Esc + Space | 30 + 31 | SETTINGS layer |
| Space + Backspace | 31 + 32 | FN layer |

---

## Config (`cradio.conf`)

| Setting | Value | Why |
|---|---|---|
| `CONFIG_BT_CTLR_TX_PWR_PLUS_8` | y | Stronger Bluetooth signal |
| `CONFIG_ZMK_SLEEP` | y | Deep sleep when idle |
| `CONFIG_ZMK_IDLE_SLEEP_TIMEOUT` | 1800000 | Sleep after 30 minutes |
| `CONFIG_ZMK_KSCAN_DEBOUNCE_PRESS_MS` | 1 | Eager debounce — lower input lag |
| `CONFIG_ZMK_KSCAN_DEBOUNCE_RELEASE_MS` | 5 | |
| `CONFIG_ZMK_KEYBOARD_NAME` | datum | |
| `CONFIG_ZMK_HID_REPORT_TYPE_NKRO` | y | NKRO, helps with home row mods |

---

## Build details

| Property | Value |
|---|---|
| Shield | `cradio_left` / `cradio_right` (Ferris Sweep / Cradio) |
| Board | `nice_nano//zmk` (Nice!nano V2, Zephyr 4.1+) |
| ZMK revision | main |
| Build trigger | push to `config/` or workflow_dispatch |

---

## Resources

- ZMK docs: [zmk.dev/docs](https://zmk.dev/docs)
- ZMK hold-tap: [zmk.dev/docs/keymaps/behaviors/hold-tap](https://zmk.dev/docs/keymaps/behaviors/hold-tap)
- Timeless home row mods (urob): [github.com/urob/zmk-config](https://github.com/urob/zmk-config)
- datum repo: [github.com/hermatician/datum](https://github.com/hermatician/datum)
