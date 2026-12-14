# WYRMM386 — the memory manager for WYRMDOS

**WYRMM386 is the WYRMDOS memory manager** (upper memory, EMS and VCPI, like EMM386), made for the WYRM486M. It's a fork of [Jemm](https://github.com/Baron-von-Riedesel/Jemm) by Japheth.

It's made by Neil at SilverClaw Gaming in Buffalo, NY: one hacker with a dream, building with help from his AI crew. The memory manager itself is Japheth's Jemm, which grew from FreeDOS EMM386, with parts by Tom Ehlert and Harald Albrecht. Huge thanks to all of them.

> **Where things are:** the WYRMDOS work is on the **`wyrmdos`** branch. `master` is kept as a clean copy of Jemm.

## What's different from Jemm

So far, only the name. Three small edits on the `wyrmdos` branch:

- **The program is `WYRMM386.EXE`** (the `Makefile` builds it under that name; JEMMEX is unchanged).
- **Its startup line reads** "WYRMDOS WYRMM386 v… — WYRM UMB/EMS/VCPI (fork of Jemm)".
- **It calls itself WYRMM386** in its own messages (`src/INIT16.ASM`, `src/JEMM16.INC`).

All the memory-manager code is Jemm's, unchanged. The work that comes next is tuning it for WYRMDOS and the WYRM486M, so heroes get the most memory below 640K.

## Building it

The same as Jemm: it's assembled with [JWasm](https://github.com/Baron-von-Riedesel/JWasm). See Jemm's [`Readme.txt`](Readme.txt) and `Makefile`.

## License

The same as Jemm: JEMM386 and JEMMEX are partly under the Artistic License (see [`Artistic.txt`](Artistic.txt)), and the small tools are public domain. Details are in section 9 of [`Readme.txt`](Readme.txt).

---

*Jemm's own README is [`Readme.txt`](Readme.txt), unchanged.*
