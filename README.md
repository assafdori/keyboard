# Corne Keyboard Layout

Personal [Vial](https://get.vial.today/) keymap for the Corne split ergonomic keyboard.

Only **Layer 0** and **Layer 1** are configured. Layers 2–7 are fully transparent (pass-through).

---

## Layer 0 — Base (QWERTY)

```
Left Half                                    Right Half
┌──────┬───┬───┬───┬───┬───┐       ┌───┬───┬───┬───┬───┬───┐
│  Tab │ Q │ W │ E │ R │ T │       │ ] │ Y │ U │ I │ O │ P │
├──────┼───┼───┼───┼───┼───┤       ├───┼───┼───┼───┼───┼───┤
│ LSft │ A │ S │ D │ F │ G │       │ = │ H │ J │ K │ L │ ; │
├──────┼───┼───┼───┼───┼───┤       ├───┼───┼───┼───┼───┼───┤
│ LCtl │ Z │ X │ C │ V │ B │       │   │ N │ M │ , │ . │ / │
└──────┴───┴───┴───┴───┴───┘       └───┴───┴───┴───┴───┴───┘
           ┌───┬───┬──────┬─────┬─────┐ ┌─────┬───────┬─────┬──────┬───┬──────┐
           │ [ │ - │ Caps │ GUI │ Spc │ │ Ent │ MO(1) │ Alt │ BkSp │ ' │ RSft │
           └───┴───┴──────┴─────┴─────┘ └─────┴───────┴─────┴──────┴───┴──────┘
                      ↑ encoder
```

**Highlights:**
- Modifiers occupy the leftmost column: `Tab`, `LSft`, `LCtl`
- Right inner column carries `]` and `=` (bottom position is absent / encoder slot)
- Standard 3-key thumb cluster: `Caps` · `GUI` · `Space` (left), `Enter` · `MO(1)` · `Alt` (right)
- Extra thumb positions: `[` and `-` on the left, `BkSp`, `'`, and `RSft` on the right

---

## Layer 1 — Numbers & Navigation

Activated by **holding MO(1)** (right inner thumb key).

```
Left Half                                         Right Half
┌─────┬───┬───┬───┬───┬───┐           ┌──────┬───┬───┬───┬───┬───┐
│ \|  │ 1 │ 2 │ 3 │ 4 │ 5 │           │ RCtl │ 6 │ 7 │ 8 │ 9 │ 0 │
├─────┼────┼────┼────┼────┼────┤       ├──────┼───┼───┼───┼───┼───┤
│LSft │Vol-│Vol+│Rew │FFd │Mute│       │ RAlt │ ← │ ↓ │ ↑ │ → │ ; │
├─────┼────┼────┼────┼────┼────┤       ├──────┼───┼───┼───┼───┼───┤
│LCtl │ Z  │ X  │ C  │ V  │ B  │       │      │Vol-│Vol+│Rew│FFd│Mute│
└─────┴────┴────┴────┴────┴────┘       └──────┴───┴───┴───┴───┴────┘
      ┌──────┬──────┬─────┬─────┬─────┐ ┌─────┬────────┬──────┬──────┬───┬──────┐
      │ LCtl │ LAlt │ GUI │ GUI │ Spc │ │ Ent │ FN_MO23│ RGui │ BkSp │ \ │ RSft │
      └──────┴──────┴─────┴─────┴─────┘ └─────┴────────┴──────┴──────┴───┴──────┘
```

**Highlights:**
- **Numbers** `1–0` on top row; `\|` (ISO backslash) on far left
- **Arrow keys** on right home row at H/J/K/L positions (vim-style: `←↓↑→`)
- **Media controls** on left home row: `Vol-` · `Vol+` · `Rewind` · `Fast-fwd` · `Mute`
- Media controls **duplicated** on right bottom row
- `RCtl` and `RAlt` fill the right inner column (top two rows)
- `FN_MO23` on right inner thumb: momentary access to layers 2 + 3 simultaneously

---

## Combos

| Keys      | Output   |
|-----------|----------|
| Tab + Q   | Escape   |

---

## Key Legend

| Symbol    | Meaning                                      |
|-----------|----------------------------------------------|
| `MO(1)`   | Momentary layer 1 while held                 |
| `FN_MO23` | Momentary layers 2 & 3 simultaneously        |
| `\|`      | Non-US backslash (ISO key between LSft and Z)|
| `Rew`     | Media Rewind / Previous track                |
| `FFd`     | Media Fast-forward / Next track              |
| `Mute`    | Toggle mute                                  |
