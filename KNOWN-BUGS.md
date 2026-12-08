# Known bugs

Things that are **wrong**, as opposed to things that are **absent**. Three lists, deliberately kept
apart, because merging them is how a project starts describing its gaps as choices:

| | |
|---|---|
| **This file** | defects. It behaves differently from the hardware and that difference is not intended |
| `README.md` § *What does not* | features that were never built. No audio, no USB — absent, not broken |
| `research/04-bypass-ledger.md` | deliberate fakes, each with a written condition for retiring it. Known, chosen, and load-bearing |

A bug that turns out to be a bypass belongs in the ledger. A bypass nobody can justify any more
belongs here.

---


## GPIO A bit 6 follows the PMU's interrupt, and nothing here says the board wires it there

Since GitHub PR #55 the machine drives `GPIOA_INPUT_VAL` bit 6 (`GPIOA_PMU_IRQ`, `0x40`) from the
PCF50605's interrupt output whenever a PMU is modelled: low while INT1..INT3 hold an event INT1M..INT3M
leave unmasked, high once the three registers are read. **The wiring is unsourced.** It comes from the
PR author's own driver on two iPod Video units; nothing in `research/`, `HARDWARE.md` or the Rockbox
sources this repository has read names that pin, and it has not been measured here. If the board puts
the PMU's interrupt somewhere else, bit 6 is a pin that moves on its own for a firmware that reads it.

Nothing in the model raises a PMU event by itself (`Memory::pmu_raise` is for tests and instruments),
and INT1..INT3 power on clear, so in an ordinary run the pin sits high and the risk is limited to a
firmware that reads bit 6 expecting something else there.

**What would settle it:** a schematic or a Rockbox/iPodLinux source that names the PCF50605's `INT`
pin's GPIO on the 5G/5.5G, or a measurement on hardware with the PMU forced to raise an event.

A second, smaller defect from the same PR's own notes: a level that is cleared under a live enable
latches again at once (that part is now modelled), but interrupt lines are only looked at every 64
instructions, so the interrupted code still gets up to 63 instructions between two entries where the
part gives it none. A handler that clears in the wrong order therefore makes a slow interrupt storm
here, not the hang a real unit shows.

---


## ✅ ~~An interrupt enable written just after a disable was cancelled by it~~ — FIXED 2026-09-06

`CPU_INT_EN` and `CPU_INT_DIS` are two write-one-to-set / write-one-to-clear ports onto one state
register, `CPU_INT_EN_STAT`. This emulator let those stores land in the MMIO region as ordinary words
and consumed them in `service_interrupts_inner` — which runs every 64 instructions and applied **set
first, then clear**. A disable and an enable of the same bit inside one service window therefore came
out **disabled**, whichever order the firmware wrote them in. Same for `COP_INT_EN`/`DIS`, both high
banks, and the `INT_FORCED_SET`/`CLR` pair.

Rockbox's `timer_register` is exactly that pair. `timer-pp.c`'s `timer_set(cycles, true)` writes
`CPU_INT_DIS = TIMER2_MASK`; `timer_start` writes `CPU_INT_EN = TIMER2_MASK` **twenty-two
instructions later** (measured with `--storelog` on `0x0007e6c8` and `0x0007e728`, the two PCs
`rockbox.map` puts inside those functions). So IRQ 1 was masked for the rest of every run:
`CPU_INT_EN_STAT` ended at `0x40000001` with `TIMER2_CFG` armed at `0xc0006f9a`, and `TIMER2_VAL` —
the ISR's acknowledge — was read **zero times in 600 s of simulated uptime**.

Doom is what noticed. On a colour target its clock is that timer (`i_system.c:111`), `I_GetTime()`
returns a counter only its callback increments, and `TryRunTics` waits on it: the run's last
instructions sat in `TryRunTics` and `D_BuildNewTiccmds`, the panel's last change was at 153 s of a
600 s run, and 29 of the 29 pictures it drew were its startup console.

RetailOS never hit it — its bulk `CPU_INT_DIS = -1` at kernel init is millions of instructions from
any enable, and a retail boot's `CPU_INT_EN_STAT` is byte-identical across the fix.

**Fixed** by applying those ports at the store (`Memory::int_ctl_port`), for both banks, both cores,
the forced trio, and the uncached `0x64004000` window iPodLinux drives the controller through;
`service_interrupts_inner` now only reads the state they leave. The control, same drive and ROM and
wheel script and `BUDGET=3000000000 --clock=5`: `TIMER2_VAL` reads **0 → 17 589**, distinct pictures
**29 → 575**, last picture first drawn **153.2 s → 600.0 s** — the final sample of the run. The
console now clears, the Freedoom title screen appears at 157.2 s, and 545 further distinct pictures
from 235.6 s onward are the 3D view with a status bar, changing every half second. **That is Doom's
attract loop, not somebody playing it**: the wheel script's last event is at 92.76 s, while the
console is still scrolling in both arms. Whether wheel input reaches the game is untested. See
[research/06](research/06-rockbox-as-oracle.md) §*"What Doom was waiting for"*.

> **Answered 2026-09-06 (`a63f7f9`), in research/06 §*"Doom is played"*: input reaches the game
> and drives the player** — when each press is held across one of Doom's button polls after the
> title is up.

**Not yet fixed by it, but next in line:** `pcm-pp.c`'s `dma_tx_lock`/`dma_tx_unlock` are the same
pair around a critical section, so audio DMA would have been masked the same way.


## ~~A drive built from a 5.5G IPSW never boots~~ — FIXED 2026-08-27

Reported by the operator, twice, and chased through three wrong framings before the answer:
*"it doesnt make sense that a synth 5g would even be able to run a 5.5g drive and vice versa — it
means our emulator is wrong in some way."* It did, and it was.

**RetailOS reads `rsrc + 0x200` looking for the resource volume's FAT12 boot sector.** On a 5G
bundle that is exactly where it is. On a 5.5G bundle the boot sector is `0xc00` further in:

| | `rsrc` devOffset | FAT boot sector | OEM | signature |
|---|---|---|---|---|
| `iPod_20.1.3` | `0x73a000` | **+0x200** | `MTOOL399` | `55aa` |
| `iPod_25.1.3` | `0x73b000` | **+0xe00** | `MTOOL399` | `55aa` |

So the mount fails, `/Resources/Fonts/PodiumSans18.ttf` is never opened, the font registry answers
null the way it is designed to for a font it does not have, that null is bound into objects, and the
first call through one of them is `bx 0` — RetailOS's own reset vector. **Twenty-nine times in a
400 M run.** `research/10`'s opening paragraph described that loop; what was missing was why the
font was missing.

**The fix is `ipsw::normalise_image_headers`**, run by `make-disk` before the write: every image
whose content this program can locate has its **declared offset** corrected so the content begins
`0x200` after it, which is the layout the 5G already has and RetailOS already reads. Offsets are
rewritten and **bytes are never moved** — shifting five megabytes of payload could overrun the next
image. `len` is counted from the bundle's own header (`0x800` on 25.1.3, where `osos` is found),
not from `devOffset`, so it changes only by the difference between that header and the image's
own: `osos` keeps its length and `rsrc` shortens by `0x600`, and every image still ends where
Apple's directory ended it. *(Until GitHub PR #47 this said `len` shrinks by the whole shift. That
cut `rsrc`'s last `0x600` bytes and made its recorded checksum unreproducible, which `install-os`
reported — issues #43 and #23.)*

```
drive built from      what moves                      resets   ata   lit pixels
iPod_20.1.3           nothing — already 0x200              0   531    75 267
iPod_25.1.3, before   —                                   29   290         0
iPod_25.1.3, after    osos by 0x600, rsrc by 0xc00         0   531    75 267
```

75 267 is `research/10` Addendum 10 §8's fingerprint to the pixel, and through the window's own
machine all three synthesised arms now reach it: **547 ATA, 75 267 lit, `Idle`** for 5.5G×25.1.3,
5G×25.1.3 and 5.5G×20.1.3 alike.

**`aupd` is deliberately untouched.** Neither signature finds its content on *either* bundle, so it
is not that the 5.5G's is unusual — this code cannot see inside it. Leaving it alone is symmetric
across families and keeps the 5G's measured `flash-update` path as it was. **Whether a 5.5G's `aupd`
needs the same correction is not established; nothing has run one.**

**One thing nearly went in as a finding and was wrong.** Sixteen bytes of the 5.5G's `rsrc` look
like ciphertext, and "Apple encrypted the 5.5G's resources" was most of a paragraph before the
control: over the whole 5 MB image, **entropy 5.614 bits/byte and 34.4 % zero bytes for 20.1.3
against 5.615 and 34.4 % for 25.1.3**. Statistically the same file, same OEM string, same `0x55aa`.
A layout difference and nothing else.

## ~~Every drive this program builds stops at its own boot logo~~ — FIXED 2026-08-25

Reported by the operator from a clean first run: *"it never reaches RetailOS — it just gets stuck on
the synthesised bootloader logo and then stops."*

Isolated by swapping one variable at a time through the window's own start path. Same synthesised
ROM, same code, only the drive changed:

```
                                        ata    lit pixels   co-proc frames
a real iPod's drive (PRISTINE)          698      75 267           —
the drive the first run built            22       2 612           0
  ... and unchanged from 356 M instructions to 4.4 G
the same built drive, `rsrc` corrected   70      71 695           4
```

Those 2 612 pixels are the synthesised bootloader's own logo, which is exactly what the operator
described, and the machine never did anything after drawing it.

> ## RETRACTED 2026-08-26 — the last row of that table is not a `rsrc` measurement
>
> **`rsrc` is not what moved it.** Re-run with one variable and the arms proved distinct, two
> drives differing in exactly the two `rsrc` words and nothing else (`cmp -l`: `0x405c`-style
> single-field diffs at drive offsets 49215 and 49217, plus the one `aupd` byte at 49240):
>
> ```
> ROM                 rsrc                       ata   lit      buckets
> synthesised 5.5G    forced 0x10000000 / 0      290   2 612    20 196
> synthesised 5.5G    Apple's 0x00000000 / 0x600 290   2 612    20 196
> Apple's retail 5G   forced 0x10000000 / 0       70   71 695    1 812
> Apple's retail 5G   Apple's 0x00000000 / 0x600  70   71 695    1 812
> ```
>
> `70 / 71 695` is what **Apple's own ROM** gives on that drive, at either `rsrc` value. `2 612` is
> what a **synthesised** ROM gives, at either `rsrc` value. The original comparison moved the ROM
> as well as the drive and read the result as the drive's doing — §6's fifth shape, *"a comparison
> that let each arm resolve its own paths, so it compared two machines as well as two builds."*
>
> **The code change stands and the reasoning below it stands**; only the boot-effect claim is
> withdrawn. A built drive whose `rsrc` matches a real drive's measured state is still the right
> drive to build — it is now known to be a *correctness* fix with no measured effect on any boot,
> which is a different and much weaker claim than the one this entry made.
>
> What actually stops that boot is not on the drive at all. research/17 has the five-arm matrix:
> **every** drive built from `iPod_25.1.3` stops, on every ROM, and RetailOS 25.1.3 is not at
> fault — under Apple's real bootloader it loads, runs and reaches Apple's own "restore from
> iTunes" screen, which is the correct response to a 5G ROM holding a 5.5G OS.

**The cause is `mark_aupd_applied` doing half of what Apple's updater does.** An IPSW's firmware
partition is written to the drive verbatim, and the updater is then marked already-applied so the
drive boots its OS on the first power-up rather than the second. But the updater's last act is not
one byte: it also rewrites `rsrc`'s load address and entry point from the values a *shipped bundle*
carries to the values a *restored drive* carries.

```
                  a real iPod, post-restore   an IPSW as shipped
    rsrc  addr          0x10000000                 0x00000000
    rsrc  entry         0x0                        0x600
```

The function's own doc asserted the opposite in as many words — *"Nothing else in the partition is
touched: `osos` and `rsrc` are Apple's bytes, unaltered"* — and that sentence is why nobody looked.

**Not fixed, and now the thing in front:** the corrected drive stops at **70 ATA and 71 695 lit
pixels**, which is where `ipod-boot retail` also stops. That is the older `ipod-boot`-vs-`ipod-gui`
divergence recorded below, and it was hidden behind this one.

**Not established:** whether every IPSW family's post-update `rsrc` takes `LOAD_ADDR_5G`. The
reference drive measured is a 5G's; the drive that exposed this was built from a 5.5G bundle. One
family measured, the other inferred from `osos` sharing the constant.

**Also unfixed, and it is an instrument:** `--check-images` calls the broken drive **OK**. It reads
the directory, reports `osos` present and `aupd` not armed, and has nothing to say about an `rsrc`
that cannot be loaded where it claims.

## ~~The window's high-level boot put the OS beside SDRAM instead of in it~~ — FIXED 2026-08-25

Found by pressing `Start` on a first run. Every synthesised iPod died in about a third of a second:

```
stopped: lost 33554432 at 8388485 instructions
```

`33554432` is `0x02000000` and it is a **program counter** — `Stop::Lost(pc)`, the CPU having left
every mapped region. The arithmetic names the fault before anything is opened:
`8 388 485 × 4 = 33 553 940` and `0x02000000 − 33 553 940 = 0x1ec`, so the CPU walked from `0x1ec`
to the top of a 32 MB window without taking one branch. `0x00000000` decodes as `andeq r0, r0, r0`;
it was sliding through zeros.

**`emu::build` registered the OS as a region at `0x10000000` and a live mirror at 0, and started the
CPU at 0.** Region lookup is first-match and `map_hardware` had already put 64 MB of `sdram` at
`0x10000000`, so the `osos` region was read by nothing — SDRAM was zeros with a copy of the OS filed
behind it. About `0x220` bytes into its own entry RetailOS programs the PP's remap windows at
`0xf000f000`, one of which is `0x00000000..0x01ffffff -> 0x10000000`. `Memory::translate` runs ahead
of the region list, so from that instruction on every low address resolved into the zeros and the
code vanished from under the program counter.

**Apple's own bootloader is the oracle and it does neither thing.** `ipod-boot retail` on a drive
that boots: 58 `READ DMA` put the firmware partition **into** SDRAM at `0x10000000..0x10736000`, and
the console then says `Running 'osos' 0 from 0x10000000`. The high-level boot now does the same —
the bytes are written into SDRAM and the CPU starts at `load_at + entry` — so there is one storage
and the remap points at it.

| `ipod-emulator --headless=200000000`, same ROM and drive | before | after |
|---|---|---|
| ending | **`Lost(33554432)` @ 8 388 485** | `BudgetExhausted` @ 200 149 075 |
| ata commands | **0** | **290** |
| code buckets | 2 097 122, every one of them the slide | 20 196 |

Covered by `emu.rs`'s `a_high_level_boot_survives_the_os_remapping_low_memory_onto_sdram`, which is
the same failure in a twenty-one-instruction operating system and needs nothing out of `resources/`,
and by `a_synthesised_rom_boots_the_os_and_this_needs_resources`, which is the whole boot.

**And what it was nearly filed as.** The run's log held twenty-five identical high-level boots and
no reason for any of them, so it read as a retry loop. There is no retry loop — `session` parks on
`wait_after_stop` and only a power command moves it, and every one of those is queued from
`on_start_device`, which is reached from a press and from nothing else. Twenty-five boots was
twenty-five presses. What was actually wrong is that **a machine that stopped printed nothing**:
`build` prints two lines and the stop path printed none. It prints `stopped: <reason>` now, on the
same stream as the boot line it ends, and a second identical ending says it is the second.

---

## ~~`ipod-boot <recipe> --flash=FILE` ignored the file~~ — FIXED 2026-08-25

Every recipe appends the caller's flags after its own, and `trace` reads a single-valued flag with
`args.iter().find_map(|a| a.strip_prefix("--flash="))` — the **first** match. So

```sh
ipod-boot warm --flash=my-synthetic.bin
```

composed `… --flash=<the configured retail dump> … --flash=my-synthetic.bin`, booted the retail
dump, and named it in its own output (`sysinfo at 0x40015898, sdram_size 0x4000000, from MA146`).
The same held for `--disk=` and for every recipe. Every `warm` measurement anyone had taken with
`--flash=` was taken on the wrong ROM, and nothing said so.

Fixed twice over: `resolve` reads `--flash=`/`--disk=` as **inputs**, ahead of `FLASH=`/`DISK=`, so
`--print` reports `command line`; and `passthrough_wins` drops the recipe's own copy of any
single-valued `--key=` the caller spelled — only keys the caller wrote, and only from the recipe's
half of the argv. `--osos-at=` is exempt by name, because `trace` collects it with `filter_map` and
`ipod-boot warm` writes one deliberately, so taking it away would be a fix that broke a mirror.
`every_repeatable_flag_a_recipe_writes_is_exempt` reads `trace.rs` and holds that exemption list to
exactly the flags that need to be on it.

---

## ~~The window declares the cold boot over 2 250 000 instructions in, before the drive has answered~~ — FIXED 2026-08-25

Found by booting Apple's software from the bench for the first time. The window's start path **does**
boot RetailOS — 768 ATA commands, the co-processor drawing, and **75 267 non-black pixels**, which is
`research/10` Addendum 10 §8's own fingerprint for this exact machine, to the pixel. What was wrong is
what the window *said about* that boot.

```
                                 before            after
the window leaves `Booting`     2 250 000     823 624 842 instr
  with                        0 ata, 0 lit    765 ata, 75 267 lit
  and publishes                 2 250 000     823 593 896 instr — 94.4 % of the boot, not 0.26 %
the first pixel lights         42 999 970 instr     0 ata
the drive first answers        57 499 970 instr
the machine stops working     872 043 218 instr   768 ata   75 267 lit   2 co-proc frames
```

At the instant the bench stopped saying *booting* and started saying *running*, the drive had
answered **nothing** and the panel was **black**. The first lit pixel was nineteen times further on;
the first ATA command twenty-five times.

**The cause was the signal, and it was chosen from a measurement taken on a different machine.**
`emu::boot_end`'s observed arm ended the boot phase on the first `0x8001052a` — RetailOS asking the
click wheel for autonomous frames — reasoning that *"a machine asking for input is a machine that has
finished starting"*. Cold-booting from Apple's own NOR, that command arrives from the **boot ROM**
long before RetailOS is loaded: `--storeaddr=0x7000c120` puts it at `@2 211 983` from
`pc = 0x4000e654`, 55 M instructions before the drive answers at all. `ipod-machine`'s snapshot code
had said so in as many words — *"the firmware turns it on once with opcode `0x052a` **early in the
boot**"*.

**And watching for a later one would not have helped**, which is the half a control caught.
RetailOS does send its own; the window's boot sends **five** `0x052a` commands in total, and
RetailOS's earliest is at `@111 545 868` — still only 12.8 % of the boot — while its other three
arrive *after* the machine has already stopped working. No arrival of this command is the end of a
cold boot.

**Fixed by measuring what a booted machine does that a booting one does not: it halts.**
`emu::Quiet` ends the boot phase on an 8 M-step trailing window that is 95 % halted with at least
one ATA command issued. Over the whole 872 M cold boot the halted fraction never exceeds **61.7 %**;
from 823.6 M it holds **99.7 %** for ever. It needs no detection of which operating system is on the
drive — Rockbox's 400 M-step budget executes 77 264 434 instructions, 80.7 % halted, on a boot of
about 100 M. `research/10` Addendum 32 is the measurement, the candidate window widths, and the
control that made an `--enterlog` zero worth reading.

**The denominators already learned are dropped, once.** `main::Learned::boot` wrote `Out::booted_at`
to the device library, so every settings file written before today carries
`device.N.boot_instructions = 2250000` and nothing would ever have cleared it —
`Settings::set_boot_shape` runs only when a recipe is committed, and a device nobody edits is never
committed. The key is now `device.N.cold_boot_instructions`: a key's name is a promise about what its
value measures, the value's meaning changed, and `settings.txt`'s own header states the mechanism —
*"keys this version does not know are ignored"*. The stale line is read by nobody and is gone at the
next save. Those devices draw no fraction until their next real boot, which is what a device that has
never booted draws.

**How to see it**, in one command — it needs `resources/`, so it is `#[ignore]`d:

```sh
cargo test --release -p ipod-gui --bin ipod-emulator \
    the_bench_boots_apples_software -- --ignored --nocapture
```

It prints the whole boot as a timeline of halted fractions, every `0x052a` the boot sent with the
instruction count of each, and what the window said about it — and it now **asserts** the three
numbers this entry is about instead of printing them under a `KNOWN BUG` heading.

## ~~`ipod-boot retail` and `ipod-gui` do not boot the same machine~~ — ROOT-CAUSED + FIXED 2026-08-26

Same NOR dump, same `PRISTINE` drive, both pinned on the command line:

| | ATA commands | co-proc | what is on the panel | instructions |
|---|---|---|---|---|
| `ipod-boot retail` | **70** | 4 kicked / 2 updates | the Apple logo | 1.2 G, still going |
| …`--clickwheel` | 70 | 4 / 2 | the same | 1.2 G |
| …`--clickwheel --bcm-registry` | 70 | 4 / 2 | the same | 1.2 G |
| `ipod-gui`'s start path | **768** | 4 / 2 | the language picker, 75 267 lit | 872 M, then quiet |

The trace front end stops at Apple's bootloader's own screen and stays there; the window boots
through to RetailOS's first interactive screen. The two build the machine in different places —
`trace.rs`'s flag parsing and `emu::build` — and the click wheel is not the difference and the
co-processor's GENCMD registry is not the difference; both were tried.

**Why it matters more than it looks.** `ipod-boot` is what `research/` was measured with, so any
figure in that directory quoted from a run past ~70 ATA commands describes the machine that stops at
the logo. It also cost this file a wrong sentence: `--enterlog` reporting zero arrivals at all five
of RetailOS's `0x052a` senders over 1.2 G was written up as *RetailOS never sends the command*, when
what it measures is a machine that never reaches the code. Found while fixing the entry above.

**One datum for whoever picks this up, measured 2026-08-25 while fixing the high-level boot.**
*Apple's bootloader is not where the trace front end stops.* `BUDGET=1500000000
DISK=resources/drives/ipod8g-retail.PRISTINE.img ipod-boot retail` prints

```
Running 'osos' 0 from 0x10000000
```

and the last instructions of that run are at `0x0029d944` / `0x00289e98` — **low** addresses, which
on the cold map are RetailOS itself seen through the remap window it programmed. 140 function names
were recovered from loaded SDRAM. So the bootloader hands over and RetailOS executes for the rest of
the budget; what it does not do is ask for the drive. Counted the same day, one line printed per
`rebuild_mmap_aliases`: `ipod-boot retail --clock=5` at 600 M programs those windows **56** times,
and the window's high-level boot on the same drive programs them **408** times in 400 M and reaches
**484** ATA commands. Whatever divides the two front ends, it is downstream of the handover and it
is not the address map.

### It was two defaults, and neither was the address map

Both front ends build the machine in their own code — `trace.rs`'s flag parsing and `emu::build` —
and they disagreed about exactly two knobs. Each is worth an order of magnitude on its own.

**1. The second core.** `trace` ran it unless told not to; the window runs it only under
`--second-core`. Same NOR dump, same `PRISTINE` drive, `BUDGET=900000000`:

```
ipod-boot retail --no-second-core       766 ata
ipod-boot retail (two cores)             70 ata
ipod-emulator --headless                769 ata   75 267 lit   the language picker
ipod-emulator --headless --second-core   70 ata    2 916 lit   Apple's logo
```

The same factor of eleven in **both** front ends, so it is the coprocessor and not a harness. It
was defaulted on in `research/04` ledger row 7 on the evidence that *"every recipe is identical
with one core and two — retail 599 ATA commands and 2 916 non-black pixels"*, which was true then.
The one-core boot has since gone to 769 and 75 267 — Apple's logo replaced by RetailOS's first
interactive screen — and the two-core boot did not come with it. **The premise expired**, so the
default is one core again and `--second-core` is where the defect now lives. Row 7 is reopened,
because one core puts its `COP_STATUS` override back on the retail path.

**2. The co-processor's GENCMD registry.** The window sets `bcm.registry` unconditionally; `trace`
required `--bcm-registry`. This is the whole of the *panel*, and it was tried in the table above
and ruled out — at 70 ATA, on a machine that never reached the code that reads it. Retried once the
first fix let it get there, one core, `BUDGET=1500000000`:

```
without the registry   769 ata    2 916 lit   Apple's logo
with the registry      705 ata   75 267 lit   the language picker
```

**3. The clickwheel.** The window builds one unconditionally; `trace` required `--clickwheel`.
A real iPod always has one. This was the whole of the ATA residual left by the first two:

```
without the wheel   705 ata
with the wheel      769 ata      <- the window's own number
```

**Both front ends, no flags on either side:**

| | ATA | instructions | panel |
|---|---|---|---|
| `ipod-boot retail` | **769** | 872 646 182 | **75 267** |
| `ipod-emulator --headless` | **769** | 872 236 211 | **75 267** |

The same ATA count, the same screen to the pixel, instruction counts 0.05 % apart. Closed.

One asymmetry survives and is **not** closed: the window reaches 75 267 with `bcm.registry`
ablated and `trace` does not, which `emu::build`'s own comment records from 2026-08-24. The two
still need different things to draw, and neither knows what.

**What this costs.** Every figure in `research/` taken through `ipod-boot` past ~70 ATA commands
describes the machine that stalled at the logo, and that is now a re-baseline rather than a mystery.
`--ppm` was no help in finding it: on the `--boot-osos` path it sat below an early return and wrote
nothing at all, and once that was fixed it wrote 76 800 magenta pixels, because it dumps the *game*
framebuffer and not the panel. `--bcm-dump=e0000:140:f0:FILE` is the one that reads what the window
counts.

## ~~The window opens at its minimum height, not its preferred one~~ — FIXED 2026-08-21

**The window never did that, and the report this replaces was written off a trace that printed two
moments on adjacent lines.** Measured from outside the process with the accessibility API — the real
`NSWindow` frame, not the program's opinion — the window is **1180 x 878 outer** at 0.5 s, 1 s, 2 s,
3 s and 5 s after launch, in every run. 878 outer is 846 client plus a 32 px title bar: the preferred
size, held. **It reads 1180 x 878 with `MIN_HEIGHT` set to 846 as well** — measured, because that was
the change everyone expected to be the fix. All raising the minimum does is stop the third block being
*printed*: the dump is gated on the fit changing, and the only term a resize moves is the too-short
boolean.

**What was really wrong is smaller and worse.** Slint clamps a not-yet-existing window's size *up* to
the declared minimum — `update_window_properties` runs before `set_visible`, the adapter's size is
still 0 x 0, and the clamp writes `min-width x min-height` into the pending window attributes. So the
window is **created** at 880 x 400 and resized to 1180 x 846 **before it is ever mapped**. Both sizes
then arrive as two queued `Resized` events in creation order, and this program computed `k` and the
too-short boolean from the first one — a size no window was ever on screen at. `too-short` went true
on every launch. Nothing read that boolean at the time (GUI.md §20 item 15), so it had no drawn
effect; it was wrong state published by the program. **§9.5's pane reads it now**, which is what
would have turned it into a first run that replaced the bench with a message about a display that
was tall enough — so this fix is what that pane is standing on.

The trace made it look like a resize because `dump_layout` printed `window` — Slint's **cache**,
which the winit event filter runs one event ahead of — beside a fit computed from a different source.
The `880 x 400` line was the creation size printed against a cache that had already caught up.

**The fix**, in `tools/ipod-gui/src/main.rs`: `own_height_logical` asks
`winit::Window::inner_size()`, the platform, now — not the `Resized` payload (a size the window
*had*) and not `slint::Window::size()` (a cache that is stale in both directions inside the filter).
`live_scale` takes the scale factor from the same place, so both halves of a logical height come from
one moment. `MIN_HEIGHT` is untouched, and raising it was never the fix: at 846 the third block
merely stops being *printed*, because the dump is gated on the fit changing.

```
window      2360 x 1692 physical — Slint's cached size, which inside the event filter is one event old
platform    2360 x 1692 physical, 1180.0 x 846.0 logical at scale 2 — winit::Window::inner_size(), asked now
measured    846.0 logical — the height the fit below was computed from
```

`IPOD_LAYOUT=1` prints all three sizes now, and `measured` is compared against `platform` rather than
against the cache — so a difference on that line means a defect instead of an expected lag.

**Why no test caught it, and this is the part worth keeping.** The suite was green — 482 tests — and
`the_column_terms_sum_to_the_declared_chrome`, `the_too_short_state_is_an_input_with_nothing_reading_
it` (since retired with the gap it asserted) and the whole `fit` module all passed. Every one of them checks arithmetic about a window. None
launched one. The guard is `the_fit_is_computed_from_the_size_the_platform_reports`
(`tools/ipod-gui/tests/startup_fit.rs`), which launches the real binary, reads `IPOD_LAYOUT=1`, and
**resizes the window from outside the process** by an amount chosen after it is running. That last
part is not decoration: an earlier version compared the program only with itself, and a
`own_height_logical` replaced by a constant — no platform call at all — passed it while the binary
believed 846 with the window 700 px tall. Five breaks were each proved to make it red, including that
one.

**Related but not the same, and now closed**: GUI.md §20 item 15 recorded the too-short state
having no §9.5 pane. It is reachable — on a 1280 x 800 display, which gives 735 usable logical px
against the 809.8 the iPod at 1:1 needs, at every scale factor. That was a real open defect, it was
never this one, and `ShortPane` in `ui/bench.slint` is the answer to it.

## ~~The window offered no way to make an iPod once you had opened it and closed it~~ — FIXED 2026-08-21

**The state is reached by opening the program, looking at it, and closing it.** `Settings::welcomed`
is written when the bench is wired, before any press, so the second launch on an empty library was
already "not your first minute" — and that bench had no route to an iPod at all. The plan was not
filed, the drawer stayed shut, the cradle was drawn `fg-dim` and unpressable, and pressing it
answered *there are no devices in the library yet, so there is nothing to start*, while the shelf
row above went on saying *the centre button makes one*. The one promise the README is built on was
gone permanently, with no error and no way past.

GUI.md §9.1 and §10.3 both describe that bench correctly — *the ghost iPod, `No devices yet`, cradle
label `press ● to make an iPod`* and *both routes offered equally*. The flag was meant to stop the
**welcome copy** returning, which is the bug §10.3 exists about; it disarmed the button instead.

**The fix** is that `Offer` has a fourth state, `Again`, and three of its four carry the plan;
`empty_device`'s `startable` reads `caps.download` alone rather than `first && caps.download`; and
the press is routed **per press, by the row that was pressed**. That last part fixed a second defect
of the same family in the other direction: `has_plan` was one boolean computed at startup, so with a
half-made first-run device sitting beside one somebody had composed by hand, pressing the composed
device **resumed the first run** instead of starting it.

Two tests: `the_wizard_does_not_come_back` (extended — it asserted the plan was *not* filed on the
second launch, which is how the gap was locked in) and
`a_bench_that_is_empty_a_second_time_still_makes_an_ipod`, which drives the registered handler.

## ~~A finished drive could be built and never recorded~~ — FIXED 2026-08-21

`Queue::busy()` reads `JoinHandle::is_finished`, so it goes false the instant the worker thread
exits — and `pump_once` stops the 100 ms timer as soon as it does. A report sent in the window
between the drain and that check was therefore stranded in the channel for ever, because nothing
would ever drain again. For the install's `Done` that is an 8 GiB-apparent drive sitting on disk
with its real name, which the library never learns about: `settings.disks` empty, the Rail stuck on
`Working`, and the next press building `my-5.5g (2).img` beside the orphan.

The close path lost the same report a second way: `Queue::stop` drained the channel looking for one
`Cancelled` and threw everything else away, so a window closed between the install's rename and the
next tick wrote a settings file that did not mention the drive.

**Fixed** by draining once more after observing `!busy()`, and by having `stop` apply what it drained
through the same path a tick uses. The interleaving itself is a few microseconds and no test can
force it; `a_run_that_finished_before_the_first_pump_is_still_recorded` and
`stopping_on_the_way_out_records_a_drive_that_was_finished` cover the consequence, offline, and both
were proved red.

## ~~A resumed first run never ticked the steps it skipped, and never said it had finished~~ — FIXED 2026-08-21

The §10.3 case: a first run fails at the build, and is relaunched. The bundle is in the cache and
verifies, so the run resumes at the build — and `Queue::press`'s resume branch updated sub-lines and
nothing else. `fetch Apple's firmware` sat `Planned` for the rest of the run, and `self.done` kept a
hole at index 1, so `first_unticked()` answered 1 for ever. §12.2's handoff note is gated on it, so
the drive finished, the timer stopped, and the window said nothing at all.

Only reachable across processes: the same-process retry was green because `pump` had already ticked
those steps. `a_resumed_run_ticks_what_it_skipped_and_reports_the_handoff` drives it offline.

## ~~An interrupted download left a partial file nobody could see or delete~~ — FIXED 2026-08-21

`fetch_watched` removes its `.part` when the **watcher** stopped the transfer and on no other path,
so curl 7 / 18 / 28 / 56 — a refused connection, an interrupted transfer, the common ones — left a
partial in the firmware cache. Nothing showed it: `Rail::fail` clears `cancellable`, so no `Cancel`
was drawn, and neither `Retry` nor `Provide` routes to the delete, so the path sitting in
`Entry::temp` was unreachable. Nothing here resumes a download, so those bytes were worth nothing.

`a_transfer_that_ends_early_leaves_no_partial_file` drives it against a local one-shot listener that
promises the release's length, sends 64 KiB and hangs up — no packet leaves the machine.

## ~~`build_volume`'s pre-write refusal was 32x under the real FAT32 floor~~ — FIXED 2026-08-21

`refuse` checked `sectors <= DATA_LBA + 65_536`, which is one **cluster count** rather than one
cluster count times 32 sectors each. So a 65 537-sector drive passed the check that exists to catch
exactly that, the file was created and `set_len` to size, and `fat32` then refused with *"2046
clusters, which is FAT16 territory"*. A pre-write refusal that lets the write start is not one.
`MIN_FAT32_SECTORS` is derived from `FAT32_MIN_CLUSTERS`, `FAT32_SPC` and the FAT itself now, and
the refusal says which of those it applied.

## ~~A cancel that arrived a moment too late was accepted and then vanished~~ — FIXED 2026-08-21

The worker's last cancellation boundary is before the install's rename. `Queue::cancel` answers
`true` for as long as the thread is alive, which is a few microseconds longer — so a request could
be accepted, the run finish correctly, and nothing ever say what had happened to it. It now reports
`Report::TooLate` and the Rail carries *The run finished before the cancel could take effect.
Nothing was undone.*

## ~~A worker that could not be started said nothing at all~~ — FIXED 2026-08-21

`Worker::spawn` ended in `.ok()`, so a failed `thread::spawn` became `handle: None` — which reads as
*already finished*. `press` returned `Press::Running`, the timer started, the first tick found
nothing to do and stopped it, and the window sat on one ticked step and four `Planned` ones with no
failure anywhere, nothing on the Rail and nothing on stderr. Out of file descriptors or out of
thread stacks is the one resource failure that is genuinely plausible here, and it was the one that
said nothing. `spawn` is fallible now and the error becomes a `Class::Permission` refusal; the
compiler is the guard, because a `Result` cannot be dropped silently.

## ~~A test downloaded 6.5 MB from Apple and wrote an 8 GiB file, and asserted nothing about either~~ — FIXED 2026-08-21

`the_registered_centre_button_starts_the_first_run_on_an_empty_library` was not `#[ignore]`d and
drove the real registered handler three times. Each press reached `volume::probe`'s
`set_len(8_589_934_592)` on the developer's own disk and spawned `curl` at Apple; the download
stopped only because the queue was dropped at the end of the test, up to one 100 ms tick later. It
asserts device count and seed identity, neither of which needs a worker. The drives directory is a
**file** in that test now, so the probe refuses and the press stops after the mint.

The same run left one `ipod-gui-data-<pid>/` in the system temp directory per test process, for
ever — 93 of them when somebody counted. `DataDirGuard` takes its directory with it now, and only
the outermost guard does, because the lock is re-entrant and a first cut of this deleted the tree
halfway through the test that had set it up.

## ✅ ~~A wheel gesture makes RetailOS write through a null pointer and destroy its own IRQ vector~~ — FIXED 2026-09-05

> **The cause was a missing coprocessor, and the null was a symptom.** RetailOS's voice pool is
> filled by a subsystem that cannot start on one core, so the allocator returned null and
> `configure(NULL, 8000, 8, 1)` wrote onto the IRQ vector at `0x18`. The second core could not run
> because a word read of `CPU_QUEUE` took `read32`'s fast path and never reached the clear in
> `read8_inner` — see `research/03` §57. With two cores, **the pool is populated and the store is
> gone.** Same descent, same drive, `--second-core` the only variable, dumping the pool this whole
> entry is about:
>
> ```text
> two cores  1088342c  10 c2 86 10  5c c1 86 10  50 ff ef 13  a4 fe ef 13
>            -> four live voices: 0x1086c210 0x1086c15c 0x13efff50 0x13effea4
> one core   1088342c  00 00 00 00  00 00 00 00  00 00 00 00  00 00 00 00
> ```
>
> And the store site itself, armed with `--enterlog`:
>
> ```text
> two cores  0x001465d0 x11   0x00146504 x4    vector page: 16 stores, NONE at 0x18
> one core   0x001465d0 x1    0x00146504 x2    vector page: 29 stores, 0x0018 IRQ FATAL
> ```
>
> Eleven executions and no vector-page write: the store is not being skipped, it is storing into a
> voice that exists. **The audio subsystem starts.** Everything below about the empty pool, the
> thirteen unstarted subsystems, the inert capability layer and the activation pass nobody calls was
> measured on a machine missing half its processor, and is kept because it is how the cause was
> found — not because it still describes this emulator.
>
> **And the menu does move.** The runs that said otherwise were starved: a 2.6 G budget buys 520 s
> of firmware time and RetailOS does not answer the first press until **1 423 s**. Stated in the
> iPod's own clock — `--until=2450s`, budget demoted to a ceiling — the same descent walks Language
> list -> `iPod` main menu -> several levels down -> **Slideshow Settings, fully drawn**. Control
> with no wheel input, same duration: five pictures, the last at 200.8 s, and nothing for the
> remaining 2 250 s. Wheel input is the only variable. See `research/12` §"RESOLVED".


**The menus stopped working on 2026-08-18 and nothing noticed for a fortnight**, because the failure
is silent: the script fires every step, the report says `106 of 106 steps fired`, and the panel holds
the language picker as though the input had simply been ignored.

**What actually happens.** About 300 ms after the first gesture, at @419 981 874:

```
0x001472d4  str  r1, [r4, #0x0]     ->  wrote absolute 0x00000000
0x001472e4  str  r2, [r4, #0x4]     ->  wrote absolute 0x00000004
0x001472ec  str  r3, [r4, #0x8]     ->  wrote absolute 0x00000008
0x001465d0  strb r1, [r0, #0x18]    ->  wrote absolute 0x00000018   <- the IRQ vector
```

Ordinary struct field stores. They land on the vector page because **`r0` and `r4` are null** — the
offsets and the absolute addresses are the same numbers, which is the whole proof and needs no
second run. `0x00000018` takes a **one-byte** `strb`, so the IRQ vector is left as three bytes of
Apple's branch and one byte of somebody's boolean.

The next interrupt therefore does not reach the handler. It branches into the boot ROM's own
signature string — `0x00000024` is `"alpl"`, `0x44` is `"20AF"`, `0x50` is `"P07-"`, all of
`portalplayer PP5020AF-07` — executes it as ARM, wanders to `0x0000000c`, and that IS the prefetch
abort vector. RetailOS's exception reporter then runs forever: **1 686 726 console writes**, and the
profile after the fault is **88 buckets** — 1.4 KB of code, all of it `printf`.

So `5 word reads of DATA` was never a firmware that stopped listening. It is a firmware with no IRQ
vector.

**Bisected to `7e30c1f`** (*the clock stops inventing time*, 2026-08-18) over the 181 commits since
the last known-good build, 9 steps. That commit is correct and is not reverted: before it a halted
core teleported `usec` to the next due interrupt, one 4 G boot skipped 2 531 061 ms, and an
untouched iPod powered itself off in seconds. What it changed is how much simulated time a unit of
work buys, and something RetailOS reads after a gesture is null on the honest clock and was not on
the free one.

**What has been ruled out**, each with its own run: the instruction budget (90 s of simulated time
costs 416 M instructions, and the descent was given 520 s), gesture pacing (30 s between gestures
fails; the old build passes at 1.7 s), press duration (300 ms `down=`/`up=` pairs fail exactly as
`press=` does), click spacing (4 ms and 100 ms give byte-identical counts), interrupt masking
(`CPU_HI_INT_EN`/`DIS` are written 14 times, all during boot, none during the input window), and the
`release` event (a script with no release at all wedges identically, after 12 reads).

### Where the null comes from, traced to the store that makes it

A four-entry table at `0x1088342c` is **zeroed at @46 945 058 and never populated**. The zeroing is
`0x000843a0`, a word-wise `bzero` — `mov r2,#0 / cmp r0,r1 / strcc r2,[r0],#4 / bcc` — and across a
whole run nothing else ever writes those four words. The slots are null from boot to crash.

A wheel gesture reaches an allocator over that table, `0x00217a70`, through a vtable dispatch at
`0x00239f24` (`bx r3`, `r3 = [r0+0x19c]`). It runs two passes:

1. **Find a free slot.** `is_busy(slot)` is `0x0014729c` — `ldrh r0,[r0,#0x68]`, nonzero means busy.
   With the slot null that reads absolute `0x68`, which is **inside the boot ROM's own
   `portalplayer PP5020AF-07` signature**, and the halfwords there are `0x3033`, `0x3034`, `0x3035`
   — the ASCII pairs `"30"`, `"40"`, `"50"`. Nonzero. **Every empty slot therefore reports itself
   busy**, and the search finds nothing.
2. **Steal the best slot.** `r8` starts at 0 (`0x00217a78`, and it is genuinely initialised — an
   earlier reading of this as an uninitialised register was wrong). No slot scores above `r6`'s
   starting 0, so `r8` stays 0, `r7 = 0`, and `r5 = table[0]` — null, like all four.

Then `configure(NULL, 8000, 8, 1)` at `0x001472ac`, whose `mov r4, r0` puts the null in `r4`, and
the four stores above land on the vector page. The guard at `0x00217b6c` checks the *result* of
`0x001465f0` and never checks `r4` itself.

`8000 / 8 / 1` is a sample rate, a bit depth and a channel count, and the pool is four deep — this
has the shape of a UI-sound voice allocator, which would make the empty pool a consequence of
**audio being unmodelled** (`README` §*What it does not do*: the Wolfson codec answers no I²C). That
identification is by argument shape and is **not** established; nothing here has read a symbol or a
string naming the subsystem.

### August was writing through the same null. It survived by luck.

The first reading of the divergence was wrong and is corrected here rather than above. `957d990`
**does** reach the allocator — 11 arrivals at `0x00217a70` and 11 at `0x001472ac` on the descent
that reaches Solitaire, with `r0 = 0` on every `is_busy` probe, exactly as today. The earlier
`NEVER REACHED` was measured on the *fast-paced* arm, which reads all 109 frames and never navigates;
the arm that actually reaches a game takes this path every time.

Page 0 at the end of that run says the rest:

```
0x00 = 00001f40 (8000)   <- clobbered      0x0c = ea00006b   intact
0x04 = 00000008 (8)      <- clobbered      0x10 = ea000070   intact
0x08 = 00000001 (1)      <- clobbered      0x14 = eafffffe   intact
                                           0x18 = ea000058   INTACT  <- the IRQ vector
                                           0x1c = ea00004e   intact
```

The `configure(NULL, 8000, 8, 1)` word stores landed in August too, on the reset,
undefined-instruction and SWI vectors — none of which RetailOS uses at runtime. **The one that is
fatal, the `strb` at `0x18`, did not land.** Today it does: writes at page 0 skip the read-only
`flash-low` region and fall through into SDRAM.

So the firmware bug is not new and the emulator did not cause it. **What changed is that we stopped
silently dropping the store that matters** — which makes today's behaviour the more faithful one and
makes "restore the old memory model" a fix that would only re-hide this. The empty pool is the
fault, and it is older than the regression.

**`--watch-range` counts attempted stores, not landed ones.** It reported 11 writes to `0x18` on the
build where that word never changed, and a first draft of this entry read that as "the write lands on
both". The hook is in `count()`, ahead of the store, so a write into a read-only region is counted
and then discarded. Recorded in `NEXT.md`'s instrument table.

### The whole chain, traced to the function that never runs (2026-09-03)

**`0x00217e04` is the pool's initialiser**, found by scanning the pool module for the only
instruction shape that can fill a slot — `str rD, [rN, rM, lsl #2]` — which occurs exactly twice in
it:

```
00217e20  mov r0, #0xa8              168 bytes
00217e24  bl  0x0025a974             operator new
00217e28  bl  0x00147354             construct
00217e2c  cmp r0, #0
00217e30  strne r0, [r4, r5, lsl #2]  pool[i] = the object      <- the fill
00217e44  str r7, [r0, #0x18]         priority[i] = 0x7fff
00217e48  blt 0x00217e20              four times
```

It has exactly one caller, `0x0023fa84`, inside `0x0023f8dc`, and **the whole of `0x0023f8dc` is
`NEVER REACHED`** — measured, along with `0x00217e04` and the constructor `0x00147354`, all three
zero on a run that crashes. `0x0023f8dc` is reached only from `0x0023fc50`, which has **no BL callers
at all**: it is dispatched through a pointer at `0x00677838`.

So the chain, end to end:

| | |
|---|---|
| `0x0023fc50` | never dispatched — its only reference is the word at `0x00677838` |
| `0x0023f8dc` | therefore never runs |
| `0x00217e04` | therefore never runs, so nothing ever `new`s the four objects |
| the pool | stays four nulls, which the C++ lazy static leaves it as **by design** |
| `0x00217a70` | a gesture asks it for a slot; `is_busy(NULL)` reads `[0x68]`, gets the boot ROM's ASCII, and reports every empty slot **busy**; the steal path returns slot 0, null |
| `0x001472ac` | `configure(NULL, 8000, 8, 1)` writes fields onto `0x00`, `0x04`, `0x08` and `0x18` |
| `0x18` | the IRQ vector. The next interrupt branches into `portalplayer PP5020AF-07` and runs away |

**This gap is long-standing, not a regression.** `957d990` also probes four null slots, so
`0x0023f8dc` has never run in this emulator. What `7e30c1f` changed is only whether step six's `strb`
lands — the three word stores onto the reset, undefined and SWI vectors landed in August too and
none of those vectors is used at runtime.

### Every measurement this session was made on a machine RetailOS was not written for (2026-09-05)

**The firmware sweep came back negative, and that is what made the next question worth asking.**
`iPod_13.1.3` — a different firmware generation from the `20.1.3` used all session — behaves
*identically*: 24 frames posted, 12 read, **29 vector-page stores**, the same null write. So this is
not a quirk of one Apple build. Every RetailOS we hold does it.

Which points at the machine. And there is one machine variable that was never changed in two days of
measurement:

```
                        single core          --second-core
ata commands                   347                     70
DATA reads                      12                      3   (boot queries only)
vector-page stores              29                     16   (bootloader only — NO null write)
panel                 language picker            Apple logo
```

**With the second core enabled the null write does not happen — because the machine never gets far
enough to make it.** It stalls at the boot logo. That is not a fix; it is the same defect
`research/06` records for `--cop-awake`, where Doom went from 3 982 ATA commands to **zero** — *"a
second interpreter that diverges before the firmware does anything observable."*

**The PP5021C has two ARM7TDMI cores and RetailOS is a dual-core operating system.** Our second core
does not work. So every conclusion in the entries above — the unstarted subsystems, the inert
capability layer, the activation pass nobody calls — was measured on a machine that is **missing half
the processor the firmware expects**.

That does not make those measurements wrong; they are all reproducible and they describe this
machine accurately. But it supplies something that was missing: a **bounded, known, plausible reason**
why a whole layer never starts, in place of an unfindable caller. If subsystem tasks are scheduled on
the COP, a machine whose COP diverges immediately would show exactly what we see — five subsystems up,
thirteen never started, and no activation pass.

**This is now the first thing to establish, and it is a real emulator milestone rather than a
mystery**: make the second core work, then re-run every measurement above. `research/06`'s
`--cop-awake` entry and `research/03`'s COP notes are the starting material.

### ✅ The second core works — and it is what stops the null write (2026-09-05)

The entry above says the first thing to establish is to make the second core work. It works, and
re-running the measurement on it does what that entry hoped: **the fatal store at `0x18` does not
happen with two cores.**

**The fault was one line, and not in the co-processor model.** Reading `CPU_QUEUE` is what clears it
and drops `MAILBOX_IRQ`, and that clear lives in `read8_inner`. `read32` has a fast path that
returns the four stored bytes straight from the region and never calls it, so a word read of
`0x60001010` took the message and left bit 29 set: the CPU was interrupted, read the queue, and was
interrupted again for the whole budget. The tell is that two numbers were *equal* — **2 953 894
reads of `0x60001010` and 2 953 894 interrupts taken**. Fixed by naming the mailbox page in
`page_is_plain`, the list every device window has to appear in, and the sixth time that list has
been the bug. Full account, recipe and the `peek32` recursion trap: `research/03` §57.

```
plain cold boot         before        after     one core
ata commands                70          620          619
interrupts taken     2 953 894      166 712            —
second core           spinning    asleep, 15 057 sleeps / 15 056 wakes
panel               Apple logo   language picker   language picker
```

#### The controlled pair, and the control that had to come first

Same route, same drive, same script, same anchor; the only variable is `--second-core`.

```
input at 210 s, on the picker      one core        two cores
frames posted                            31               31
frames DROPPED unread                    25                0
word reads of DATA                        5               31
vector-page stores                       29               16
store at 0x0018 (fatal)              1, from 0x001465d0   NONE
```

**One core drops 25 of 31 wheel frames and writes through the null pointer. Two cores read every
frame and never do.** That is the whole defect this file has been describing, and the missing half
of the processor is what produced it.

The first attempt at this pair proved nothing, and is worth keeping because the failure is a
standing trap. Both arms were anchored at **80 s**, and the picker does not draw until **200 s** —
so all 28 steps landed on the boot screen, both arms showed 16 benign stores and no `0x18`, and it
read as a fix. It was the absence of the *trigger*.

The 80 s came from `clean-run-matrix.sh`, whose comment records the picker at **73.2 s**. That is
not a route difference — `ipod-boot retail`, the canonical route, draws it at **200.4 s** on the
same drive, within half a second of the hand-rolled `trace --boot-osos --cold-boot` used here. What
differs is the **drive**: the matrix builds one per generation from an IPSW, and these runs use
`ipod8g-retail.PRISTINE.img`. A drive is part of the machine, and an anchor measured on one does
not transfer to another. **Take the anchor from the film's own `first_usec` — column 5 — for the
run in hand.**

#### What this does not yet claim

The crash is gone; **the menu still does not move.** Both arms draw five pictures and stop at the
language picker, so with two cores RetailOS now consumes every wheel event and survives, and still
does not act on one visibly. That is a different and much better-posed question than the one this
file opened with, and it is the next one.

#### Ruled out, in order, and what is left

Four things could have explained a menu that does not move. Three are dead on measurement.

| | measurement | verdict |
|---|---|---|
| the clickwheel model is wrong | Rockbox, same model, same script: a new picture per detent from 20.4 s, 12 distinct pictures | **dead** — the model is correct |
| the COP eats the frames | 31 posted, 31 read, **31 by the CPU and 0 by the coprocessor** | **dead** |
| the driver is confused about the device | 10 transmits, **0 commands the model has no evidence for**; reporting ON, receiver armed, IRQ 40 asserted 31×, all 31 acknowledged | **dead** |
| the CPU posts UI work to `COP_QUEUE`, which is storage-only | every write in `0x60001000..0x6000103f` during a live descent: `SET` ×4, `CLR` ×4, `CPU_QUEUE` ×24, **`COP_QUEUE` ZERO** | **dead** |

The frames RetailOS receives are the frames Rockbox receives — a select press arrives as
`0xc000011a` (`buttons 0x01`), and a rotation steps `pos 0` through `pos 14`, one frame per detent.

And the event is not dropped on the floor: **`SET` and `CLR` are written 5 704 instructions after
the select press** (`@1050420018` and `@1050420037` against a frame at `@1050414320`), which is
`thread-pp.c`'s `core_wake` / `core_sleep` handshake. The button reaches cross-core scheduling.

So RetailOS receives every event, acknowledges it, schedules against it, and draws nothing. What is
left is above the driver and above the mailbox — and the one address that is known to be on the old
path is `0x001465d0`, the store that used to land on the IRQ vector. Whether two cores reaches it at
all is the next measurement.

#### Ruled out: the coprocessor is not eating the events

The obvious suspicion, once two cores were running, was that the COP had taken over the wheel and
the CPU's UI was waiting for frames that were being consumed elsewhere. It has not. `data_reads`
now splits by asking core — there was no instrument for this, because with one core there was no
question — and on the descent above:

```
clickwheel: 31 frames posted (0 dropped unread), 31 word reads of DATA (31 with a frame waiting)
  31 by the CPU, 0 by the coprocessor
  10 transmits started, 0 of them commands we have no evidence for
```

**Every frame is read by the CPU. The coprocessor reads none.** The firmware also talks back to the
wheel ten times and never sends a command the model has no evidence for, so the driver is running
and is not confused about the device. Whatever stops the menu moving is downstream of a driver that
receives every event, on the core that draws.

### The capability receives exactly one virtual call, and it is a no-op (2026-09-05)

Two measurements that close off the tree-walk thread entirely.

**The subsystem manager is not a tree node and never was.** Its constructor, in full:

```c
void FUN_001e080c(void) {
  puVar1 = FUN_0018afb8();
  *puVar1 = DAT_001e0834;                        // vtable 0x00670720
  *(undefined1 *)((int)puVar1 + 0x1a) = 0;
  puVar1[7] = 0;
  *(undefined4 **)(DAT_001e0838 + 8) = puVar1;   // register in a global. that is all
}
```

No parent, no attachment, no list insertion. It is a standalone singleton, so **the `+0x84` tree walk
was never going to reach it** — the two share an offset and nothing else. That thread is closed.

**And on the capability object, only one slot is ever dispatched.** `--readlog` on three adjacent
vtable words in one run:

| slot | what it is | reads |
|---|---|---|
| `+0x20` `0x006706c4` | `FUN_001dee48`, *activate me* | **0** |
| `+0x24` `0x006706c8` | `0x0018ce80`, a base-class `bx lr` | **1** |
| `+0x28` `0x006706cc` | `FUN_001dee1c`, *request subsystem 8* | **0** |

So the `"Str "` capability is constructed, registered, made current — and the only virtual call it
ever receives in a whole run **does nothing**. The two methods that would start audio are never even
looked up.

That single `+0x24` call comes from `FUN_0018ccb4`'s *second* pass, the one that runs unconditionally.
The *first* pass — `+0x20`, activate — is the one gated behind `r6 == 0`.

**Stated as plainly as the evidence allows: in this image, as executed here, no live path calls
`FUN_0018ccb4(owner, 0)`.** Its only caller passes a non-null capability by construction; the two
routes through `FUN_0018cb20` are an orphaned function and a slot nothing dispatches. Either one of
those is live on real hardware for a reason not visible here, or activation happens by a path not yet
found.

### RETRACTED SAME DAY — the audio node is NOT in the tree (2026-09-05)

Enumerated the 25 objects the `+0x84` walk visits, with `--regs-at` at the dispatch:

```
13e425ac  13e4219c  13e420c4  13e41eb0  13e41e60  13e3fd34  13e3f45c  13e3e834
13e3e730  13e3e5a4  13e3e46c  13e0697c  13e06878   … 25 in all
```

`0x13e4219c` is in that list, and it is also the object carried in `r3` when the `"Str "` capability
is constructed. **I read that coincidence as "the node that owns audio is walked" and it is not.**

Checked properly, by dumping the vtable pointers instead of matching addresses between two lists:

```
0x13e4219c  vtable 0x0066c8f0     <- in the walk, but a DIFFERENT class
0x13e36d64  vtable 0x00670720     <- the subsystem manager; its +0x84 is FUN_001dfdb0
```

`FUN_001dfdb0` — the route to activate-all — is slot `+0x84` **of `0x00670720` only**. `0x13e4219c`
has a different table, so its `+0x84` is some other method entirely, and visiting it says nothing
about audio. **The original reading stands: `0x13e36d64` is not in the tree, and membership is the
gap.** The timing observation below is still a true fact about the ordering and is no longer offered
as the explanation.

**The mistake is the same shape as the caller-scan one earlier today**: an address appearing in two
lists was taken as identity without checking what class it belonged to. Two objects can both be
"visited" and share nothing. Dump the vtable; do not match on addresses.

**Also settled in passing:** the isCurrent predicate (`FUN_001ea534`, slot `+0x9c`) is a **UI label
chooser**, not an activation path — both of its callers use its answer only to add 1 to a resource
index and fetch a different string. It is asked seven times and answered *no* seven times, and
nothing acts on it. The vtable base is confirmed as `0x00670720` by that offset, which also confirms
route B is slot `+0x84`.

### A behavioural target: the wheel should spin the disk, and here it does not (2026-09-04)

**Operator memory, recorded as such:** on a real iPod at the language picker, *moving the wheel spins
the drive*. That is a signature of the working machine, and it is directly measurable here.

Measured, same ROM, same drive, same budget, one variable:

```
no input, to 140 s     ata commands: 347
20 detents, to 140 s   ata commands: 347
```

**Identical. Wheel input causes exactly zero disk activity in this emulator.** The click's sound
object (`0x10882440`) is already resident when `FUN_001b9168` is entered at `@419.9 M`, so nothing on
that path needs the drive — which is what "audio never started, so nothing ever asks for anything"
looks like from the outside.

**This is worth more as an acceptance criterion than as a clue.** When the fault is fixed, a run with
wheel input must show *more* ATA commands than one without. That is a cheap, mechanical check that
does not depend on reading a screen, and it can go in the boot matrix.

**And it explains the Rockbox/RetailOS asymmetry the operator raised.** Rockbox works here precisely
because it does none of this: it drives the panel and the drive itself and never touches RetailOS's
capability, subsystem or audio machinery. Rockbox passing on all three ROM/IPSW pairs therefore
proves the ATA path, the drive and the wheel are sound — which is exactly why the remaining fault has
to be inside RetailOS's own initialisation and nowhere else.

### The timeline, and what slot `+0x84` actually is (2026-09-04)

Slot `+0x84` is not "activate this object" — it is a **tree-walk visitor**:

```c
void FUN_001d2f08(node, ...) {
  (**(code **)(*node + 0x84))(node);      // visit this node
  FUN_001e2828(&iter, node + 6);          // iterate its children
  while (FUN_001e27e0(&iter, &child))
    (**(code **)(*child + 0x84))();       // visit each child
}
```

It runs **exactly once**, at **@127.5 M**, from `0x001d2910`, rooted at `0x13e42708` — one visit to
the root and **24 to children**. The subsystem manager `0x13e36d64` is **not among the 25**.

**The order rules out the obvious guess.** Measured entry times on one run:

| @instr | what |
|---|---|
| 53 201 100 | the subsystem manager `0x13e36d64` is constructed |
| 127 575 496 | the `+0x84` tree walk runs, 25 nodes, manager not among them |
| 217 182 667 | the `"Str "` capability `0x10874aa8` is constructed |
| ~351 700 000 | five subsystem-start messages; the capability is made **current** |
| 359 641 547 | the language picker draws |
| ~419 980 000 | first input → the null store → the IRQ vector dies |

So the manager **already existed** when the walk ran — this is not a construction-order race. It
simply is not in that tree. And the capability it would have to activate did not exist until 90 M
instructions *after* the walk, so that single early walk could not have started audio even if the
manager had been visited.

**Which means a second activation must happen on a real iPod, later** — after the capability is
constructed at 217 M and before the picker at 359 M. Nothing in this machine performs one.

### Route B is a method on the subsystem manager, and it is the only one never called (2026-09-04)

`FUN_001dfdb0` — the route that reaches *activate-all* — is **vtable slot `+0x84`** of the class
whose table is at `0x00670720`. The constructor at `FUN_001e080c` installs that table and stores the
object into a global at `0x10822eb4`; read at runtime, that global holds **`0x13e36d64`** — which is
the **same object** `r0` carries in all five subsystem-start message sends.

So route B is a method on the **subsystem manager itself**, and that object is anything but idle:
`--readlog` on its vtable pointer counts **233 dispatches** across a run, from a dozen sites in
`0x001e0xxx` and beyond.

**And slot `+0x84` is not one of them.** `--readlog` on `0x006707a4` reports **zero**, against a
control in the same run — `0x006706c8`, the slot that *is* dispatched, read once by the thunk at
`0x0018ce50`. The instrument works; the answer is a real zero.

So the object is constructed, registered, and used two hundred times, and the one method that would
activate its capabilities is never invoked. Twenty-one sites in the image dispatch slot `+0x84` on
*some* object, so the mechanism is ordinary — this object simply never receives it.

**The state of the whole question, in one line:** every link from *activate-all* down to *Brick plays*
is present, measured, and understood; the entry to that chain is one virtual call that this machine
never makes, and nothing found so far explains why a real iPod makes it.

### Re-verified counts after the scan fix (2026-09-04)

Every count taken with the broken scan was re-run. Most held; one did not:

| | buggy | corrected |
|---|---|---|
| RTXC task creator `0x0011c808` | 36 | 36 |
| message sender `0x0018ad88` | 18 | 18 |
| voice-pool accessor `0x00217968` | 12 | 12 |
| **subsystem request `0x000cd30c`** | **7** | **10** |

So *"thirteen of eighteen subsystems are never started"* stands — the message-sender census was
unaffected — but the subsystem-request census had **three hidden sites**: a `bleq` asking for id 5,
a `b` asking for id 9, and `FUN_00144d3c`, which is **generic**:

```
00144d50  ldrb r0, [r4, #0x11]   ; the id is a byte field ON THE OBJECT
00144d58  b    0x000cd30c        ; request that subsystem
```

**Subsystems are a property of the object**, and `FUN_00144d3c(obj)` means *start whatever this
object belongs to*. It runs **four times**, on `0x10874e94`, `0x108782c4`, `0x10878ed4` and
`0x10879af8`. Ghidra names some of the neighbourhood: `ss_get_status`, `RsistrAccsryMgr`,
`HPhoneDetTask`.

**It is not the audio path.** The `"Str "` capability at `0x10874aa8` has a different layout — its
`+0x10` is a pointer (`0x10874abc`), so `+0x11` reads `0x4a`, not a subsystem id, and no object
carrying `8` in that field is ever passed here. Audio is requested only through `FUN_001dee1c`,
vtable slot `+0x28`, which the activation pass would call and does not.

So the corrected scan widened the map without moving the conclusion: **the only route to audio is the
activation pass, and the two ways to reach it are still `NEVER REACHED`.**

### My own caller scan was blind to conditional branches (2026-09-04)

**Every "zero callers" in the entries below was produced by a scan that only matched
`0xEB`/`0xEA` — unconditional `BL` and `B`.** ARM encodes the condition in the top nibble, so
`bne` (`0x1A`), `beq` (`0x0A`) and `blle` (`0xDB`) are all branches this missed. The correct test is
`(word >> 25) & 7 == 5`, which accepts any condition.

It changed results materially:

| | with the bug | corrected |
|---|---|---|
| callers of `FUN_0018ccb4` (start/make-current) | **0** | 1 — `bne` at `0x000d0604` |
| callers of `0x0018ce38` (activate-all) | 1 | **2** — plus `blle` at `0x0018cba4` |
| callers of `0x0018ce98` (makeCurrent) | **0** | **2** — `beq` at `0x00163a8c`, `bne` at `0x001dfdc8` |

Three "this is unreachable, §46 again" conclusions were wrong, and one of them —
`FUN_0018ccb4` — was reported as unreachable in the entry directly below while the emulator was
simultaneously showing it **running**. That contradiction should have been caught at the time: a
function cannot both execute and have no way in.

### What the corrected scan shows

**`FUN_000d05c0` always makes the capability current, never activates.** Its tail call is
`movne r1, r0` (the `"Str "` singleton) then `bne 0x0018ccb4` — so `r6 != 0` by construction and the
activation branch is unreachable *from here by design*. This path is not the bug.

**The activate-all route is `FUN_0018cb20`**, which reaches `0x0018ce38` through a conditional
`blle`. It is entered from the thunk at `0x0018ce98`, whose two callers are `FUN_00163a30` and
`FUN_001dfdb0` — the latter a vtable slot at `0x006707a4`. **All five of those addresses are
`NEVER REACHED`.**

**And the end state confirms the switch.** Dumped at the end of a run: `[owner+0x08] = 1` (started)
and **`[owner+0x18] = 0x10874aa8`** — the `"Str "` capability **is** current. It was made current and
never activated, which is exactly what the `r6 != 0` branch does. The earlier `isCurrent` reads of
zero were all before `@359 M`, when the store happens; they were right and so is this.

### The activation pass exists, has two modes, and only the wrong one runs (2026-09-04)

**`FUN_0018ccb4(owner, cap)` is the capability start routine, and it is a two-way switch:**

```
0018cccc  ldrb r0, [r4, #0x8]   ; already started?
0018ccd4  bne  0x0018cd04       ;   yes -> nothing to do
0018ccdc  cmp  r6, #0           ; r6 = the second argument
0018cce4  strne r6, [r4, #0x18] ;   non-zero: just make THIS one current...
0018cce8  bne  0x0018ccf4       ;   ...and skip activation entirely
0018ccf0  bl   0x0018ce38       ; ZERO: ACTIVATE EVERY CAPABILITY
```

`0x0018ce38` iterates the collection at `owner+0xc` with the **slot `+0x20`** thunk as its callback.
On the `"Str "` capability, slot `+0x20` is `FUN_001dee48`, which tail-branches into the base class's
activate, which calls **slot `+0x28`** — `FUN_001dee1c` — **which requests subsystem 8.** That is the
whole path from "activate all" to "start audio", and every link of it is present in the firmware.

**It runs exactly once, and takes the other branch.** Measured: `r0 = 0x10874a88` (the owner),
**`r1 = 0x10874aa8` — the `"Str "` capability itself** — so `r6 != 0`, so it sets `owner->current`
and skips activation. The write at `0x0018cce0` is in the run's store census, which is how the path
is known rather than inferred; an earlier reading of this as the *already-started* branch was wrong,
because `0x0018cd04` is also the fall-through after the second pass.

**Nothing ever calls it with zero.** `0x0018ce38` is `NEVER REACHED`, and so the thirteen unstarted
subsystems stay unstarted.

**Operator testimony, recorded as such.** A real iPod clicks the piezo when scrolling *and* when
pressing buttons — through the headphones instead if they are plugged in — and, from memory, does so
on the language picker of a fresh device. That is not a measurement and is marked as memory, but it
is the only evidence available about the real machine, and it says a real iPod has its sound path
running by that screen. Which means a real iPod **does** perform the activate-all pass before the
picker, and ours does not.

**The one open question, finally singular:** what calls `FUN_0018ccb4(owner, 0)`. It has **zero**
direct callers — the single run arrives with `lr = 0x00284530`, tail-branched out of the chain
below `0x000d05c0`, so the entry is a computed one. `research/03` §46 for the fifth time.

### Thirteen of eighteen subsystems are never started (2026-09-04)

The message vocabulary is small and enumerable. `FUN_0018ad88(target, msg, 0, 0, 0)` is the sender,
and **eighteen** tiny functions call it, one per message:

```
63800001 63800002 63800003 63800004 63800006 63800007 63800009 6380000d 6380000f
63800012 63800014 63800016 63800017 63800018 6380001c 6380001e 63800022 63800023
```

`0x63800003` is *start audio*, sent by `FUN_0018ae70`. Armed all eighteen senders on a run that
crashes. **Five fire:**

| sender | message |
|---|---|
| `0x0018abb8` | `63800012` |
| `0x0018abe8` | `63800009` |
| `0x0018ac94` | `6380000d` ×2 |
| `0x0018aea0` | `6380001e` ×2 |
| `0x0018af68` | `63800002` |

**Thirteen never do, and audio is one of the thirteen.** So this is not an audio-specific failure —
RetailOS is bringing up a *minimal set* of subsystems, and the same is true of the id-based path
measured a day earlier, where five distinct ids are requested and audio's is not among them.

**Two things this rules out.** Headphone detect is answered correctly — `GPIOA` at `0x6000d030`
reads `0x20` (hold off, no headphones) throughout, and RetailOS genuinely consults it, eight reads
from three sites. And the caller of the allocator **does** check for null (`if (iVar1 != 0)` in
`FUN_001b9168`), so Apple's own code treats an exhausted pool as survivable — the fault is inside
the allocator's steal path, which configures through the null slot *before* returning it. On real
hardware that path is never taken because the pool is never empty.

**The shape of the remaining question.** RetailOS at the language picker runs a reduced set of
subsystems, which is plausibly correct for a first-run setup screen. What is not explained is why
its own UI, on that screen, plays a sound through a pipeline that setup has not started. Either a
real iPod does not click on that screen, or a real iPod starts more than five subsystems by then.

### Everything else works. Brick runs. (2026-09-03)

**The decisive experiment.** `a72a768`'s one line was put back **as a temporary diagnostic** — raw
address instead of translated, the pre-2026-08-19 behaviour — and the descent re-run. It was reverted
immediately afterwards and the tree is clean; this is recorded because of what it proves, not as a
change anyone should make.

With that single line reverted, on today's build:

- **Language picker → main menu → Extras → Games**, every gesture landing where it was aimed
- the **Games menu** drawn: `Brick · Music Quiz · Parachute · Solitaire`
- one more Select and **Brick runs** — three lives, the score, the paddle, the ball, the brick rows

**And the audio chain is `NEVER REACHED` throughout, including while Brick is playing.**
`FUN_0024d88c`, `FUN_0023fc50` and `FUN_00217e04` are all zero on a run that reaches the game.

So two things are now established that were not before:

1. **The machine is sound end to end.** Menus, submenus, the games list, and a built-in game running.
   Nothing else is broken; the wheel, the display, the drive and the firmware all work.
2. **RetailOS tolerates audio being absent everywhere except one unchecked null dereference.** It does
   not need audio to draw menus, to navigate, or to play Brick. The empty voice pool costs exactly one
   store, and that store lands on the IRQ vector.

**Why this is still not a licence to revert.** The MMAP unit is modelled — eight windows, rebuilt when
the firmware programs them, applied by `translate` to instruction fetch and data alike, as the real
PP502x applies it. So a null store at virtual `0x18` reaches whatever physical memory holds the
vectors **on real hardware too**. A real iPod therefore cannot be making this store, which means its
voice pool is not empty, which means audio does start there. The gap is real and reverting only hides
it — and breaks cold-booted Rockbox, which is what the line was written to fix.

### Five things it is not (2026-09-03)

Each of these was a live theory, and each is now eliminated by a run rather than by argument:

**It is not timing.** `research/03` records `MP3ExampleTask` and `LoadDataTasks` starting only at
2 400 simulated seconds, which made the earlier 600 s control look short. Re-run at **`--until=2400s`
— forty minutes of iPod time — with no input**: still 27 task creations, `setCurrent` still
`NEVER REACHED`, audio still never requested. Identical to 140 s.

**It is not the drive.** A **real iPod's own drive** (`ipod8g-retail.PRISTINE.img`), driven with the
same script, produces the **same 29 vector-page stores** and the same fault. Nothing about our
IPSW-built volumes is responsible.

**It is not the piezo.** `AsyncPiezo` starts once and blocks; `--watch-range` and `--input-regs` over
`0x7000A000:64` both report nothing in a whole run. The zero is trustworthy — the same instrument on
the adjacent I²C block at `0x7000C000` reports **14 056** writes as a control. The piezo is
unmodelled *and* unused, so modelling it would add a device nothing talks to.

> **Half of that last sentence is wrong, corrected 2026-09-06.** The register was mapped and
> `Rockbox drives it` — 8 clicks in a 170 s run, `0x8080005B` to start and `0x00000000` to stop,
> with `--storeaddr=0x7000a000` agreeing at 16 stores against the device model's 16. So it is **not**
> a device nothing talks to, and "modelling it would add nothing" was a prediction rather than a
> measurement.
>
> The zero itself stands for the run it was taken on, and the I²C control was the right control for
> the *instrument*. What it could not control for was the **machine**: that run was one-core and
> crashed at the language picker on the first actionable wheel event, which is the failure the entry
> above this one fixes. A firmware that is about to die on a null store is not evidence about when a
> healthy one clicks. `research/05` §"The click" has the register, both drivers, and the recipes.

**It is not the byte at `0x68`.** `is_busy(NULL)` reads absolute `0x68`, which holds `0x3032` — the
`"20"` of the boot ROM's `2003.10.30` build string — so every empty slot reports *busy*. Making it
read zero would not help: the free-slot path ends at `ldr r5,[r4,r7,lsl #2]`, which is null whichever
index it picks. **The allocator requires a populated pool; no memory-content change substitutes for
that.**

**And `makeCurrent` cannot be reached statically.** `0x0018ce98` — `mov r1,r0 / ldr r0,[r0,#4] /
b 0x0018cb20`, the base class's *make myself current* — appears in **no vtable** and has **zero**
BL callers. Its sibling `resign` at `0x0018cea4` likewise. This is `research/03` §46's wall a fourth
time: the dispatch exists and is not in the call graph.

### What triggers it, narrowed by four controls (2026-09-03)

The vector-page guard makes this cheap to bisect by input, and the answer is sharp:

| input at the language picker | vector-page stores |
|---|---|
| none at all, 600 s of simulated time | **16** — the bootloader's, and nothing else |
| `touch` then `release`, no movement, no button | **16** — clean |
| **HOLD engaged**, then twenty detents | **16** — clean |
| twenty detents, no hold | **29** — the null store lands |
| one `down=select` / `up=select`, **no scrolling at all** | **29** — the null store lands |

So a *touch* is not enough and a *held* wheel is correctly ignored — **our hold switch is right, and
that is a positive control for the whole input path.** What triggers it is an **actionable** event:
a detent or a button. Not the Select specifically, and not the scroll specifically; either will do.

**The clicker is the obvious suspect and the evidence does not support it.** `research/05` §3 puts the
piezo inside the SoC at `0x7000A000`, and RetailOS has an `AsyncPiezo` task. Measured: the task
**starts once** (`0x00285060`, at 49.7 M, `lr = 0xeeeeee23` — RTXC's task-start poison, so this is
the entry) and then blocks. `--watch-range` and `--input-regs` over `0x7000A000:64` report **nothing
at all** — the piezo registers are never touched in a whole run. The piezo is unmodelled *and*
unused, so it is not what the click is being routed to, and modelling it would not by itself fill
the voice pool.

> **"Unmodelled" stopped being true on 2026-09-06** — it is `hw/piezo.rs` now — and "unused" was
> only ever true of that run. See the correction above and `research/05` §"The click". The last
> clause survives: filling the voice pool is a separate question and the register has nothing to do
> with it.

**And the capability layer does not wake up on its own.** `setCurrent` — `0x0018cac8`, which stores
the object at `[owner+0x18]` and then dispatches its vtable slot `+0x8` — is `NEVER REACHED`, and so
are both of its callers. With **no input at all and 600 s of simulated time**, nothing changes: no
capability is ever made current, and audio is never requested. It is not a timing problem.

**Where that leaves the shape of the fault.** RetailOS at the language picker has no active
capability, which is very likely correct for a pre-setup modal screen. So the open question is not
"why is audio off" but **why an actionable wheel event on that screen reaches a PCM voice allocator
at all** — because on real hardware the same screen, with the same empty pool, does not crash.

### The capability layer is inert, not just its start call (2026-09-03)

Two measurements that change the shape of the remaining question.

**No method of the `"Str "` capability is ever called.** Armed seven of its vtable entries —
`0x001dee88`, `0x001dee0c`, `0x001dee48`, `0x001df210` and three from the `0x0018cexx` base — and
every one is `NEVER REACHED`. The object is constructed once and is completely inert. The eight
fetches of its singleton all come from `FUN_001dfee0`, which is `isCurrent` on the *shell's* vtable
(slot `0x006707bc`) — it fetches the object only to compare it.

**And the shell has no current capability at all.** `isCurrent` is
`ldr r0,[r5,#0x18] / cmp r0,r6`, and `--regs-at` on the compare reads **`r0 = 0x00000000`** every
time, against `r6 = 0x10874aa8` (the `"Str "` object). `[shell + 0x18]` is null throughout the run.

So the gap is not one uncalled method. **A whole layer — capability selection — never happens.**
Nothing is ever made current, so nothing is ever started, so audio is never requested.

**One control worth having**: a real iPod's own drive (`ipod8g-retail.PRISTINE.img`, 1.11 G
instructions to 300 s) also boots to the **Language picker**, so this is not an artefact of a
freshly-built volume. And on a boot with no input the vector-page guard reports **16 stores across 1
word** — the bootloader's, and nothing else. The null store needs a wheel event; a machine left alone
is clean.

**What is not yet explained, and should not be glossed:** if a bare wheel movement on the language
picker asks for a voice, a real iPod would face the same empty pool at the same moment. Either the
click is not played on that screen on real hardware, or the pool is not empty by then. This file does
not know which, and the difference matters — the first would make our fault a missing *selection*,
the second a missing *initialisation*.

### The object is built and registered; nothing ever calls its start slot (2026-09-03)

Two links further, and the bottom of the chain is now a **registry walk that does not happen**.

The class is a capability object tagged with the fourcc **`"Str "`** (`r2 = 0x53747220`, read off a
live run). Its singleton accessor `FUN_001dedb8` is a C++ lazy static, and it **runs — eight times**,
always from `0x001dfee4`. The constructor `FUN_001dee4c` **runs once**: it installs vtable
`0x006706a4` and clears the one-shot flag at `+8`.

So the object exists, is correctly built, and is handed out. What `0x001dfee0` does with it is
**register** it — fetch the singleton and tail-branch into `0x0018cebc` in the base-class module.
Eight times. It never starts it.

**Slot `+0x28` of that vtable is `FUN_001dee1c`, the audio starter, and nothing calls it.** The
mechanism is not missing: **74 sites in the image call slot `+0x28`** through some object, so
"start this capability" is a normal thing for this firmware to do. This one object never receives it.

So the shape at the bottom is: a capability is constructed and registered, and the pass that would
walk the registry and start it either does not run here or does not include this entry.

**Not audio, and worth being exact about it.** Nothing above needs sound to come out. The PCM task's
*first act* is filling the four-slot voice pool, before its loop; once the pool is non-null a wheel
click gets a voice instead of `NULL` and the IRQ vector is never written. The Wolfson codec can stay
unmodelled and M6 can stay a 1.0 item. **What is being fixed is a crash, not a feature.**

### The audio starter is a virtual method that is never dispatched (2026-09-03)

Two links further. **`FUN_001dee1c` is the one place in 7.5 MB that requests subsystem 8:**

```c
undefined4 FUN_001dee1c(int param_1) {
  if (*(char *)(param_1 + 8) == '\0') {
    FUN_000cd30c(8);                      // start audio
    *(undefined1 *)(param_1 + 8) = 1;     // once only
  }
  return 1;
}
```

A one-shot *ensure audio is running*. It is **NEVER REACHED**, and its only reference in the whole
image is a **DATA** word at `0x006706cc` — a **vtable slot**. It is a virtual method that nothing
ever dispatches.

**A wrong turn worth recording.** The subsystem request goes through `FUN_000cd30c`, which falls
into `FUN_000cd314`; scanning for callers of the *second* address found nineteen sites and **not one
of the five that actually run**, because the live callers all use the wrapper. Ghidra's xref list
had the same nineteen. The runtime `lr` values were the thing that exposed it — five addresses that
appeared in neither list. **Scan for the entry the callers use, not the one the code falls into.**

The seven real requests, measured, with the ids they ask for:

```
0x000fec90  id 13     0x00171124  id 4      0x001c7e24  id r4 (computed)
0x0012b560  id 10     0x00171154  id 4      0x00284f24  id 12
0x001dee34  id 8   <- audio, and this site never executes
```

**Where this stands.** The chain is now twelve links and every one is measured:

```
??? dispatches vtable slot 0x006706cc  ->  FUN_001dee1c requests subsystem 8
  ->  FUN_001e0458 case 8  ->  post 0x63800003  ->  FUN_001eccdc gate
  ->  FUN_001ed9f0 sets [obj+0x484] = 1  ->  FUN_001e9f9c passes its first gate
  ->  FUN_0024d88c constructs the audio manager  ->  FUN_0024e718 defines its tasks
  ->  FUN_0023fc50 fills the four-slot voice pool
  ->  a wheel click gets a voice instead of NULL  ->  the IRQ vector survives
```

The single open question is the first line: **which class owns the vtable at `0x006706a0`, and what
should call its slot `+0x2c`.** Its neighbours are `0x001dee88`, `0x001dee0c` and `0x001dee48` from
the same module over a `0x0018cexx` base, so the class is identifiable from the table alone.

### Audio is subsystem 8, and nothing ever asks for it (2026-09-03)

Three links further up, and the shape changes from "a flag nobody sets" to "a subsystem nobody
requests".

**What sets the flag.** `FUN_001eccdc` is a message dispatcher on `param_2[1]`. The branch that calls
the setter is guarded by a two-instruction immediate compare — `sub r12,r1,#0x40000002` then
`subs r12,r12,#0x23800000`, ARM's way of testing a constant it cannot encode in one field:

```
001ecd54  sub  r12, r1, #0x40000003
001ecd58  subs r12, r12, #0x23800000
001ecd5c  bne  0x001ed16c              ; skip unless r1 == 0x63800003
001ecd64  bl   0x001ed9f0              ; -> mov r0,#1 / strb r0,[r4,#0x484]
```

**So audio starts on message `0x63800003`.** That constant appears three times in the image; the one
that matters is `0x0018ae8c`, the literal pool of `FUN_0018ae70` — a one-line wrapper whose whole
body is `FUN_0018ad88(param_1, 0x63800003, 0, 0, 0)`. It is the sender, and it is **NEVER REACHED**.

**Who would send it.** `FUN_0018ae70` has one caller, and it is `case 8` of a switch in
`FUN_001e0458`. That function **runs seven times**, measured, with `r0` = **0, 3, 2, 0xd, 4, 0xd, 4**
— and never 8. Its own only reference is `DATA`, from a handler table at `0x000b0260`, so it is
dispatched rather than called.

Subsystems are addressed **by name**: `FUN_000cd314` resolves one through `FUN_001173ac` and passes
`id & 0xff` on. Five distinct ids are requested during a boot. Audio's is not among them.

**Where this now stands.** The question is no longer about a null pointer, a task, or a flag — each
of those is a consequence. It is: **what enumerates the subsystems to start, and why is 8 absent
from that set here?** Everything below it is understood and measured:

```
subsystem 8 requested  ->  FUN_001e0458 case 8  ->  post 0x63800003
  ->  FUN_001eccdc gate  ->  FUN_001ed9f0 sets [obj+0x484] = 1
  ->  FUN_001e9f9c passes its first gate  ->  FUN_0024d88c constructs the audio manager
  ->  FUN_0024e718 defines its tasks  ->  FUN_0023fc50 fills the four-slot voice pool
  ->  a wheel click gets a voice instead of NULL  ->  nothing is written to the IRQ vector
```

Ten links, every one of them measured on a running machine rather than inferred from the call graph.

### The chain from the crash to a single byte, and where it now stands (2026-09-03)

Walked from the faulting store to one flag, each link measured rather than reasoned:

| | |
|---|---|
| `FUN_001eccdc` | **runs, 8 times.** Its call to the setter at `0x001ecd64` is `NEVER REACHED` — a gate inside it, not yet identified. **This is the live end of the chain.** |
| `FUN_001ed9f0` | `mov r0,#1 / strb r0,[r4,#0x484]` — the **only** thing in 7.5 MB that sets the flag. Never runs |
| `[obj + 0x484]` | stays **0**. Written once, by the object's constructor at `0x001ef1cc`, zero-initialising (`r5 = 0`, read with `--regs-at`) |
| `FUN_001e9f9c` | runs **45 times**, and returns at its first instruction pair every time: `ldrb r0,[r0,#0x484] / cmp r0,#0 / ldmiaeq sp!,{r4,pc}`. Its call to the audio accessor is never reached |
| `FUN_0024d88c` | audio's lazy-static accessor. **24 of its 26 call sites never run at all**; the one that does is `FUN_001e9f9c`, which is stopped by the flag |
| `FUN_0024e718` | the audio manager's constructor — creates its tasks. Never runs |
| `FUN_0023fc50` | the PCM task body, whose first act fills the voice pool. Never defined |
| the pool | four nulls |
| a wheel click | asks for a voice, gets null, configures through it onto the **IRQ vector** |

**One byte, `[obj + 0x484]`, gates the whole of audio**, and nothing in a boot ever sets it.

**Method note.** Every link here came from the emulator, not from Ghidra's call graph: `--enterlog`
on a function *and* on the instruction after its gate, so "the function runs but the call does not"
is distinguishable from "the function does not run" — which is exactly the distinction that made
`FUN_001eccdc` the live end rather than another dead one. `research/03` §46's *"RetailOS is C++ and
its control flow is not in the call graph"* is why the static route kept dead-ending; the dynamic one
did not.

**Next**: decompile `FUN_001eccdc`, find the branch that skips `0x001ecd64`, and measure what it
tests. It runs eight times, so whatever it reads is available to measure.

### Root cause: audio is a lazy singleton and nothing ever asks for it (2026-09-03)

Traced to the top. **`FUN_0024d88c` is a C++ lazy-static accessor** — guard, construct, register a
destructor, release — and the thing it constructs is the audio manager:

```c
undefined4 FUN_0024d88c(void) {
  if (((*DAT_0024d8d4 & 1) == 0) && (FUN_0025ab48(DAT_0024d8d4) != 0)) {   // __cxa_guard_acquire
    uVar2 = FUN_0024e718(DAT_0024d8d8);                                    // the CONSTRUCTOR
    FUN_0025aa40(uVar2, DAT_0024d8e0, DAT_0024d8dc);                       // __cxa_atexit
    FUN_0025ab64(DAT_0024d8d4);                                            // __cxa_guard_release
  }
  return DAT_0024d8d8;
}
```

`FUN_0024e718` is what creates the audio tasks — one directly, and the PCM task through
`0x001b0758`. **It has 26 call sites, and `FUN_0024d88c` is `NEVER REACHED`.** Nothing in a boot
ever asks for audio, so the singleton is never constructed, so its tasks are never defined.

The chain, complete:

| | |
|---|---|
| `FUN_0024d88c` | audio's lazy-static accessor. 26 call sites, **none of them reached** |
| `FUN_0024e718` | its constructor — creates the audio tasks. Never runs |
| `0x001b0758` → `0x0028c314` | the PCM task's starter. Never runs. Its working siblings in the same template family (`0x0028c19c` and five more) **do** run, for other objects |
| `FUN_0023fc50` | the PCM task body, whose first act is to fill the voice pool. Never defined |
| the pool | four nulls — the state its own lazy static leaves it in |
| a wheel click | asks that pool for a voice, gets null, and configures through it onto the IRQ vector |

**How the two independent faults line up.** The empty pool has been true since before 0.1. Until
`a72a768` (2026-08-19) the fatal byte store was eaten by the flash model, so it was harmless and
Brick played. That commit fixed a real defect — byte stores under 1 MB were being swallowed after
the MMAP remap, which is why cold-booted Rockbox could not mount its partitions — and in doing so
removed the accidental protection.

**Its own regression control could not have caught this.** The commit records *"Unmoved: retail 599
ATA and **2 916 pixels**"* — and 2 916 is the Apple boot logo, not the language picker's 75 267. The
RetailOS arm it checked was already stopping at the logo, so "unmoved" meant "still not working",
and a RetailOS regression was invisible to it. Same shape as every other insensitive control in this
file.

**The open question is now bounded and concrete**: which of `FUN_0024d88c`'s 26 call sites is
supposed to run on a real iPod, and what stops it here. That is a far smaller question than "why is
there no audio", and it is the one to answer next.

### The task list, and the PCM task is not on it (2026-09-03)

`research/03` §"the dispatcher hook" names RTXC's task-creation entry — **`0x0011c808`** — and it is
the instrument this needed. On a run that crashes, it is entered **27 times**, and `r1` is the task
body each time:

```
000d2ff4  00151ab4  001519e8  001abfb0  00170d0c  00170ea4  00164d54  00186b20
00186c20  001239b8  000c8da8  000c8dc8  000cc614  0016b044  00184558  0028c110
000e1dbc  0028be28  0028c708  0028bfa0  0028c408  0028c588  000e660c  00156228
001b9b3c  00197e98  0014165c
```

**`0x0023fc50` is not there.** So the PCM task is not merely unscheduled and not merely unstarted —
it is never *defined*. That agrees with the `--readlog` result on its vtable slot (`0x00677838`,
**zero reads** against a control that fires eight), and the two were measured independently.

Six of the twenty-seven — the `0x0028bxxx`/`0x0028cxxx` cluster — take a heap object in `r0` and a
small thunk near the caller in `r1`, so the generic shape *does* exist: a thunk that dispatches into
the object. Whatever picks the PCM queue up never runs.

**Where not to look.** `research/03` §46 records three consecutive static dead ends chasing exactly
this shape — *"RetailOS is C++ and its control flow is not in the call graph"* — and names
`--novelty` as the instrument that broke the deadlock, by recording the instruction count at which
each code bucket **first** executes. That is the next thing to run, not another xref.

### Why the same store was harmless in August: byte writes were going into the flash

**The two machines differ by one byte.** Page 0 at the end of the descent, same ROM, same drive,
same script:

```
today   ... fe ff ff ea | 01 00 00 ea | 4e 00 00 ea
08-18   ... fe ff ff ea | 58 00 00 ea | 4e 00 00 ea
                           ^^
```

Everything else is identical — `0x00`, `0x04` and `0x08` carry the same `8000 / 8 / 1` in both. The
whole difference between a machine that deals a hand of Solitaire and one that hangs is byte `0x18`.

`locate_write` and `translate` are **byte-identical** between the builds; the change is in
`write8_inner`:

```rust
// 08-18                                  // today
Some(n) => n.hit(addr)                    let nor_addr = self.translate(addr);
                                          Some(n) => n.hit(nor_addr)
```

**`--cold-boot` gives the NOR model a window at `(0, size)`** (`trace.rs`, `windows.push((0, size))`),
so address `0x18` is inside the flash's own window. Asking with the **raw** address therefore hit the
low NOR window, and the byte went to the chip's **command state machine** — where a write is an
unlock sequence, not data — and was swallowed. Asking with the **translated** address misses the
window, falls through, and lands in SDRAM.

**Today's behaviour is the correct one and must not be reverted.** Once RetailOS is running, address
0 is SDRAM; a store there is a store to RAM, and routing it into the flash command machine was
wrong. August was not surviving the bug, it was *mis-delivering* the store that expresses it.

**So there are two independent faults, and either one alone hides the other:**

1. **RetailOS dereferences null** because its PCM task never starts, so the voice pool is empty.
   This has always been true here — `957d990` probes four null slots too.
2. **The store that made it fatal was previously being eaten by the flash model.** Fixing that made
   fault 1 visible, which is what "the menus stopped working" actually was.

Fixing 1 is the honest repair; fixing 2 back would only re-hide it. Note the consequence for the
hardware question: **a real iPod does not do this**, because on real hardware the PCM task runs and
the pool is not null — the null store is a symptom of unmodelled audio, not something Apple's
firmware does on real silicon.

### It is the PCM task, and it is never started (2026-09-03, via Ghidra)

**The subsystem is named, by a string rather than by inference.** `FUN_00240614` builds the object
whose vtable is `0x0067782c`, and it registers the name `TPCMQUEUE`:

```c
FUN_0007ce4c(param_1 + 7, s_TPCMQUEUE_00240830, 0x1f, ...);
*param_1 = DAT_00240848;          // vtable = 0x0067782c
```

So this is the **PCM queue** — audio. The `8000 / 8 / 1` reading was right, and it is now evidence
rather than argument shape: the voice constructor `FUN_00147354` sets `16` and `2` as its defaults,
which is 16-bit stereo, and `configure` later asks for 8 kHz 8-bit mono.

`0x0023fc50` is **vtable slot `+0xC`**, and it is not a method at all:

```c
void FUN_0023fc50(int param_1) {
  iVar1 = FUN_0023f8dc(param_1);            // <- allocates the four voices
  if (iVar1 != 4) FUN_00144cc8(0, 0xe7, 0);
  do {
    while (*(char *)(param_1 + 200) != '\0') { /* DMA and buffer work */ }
    FUN_002353b0(param_1 + 0x1554);          // block
  } while( true );                            // never returns
}
```

**It is an RTXC task body.** The pool initialiser is the first thing it does, before its loop — so
the four voices exist from the moment the task starts, and never otherwise.

Measured: the object **is** constructed, exactly once (`FUN_00240614` x1), and its task body is
**NEVER REACHED**. RetailOS builds the PCM queue and never runs it.

**So the question is not "who calls slot +0xC" — nothing calls it. The question is why RetailOS
never starts this task**, and that is a scheduler-and-hardware question of exactly the kind this
emulator exists to answer. The audio hardware is unmodelled (`README` §*What it does not do*: the
Wolfson codec answers no I²C), which is the obvious first suspect and is **not yet established** —
nothing here has shown the task creation failing, or shown what it waits on.

Note what does **not** follow: the codec is written 52 times and never read — there is no `dev 0x35`
on the bus, only `dev 0x34` — so a codec that never answers cannot be what blocks a *read*. Whatever
stops the task, it is not I²C silence.

**Not reproducible without a wheel script.** A boot left alone never takes the path, which is why
every fingerprint in `research/17` is still green and the boot matrix cannot see this.

## The iPod the first run makes says 30 GB and its drive is 8 GiB — 2026-08-21

`work::plan`'s first step reads *5.5G, 30 GB, white, model A444* — the model table's own figures for
that part number; it read `black, model A446` until the default moved on 2026-08-25, and the
disagreement this entry is about is untouched by that, because `A444` and `A446` are one 30 GB row in
two colours — and `Plan::of` then builds a drive of `ipsw::DEFAULT_SECTORS`, which is 8 GiB.
RetailOS learns its capacity from ATA `IDENTIFY`, so its About screen will read 8 GB on a device the
shelf, the plan and Parts all call 30 GB. Nothing is corrupt and the drive boots; the two numbers
simply disagree, and somebody will notice.

**Measured**, so the cost of each answer is on the table rather than assumed: an 8 GiB drive costs
20 987 904 bytes on APFS and a 30 GB one costs 31 440 896 — 21 MB against 31 MB. Cost is not the
objection.

GUI.md §10.1 says 8 GiB three times, so this is an **operator decision** rather than a defect with
an obvious fix: either the drive follows the model (and §10.1's three figures change), or the model
follows the drive (and the synthesised iPod stops being a 30 GB one). The plan and the worker take
`sectors` from one call, so whichever way it goes they cannot end up disagreeing with each other.

## ~~A resumed machine was dead, and looked like one that ignored input~~ — FIXED 2026-08-20

Reported as *"the booted RetailOS is not taking anything when I click on the hold switch or use the
click wheel — just stuck on the language screen."* It was not an input defect. The saved machine
carried every memory region, both interrupt banks and the whole CPU, and omitted **`mmap_regs`** —
the sixteen words defining the MMAP unit's address windows. RetailOS executes entirely through the
low window, so a restored machine read zeros at its own program counter, executed `andeq r0, r0, r0`
through address space, and was declared `Lost` a few hundred instructions later.

```text
before   pc 0x002079dc reads 00 00 00 00    Lost after 223 instructions
after    pc 0x002079dc reads 04 00 00 1a    3 000 000 and still running
```

**The silence is the lesson.** The co-processor still held the last picture it had been given, so
the window showed an ordinary iPod that ignored every button — a dead machine and an unresponsive
one are indistinguishable from outside when the panel is somebody else's memory.

Ruled out along the way, each with its control: the second core (arms with and without it were
byte-identical), the user's particular snapshot (reproduced with a fresh one, same binary, same
flags), and the click wheel itself (`CTRL 0x600a1f00`, receiver armed, in the saved state).

The format is `IPODSNP7`; older images are refused rather than misparsed.
`tests/snapshot_round_trip.rs` is the guard, and it is verified to fail without the fix — its first
version was **not**, because it restored into a machine that had already configured the windows
itself.

## ~~A truncated snapshot took the whole program down~~ — FIXED 2026-08-20

`Machine::restore`'s doc had always promised *"returns false on a bad or truncated image"*. It
indexed the buffer directly, so a short one **panicked**. A snapshot is written by a background
thread as the window closes, which makes a truncated one exactly what a crash or a full disk leaves
behind — the moment when killing the program is least useful. Every read is bounds-checked now and
the caller cold-boots.

## iPodLinux's userland stalls at ZeroLauncher's last step — 2026-08-20

> **The window does not offer iPodLinux because of this.** The install works, the kernel boots
> cleanly, and then this happens — so offering it would be offering a 101 MB download that ends at a
> stalled screen. `ipod-boot install-linux` still builds the drive, and `Os::IPodLinux` and
> `Loader::IPodLoader2` are still in the compatibility engine with their rules and their tests. The
> way back is deleting a line from `Os::OFFERED`.

Unchanged as a symptom, but no longer a mystery. ZeroLauncher reaches **"Finishing Up…"** and spins;
the profile puts **94.9 %** of the phase in two adjacent buckets. Disassembling the flat binary off
the drive shows a three-instruction poll:

```
    mov  r12, #0xc5000000
    ldr  r2, [r12, #0x184]
    orr  r0, r2, #0x100        ; set bit 8
    str  r0, [r12, #0x184]
    ldr  r3, [r1, #0x184]
    tst  r3, #0x100
    bne  .-16                  ; spin until the hardware clears it
```

`0xc5000000` is `USB_BASE` and `+0x184` is `PORTSC1`, whose bit 8 is **port reset**: software sets
it, hardware clears it when the reset completes. We model that region as plain memory, so the bit
stays set and the poll never ends. One register away, `USB_BASE + 0x140` bit 1 is already filtered
for precisely this reason.

**Not yet claimed as the cause**: the address the profile reports depends on where the kernel loaded
the flat binary, and that base is inferred rather than read. A run logging reads of `0xc5000184` is
what settles it, and until it lands this is a decode that fits, not a measurement.

## `install-linux` cannot fit a bootloader into a full firmware partition — 2026-08-21

`ipod-boot install-linux` refuses, before writing anything, with

```text
no room: moving the later images by 57344 bytes needs 13952512 of a 13895680-byte partition
```

on every drive it has been tried against — one built here by `ipod-boot make-disk`, and one off real
hardware. ~~**Reported, not independently reproduced**~~ — **reproduced 2026-09-07**, on a drive
built that minute by `ipod-boot make-disk` from `iPod_20.1.3.ipsw`, against the **v2.8.1 release**
loader rather than the vendored 2.9.0d, and the refusal is the same string to the byte. It exits 1.
The `0x0C` arm was re-checked at the same time and refuses `ipod8g-retail.PRISTINE.img` correctly,
so both arms of this command do what they say.

The arithmetic in `install::install_linux` is coherent with them, which is what makes the report
worth recording rather than discounting. `osos` is written at `entry_offset` inside its own slot,
anything after it has to shift by `delta`, and the shift has to end inside the partition:

```rust
delta  = end - next.dev_offset + FW_SECTOR;
needed = last.dev_offset + align(last.len) + delta;
if needed > part_sectors * 512 { … }
```

`13895680 = 27140 × 512`, `delta = 57344 = 112 × 512`, and the overshoot is `56832 = 111 × 512` —
one sector less than `delta`. So on these drives the last image already ends **512 bytes** short of
the partition's end: the firmware partition is packed to within one sector and there is no room to
push anything into it at all. That is a property of how the partition is laid out, not of the
bootloader's size — the vendored 2.9.0d is 57 676 B against the release's 56 912 B, so replacing one
with the other moves the shortfall by 512 bytes and does not remove it.

**The consequence to say out loud**: `compose.rs` will happily verdict an iPodLinux recipe `Ok`, and
the command that would build it cannot complete. The `0x0C` refusal in `install.rs` used to end
*"A drive built by `ipod-boot make-disk` from an .ipsw is 0x0B and works"*; the last two words were
removed on 2026-08-21 because nobody can currently demonstrate them. They go back when this is
fixed.

**What would settle it**: run it against a `make-disk` drive with `RUST_LOG` off and read the
report's `firmware partition at …, N image(s)` line, which prints before the refusal. If the
partition really is packed to one sector, the fix is to grow the firmware partition in `make-disk`
rather than to shrink the payload.

### Settled 2026-09-07 — the room exists, it is just not declared

`make-disk` says so itself, on the line before it writes: *"Firmware-20.6.3 — 13895680 bytes (27140
sectors), and it **fits MBR partition 0 exactly**"*. So the partition is packed to one sector because
it is **sized to the payload**, and the diagnosis above is right.

But the disk is not full. Read the MBR of either drive and the two partitions do not touch:

| | start LBA | sectors | ends at |
|---|---|---|---|
| partition 0, firmware | 63 | 27 140 | 27 203 |
| partition 1, FAT32 | **32 768** | 16 744 448 | — |

**5 565 unallocated sectors — 2.85 MB — sit between them**, and `delta` is 112. On a `make-disk`
drive every byte of that gap is zero (checked: the only distinct byte value in all 2 849 280 of them
is `00`). Declaring partition 0 as **32 705** sectors — 63 + 32 705 = 32 768, abutting partition 1
with no overlap — makes the command complete, and completely:

```text
firmware partition at 0x7e00, 3 image(s): osos, rsrc, aupd
moving 2 later image(s) on by 57344 bytes
installed at +0x735a00, 56912 bytes, checksum 0x2cd84e43
… 1767 file(s) in 408 directory(ies), 213317701 bytes
ipodloader.conf — ZeroSlackr
```

`+0x735a00` is the entry offset research/16 records, so this is the drive that note was measuring.

**Two things to check before doing it in `make-disk`, and the second is the sharp one.**

1. **`ipodpatcher` does not make this check at all.** `add_bootloader` computes the same `delta` and
   calls `diskmove`; the space test above it is literally `/* TODO: Check the size of the
   partition. */`. So the tool that does this on real hardware moves images past the declared end of
   the firmware partition without asking, which is evidence that the gap is where they are meant to
   go — AGENTS.md §4, upstream is the oracle.
2. **The gap is NOT empty on a drive off real hardware.** The same 5 565 sectors on
   `ipod8g-retail.PRISTINE.img` hold high-entropy data with no strings in it. Growing the partition
   is safe on a drive `make-disk` built and is **not** demonstrated safe on somebody's own iPod, and
   these are the drives AGENTS.md §3 is about. Whatever the fix is, it has to observe what is in
   that gap rather than assume it, and a drive off hardware is `0x0C` anyway so it is refused one
   step earlier today.

The 32 705-sector drive above was built **in scratch, as an instrument control** — to find out
whether these rows can produce a number at all, per AGENTS.md §6 — and is not a fix. Nothing in the
repository writes a partition table like that.

**What the control saw, which is the reason to bother fixing this.** `ipod-boot loader` on that
drive, 2 G at `--clock=5`, real 5G NOR: **3 870 ATA commands, no unmapped accesses, 7 pictures,
4 406 lit pixels**, and the last frame is not the bootloader's menu but ZeroSlackr's own console —

```text
==========================
  Welcome to Keripo's
  Project ZeroSlackr
==========================
- Initiating iPodLinux
- Syncing partition
hda: no DRQ after issuing WRITE
```

So the whole chain works on the **v2.8.1 release** loader, which nothing had run before: ipodloader2
is entered at `0x10735a00`, reads the FAT32 volume, loads the 1 531 200-byte `vmlinux`, and the
kernel reaches userland. Only the partition arithmetic stands between the matrix and that number.

**And it exposes a new one, unrelated to this entry**: `hda: no DRQ after issuing WRITE`, repeated —
the kernel's IDE driver gets no DRQ on WRITE, while its reads clearly work, since it got this far.
That is a better-specified successor to research/16's open question about where the `ide` probe
stops. Not filed as its own entry yet because it was seen on a drive whose partition table this
project does not write; it wants re-observing on a legitimately built one.

## The cold boot takes longer in simulated time than hardware does — MOSTLY EXPLAINED 2026-08-18

**It was the clock, and the clock was ours.** `--clock` sets how many interpreter instructions make
up one simulated microsecond, and the real PP5021C is 75. It defaulted to **5** — adopted in
research/03 as a deliberate accelerant, because the bootloader polls with timeouts and a low clock
skips its delay loops, so a fixed instruction budget reached further. It was never turned back.

At 5, a 1.6 G boot is 320 simulated seconds. At 75 it is 21, against hardware's five or ten. The
factor of thirty this entry could not account for was fifteen of clock and two of everything else.

The residue is real but ordinary, and one part of it is now identified: **every ATA command
completes in a flat 50 µs**, where a 1.8-inch 4200 rpm drive needs roughly 14 ms of seek and
rotational latency before it transfers anything. That makes the emulated machine *faster* than
hardware at the disk, not slower, which is its own fidelity bug — it is why the Apple logo does not
dwell — but it means the remaining simulated-time gap is not the drive waiting.

**A last observation, because it cost a day elsewhere:** the low clock was not merely a measurement
artefact. It made the machine's own sense of time run fifteen times fast, so *anything that waits*
behaved wrongly — the operator found it by playing Brick, where the ball moved so fast the game was
unplayable, not by reading a counter.

**What you see:** the Apple logo, then a white screen for most of a minute. The white screen is
faithful — the hardware shows one too — but not for that long. The footer now carries a progress
bar during the boot, so at least it is visibly working rather than apparently hung.

**How you would know it is fixed:** a cold boot that reaches the language picker in a simulated time
of the same order as the hardware's, without the instruction count falling.

## ~~The hold switch does not reach RetailOS after boot~~ — FIXED 2026-08-18

The diagnosis in this entry was right and the conclusion was reachable from it: RetailOS reads the
line four times in a whole boot, which is initialisation and not a poll, so it learns about every
later movement from a **GPIO interrupt** — and this emulator modelled no GPIO interrupt at all.

RetailOS asks for it in as many words. It writes `GPIOA_INT_EN = 0xe0` once, from `0x00281c20` —
bits 5, 6 and 7, where bit 5 is this switch — and `GPIOA_INT_LEV = 0` from the very next store. Then
it waits. The block is now modelled from `ipodloader2` and Rockbox, which agree address for address.

**Engaging** hold fires the interrupt and Apple's own padlock appears in the title bar. **Releasing**
does not fire — the released level does not match `INT_LEV` — and RetailOS notices anyway, because
once locked it polls the pin rather than waiting. So the release half needed no code, and the four
reads that made this look broken were never the whole story.

## The brightness slider does nothing, and the dimmer is reading the wrong signal — 2026-08-18

**What you actually see.** The panel does dim — the level drops during the boot and the window
renders it — so it looks like brightness support and is not. Moving RetailOS's own slider changes
nothing, and the number the window dims by is a tally of screen-wake toggles rather than a
brightness. Partially working in appearance, not in fact, which is the worst of the three states and
the reason this entry is long.

**Parked 2026-08-18** after six eliminations. What follows is the record, so that the next attempt
starts from what is ruled out rather than from the top.

`Backlight` counts pulses on **`GPIOB_OUTPUT_VAL` bit 0x10** and decides direction from how long the
pin stayed low: shorter than `BACKLIGHT_STEP_USEC` steps up, longer steps down. The threshold is
100 µs because **Rockbox's** `backlight_hw_brightness` delays 10 µs to brighten and 200 µs to dim.

Rockbox is not the firmware this emulator runs, and the widths say so. Instrumented over a 2.2 G
boot, the eight pulses measure:

```
0 µs · 1 µs · 28 157 µs · 10 232 702 µs   (and four more at 0)
```

Nothing there is 10 or 200. Six land under the threshold by being **zero** — both edges inside the
same simulated microsecond — and two are separated by tens of milliseconds and ten *seconds*. Those
are not the two ends of a pulse; they are unrelated events being paired by a model that assumes
every falling edge is a dimmer step.

Rockbox is also explicit that this is the wrong pin for the job. `backlight_hw_brightness` pulses
**`GPIOD_OUTPUT_VAL` bit 0x80**; `GPIOB` bit `0x08` and `GPIOD` bit `0x80` together are the
*enable*. Our `0x6000d024` bit `0x10` is neither, and `0x6000d02c` is written exactly twice in a
whole boot, at init, with `0x20`. So GPIOB bit 0x10 is almost certainly an enable line — a handful
of toggles for screen-on and inactivity — and the level derived from it is an artefact of counting
them.

**What you see:** the slider moves and the panel does not. Worse, when the window *does* dim, the
figure it dims by is not the device's brightness.

**Confirmed on a live machine, 2026-08-18.** Driven over the control socket to Settings →
Brightness, RetailOS's own slider moves from full to a quarter — it is on screen, it responds, the
firmware is doing its half. Across that:

```
before:  backlight=32/32 up=46 down=2
after :  backlight=32/32 up=46 down=2      ← the model saw nothing at all
unmapped writes: none, before and after
```

Two facts, and the second is the useful one. The dimmer counts **zero** steps while the slider
travels its whole range, so the pin it watches is not the one brightness goes to. And **nothing is
written to an unmodelled address**, so the real write lands in a device this emulator already has —
it is being received and then not understood, rather than missed. The PCF50605 over I²C is the
prime suspect, since it drives the panel supply.

The level had also already railed: reaching that screen at all took it from 20 to 32 with **46 up
against 2 down**, because scrolling keeps the backlight awake and every one of those toggles is
counted as a brightness step.

**Where the search has got to.** The instrument now exists: `pmu` and `writes` on the control
socket dump the PMU's per-register write census and the `--watch-writes` census live, so a control
can be moved and the answer asked for immediately.

Ruled out, each by measurement rather than by argument:

| | |
|---|---|
| **The PMU** | Slider full → 65 %: not one PCF50605 register *value* changed. Only `0x2e`/`0x2f` moved, and only their counts — those are the ADC control registers being polled |
| **An unmodelled address** | `unmapped` is empty before and after, so the write lands somewhere this emulator already maps |
| **GPIOD bit 0x80** | Rockbox's own method for this model. RetailOS writes `0x6000d02c` **twice in a whole boot**, with `0x20` |

What the census did turn up is a **second GPIO bank at `0x6000d800`–`0x6000d96c`**, which appears
nowhere in this project's notes and nowhere in Rockbox's `pp5020.h`. It mirrors the A–D bank's
layout one bank up, and it is the busiest thing in the device window:

```
0x6000d80c  x5106     0x6000d81c  x5106     0x6000d82c  x1730     0x6000d92c  x1440
```

By the A–D layout that makes `0x6000d82c` an `OUTPUT_VAL` whose enable and direction registers are
being toggled 5 106 times each — a pin being bit-banged hard, by something we do not model and have
never named.

**That bank was tried, and it is the wheel — 2026-08-18.** Pointing the dimmer at `0x6000d82c`
bit `0x80` made the panel dim while somebody *navigated*, which the operator spotted immediately.
The two-arm control:

```
  scroll DOWN on the brightness screen — a real brightness change    0 pulses
  scroll the same amount in a MENU     — no brightness change       +3 pulses
```

Backwards in both arms, so it is not the dimmer. Reverted.

**The mistake is worth more than the result.** The measurement that pointed there — *"slider full to
minimum: `0x6000d024` +0, the `0x6000d800` bank +236/+236/+112"* — looks like a controlled A/B and
is not one. **Moving RetailOS's slider means turning the wheel**, so "what moved while the
brightness changed" and "what moved while the wheel turned" were one question asked once, and every
register that answers to the wheel answered it. `research/04`'s rule R5 says a control only proves
what it exercises; this one exercised the wheel and was read as proving brightness.

The control that separates them is the two-arm one above, and it is cheap. Run it before believing
any candidate.

**Where that leaves it.** Two pins are now eliminated by measurement rather than by argument:
`0x6000d024` (steps on screen-wake activity, never on the slider) and `0x6000d82c` (steps on the
wheel, never on the slider). A real brightness change produced **no pulses on either**, and no PMU
register value, and no unmapped write. So the brightness path is still unfound, and the remaining
candidate this project has not looked at is the **video co-processor** — which would make this a
facet of ledger #6 rather than a bug of its own.

**Localised, 2026-08-18, by a control that finally matched.** Every earlier attempt compared two
different *situations* — brightness screen against menu, slider moving against not — so brightness
and wheel activity were never separated. The control that works keeps everything identical and
varies only whether brightness can change:

```
  arm 1   Brightness at MAX, 31 clicks down   brightness falls      wheel: 31
  arm 2   Brightness at MIN, 31 clicks down   cannot change         wheel: 31
  arm 3   a MENU,            31 clicks down   redraws, no change    wheel: 31
```

| | arm 1 | arm 2 | arm 3 |
|---|---|---|---|
| `0x6000d80c` | +72 | **0** | +1214 |
| `0x6000d81c` | +72 | **0** | +1214 |
| `0x6000d82c` | +36 | **0** | +434 |
| `0x6000d824` | +18 | **0** | +44 |
| `0x6000d92c` | +18 | **0** | +52 |

**Arm 2 is zero on every register.** Same screen, same wheel, same redraw path — the only difference
is that brightness had nowhere left to go. So brightness does write to this block, and the earlier
conclusion that it was "the wheel" was wrong for the same reason everything before it was wrong: the
control did not match.

Arm 3 says the block is **shared with the panel** — menu redraws drive it hard. But the ratios
differ: against `d80c`, register `0x6000d824` is **seven times more active** in the brightness arm
(0.25) than in the redraw arm (0.036), which is what a different transaction on a shared bus looks
like.

**What remains is decoding, not searching.** Counting writes cannot separate two transaction types
on one bus; the bytes can. `watch_range_log` already records `(pc, addr, value)` and is printed only
by the headless report — exposing it over the control socket would let one brightness step be
captured as a byte sequence and read.

**The transaction is captured, 2026-08-18.** `bus` on the control socket drains the value log, so
one brightness step can be isolated. Twenty clicks produced **120 writes = five identical 24-write
units**, one per step, four clicks apart:

```
  d82c/d82d = 80 80   @0x282a38        d80c/d80d = 00 20   @0x2829f0
  d81c/d81d = 80 80   @0x282a04        d81c/d81d = 00 20   @0x282a04
  d80c/d80d = 80 80   @0x282a18        d80c/d80d = 00 80   @0x2829f0
  d824/d825 = 08 08   @0x282d80        …  d92c/d92d = 80 80
```

Two pins bit-banged in one word — bit 7 of each byte — a clock and data pair.

**Stepping UP and stepping DOWN are byte-for-byte identical**, across all 120 writes, and the unit
repeats identically 5/5 times. So neither the direction nor the level is in any byte. The writer PCs
are identical to the panel's too, so filtering by routine cannot separate them either.

That leaves the **intervals**, which the log does not record — same writes, different delays, which
is Rockbox's model of this dimmer after all. The width figure this file used to cite is worthless
for the same reason: `Backlight` pairs a falling edge with the *next* rising edge, and on a clocked
bus that spans an entire transaction, giving 820 306 µs for a "pulse".

**The next step is small and specific:** add `usec` to `watch_range_log`'s tuple. With a timestamp
per write, the intervals inside one unit are readable, and up-versus-down should fall out
immediately — after which the level is a count of units in a direction, not a guess.

**And the interval measurement retires that whole line of attack — 2026-08-18.** With `usec` in the
log, one step down and one step up were captured and compared:

```
  DOWN   0 0 0 0 0  1 0  2 0 0 0  1 0 0 0  30  0 0 0 0  1 0     (us between writes)
  UP     0 0 0 0 0  0 0  3 0 0 0  1 0 0 0  30  0 0 0 0  1 0
```

Identical structure, the same 30 µs gap in the same place, 1–3 µs of jitter and nothing else. So the
direction is **not** in the bytes, **not** in the writer PCs, and **not** in the timing.

**Which means the "found it" above was over-claimed, and the control was confounded again.** The
argument was: arm 2 changed nothing because brightness had nowhere to go. The truer reading is that
with the slider already at the floor **nothing redrew** — and arm 3 shows this window answers to
redraws hard (`d80c` +1214, `d82c` +434 for a menu scroll that changes no brightness at all). Arm 1
changed brightness *and* redrew the slider bar, so its traffic is explained by the redraw alone.
Varying two things together is the same mistake as before, better disguised.

**Honest state: brightness produces no observable MMIO write in any window yet watched** — GPIO A–D,
the `0x6000d800` bank, the PMU's registers, the `0x70000000` window, unmapped space. The one path
that is structurally invisible to `--watch-writes` is the video co-processor, which RetailOS feeds
by DMA, and that is where this now points. It makes brightness a facet of ledger **#6** rather than
a defect of its own.

**How you would know it is fixed:** a control that varies brightness while holding *redraw* constant
— not merely wheel movement — shows traffic, and the level tracks the slider monotonically while
menu scrolling changes nothing.

This is the fifth model defect in this project first attributed to missing hardware and found to be
a misread of a signal we already had.

## ~~The boot progress bar is an estimate presented as a measurement~~ — FIXED 2026-08-18

Reported by the operator: *"the boot indicator on the bottom and the actual boot state are not
properly connected... the language screen was long there before it finished."* Correct, and the code
says so plainly.

The bar is `executed / snap_at`, and the phase flips on `executed >= cfg.snap_at`. `snap_at` is
**1 600 000 000 instructions** — a point chosen because it is a good place to *resume from*, not
because it is where the boot ends. RetailOS reaches the language picker before it, so the bar keeps
filling after the machine is up and interactive, and the "about N s left" beside it is counting
toward a number the user cannot observe.

**What is wrong is the claim, not the number.** An instruction budget is a fine trigger for taking a
snapshot. It is not a statement about whether the OS has finished starting, and presenting it as one
teaches somebody to distrust the one progress indicator this program has.

**There is a real signal.** The click wheel's `reporting` flag is RetailOS enabling wheel reports —
it means the UI is accepting input — and `Stats::reporting` already carries it. A phase derived from
that is an observation; a phase derived from a constant is a guess.

**Fixed.** The phase now ends on `Stats::reporting` — RetailOS writing `0x8001052a` to ask for wheel
frames, which is a machine that has finished starting — with `snap_at` kept only as a fallback so a
boot that dies before the UI does not claim to be booting for ever. The bar itself still counts
instructions, because nothing better is available *during* a boot, but it says **"roughly N %"** and
no longer offers a seconds-remaining figure it cannot honour.

**And the replacement signal was wrong too, measured 2026-08-24, fixed 2026-08-25** — see *The
window declares the cold boot over 2 250 000 instructions in*, at the top of this file.
*"RetailOS writing `0x8001052a`"* is the sentence that turned out not to be true of a cold boot from
Apple's own NOR: the boot **ROM** writes it first, at `@2 211 983` from `pc = 0x4000e654`, 821
million instructions before RetailOS reaches its menu. The operator's original complaint — the bar
filling after the language screen was up — was still fixed; the bar then finished long **before** it,
which is the same defect with its sign flipped.

**Three signals, and only the third is an observation of a boot.** `snap_at` was a constant. The
first `0x8001052a` was a real event belonging to a different machine's startup. What ends the boot
phase now is *the machine going quiet with its drive answered* — `emu::Quiet` — because a booted
machine halts and a booting one does not, whatever is on the drive. The paragraph above that names
`Stats::reporting` as *"a real signal"* is the reasoning that produced the second wrong answer, and
it is left standing: it is a good example of a plausible sentence about a register that nobody had
watched fire.

## `MENU`+`SELECT` and `PLAY` are delivered and ignored

Held for 400 M instructions at the main menu, the machine keeps running (`research/10` Addendum 31
§5). On a real 5G that pair is caught by the wheel controller or the PMU before the OS is involved,
and neither is modelled. The window says so on screen rather than pretending the buttons work.

## Four values in the co-processor transport are chosen, not measured

The display path was derived from RetailOS's own parser rather than from a datasheet, and four
values in it were picked because they worked. There is also **no timing model** in that transport at
all — every reply is instant. A bug that only appears when a reply is late is therefore invisible
here, and would be a difference from hardware nobody would see until real timing arrived.

Listed in `research/04` with retirement conditions. Repeated here because "it works" and "it is
right" are not the same claim.

## Purchased titles do not launch

Apple's DRM refuses them. The identity it binds to is understood — the 8-byte FireWire GUID in
`sysinfo_t` — but supplying the right one gets past identity and into a keystore that returns a null
context, and the wall after that is a control-flow-flattened function.

**Corrected 2026-08-18: it does not "return failure".** The context flag at `0x14937190` is written
thirteen times in a boot, **all zero**, by three PCs — two of which are the allocator and memset
paths that zero the same buffer elsewhere. Nothing ever writes a verdict there. So the check is not
running and deciding no; the **success path never executes**, which is a different search: find what
would write it, and why we never arrive.

Three hypotheses died the same day and are recorded so nobody re-runs them. It is **not the second
core** — `wake_cop` first executes at 1 700 032 431, after the refusal at 1 628 342 943, and
`--cop-awake` is identical to the instruction across the whole path. It is **not the clock** — a 6 G
A/B at `--clock=5` and `--clock=75` lands on the same 933 ATA commands, the same framebuffer, and
the flag zero in both arms. It is **not unmodelled hardware** — of 164 registers touched in the
`0x60000000` window and 42 in `0x70000000`, six have no mention anywhere in the model, all are read
between four and eight times, and none from the DRM's own code.

Arguably not a bug: the emulator is doing what the firmware tells it to. It is here because someone
will reasonably expect a game they bought to run, and it will not.

## `ipod-boot rockbox` runs Rockbox against a volume Rockbox is not installed on — 2026-08-18

`DISK` defaults to `resources/drives/ipod8g.img`, a stock Apple volume with no `.rockbox` directory
anywhere on it. Rockbox boots, mounts it, finds no theme and no fonts, and falls back silently to
the 8 px sysfont it carries — which is what `docs/media/ipod-14-rockbox-menu.png` was a picture of
until today. Nothing in the run says so: a themeless install is an ordinary condition for Rockbox,
not an error.

**It is not a FAT32 or ATA defect**, and the measurement that says so is in
[research/06](research/06-rockbox-as-oracle.md): on a volume written by our own `put-files`, the
231 928-byte font is present across 57 clusters, reads back SHA-256-identical to the zip's copy
through the independent reader, and Rockbox loads it — **15 px rows, five consecutive gaps of
exactly 15**, against **8 px, seven of seven** on the default disk.

A second flag is wanted with it and is equally invisible: Rockbox **writes** to a volume that has
`.rockbox` on it, so a run against a real install needs `--disk-writable` or it panics at
`dc_writeback_callback()` about 20 M instructions in. On the stock volume it changes nothing, which
is why its absence was never noticed.

**How you would know it is fixed:** `ipod-boot rockbox` with no arguments either boots a volume Rockbox is
installed on, or says out loud that the one it was handed has no `.rockbox`. Today it does neither.

## The gif encode invents pixels the panel never showed — 2026-08-18

Not an emulator defect; an asset-pipeline one, recorded here because it was read as an emulator
defect and cost a measurement to clear.

`docs/media/ipod-15-rockbox-wheel.gif` carries yellow ticks at a 24 px period that **do not exist in
any frame the machine produced**. The gif stores a keyframe plus three difference bands, each with a
transparent index and disposal 1 — ffmpeg's `-gifflags +transdiff`, on by default. On row 23 the
stored difference frame writes only `#000000` and leaves 26 pixels transparent, and the keyframe
under every one of them is the selection bar's yellow. So the ticks are the keyframe showing through
holes the encoder punched. The raw frames read one run of 320 px on that row at every cadence tried,
including frames caught mid-redraw, and the gif's own keyframe is byte-identical to ours — 0 of
76 800 pixels differ — so the encode's input was clean.

**How you would know it is fixed:** every frame in a shipped gif reports `transparent no`.
`-gifflags -transdiff` does that, measured. `ipod-film asset`'s `publish()` does not
set it.

---

## ~~An idle iPod ages thousands of times too fast, so it powers itself off in seconds~~ — FIXED 2026-08-18

**Nothing anywhere bounds simulated time against real time**, and the sleep path does not merely
run fast, it runs *instantly*.

`lib.rs`'s run loop, on `CPU_CTRL`'s sleep bit: the core asks to be switched off, and the clock
**jumps straight to whichever interrupt is due first** — `slept_usec += delta` — with no real time
passing and no instructions executed. Rockbox's tick is 100 Hz, so an idle machine loops *run a
handful of instructions, skip 10 ms, repeat*. One 4 G boot accumulates `2 535 581 halts,
2 531 061 ms of simulated time skipped`: forty-two minutes of iPod inside a few seconds of ours.

**That is correct for a headless run and wrong at the window**, and the window is where a person is.
`ipod-gui`'s `emu.rs` uses `Instant` only to *measure* (`wall_secs`) — there is no throttle, no
frame budget, and no cap on how far the machine may run ahead of the wall clock. Measured: with no
wheel input, warm Rockbox prints `Shutting down…` at **190 M instructions**, which at the window's
~14 M instructions/sec is about **thirteen seconds after you stop touching it**. On the hardware the
same firmware gives you the ten real minutes it was configured for, and any button resets the timer.

**This is not the firmware misbehaving and not a wrong device model.** Rockbox and RetailOS both do
exactly what an iPod does after N idle minutes; they simply get there absurdly fast. Which is why it
reads as "the emulator powers off for no reason" and was filed for weeks as an oddity rather than a
defect — [ROADMAP](ROADMAP.md) M1 carried it as *"honest rather than a defect … but a person at the
window would not see it, so it wants confirming interactively."* It has now been confirmed from the
mechanism rather than by watching.

**FIXED the same day, by deleting the teleport rather than by pacing anything.** A halted core now
costs the simulated clock exactly what a running one does, so the clock advances at the same rate
whether the machine is busy or idle and the whole thing keeps **one honest ratio** to the real part.
At a third of speed everything takes three times as long — including waiting.

> **The mechanism changed on 2026-09-08 and the rule did not.** This paragraph read *"costs one loop
> iteration per cycle"* until then, and it was that literally: the loop ran an iteration per halted
> cycle, so a machine doing nothing cost as much host CPU as one doing something. That is the second
> half of the sentence below about the headless path, and it is now delivered — a halted stretch is
> settled in closed form by `Machine::idle_jump` instead of walked, bounded by every deadline that
> could end it. **The iPod's clock is untouched**: same cycles, same microseconds, same halts, and
> `ipod-boot rockbox` at 1.5 G reports the same `429 048 halts, 19 104 ms` either side of the change,
> byte-identical across the whole report. What it cost was 41.5 s of host time; it now costs 5.3 s.

| | halts | simulated time halted | outcome |
|---|---|---|---|
| before | 2 535 581 | 2 531 061 ms | `Shutting down…` at 190 M |
| after | 2 122 | 19 026 ms | menu still up at 1.5 G |

1.43 G idle cycles ÷ 75 per µs = 19.0 s, which is the 19 026 ms reported — the accounting closes.

**The control that matters:** the 600 M fingerprint is **byte-identical** to the pre-change binary
(`ata commands: 488`, `ata dma: 466 transfers, 21 087 744 bytes`), built by stashing the change and
compiling the old tree into its own target directory, per R4. The boot path never halts, so this
could not have moved it — and now it is shown not to have.

Two details worth keeping. **Nothing armed still wakes at once and costs nothing**: with no deadline
we hold, a real core is waiting on an external event we have no model of, and charging even one
cycle for it would invent time. And `idle_frac`/`idle_steps` are **not** in the snapshot — a
sub-microsecond remainder carried across a restore makes the first step after one credit a
microsecond it did not earn, which is exactly how the version-3 control caught this, falling back
by 998 where it owed 999.

**How you would know it is fixed:** leave the window alone for a minute and the iPod is still on.
The fix belongs in the window rather than in the machine — clamp the sleep jump so simulated time
cannot outrun the wall clock while a person is watching, and leave the headless path skipping,
because a research run that waited out 42 minutes of idle in real time would be useless. That makes
it the same question as **M7**, approached from the other end: M7 is the machine being too slow while
executing, this is the machine being infinitely fast while halted.

> **The "leave the headless path skipping" half landed 2026-09-08, and it is the *host* that skips.**
> The paragraph above was written when the only way to make idle cheap was to make it free, so it
> proposed one behaviour headless and another at the window. It does not need to: a jump that skips
> host iterations while charging the clock every microsecond is correct in both places, and there is
> now one machine again. What remains for the window is the opposite clamp — stopping simulated time
> **outrunning** the wall clock — which is unrelated to this and still open.

## Not bugs, though they look like ones

- **A white screen during a cold boot.** The hardware does this too. Its *length* is the bug above.
- **The charging screen after a while.** Authentic 5G behaviour with a charger attached.
- **"Restore from iTunes" after `make-disk`.** The bundle's updater family does not match the iPod
  your NOR dump came from. The window now says so before it boots, and `make-disk` prints the family
  on the command line, so this should be hard to reach by accident.
- **`aupd` running the flash updater on first boot.** Correct — it takes two boots.
  `ipod-boot flash-update` is the recipe.
