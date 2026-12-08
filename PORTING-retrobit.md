# Retrobit browser build: MZPico wasm branch ported to mz800emu v2.0.8

Branch `retrobit/wasm-2.0.8`, based on upstream tag `v2.0.8` (87a1c22).
Source of the browser changes: `MZPico/mz800emu` branch `wasm` at `ca2b709`
(2026-11-13), whose base is upstream `cfe2bb3` (v2.0.5-preview-6). Build recipe:
`MZPico/mz-catalog` `tools/wasm` (see `RECIPE_COMMIT` in the build provenance).

## Taken over

| MZPico commit(s) | Here |
| --- | --- |
| 44450c9 5b7e358 7bd2a8c ee0b497 91e732e 7bcbc48 | cherry-picked (Emscripten build, GLES 3.0, main loop, speed meter) |
| c9b3ebf c4ea337 2ebb936 6a20894 | cherry-picked (audio callback) |
| 198ba4c 08471b1 1e8e08c 21ea879 | cherry-picked; 198ba4c conflict: MZPico's palette LUT taken |
| 87075dd 7ed9d31 | applied as their net change (attribute-less GL blit by default) |
| 071e6cf 60b43d0 | only the `--kiosk` parts; kiosk also covers the v2.0.8 overlay "classic menu" request |
| 4473304 | `--cmthack-autofile`, merged with the v2.0.8 file chooser and replay note |
| 1e700db | cherry-picked (8255 PA7 / 556 cursor timer) |
| 85aaf11 f6f0f90 285098f 32033df 2bc0027 132cf54 | rewritten on the v2.0.8 main loop: `mz_wasm_total_screens`, `mz_wasm_media_*` (same op numbers), `mz_wasm_cmt_*`, `mz_wasm_fdd_path`, `mz_wasm_warp_*` |
| ca2b709 | cherry-picked (RAM disk 2/4/8 MB) |

## Left out

- The bootstrap parts of 071e6cf and 60b43d0, and f977775 4c25faa 0ad1c70: the
  v2.0.8 bootstrap reproduces the monitor ROM state itself (MSTP/CTC0, PC0,
  CPU and work area, VRAM), measured on a real MZ-800. The commit titles
  "Bootstrap: ..." of the two cherry-picks above carry only the kiosk parts.
- befcf24 (`mz_wasm_restart`) and b81aded (snapshots): not used by Retrobit.
  A reset that runs the program again uses `mzarch_main_reset_and_run_mzf()`.
- f57cf61 68a7718 5f53ff0 601c4d1 (Unicard MZPico NET and explorer), 45725d7
  (headless realtime), 56ed126 (tracepoints) and b4ebc08 (MCP regions,
  RAM disk wait states): not used by the browser player.

## Not ported from the owner's desktop build

- `[AUDIO_DEVICE] device_sample_frames` (iMac 1c5f266): the browser's SDL audio
  needs a power of two; the page sets `SDL_AUDIO_DEVICE_SAMPLE_FRAMES` (1024),
  which the MZPico SDL patch honours.
- `[DISPLAY] frame_blending` (iMac 1c5f266): CPU blending per display refresh,
  while the browser build draws through the GL blit. Would need a GPU blend.
