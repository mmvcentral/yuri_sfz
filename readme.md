# Yuri Sakazaki (SFZ hybrid) — MUGEN character

## Introduction

**Yuri Sakazaki** is a playable fighter from SNK’s *Art of Fighting* and *The King of Fighters* series: she is Ryo and Takuma’s student of Kyokugenryu karate, energetic and often comic relief, with a storyline that ties her to the Sakazaki dojo, her father’s disappearance, and the broader AoF/KOF narrative.

This MUGEN release is a **Street Fighter Zero 3–style** conversion by **Ehnyd** (also credited as **«VRG»**), blending **SFZ3** mechanics and presentation with **Capcom vs. SNK 2** influences (movement, guard, voices, and effects). It is **not** an official SNK or Capcom product.

## Bundled files (see `yuri_sfz.def`)

| Role | File |
|------|------|
| Definition | `yuri_sfz.def` |
| Commands | `SFZ_Yuri.cmd` |
| Main states | `SFZ_Yuri.cns` |
| Resolution helpers | `320.cns` (320×240), `384.cns` (384×224) |
| Sprites / animation / sound | `SFZ_Yuri.sff`, `SFZ_Yuri.air`, `SFZ_Yuri.snd` |
| Palettes | `Pals/*.act` (Z/X/V-ISM style numbering) |

For default **4:3**, keep **`st2 = 320.cns`** in `yuri_sfz.def`. For **16:9 (384×224)**, set **`st2 = 384.cns`**, uncomment **`localcoord = 384,224`** under `[Info]`, and see `docs/log.md`.

## Fight system architecture

### Core loop

- **Life and power**: Standard life; power bar up to **3000** for Super/MAX usage (see `[Data]` in `SFZ_Yuri.cns`).
- **Command file** (`SFZ_Yuri.cmd`): Maps **directional + button** sequences to **named commands** (`Hado_*`, `Dragon_*`, `Tatsu_*`, `RDP_*`, `Smash_*`, supers, dashes, throws, Zero Counter). **`State -1`** in the same CMD routes those commands to **state numbers** in `SFZ_Yuri.cns` (specials, supers, normals, grapples).
- **State machine** (`SFZ_Yuri.cns`): Implements **stand / crouch / air**, **hit/guard**, **custom guard gauge** (`var(12)` and related), **Guard Break**, **Zero Counter** (states around **2600**), **recovery** (ground/air), **SFZ-style Super Combo Finish** helpers (see `320.cns` / `384.cns` for **states -2 / -3**), and full **special / super** sequences (Kō'ōken, Chō Upper, Raiōken, Saifa, Hyakuretsukyaku, Haoh Shōkōken, Hien Houou Kyaku, Yuri SGS, etc.).

### Hybrid systems (author design)

| System | Behavior (high level) |
|--------|------------------------|
| **Throws** | **Capcom Fighting Jam**–style grapple logic (front/back/air) wired to states **800 / 850 / 900** and related. |
| **Hit / guard FX** | **Street Fighter Zero**–style explods and flash patterns. |
| **Dash** | **Forward**: CvS2-like run (**state 100** chain); **back**: CvS-style back dash with lift (**105 → 106**). |
| **Guard** | Standing/crouch/air guard with **shake**, **guard gauge decay**, **Guard Break** (stand/crouch/air variants). |
| **Zero Counter** | While blocking (**states 150 / 152**), **Forward + HP+HK** with **1 stock** (command `ZC` → **2600**). |
| **Recovery** | **2× punch** on ground or in air: **normal / air recovery** (mixed KOF/SFZ logic per author notes). |
| **KO by guard** | **CvS-style** guard-crush KO when guard gauge is exhausted. |
| **Supers** | **SFZ**-style Super FX and **SCF** (Super Combo Finish) presentation; **group 5000** in SFF/AIR reworked for finish effects. |

### ISM-style palettes

Palette filenames follow **Z-ISM / X-ISM / V-ISM** numbering (SFZ convention), mapping **12** palettes to different **ISM** and **level** combinations (see `yuri_sfz.def` `[Files]` `pal1`–`pal12`).

### Opponent-specific content (intros / taunts)

- **Intros** (`SFZ_Yuri.cns` / `SFZ_Yuri.air`): Multiple **generic** intros (**191–196**) plus **Ryo Sakazaki**, **Sakura Kasugano**, and **Dan Hibiki** variants when the appropriate opponent is present (partner ID / name triggers in states).
- **Win poses**: Several endings including **Dan-style** poses, **V-sign**, and **wardrobe slip** humor—**animation** and **state** labels are aligned between **AIR** and **CNS**.

---

## Skills and motion (command → state)

| Category | Examples | CMD → CNS |
|----------|----------|-----------|
| **Supers** | Haoh Shōkōken, Hien Houou Kyaku, Yuri SGS (Lv3), Ranbu | `Super1_*`, `Super2_*`, `MAX` → **3000–3300 / 3200–3220** |
| **Specials** | Kō'ōken, Chō Upper (incl. Double/Triple lines), Raiōken, Saifa, Hyakuretsukyaku, Sakura Smash | `Hado_*`, `Dragon_*`, `Tatsu_*`, `RDP_*`, `Smash_*` → **1000–1600** |
| **System** | Zero Counter, FF/BB dash, throws | `ZC`, `FF`, `BB`, `FT`, `BT`, `AT` |
| **Normals** | Standing / close / crouch / air chains | Button + distance + `holddown` / `holdfwd` |

Exact **frame data** and **HitDef** attributes live in **`SFZ_Yuri.cns`** per state; **`SFZ_Yuri.air`** defines **sprites, CLSN, and timing**.

### Animation ↔ gameplay

- **Standing / crouch / close / jump** groups in **AIR** mirror **CMD** `State -1` branches (e.g. close **201–251** when `P2BodyDist X < 15`).
- **Specials** use **multi-segment** states (e.g. Chō Upper **W/M/S** with **double/triple** upper follow-ups gated by **button strength** and **movecontact**).
- **Super Combo Finish** uses **helpers** and **explods** in **states -2 / -3** in **`320.cns` / `384.cns`** (resolution-specific placement).

---

## Documentation index

| Document | Purpose |
|----------|---------|
| `readme.md` | This file: overview, system architecture, index |
| `docs/log.md` | Version history, release notes, credits |
| `docs/TRANSLATION.md` | Original Spanish readme, comment glossary, encoding notes |

---

## License

This fan work and its bundled MUGEN scripts and documentation are offered under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International** (**CC BY-NC-SA 4.0**): you may share and adapt the material **non-commercially** if you **credit Ehnyd / «VRG»** and **SNK/Capcom** as appropriate, **link** the license, and **distribute derivatives** under the **same** license.

**Creative Commons CC BY-NC-SA 4.0** — full legal text: [https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode)

**Yuri Sakazaki** and related trademarks and copyrights are owned by **SNK** (and others). This is an **unofficial** fan project; **no** commercial use of SNK or Capcom IP is granted by this readme.
