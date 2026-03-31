# Creator log and release history

## Version 1.0 — 31 December 2022

Source: original author notes (Spanish) preserved in `docs/TRANSLATION.md`.

After playing *Street Fighter Zero 3 Double Upper* (PSP) and studying Eagle and Maki (characters brought from *Capcom vs. SNK 2*) in that release, the design direction became a hybrid between **Street Fighter Zero 3** and **Capcom vs. SNK 2**.

### Feature and changelog

- Missing sprites added for some animations and/or states.
- Throw system matches **Capcom Fighting Jam**.
- Hit and guard explods remain SFZ-style.
- Special move VFX fully redesigned.
- Animation group 5000 fully reworked (both SFF and AIR).
- AIR file reorganized.
- CMD corrections applied.
- Some missing sounds added for certain animations.
- Color palettes are completely new.
- Super Combo Finish flashes match an SFZ3-style character.
- Zero Counter.
- Guard-gauge KO (CvS-style).
- Super FX from SFZ.
- Forward dash (CvS2).
- Back dash (CvS).
- Guard Break (CvS / SFZ blend).
- Recovery system (KOF and SFZ blend).
- Voice set from *CvS2*.

### Design note (author)

**Yuri Sakazaki in SFZ style?** Same approach as the author’s earlier Haohmaru conversion, applied to this character.

### Resolution

The character targets **4:3 (320×240)**. For **16:9 (384×224)**, in the DEF file set `localcoord` from `320,240` to `384,224` and use **`384.cns`** instead of **`320.cns`** for correct scaling and behavior.

### Credits (as listed by the author)

- SNK / Neo Geo (now SNK) — character creation.
- Capcom — *Street Fighter Zero 3*.
- Ses — MUGEN Character Maker (MCM).
- DCelso — palette tool (“Paletero”).
- Phantom.of.the.Server — base Yuri reference.
- N64Mario — SFZ character template.
- M.M.R., Adamskiem, H’h — SFZ characters used as references.

Release date stated by author: **31 December 2022**.
