# Unofficial community integration test build (2026-12)

> **Unofficial / not upstream.** This is a community test build from
> [`cxandy/deskhop`](https://github.com/cxandy/deskhop), not an official DeskHop
> release and not endorsed by the upstream maintainer. Individual PRs remain the
> unit of upstream review; this branch is an integration/testing vehicle only.

## Snapshot

- **Upstream base:** [`hrvach/deskhop` `main`](https://github.com/hrvach/deskhop/commit/7c1e7b2171849115a1e2062cd810a8de6c370083)
  at `7c1e7b2171849115a1e2062cd810a8de6c370083` (2026-09-28, `Add LED behaviour configuration...`)
- **Integration branch:** `cxandy/deskhop` `integration/2026-12`
- **Release / tag:** [`integration-2026-12`](https://github.com/cxandy/deskhop/releases/tag/integration-2026-12)
- **Firmware artifact:** `deskhop-v0.80-integration-2026-12.uf2`
  (524288 bytes, built from the tagged commit)
- **SHA-256:** `768f0e7c475b7878c166f5586c4dc0144f8b3be4ad4ab525b6efa67dbc02b20a`
- **Reported firmware version:** v0.80 (metadata version `0x00b4`);
  this batch does not bump the version, so verify the SHA-256 above before flashing.

## Included PRs

All PR commits were merged with their original authors and commit messages
preserved. Conflict-resolution details are recorded below.

| PR | Author | Original commit | Merge commit | Scope |
| --- | --- | --- | --- | --- |
| [#389](https://github.com/hrvach/deskhop/pull/389) | cxandy | `7de2bfe` | `6b9dd1e` | Increase XOSC startup delay for cold boot (`PICO_XOSC_STARTUP_DELAY_MULTIPLIER=64`). |
| [#398](https://github.com/hrvach/deskhop/pull/398) | jbms (Jeremy Maitin-Shepard) | `105b94d` | `803f4dd` | Align firmware CRC32 metadata packing (`<IHxxI`, padding + static asserts), validate 256 KiB image size and add `--verify`; preserve Pico SDK CMake flags, default to Release, wire `DISK_BIN` dependency, support prebuilt host tools. Covers the overlapping metadata alignment fix from [#391](https://github.com/hrvach/deskhop/pull/391); #391 is not merged separately. |
| [#390](https://github.com/hrvach/deskhop/pull/390) | mkolodzej (Matt Kolodzej) | `9196573` | `cb61ad0` | Fix keyboard lock LEDs on Report-ID keyboards and move local LED sync to Core 1 to avoid cross-core USB host races. |
| [#392](https://github.com/hrvach/deskhop/pull/392) | mkolodzej (Matt Kolodzej) | `2a00c6b` | `aeedeff` | Check relative mouse endpoint (`ITF_NUM_HID_REL_M`) readiness and validate the vendor HID packet preamble. Its shift-UB fix in `src/hid_report.c` is superseded by #400 (see resolution below). |
| [#400](https://github.com/hrvach/deskhop/pull/400) | jbms (Jeremy Maitin-Shepard) | `3fd35b6` | `809de9c` | Guard USB host HID report bounds/descriptor parsing, add `is_signed` handling to `get_report_value()`, fix unsigned mouse buttons and `CONSTANT` padding, and harden boot-mouse and parser paths. |
| [#395](https://github.com/hrvach/deskhop/pull/395) | rene1977 (Rene Schumann) | `cdbc4b0` | `546bd30` | Avoid USB remote wakeup on empty keyboard reports, coalesce release reports while suspended, and deliver a deferred release after resume before newer input. |
| [#403](https://github.com/hrvach/deskhop/pull/403) | jbms (Jeremy Maitin-Shepard) | `893a0f4` | `6f4d8e7` | Update README Linux udev rules: match config-mode `2e8a:107c`, scope `uaccess` to Interface 02, and set `ID_INTEGRATION=external` for DeskHop input devices. Docs only; no firmware behavior change. |

## Conflict resolution and integration notes

- **#392 + #400 (`src/hid_report.c`):** both PRs changed `get_report_value()`.
  The conflict was resolved in favor of #400's
  `get_report_value(..., is_signed)` implementation, which includes unsigned
  shifts, bounds/size guards, 32-bit shift handling, and selective sign extension;
  it supersedes #392's shift-UB change in that function. #392's `src/mouse.c`
  relative-endpoint readiness check and `src/usb.c` vendor preamble validation
  are retained, as are #400's other HID host fixes. Both authors are asked to
  review this combined result.
- **#389 + #398 (`CMakeLists.txt`):** #398's CMake changes were applied around
  the cold-boot line, which remains
  `add_compile_definitions(PICO_XOSC_STARTUP_DELAY_MULTIPLIER=64)`. The final
  build flags were checked to include `-mcpu=cortex-m0plus -mthumb`,
  `-Ofast -DNDEBUG`, and `-DPICO_XOSC_STARTUP_DELAY_MULTIPLIER=64`.
- **#390 + #392 + #400 (`src/usb.c` / `src/led.c`):** #390's Core 1 LED sync and
  removal of the Core 0 `restore_leds()` call are retained alongside #392's
  vendor preamble check and #400's host callback guards.
- No conflict markers remain in the tree.

## Verification status

Verified for this combined tree:

- Clean Release build (`cmake --build build --clean-first -j 8`) completed with
  **0 compiler warnings/errors** using `arm-none-eabi-gcc 15.2.0` with bundled
  Pico SDK/TinyUSB (FLASH 188 KB / 100%, RAM 138564 B / 52.86%).
- `python misc/crc32.py --verify build/deskhop.bin` exited 0; metadata magic
  `0xf00d`, version `0x00b4`, CRC32 `0xe90ee2f4` at byte offset 8.
- `git diff --check` clean; no unresolved conflict markers.

**Not yet verified:** this combined UF2 has not been flashed or hardware-tested
as a whole. Individual PR descriptions contain author-reported testing on their
original branches; those results do not cover this integration build.

Suggested focused checks:

1. **#389:** full-power cold boot (power removed, not just reset), repeated on
   both RP2040 boards, with the integrated build.
2. **#398:** firmware metadata/CRC check, flashing/upgrade path, config mode, and
   normal boot after flash; confirm the generated image matches the documented
   layout and build flags.
3. **#390:** lock LEDs on Report-ID keyboards, LED updates while awake/blinking,
   and no USB host lockups or EP0 contention.
4. **#392 / #400:** relative mouse mode; config-mode vendor packets (invalid
   preamble rejected, valid packets accepted); boot-protocol mice with 3/4/5-byte
   reports; report-mode mice including highest buttons and padding bits;
   malformed HID descriptors and hot-plug without watchdog resets.
5. **#395:** host suspend/resume behavior (empty reports must not wake the host;
   a real keypress must wake it), deferred release ordering, external resume,
   and disconnect/reconnect. Switching between two independently sleeping
   computers was not tested by the PR author.
6. **#403:** Linux udev rule behavior (`0600 root:root` on Interfaces 00/01,
   seat access on Interface 02), WebHID config mode, and no spurious lid-open
   events on libinput >= 1.32.

## Out of scope for this batch

- No configuration/feature PRs and no `disk/disk.img` changes are included.
- Second-batch items such as #396/#401 and #399/#402 are not included.
- #391 is covered by #398 and was not merged as a separate commit.

## Flash and rollback

- Back up the current known-good firmware/configuration first.
- Flash the release UF2 via BOOTSEL; verify its SHA-256 against the value above.
- To roll back, flash the previous known-good upstream v0.80 (or earlier backup)
  UF2 via BOOTSEL. This batch introduces no `disk/disk.img` or WebConfig changes.
- Report results on the relevant included PR and/or the release page with board
  revision, attached keyboard/mouse model, and exact steps.
