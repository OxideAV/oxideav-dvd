# oxideav-dvd

[![Crates.io](https://img.shields.io/crates/v/oxideav-dvd.svg)](https://crates.io/crates/oxideav-dvd)
[![Docs.rs](https://docs.rs/oxideav-dvd/badge.svg)](https://docs.rs/oxideav-dvd)
[![CI](https://github.com/OxideAV/oxideav-dvd/actions/workflows/ci.yml/badge.svg)](https://github.com/OxideAV/oxideav-dvd/actions/workflows/ci.yml)

Read-only **DVD-Video** disc reader — ISO 9660 + UDF 1.02 mount +
`VIDEO_TS/` directory walk + IFO body parser (VMGI / VTSI / PGC /
TT_SRPT / VTS_PTT_SRPT / VTS_C_ADT) + VOB demuxer (MPEG-PS pack
+ nav-pack + DVD substream router) + optional **VOB → Matroska
mux** with `ChapterTimeStart` / `ChapterTimeEnd` carried over from
the PGC playback-time fields. Clean-room per ECMA-267 / ECMA-268 +
OSTA UDF 1.02 + the ECMA-167 UDF base standard + RFC 9559 §5.1.7 +
mpucoder + stnsoft community RE references.

## Scope

The crate handles the **physical + filesystem + disc-identification +
IFO structural + VOB demux + navigation-VM** layers — enough to point a
player at a DVD-Video disc image or block device, enumerate the
title-set files, pull the title / chapter / program-chain / cell layout
out of every IFO (including the typed `CellCategory` decode of each
cell's byte-0 category field — cell type / block type plus the
seamless / interleaved / STC-discontinuity / seamless-angle flags an
angle-splice engine branches on; the per-PGC `PGC_AST_CTL` /
`PGC_SPST_CTL` stream-control tables that map a *logical* audio /
sub-picture stream onto the *physical* substream a demuxer routes on,
with a `SubpictureStreamControl::resolve(SubpictureDisplay)` 4:3 / wide
/ letterbox / pan&scan picker; the program-map navigation
(`program_entry_cell` / `program_cell_range`) that resolves a
chapter/program jump to its cell span; and the typed `PlaybackMode`
sequential/random/shuffle + `StillTime` None/Seconds/Infinite views),
demux each cell's VOBUs into raw
MPEG-2 video + AC-3 /
DTS / SDDS / LPCM audio + subpicture elementary streams keyed by track
ID (the full four-band private_stream_1 audio allocation, with a
per-raw-ID substream census that keeps out-of-spec IDs observable),
answer time-based seek queries through the per-PGC `VTS_TMAPTI` time map
+ the title-set `VTS_VOBU_ADMAP` absolute-sector list, decode subpicture
overlays to RGBA, and execute the PGC navigation command VM. The
nav-pack decoder also surfaces the typed **DSI** sub-sections
(`DSI_GI` general info; `SML_PBI` seamless-playback interleaved-unit
flags + a typed `next_ilvu()` chain pointer (non-interleaved /
end-of-interleaving / next-ILVU) + audio-gap presence iteration;
`SML_AGLI` 9-cell seamless-angle table; `VOBU_SRI` 19-forward +
19-backward seek pointers + bracket pointers, with typed
`SriPointer` sentinel decode and `seek_forward` / `seek_backward`
nominal-second scrub resolvers over the 19-bucket span table; `SYNCI`
per-audio + per-subpicture sync pointers, each typed into a
`SyncPointer` (absent / no-more / inside-VOBU / offset+direction))
that chapter-accurate seek and A/V sync need, plus the
PCI **highlight information** (HLI_GI timing + the three SL_COLI
selection/action colour-contrast schemes + the per-button BTN_IT
table — geometry, D-pad adjacency and the action command, the latter
also surfaced as a typed `NavInstruction` via
`ButtonInfo::command_instruction()` through the shared `nav`
disassembler) that a menu renderer needs to draw and route button
input, plus the PCI
**NSML_AGLI** non-seamless angle jump table (9 `nsml_agl_cN_dsta`
cells, each carrying a direction bit + signed sector offset, with the
`0x0000_0000` absent and `0x7FFF_FFFF` no-more-video sentinels) that a
player re-seeks against on a non-seamless angle switch, and the
`PCI_GI` 32-byte `vobu_isrc` royalty-management field (raw bytes plus a
trimmed-ASCII `vobu_isrc_str()` accessor; the field is all-zero on the
vast majority of discs), and the trailing `RECI` Recording-Information
region (packet offset `0x316`, the 189 bytes filling the fixed-length
PCI packet after the `BTN_IT` table) surfaced verbatim as
`PciPacket::reci` with a `has_reci()` test — its internal layout is
undocumented per `mpucoder-pci_pkt.html`, so it is captured raw rather
than decoded. A new
**`nav` module** decodes each 8-byte
`NavCommand` word into a typed `NavInstruction` tree —
NOP / Goto / Break / SetTmpPML, the full `Link*` family (with
the 13-entry link-subset table), `Exit` / `JumpTT` /
`JumpVTS_TT` / `JumpVTS_PTT`, the four-way `JumpSS` /
`CallSS` target selector, the `SetSystem` family
(`SetSTN` / `SetNVTMR` / `SetGPRMMD` with counter-mode bit /
`SetAMXMD` / `SetHL_BTNN`), the plain `Set` arithmetic family
(12 SET sub-ops × GPRM-or-SPRM source), and classifier sub-ops
for the compound Type 4..6 CMP/SET/LNK encodings. The
**`vm` module** wraps the decoder with a register file
(16 GPRMs + 24 SPRMs with spec-defined defaults + per-GPRM
counter-mode bits), an RSM call/return stack, intra-list PC
handling (`Goto` / `Break` / runaway-loop bound), and a
`Vm::step(NavInstruction) -> VmAction` interpreter that surfaces
`Link` / `JumpTitle` / `JumpVtsTitle` / `JumpVtsPtt` / `JumpSs` /
`CallSs` / `Resume` / `SetNavTimer` / `Exit` actions to the
playback engine. The **`engine` module** is that playback
engine's navigation core: the four-domain model with the
`mpucoder-vmi-jmp` transition-legality tables, angle-aware cell
navigation, Type-1 Link resolution, the `PgcRunner` per-PGC
playback state machine, transfer resolution into typed
`JumpResolution` destinations with SPRM 4/5/6/7 bookkeeping, and
the loop-safe `plan_title_cells` static title schedule. **No CSS yet** — CSS authentication / descrambling
is delegated to the external `oxideav-css` crate.

| Layer | Status |
|-------|--------|
| ISO 9660 PVD + path-table + directory walk | landed |
| UDF 1.02 mount (PVD / PD / LVD / FSD / FE / FID) | landed |
| VIDEO_TS file enumeration (VIDEO_TS.IFO / .VOB / .BUP + VTS_xx) | landed |
| `dvd://` source driver (registry feature) | landed |
| VMGI / VTSI MAT parse (header + sector pointers) | landed |
| VTSI_MAT / VMGI_MAT stream-attribute extension (video / audio × 8 / subpicture × 32 / karaoke MC extension) | landed |
| VMG_VTS_ATRT (per-VTS attribute copies — entry header + VTS_CAT + raw attribute blob) | landed |
| VMG_PTL_MAIT (country-keyed parental management — 8 levels × (Nts + 1) 16-bit allow-masks per country) | landed |
| VMGM_PGCI_UT / VTSM_PGCI_UT (menu PGCI Unit Table — outer ISO 639 language-unit search-pointer list + inner per-LU PGC search-pointer list + PGC bodies + menu-existence flag decoder) | landed |
| FP_PGC (First-Play PGC — disc-insertion startup routing via `DvdDisc::parse_fp_pgc`; byte-addressed per VMGI_MAT `0x0084`, body parsed by `Pgc::parse`) | landed |
| TT_SRPT (title list) + VTS_PTT_SRPT (chapter list) | landed |
| VTS_PGCI + PGC (program chains + cells + colour-LUT + command table) | landed |
| PGC stream-control tables (PGC_AST_CTL 8× audio + PGC_SPST_CTL 32× sub-picture logical→physical maps + `resolve(SubpictureDisplay)` 4:3/wide/letterbox/pan&scan picker) | landed |
| PGC program-map navigation (`program_entry_cell` / `program_cell_range`) + typed `PlaybackMode` (sequential/random/shuffle) + `StillTime` (None/Seconds/Infinite) on PGC + cell | landed |
| VTS_C_ADT (cell-to-VOB-sector lookup) | landed |
| VMGM_C_ADT / VTSM_C_ADT + VMGM_VOBU_ADMAP / VTSM_VOBU_ADMAP (menu cell-address tables + menu VOBU sector maps via `DvdDisc::parse_vmgm_c_adt` / `parse_vtsm_c_adt` / `parse_vmgm_vobu_admap` / `parse_vtsm_vobu_admap`) | landed |
| VTS_VOBU_ADMAP (per-VOBU sector list + partition lookup) | landed |
| VTS_TMAPTI (per-PGC time map + seconds → VOBU sector seek) | landed |
| VOB demux (MPEG-PS pack + nav-pack + PES) | landed |
| PES header-extension typed decode (`PesHeaderExt` — scrambling control / priority / data alignment / copyright / original bits + ESCR base·ext + ES-rate + additional-copy-info + previous-PES CRC + the `PesExtension` group: 16-byte private data / pack-header field / program packet sequence counter / per-PES P-STD buffer / extension-field-2 + stuffing count; DSM-trick-mode rejected as not-used-by-DVD) | landed |
| DVD substream routing (AC-3 `0x80` / DTS `0x88` / SDDS `0x90` / LPCM `0xA0` audio bands + subpicture `0x20..=0x3F` — the full private_stream_1 allocation; the `0x98..=0x9F` gap stays unmapped) | landed |
| Pack-structure classifier (`classify_pack` → typed `PackClass` / `PackKind` per the `stnsoft-vobov` rules — one pack per 2048-byte sector, one-or-two packets all of one kind (nav / video / MPEG-audio / private_stream_1 / padding), padding-only-second-packet, private_stream_2-only-inside-NAV; plus the `VOB_FILE_SPLIT_SECTORS` 0x7FFFF 1 GB file-split constant) | landed |
| Substream taxonomy + demux census (`DvdSubstreamKind` five-band map with `band()` / `capacity()` / `classify()`; `VobStreams::substream_census` per-raw-ID packet + byte counts; `substreams_seen()` typed inventory + `unallocated_substreams()` out-of-spec visibility) | landed |
| Copy-control decode (`copyctl` — `Cgms` / `ApsType` 2-bit value tables, `CopyControlInfo` analog-output field pack/unpack, `CprMai` sector-level CCI parser over the ECMA-267 §16 Data Frame incl. `from_data_frame()`; PCI `vobu_cat` kept raw — the APS trigger's bit offset is member-gated) | landed |
| Generic audio-substream header decode (`AudioSubstreamHeader` — FrmCnt + FirstAccUnit prefixing every AC-3 / DTS / SDDS / LPCM payload; `access_unit_offset()` PTS-aligned-frame locator via the `3 + FirstAccUnit` rule) | landed |
| LPCM 7-byte audio-pack header decode (quantisation / sample rate / channels / dynamic range) | landed |
| LPCM sample unpacking, all three widths (`unpack_samples_16bit()` big-endian channel-interleaved `i16`→`i32`; `unpack_samples_20bit()` / `unpack_samples_24bit()` two-sample-frame group decode per the staged `dvd-lpcm-sample-packing.md` trace — all-highs-then-all-lows, 20-bit low nibbles packed two-channels-per-byte, 24-bit low bytes; `unpack_samples()` dispatcher; `bytes_per_sample()` ratio 16=`2/1` 20=`5/2` 24=`3/1`; odd-channel 20-bit refused — trailing-nibble position unverified) | landed |
| AC-3 sync-frame header decode (`syncinfo()` fscod / frmsizecod + `bsi()` bsid / bsmod / acmod / mix-level conditionals / lfeon → sample rate + frame size + nominal bitrate + channel layout) | landed |
| DTS core frame-header decode (10-byte sync frame — ftype / short / cpf / nblks / fsize + amode channel arrangement + sfreq sample rate + rate targeted bitrate + mix/dynf/timef/auxf/hdcd flags) | landed |
| User Operation flag decoder (TT_SRPT / PGC / PCI-VOBU three-level OR-merged `UopMask`) | landed |
| VOBU_SRI search-table decode (typed `SriPointer` sentinel/offset + `seek_forward`/`seek_backward` non-overshoot scrub resolver over the 19-bucket `SPAN_SECONDS` table) | landed |
| SYNCI A/V-sync pointers (typed `SyncPointer` per audio/subpicture stream — absent / no-more / inside-VOBU / offset+direction) | landed |
| SML_PBI seamless playback (`next_ilvu()` typed chain pointer + audio-gap presence iteration) | landed |
| NAV-pack PCI highlight (HLI_GI + SL_COLI + BTN_IT buttons; per-button `command_instruction()` → typed `NavInstruction` via the shared disassembler) | landed |
| NAV-pack PCI NSML_AGLI (non-seamless angle jump table — 9 `nsml_agl_cN_dsta` cells with direction bit + absent / no-more-video sentinels + 1-based `angle()` accessor) | landed |
| NAV-pack PCI `vobu_isrc` (32-byte ISRC royalty-management field; raw bytes + `has_vobu_isrc()` / trimmed-ASCII `vobu_isrc_str()`) | landed |
| PCI_GI `c_eltm` → typed `PgcTime` + ns (`cell_elapsed_time()` / `cell_elapsed_ns()`, mirroring the DSI_GI half for PCI/DSI cross-check) | landed |
| PCI_GI `hli_ss` → typed `HighlightStatus` enum (None / AllNew / UsePrevious / UsePreviousExceptCommands) + geometry-inheritance + own-commands classifiers | landed |
| HLI_GI `btn_md` → typed `ButtonMode` view (`btngr_ns` group count + three 3-bit `btngrN_ty` codes) | landed |
| NAV-pack DSI typed sub-sections (DSI_GI + SML_PBI + SML_AGLI + VOBU_SRI + SYNCI; DSI_GI `c_eltm` → typed `PgcTime` + ns) | landed |
| Program Stream System Header typed decode (`SystemHeader` — rate/audio/video bound + fixed/CSPS/audio-lock/video-lock/packet-rate flags + 4 `StreamBound` P-STD buffer entries with `buffer_bytes()`; surfaced on `NavPack::system_header`) | landed |
| MPEG-2 video header decode (`mpeg` module — `SequenceHeader` size/aspect/frame-rate/bit-rate/VBV + `SequenceExtension` profile/level/chroma/size-ext + `SequenceDisplayExtension` colour-description/display-size + `GopHeader` SMPTE TC/closed/broken + `PictureHeader` TR/coding-type/VBV-delay + `PictureCodingExtension` f_codes/picture-structure/coding-flags) | landed |
| MPEG video elementary-stream scanner (`iter_start_codes` + `scan_video_sequence` → `VideoSequenceInfo` track summary; `VobStreams::video_sequence_info()` demux→summary) | landed |
| DVD-compliance validator over the video ES (`check_dvd_compliance` / `validate_dvd_compliance` / `scan_gop_stats` → typed `DvdVideoViolation` list per the `mpucoder-dvdmpeg` restriction table — per-system image-size ladders, coded-frame-rate set, 4:3 / 16:9 aspect gate, MPEG-1 1856 kbps / MPEG-2 9800 kbps declared-rate ceilings, MP\@ML / SP\@ML profile gate, low-delay prohibition, colour-description code points, GOP frame/field bounds + GOPs-not-optional) | landed |
| MKV mux + chapter encoding wiring | landed |
| VM instruction **decode** (typed `NavInstruction` disassembler — non-executing) | landed |
| `PgcCommandTable` typed-instruction iterators (`pre_instructions` / `post_instructions` / `cell_instructions` + 1-based `cell_instruction(index)`) | landed |
| Sub-Picture Unit (SPU) decode (SPUH + SP_DCSQT command stream + PXDtf/PXDbf 2-bit RLE) | landed |
| SPU → RGBA compositor (palette + contrast resolve + BT.601 YCbCr→RGB + field interleave) | landed |
| VM **execution** (interpreter over SPRMs/GPRMs + RSM stack + PC) | landed |
| Playback **domain model** + jump/call transition legality (`engine::Domain` / `target_domain` / `transition_permitted` — the four `mpucoder-vmi-jmp` tables incl. the "not allowed" rows) | landed |
| Angle-aware cell navigation (`Pgc::angle_block_span` / `cell_for_angle` / `next_cell` / `cell_walk` / `program_containing_cell`) | landed |
| Type-1 **Link resolution** (`engine::resolve_link` — 13 `Link*` subsets + numbered forms → typed `LinkOutcome` at a `PgcPosition`, angle-resolved, `hl_bn` extraction) | landed |
| **`PgcRunner`** playback state machine (pre → cells + cell commands → PGC still → post → next-PGCN chain; typed `PlaybackEvent` stream; `SetNVTMR` resume via `Vm::run_list_from`; SPRM 3 angle / SPRM 8 button integration; `new_at_cell` chapter entry) | landed |
| Non-sequential PGC playback (random / shuffle `PG playback mode` byte `0x00A3` — `PgcRunner` halts the cell walk at every program boundary with `PlaybackEvent::ProgramBoundary`; `jump_to_program` / `end_programs` / `new_at_program` hand the program order to the player, since the disc byte fixes only the mode + program count) | landed |
| Transfer resolution + SPRM bookkeeping (`resolve_action` → typed `JumpResolution`; `note_title_position` SPRM 4/5/6/7; `ResumeContext::effective_cell` rsm-cell override) | landed |
| Title / chapter / menu-PGC resolution (`TtSrpt::title`, `VtsPttSrpt::ptt`, VTS_PGCI entry-PGC-by-title via `PgciSrp` category decode, `PgciUt::resolve_menu` language fallback) | landed |
| Static title plan (`plan_title_cells` — entry PGC → angle walk → next-PGCN chain, loop-safe, per-cell sector spans) | landed |
| Disc-level title plan (`DvdDisc::plan_title` → `TitlePlan` with `absolute_lba()` VOB-relative → disc-LBA addressing) | landed |
| Menu interaction bridge (`navigate_button` D-pad adjacency / `initial_button` fosl override / `select_button` SPRM-8 + auto-action / `activate_button` via VM / `forced_action` foac) | landed |
| Typed SPRM accessors — language slots + sentinel-typed integer slots (SPRM 0 / 1 / 3 / 12 / 13 / 16 / 17 / 18 / 19) | landed |
| CSS authentication + descrambling | external `oxideav-css` crate |

## Quick start

```rust,no_run
use oxideav_dvd::DvdDisc;

// Open a DVD-Video ISO or block device.
let disc = DvdDisc::open("path/to/disc.iso").unwrap();

println!("volume_id = {}", disc.volume_id);
println!("title_set_count = {}", disc.title_set_count);
for f in &disc.video_ts_files {
    println!("  {:?}  lba={}  size={}", f.kind, f.lba, f.size);
}
```

## Standalone build

`oxideav-core` is gated behind the default-on `registry` feature.
Drop the framework dependency entirely with:

```toml
oxideav-dvd = { version = "0.0", default-features = false }
```

The `DvdDisc`, `iso9660::*`, and `udf::*` parser surface stays
available; only the `dvd://` source-registry plumbing disappears.

## DVD → MKV

Enable the **`mkv-output`** feature to convert a DVD title to a
Matroska file:

```toml
oxideav-dvd = { version = "0.0", features = ["mkv-output"] }
```

```rust,no_run
oxideav_dvd::convert_dvd_to_mkv(
    "dvd:///mnt/disc.iso",  // or a bare /path/to/disc.iso
    1,                       // title number (1-based)
    "/tmp/title-01.mkv",
).unwrap();
```

The muxer preserves each PES packet's 90 kHz PTS, sizes the MKV
`Tracks` element to the streams the title actually carries
(video + AC-3 / DTS / LPCM / subpicture), and emits one MKV
`ChapterAtom` per `DvdChapter` with `ChapterTimeStart` /
`ChapterTimeEnd` computed from the PGC playback-time BCD field
(30 fps for NTSC, 25 fps for PAL — per `mpucoder-pgc.html`).

The feature is **default-off** so the parse-only surface above keeps
compiling without pulling in `oxideav-mkv`; it requires
`oxideav-mkv >= 0.0.8` (the release that landed
`MkvMuxer::add_chapter`).

## Decoding a Sub-Picture Unit

The `spu` module turns the raw bytes of a DVD subtitle / menu
overlay into a typed control sequence plus run-length-decoded
pixel data, without rendering. The PGC palette + final
framebuffer step stays with the caller:

```rust,no_run
use oxideav_dvd::{SubPictureUnit, SpuCommand, decode_rle_field, render_field};

// `spu_bytes` is the concatenation of every subpicture PES packet
// payload for one subpicture stream over one display interval.
let spu_bytes: &[u8] = &[];
let unit = SubPictureUnit::parse(spu_bytes).unwrap();

for dcsq in &unit.control_sequences {
    println!("delay = {} ms", oxideav_dvd::spdcsq_stm_to_ms(dcsq.start_time));
    for cmd in &dcsq.commands {
        if let SpuCommand::SetColor { emphasis2, emphasis1, pattern, background } = cmd {
            println!("palette = {:x}/{:x}/{:x}/{:x}",
                     background, pattern, emphasis1, emphasis2);
        }
    }
}

// Materialise the top field's 2-bit palette indices given the
// known display width / line count.
if let (Some((top_off, _)), Some((w, h))) = (unit.pixel_data_offsets(), unit.display_dimensions()) {
    let lines = (h + 1) / 2;
    let pixels = render_field(&spu_bytes[top_off as usize..], w, lines).unwrap();
    println!("decoded {} top-field palette-index pixels", pixels.len());
}
```

The decoder handles the four PXD run-length forms (`n n c c` /
`0 0 n n n n c c` / `0 0 0 0 n n n n n n c c` /
`0 0 0 0 0 0 n n n n n n n n c c`), the 16-bit-form "count=0 =
until end of line" terminator, and the per-row byte alignment
required by `mpucoder-spu.html` §PXDtf.

To go all the way to a finished overlay, pass the parsed unit and
the PGC's 16-entry palette to `SubPictureUnit::composite`:

```rust,no_run
use oxideav_dvd::SubPictureUnit;
use oxideav_dvd::ifo::PaletteEntry;

let spu_bytes: &[u8] = &[];
let palette: [PaletteEntry; 16] = [PaletteEntry::default(); 16];

let unit = SubPictureUnit::parse(spu_bytes).unwrap();
if let Some(bmp) = unit.composite(spu_bytes, &palette).unwrap() {
    // bmp.rgba is width*height*4 bytes of [R, G, B, A], to be blended
    // onto the decoded MPEG-2 frame at (bmp.x, bmp.y).
    println!("overlay {}x{} at ({},{})", bmp.width, bmp.height, bmp.x, bmp.y);
}
```

`composite` resolves the four 2-bit pixel codes through the unit's
own `SET_COLOR` (→ `0..=15` palette index) and `SET_CONTR`
(→ `0..=15` alpha), converts the palette's BT.601 studio-swing
YCbCr to RGB (`ycbcr_to_rgb`, luma scale `Y = 16` 0 % … `Y = 235`
100 % per `stnsoft-color_pick.html`), and interleaves the
top-field (lines 1, 3, 5, …) and bottom-field pixel data into one
row-major `SpuBitmap`. Positioning/scaling the overlay onto the
video frame stays with the player.

## Decoding an LPCM audio-pack header

The `lpcm` module pulls the 7-byte audio-pack header off the start
of a `private_stream_1` LPCM PES payload (substream `0xA0..=0xA7`)
and surfaces the sample format the raw PCM bytes were encoded in:

```rust,no_run
use oxideav_dvd::{LpcmHeader, LpcmQuantisation, LpcmSampleFrequency, peel_lpcm_payload};

// `lpcm_payload` starts at the substream-ID byte (`0xA0..=0xA7`) —
// the same shape `VobStreams::lpcm` would carry if the demuxer
// preserved the substream selector ahead of the body.
let lpcm_payload: &[u8] = &[
    0xA0, // sub_stream_id (track 0)
    0x01, // number_of_frame_headers
    0x00, 0x14, // first_access_unit_pointer = 20
    0x00, // emphasis=0 mute=0 frame=0
    0x01, // q=16-bit, sr=48 kHz, 2-channel
    0x00, // dynamic_range X=0, Y=0
    /* … raw big-endian PCM samples … */
];

let (h, samples) = peel_lpcm_payload(lpcm_payload).unwrap();
assert_eq!(h.track(), 0);
assert_eq!(h.quantisation, LpcmQuantisation::Bits16);
assert_eq!(h.sample_frequency, LpcmSampleFrequency::Hz48000);
assert_eq!(h.channel_count, 2);
assert_eq!(h.bitrate_kbps(), Some(1_536));
assert!(h.is_within_dvd_video_limit());
// `samples` is the big-endian PCM tail; for the 16-bit case unpack it
// into channel-interleaved signed values:
let pcm = h.unpack_samples_16bit(samples).unwrap();
let _ = pcm; // [L0, R0, L1, R1, …] as i32
```

`LpcmHeader::bitrate_kbps()` returns the `channels × sample_rate ×
bits_per_sample / 1000` rate; `is_within_dvd_video_limit()` checks
the result against the 6144 kbps DVD-Video ceiling per
`stnsoft-LimPcmAud.html` (the red-highlighted combinations like
96 kHz × 24-bit × 8-channel return `false`). `linear_gain()` /
`gain_db()` evaluate the two parameterisations of the X/Y
dynamic-range coefficient on `mpucoder-lpcm.html`
(`2^(4 - (X + Y/30))` and `24.082 - 6.0206 X - 0.2007 Y`); applying
the gain to the decoded samples stays with the audio decoder.
`unpack_samples_16bit()` reads the PCM tail as big-endian
channel-interleaved `i16` widened to `i32` (per the
`mpucoder-lpcm.html` storage order); `frame_stride_bytes()` and
`sample_frame_count_16bit()` size the buffer.

Above the sample sits the **LPCM audio frame** (150 ticks of the
90 kHz clock, 600 fps, `FrmNum` modulo 20 — the geometry
`stnsoft-ass-hdr.html` documents): `audio_frame_size_bytes()`
evaluates the `rate × quantization × channels / 4800` formula and
`split_frames()` cuts the PCM tail into whole frames for **all
three** quantisation widths — a 20-bit sample has no whole-byte
stride but a 20-bit frame always does (48 kHz 20-bit stereo = 400
bytes/frame) — with `LpcmFrames::partial_tail()` flagging a
truncated pack. `access_unit_offset()` applies the
`3 + FirstAccUnit` PTS-pointer arithmetic (zero = no first access
unit). The intra-frame 20-bit / 24-bit sub-byte packing is pinned
by the staged `dvd-lpcm-sample-packing.md` trace — groups of two
sample-frames storing all the high `T M` bytes first, then the low
parts (nibbles packed two-channels-per-byte for 20-bit, whole low
bytes for 24-bit) — and `unpack_samples_20bit()` /
`unpack_samples_24bit()` (or the `unpack_samples()` dispatcher)
decode it, sign-extended to `i32`. The one recorded edge stays
refused: an **odd** channel count at 20-bit returns `None`, because
the trace marks the trailing-nibble position unverified.

## Decoding an AC-3 sync-frame header

The `ac3` module pulls the AC-3 (Dolby Digital) `syncinfo()` +
`bsi()` header fields off the start of an AC-3 elementary stream —
the raw bytes the demuxer routes to `VobStreams::ac3` from
`private_stream_1` substream `0x80..=0x87`. It surfaces the format
a player needs to size buffers and label the track without pulling
in a full AC-3 audio decoder:

```rust,no_run
use oxideav_dvd::{Ac3Header, Ac3AudioCodingMode, Ac3SampleRate};

// `frame` starts at the AC-3 sync word (0x0B77).
let frame: &[u8] = &[];
let h = Ac3Header::parse(frame).unwrap();

assert_eq!(h.sample_rate, Ac3SampleRate::Hz48000);
println!("{} Hz, {} kbps nominal",
         h.sample_rate_hz().unwrap(),
         h.nominal_bitrate_kbps().unwrap());

// 3/2 + LFE → 5.1
if h.audio_coding_mode == Ac3AudioCodingMode::ThreeTwo && h.lfe_on {
    println!("5.1 surround ({} channels)", h.total_channel_count());
}

// Seek to the next frame boundary.
let next = h.frame_size_bytes().unwrap();
println!("frame is {next} bytes");
```

`frame_size_words()` / `frame_size_bytes()` read the 38-entry
`frmsizecod` table (with separate 32 / 44.1 / 48 kHz word-count
columns) selected by the decoded `fscod`; reserved `fscod` /
`frmsizecod` codes are preserved and return `None`. The decode
covers the deterministically-positioned `bsi()` prefix
(`bsid` / `bsmod` / `acmod` + the `cmixlev` / `surmixlev` /
`dsurmod` conditionals + `lfeon`); the variable-length `bsi()` tail
and the audio blocks stay with a downstream decoder, per
`stnsoft-ac3hdr.html`.

## Decoding a DTS core frame header

The `dts` module pulls the 10-byte DTS Coherent Acoustics core
frame header off the start of a DTS elementary stream — the raw
bytes the demuxer routes to `VobStreams::dts` from
`private_stream_1` substream `0x88..=0x8F`. It surfaces the format
a player needs to size buffers, label the track, and seek to a
frame boundary without pulling in a full DTS audio decoder:

```rust,no_run
use oxideav_dvd::{DtsHeader, DtsAudioMode, DtsSampleRate, DtsBitRate};

// `frame` starts at the DTS sync word (0x7FFE8001).
let frame: &[u8] = &[];
let h = DtsHeader::parse(frame).unwrap();

assert_eq!(h.sample_rate, DtsSampleRate::Hz48000);
println!("{} Hz, {} channels",
         h.sample_rate_hz().unwrap(),
         h.channel_count().unwrap());

// 5-channel arrangement at 768 kbps targeted.
if h.audio_mode == DtsAudioMode::FiveChannel && h.bit_rate == DtsBitRate::Kbps768 {
    println!("DTS 5.0 @ {} kbps", h.targeted_bitrate_kbps().unwrap());
}

// Seek to the next frame boundary; each frame carries `sample_count`
// PCM samples per channel.
println!("frame is {} bytes, {} samples/ch",
         h.frame_size_bytes(), h.sample_count());
```

`frame_size_bytes()` returns `fsize + 1` (1006 bytes for a
768 kbps DVD stream, 2013 for 1536 kbps); `sample_block_count()`
returns `nblks + 1` (16 on DVD → `sample_count` = 512 samples).
The `amode` table decodes the 16 standard channel arrangements
(with user-defined codes `0x10..=0x3F` preserved and a `None`
channel count), the `sfreq` table maps the nine valid sampling-rate
codes (reserved codes return `DtsSampleRate::Invalid`), and `rate`
recognises the two DVD-Video bit-rate codes. The variable-length
remainder of the DTS bit stream after the `hdcd` flag stays with a
downstream decoder, per `stnsoft-dtshdr.html`.

## Querying User Operation prohibitions

The `uops` module surfaces the 25-entry user-operation table per
`mpucoder-uops.html` plus the spec's three-level OR-merge rule.
Three on-disc fields carry a UOP-prohibition mask — the TT_SRPT
entry (bits 0+1 packed in `title_type`), the PGC header (offset
`0x0008`), and the PCI packet (`PCI_GI 08`) — and a set bit in
*any* of them inhibits the associated control.

```rust
use oxideav_dvd::ifo::{DvdTitleEntry, Pgc};
use oxideav_dvd::uops::{UopMask, UserOp};
use oxideav_dvd::vob::PciPacket;

fn user_op_allowed(
    title: &DvdTitleEntry,
    pgc: &Pgc,
    pci: &PciPacket,
    op: UserOp,
) -> bool {
    let merged = UopMask::merge_or(
        title.uop_mask(),
        pgc.uop_mask(),
        pci.uop_mask(),
    );
    merged.is_allowed(op)
}

// `Pgc::uop_mask().iter()` walks the currently-prohibited ops in
// ascending bit order; reserved bits above bit 24 are skipped.
fn report(pgc: &Pgc) {
    for op in pgc.uop_mask().iter() {
        println!("PGC blocks {:?}", op);
    }
}
```

Each accessor wraps a `u32` newtype; `UopMask::from_bits` /
`raw()` round-trip the on-disc value exactly. `fits_level(level)`
validates that a mask carries only the bits the spec table marks
present at that level — useful for an IFO sanity-checker.



## Reading the DSI cell-elapsed time

Every Nav-Pack carries a DSI_GI block whose 4-byte `c_eltm` field
is a BCD `hh:mm:ss:ff` cell-elapsed timestamp plus a 2-bit frame-
rate code (`11` = 30 fps, `01` = 25 fps; `00` / `10` are spec-
illegal). The typed accessor decodes the field through the same
`PgcTime` shape used by the PGC playback-time fields:

```rust,no_run
use oxideav_dvd::{NavPack, ifo::FrameRate};

let sector: &[u8] = &[]; // 2048 bytes covering one Nav-Pack
let nav = NavPack::parse(sector).unwrap();

let t = nav.dsi.cell_elapsed_time();
assert!(matches!(t.frame_rate, FrameRate::Ntsc30 | FrameRate::Pal25));
println!("cell elapsed = {:02}:{:02}:{:02}.{:02} ({} ns)",
         t.hours, t.minutes, t.seconds, t.frames,
         nav.dsi.cell_elapsed_ns());
```

`PgcTime::to_nanoseconds()` is also available directly on the
type, returning the rational `(frames × 1e9) / fps` conversion
without needing the `mkv-output` feature.

## Summarising the MPEG-2 video stream

The `mpeg` module decodes the ISO/IEC 13818-2 elementary-stream
video headers that ride inside a DVD VOB's video PES (start-code
`0x000001E0`) — enough to label a track and find GOP entry points,
without decoding any macroblocks. After demuxing, hand the video
buffer to the scanner:

```rust,no_run
use oxideav_dvd::{scan_video_sequence, AspectRatioCode, PictureCodingType};

let video: &[u8] = &[]; // VobStreams::video bytes
let info = scan_video_sequence(video);

if let Some((w, h)) = info.coded_size() {
    println!("{w}×{h}, MPEG-{}", if info.is_mpeg2() { 2 } else { 1 });
}
if let Some((num, den)) = info.frame_rate() {
    println!("{:.3} fps", num as f64 / den as f64);
}
if let Some(seq) = info.sequence {
    assert!(matches!(
        seq.aspect_ratio,
        AspectRatioCode::Ratio4x3 | AspectRatioCode::Ratio16x9
    ));
}
if let Some(pic) = info.first_picture {
    // The first picture of a closed GOP is an I-frame — a seek
    // target a player can decode cold.
    assert_eq!(pic.coding_type, PictureCodingType::Intra);
}
```

`check_dvd_compliance(stream, TvSystem::Ntsc)` (or the split
`scan_gop_stats` + `validate_dvd_compliance` pair for header-only
checks; `VobStreams::dvd_compliance` runs it straight off a demux)
audits the same stream against the DVD restriction table in
`mpucoder-dvdmpeg.html` and returns a typed `DvdVideoViolation` list:
the per-system image-size ladders (MPEG-1 352×240 / 352×288; MPEG-2
{720, 704, 352} × {480, 576}), the coded-frame-rate set (24 fps
progressive both systems, 29.97 NTSC-only, 25 PAL-only), the 4:3 /
16:9 aspect gate, the declared-bit-rate ceilings (1856 kbps MPEG-1 /
9800 kbps MPEG-2, VBR escape accepted), the MP\@ML / SP\@ML profile
gate, the low-delay prohibition, the colour-description code points,
and the GOP bounds (18/15 frames MPEG-1, 36/30 fields MPEG-2, with
field pictures counted 1 and frame pictures 2 via each picture's
coding extension) plus the GOPs-are-not-optional rule.

`VideoSequenceInfo` carries the first `SequenceHeader`,
`SequenceExtension` (its presence is what makes the stream MPEG-2),
`SequenceDisplayExtension`, first `GopHeader`, and first
`PictureHeader`. The individual `SequenceHeader::parse` /
`SequenceExtension::parse` / `SequenceDisplayExtension::parse` /
`GopHeader::parse` / `PictureHeader::parse` /
`PictureCodingExtension::parse` entry points decode each header in
isolation; `iter_start_codes` exposes the raw `00 00 01 xx` walk for
a caller that wants to drive the layers itself. The
`VobStreams::video_sequence_info()` shortcut runs the scanner over a
just-demuxed title. All field layouts come from
`mpucoder-mpeghdrs.html` cross-checked against the DVD MPEG
constraints in `mpucoder-dvdmpeg.html`.

## Time-based seek (`VTS_TMAPTI` + `VTS_VOBU_ADMAP`)

Once a `VtsIfo` is parsed, the `time_map` field carries one time map
per PGC and `vobu_admap` carries the title-set VOBU sector list. Both
fields are `Option`s; a `None` indicates the corresponding sector
pointer in `VTSI_MAT` was zero (the table was elided by the
authoring tool).

```rust,no_run
use oxideav_dvd::DvdDisc;

let disc = DvdDisc::open("path/to/disc.iso").unwrap();
let mut reader = std::fs::File::open("path/to/disc.iso").unwrap();
let vts = disc.parse_vts(&mut reader, 0).unwrap();

// Where does PGC 1's playback timeline sit at the 30-second mark?
if let Some(sector_in_vob) = vts.vobu_sector_at_pgc_time(1, 30) {
    // Translate the VOB-relative sector to an absolute disc LBA.
    let abs_lba = vts.mat.title_vob_sector + sector_in_vob;
    println!("seek to LBA {abs_lba}");
}

// Iterate every VOBU in the title-set VOBs.
if let Some(admap) = &vts.vobu_admap {
    for vobu in 1..=admap.vobu_count() as u32 {
        let s = admap.vobu_start_sector(vobu).unwrap();
        println!("VOBU {vobu} starts at VOB-relative sector {s}");
    }
}
```

`VobuAdmap::vobu_containing(sector)` performs the inverse lookup —
given a VOB-relative sector, return the 1-based VOBU number whose
range covers it (using a binary partition over the entry list).

## Disassembling a NavCommand

The `nav` module decodes each 8-byte PGC command word into a typed
`NavInstruction` tree without executing anything — useful for disc
debuggers, analysers, and the future Phase-3c executor:

```rust,no_run
use oxideav_dvd::{NavInstruction, JumpSSTarget};
use oxideav_dvd::ifo::NavCommand;

// A JumpSS-to-First-Play command (type=1 jump family, selector=0).
let nc = NavCommand { bytes: [0x30, 0x06, 0, 0, 0, 0x00, 0, 0] };
assert_eq!(nc.decode(), NavInstruction::JumpSs(JumpSSTarget::FirstPlay));
```

The decoder covers the well-defined opcodes in Types 0..3 (NOP,
Goto, Break, SetTmpPML, the full Link family with the 13-entry
link-subset table, Exit, JumpTT, JumpVTS_TT, JumpVTS_PTT, the
four-way JumpSS / CallSS target selector, the SetSystem family,
the plain Set arithmetic family with 12 SET sub-ops × GPRM-or-SPRM
source) AND the compound Type 4..6 forms (`SetCLnk`, `CSetCLnk`,
`CmpSetLnk`) — each surfaces the full operand triple: SET source
(register `srs` / `sr2` or 16-bit immediate per the SET-dir flag),
CMP right-hand side (register `cr2` or 16-bit immediate per the
CMP-dir flag), shared selector register (`scr` for Type 4, `sr1`
for Types 5+6), CMP left-hand register (Type 5 only — `cr1`), the
6-bit `hl_bn` highlight-button override, and the 5-bit Link
subset code. The two "Illegal" red rows (SET-dir=1 AND CMP-dir=1
for Types 5+6) surface as `NavInstruction::Invalid` per the spec
page's rejection. The `Register` enum maps an operand byte to
`Gprm(0..=15)` / `Sprm(0..=23)` / `Invalid(_)` per the asterisk
note on `mpucoder-vmi.html`.

## Executing PGC commands

The `vm` module wraps the disassembler with an interpreter that
owns the register file (16 GPRMs + 24 SPRMs with spec-defined
defaults) and the navigation-resume stack:

```rust,no_run
use oxideav_dvd::{Vm, VmAction, SPRM_AUDIO_STREAM};
use oxideav_dvd::ifo::NavCommand;

let mut vm = Vm::new();
// SPRM defaults loaded per mpucoder-sprm.html.
assert_eq!(vm.regs.sprm(SPRM_AUDIO_STREAM), 15);

// Run a PGC's pre-command list end-to-end.
let pre: Vec<NavCommand> = vec![/* … from PgcCommandTable.pre … */];
let (action, pc) = vm.run_list(&pre);

match action {
    VmAction::Continue => { /* list ran off the end cleanly */ }
    VmAction::JumpTitle { ttn } => { /* player loads title `ttn` */ }
    VmAction::Link(link) => { /* re-enter PGC per `link` */ }
    VmAction::CallSs(target) => { /* push resume + load `target` */ }
    VmAction::Resume(point) => { /* RSM popped — restore `point` */ }
    VmAction::SetNavTimer { seconds, pgcn } => { /* arm wall-clock callback */ }
    other => { /* Break / Exit / NoOpRaw / … */ }
}
let _ = pc;
```

`Vm::step` handles Type 0..3 instructions (Set / SetSystem /
SetGprmMd / SetStn / SetNvtmr / SetHl_BTNN / SetTmpPml / NOP /
Goto / Break) entirely in-process; the Link / Jump / Call family
mutates persistent register state when relevant (CallSs pushes
the resume frame, RSM pops it) then surfaces the destination as
a typed `VmAction` for the playback engine. The compound Type
4..6 forms are executed in spec order per
`mpucoder-vmi-sum.html`:

- **Type 4 `SetCLnk`** runs the SET first, then compares the
  post-SET value of `scr` against `cmp_rhs`; on a `true` compare
  the inner Link subset surfaces as `VmAction::Link(Subset)`,
  otherwise the action collapses to `VmAction::Continue` (the
  outer command list keeps walking).
- **Type 5 `CSetCLnk`** compares first; on `true` it runs SET
  then fires Link; on `false` neither SET nor Link runs.
- **Type 6 `CmpSetLnk`** compares first; on `true` it runs SET;
  the Link **always** fires regardless of the compare outcome —
  that's how Type 6 differs from Type 5.

A compound whose inner Link subset is `Nop` collapses to
`Continue` even when the SET / CMP ran; an `Rsm` subset pops the
same RSM stack as a bare Type-1 `LinkSub::Rsm`. Runaway `Goto`
loops are bounded by a step budget so a malformed disc can never
hang the interpreter.

### SPRM bitfield-aware accessors

Every SPRM the spec page documents with a non-integer layout has a
typed accessor — bit-packed payloads (SPRM 2 sub-picture state,
SPRM 8 highlighted button, SPRM 11 karaoke mixing, SPRM 14 video
preference, SPRM 15 audio capabilities, SPRM 20 region mask) as well
as the two-byte ISO 639 / ISO 3166 language slots
(SPRM 0 menu language, SPRM 12 parental country, SPRM 16 / 18
preferred audio / sub-picture language) and the sentinel-typed
integer slots (SPRM 1 audio stream `0..=7` + `15`-none, SPRM 3 angle
`1..=9`, SPRM 13 parental level `1..=8` + `15`-none, SPRM 17 / 19
language extension enums). The `RegisterFile` surfaces them all so a
playback engine doesn't re-implement the layouts on each callsite —
refer to `docs/container/dvd/application/mpucoder-sprm.html` for the
canonical field allocations.

```rust,no_run
use oxideav_dvd::{
    Vm, AspectRatio, DisplayMode, AudioStreamSelector, ParentalLevel,
    AudioLanguageExt, SubpictureLanguageExt,
};

let vm = Vm::new();
// SPRM 2 default = "stream 62 / do-not-display"
let spu = vm.regs.subpicture_stream();
assert!(spu.is_none_sentinel());
assert!(!spu.display);

// SPRM 8 default = button 1
assert_eq!(vm.regs.highlight_button(), 1);

// SPRM 14 video preference (4:3 / Normal mode by default)
let vp = vm.regs.video_preference();
assert_eq!(vp.aspect, AspectRatio::Ar4x3);
assert_eq!(vp.mode, DisplayMode::Normal);

// SPRM 20 region mask — default = no regions enabled
assert!(!vm.regs.region_allowed(1));

// SPRM 1 / 3 sentinels — defaults
assert_eq!(vm.regs.audio_stream(), AudioStreamSelector::None);
assert_eq!(vm.regs.angle_number(), Some(1));

// SPRM 13 parental level — uninitialised raw "0" → `Invalid(0)`
// (the spec defines `1..=8` real, `15` = control-off; the
// "player specific" default leaves the slot zero).
assert_eq!(vm.regs.parental_level(), ParentalLevel::Invalid(0));

// SPRM 16 / 18 language code defaults — `0xFFFF` "not specified"
assert!(vm.regs.preferred_audio_language().is_not_specified());
assert!(vm.regs.preferred_subpicture_language().is_not_specified());

// SPRM 17 / 19 extension defaults — "not specified"
assert_eq!(
    vm.regs.preferred_audio_language_ext(),
    AudioLanguageExt::NotSpecified,
);
assert_eq!(
    vm.regs.preferred_subpicture_language_ext(),
    SubpictureLanguageExt::NotSpecified,
);
```

For the language slots, `LanguageCode::ascii_bytes()` returns
`Some([hi, lo])` when both bytes are printable ASCII letters and
`as_string()` returns the lower-cased ISO 639 / ISO 3166 alpha-2
form. The `0xFFFF` value matches the `LanguageCode::NOT_SPECIFIED`
sentinel and `is_not_specified()` short-circuits both decoders.

Each accessor decomposes the raw `u16` according to the spec
page's bit allocation and preserves the original word on the
returned view's `raw` field, so a caller that wants to forward
the SPRM verbatim can round-trip it bit-for-bit.

## Running a PGC (navigation engine)

The `engine` module composes the IFO parsers, the `nav`
disassembler, and the `vm` interpreter into player-level
navigation. `PgcRunner` drives one PGC through its spec-ordered
flow — pre commands → angle-aware cell walk (each cell optionally
followed by its cell command) → PGC still → post commands →
next-PGCN chain — emitting a typed `PlaybackEvent` per step:

```rust,no_run
use oxideav_dvd::{PgcRunner, PlaybackEvent, Vm, resolve_action, transition_permitted, Domain};
use oxideav_dvd::ifo::Pgc;

let pgc: Pgc = todo!("VtsIfo::pgc(pgcn) / Pgci::entry_pgc_for_title(ttn)");
let mut vm = Vm::new();
let mut runner = PgcRunner::new(&pgc, 1);
loop {
    match runner.next_event(&mut vm) {
        PlaybackEvent::PlayCell { cell, first_sector, last_sector, .. } => {
            println!("demux cell {cell}: sectors {first_sector}..={last_sector}");
        }
        PlaybackEvent::PgcStill { still } => { /* freeze last frame */ }
        PlaybackEvent::NavTimer { seconds, pgcn } => { /* arm wall clock */ }
        PlaybackEvent::NextPgc { pgcn } => { /* load PGC `pgcn`, new runner */ }
        PlaybackEvent::Chapter { pttn } => { /* VtsPttSrpt::ptt(ttn, pttn) */ }
        PlaybackEvent::ProgramBoundary { finished_program } => {
            // Random / shuffle PGC: the player picks the next program
            // (runner.jump_to_program(n)) or ends the program phase.
            let _ = (finished_program, runner.end_programs());
        }
        PlaybackEvent::Transfer(action) => {
            // Cross-domain jump/call — check legality, then resolve.
            assert!(transition_permitted(Domain::VtsTitle, &action, 1));
            let _dest = resolve_action(&action, None);
            break;
        }
        PlaybackEvent::Finished => break,
        _ => break, // Stop on an unknown event.
    }
}
```

Camera angle comes from SPRM 3 at every step (angle blocks
contribute exactly one cell each per `mpucoder-pgc.html`);
`Link*` highlight-button overrides land in SPRM 8. For the
non-interactive case — a ripper or the `mkv-output` pipeline —
`plan_title_cells(&vts.pgci_srp, &vts.pgcs, ttn, angle)` returns
the title's whole cell schedule (entry PGC → next-PGCN chain,
loop-safe) as `(pgcn, program, cell, sector-span)` rows without
executing any commands.

## Playback-runtime helpers (stills, stream selection, trick play)

Around the runner sit the per-frame runtime decisions a player makes:

- **Still time** — `StillClock::start(still)` models the freeze-frame
  hold a cell's still byte or the PGC still byte (255 = infinite)
  imposes: `advance_ms()` expires a timed hold exactly once,
  `try_user_release()` honours the UOP 18 "Still off" prohibition
  across the merged title/PGC/VOBU masks, and `release()` ends a
  still-menu hold when a button activation transfers control.
  `PlaybackEvent::still_clock()` arms it straight from a
  `PlayCell` / `PgcStill` event.
- **Stream selection** — `select_audio_stream` resolves SPRM 1 over
  `PGC_AST_CTL` with SPRM 15 capability gating (karaoke-variant vs
  plain codec bits) and an SPRM 16/17 language-preference fallback;
  `select_subpicture_stream` resolves SPRM 2 (display bit, 62/63
  sentinels) through the SPRM 14 display mode onto the right
  `PGC_SPST_CTL` column with an SPRM 18 fallback; `karaoke_routing`
  merges SPRM 11 `AMXMD` mix bits with the VTS multichannel-extension
  entry into per-channel guide-vocal/melody routes.
- **Trick play** — `scan_step(dsi, direction, seconds_per_step)`
  walks VOBUs over the DSI search tables (video brackets for fine
  strides, the 19-bucket span tables for coarse ones) returning
  absolute-LBN jumps / `NoMoreVideo` / `CellBoundary`;
  `scan_permitted` applies the C_PBI restricted flag + UOP 8/9;
  `reference_frame_span` gives the sector range fast play reads to
  decode 1–3 reference frames per VOBU.

`tests/playback_integration.rs` drives all of it end-to-end over a
synthetic six-sector in-memory VOB: runner → stream selection →
per-cell demux → LPCM bytes → PCM frames → samples → SPU composite
through the PGC palette → SRI trick-play walk → UOP-guarded stills.

## Copy control (CGMS / APS)

The `copyctl` module types the two analog copy-control fields:

```rust
use oxideav_dvd::{ApsType, Cgms, CopyControlInfo, CprMai};

// Decode a raw 6-byte sector CPR_MAI field (raw-frame tooling only —
// ordinary 2048-byte user-sector reads / .iso images don't carry it).
let mai = CprMai::parse(&[0xF0, 0x00, 0, 0, 0, 0]).unwrap();
assert!(mai.cpm && mai.cp_sec);            // protected + CSS-scrambled
assert_eq!(mai.cgms, Cgms::CopyNever);

// Pack the player-facing CCI into the analog-output field
// (b4-b3 CGMS, b2-b1 APS, b0 ASB).
let cci = CopyControlInfo::new(Cgms::CopyOnce, ApsType::Agc, true);
assert_eq!(cci.to_analog_field(), 0b0001_0011);
assert_eq!(CopyControlInfo::from_analog_field(0b0001_0011), cci);
```

The per-VOBU APS trigger rides in the PCI `vobu_cat` flags, which this
crate preserves as a raw `u16` (`PciPacket::vobu_cat`): the trigger's
exact bit offset is fixed only by the member-gated DVD Forum *Part 3*
book, so no bit layout is invented for it.

A second targeted search pass over the staged corpus
(`dvd-substream-ids-and-copy-protection.md` §5, 2026-07-31) confirmed
that **both** open items stay open — no citable source pins the
`vobu_cat` APS bit offset, and ECMA-267 §16.3 (two sentences in full)
fixes only the `CPR_MAI` field's position / width / all-ZERO default.
The pass ratifies this crate's behaviour as the settled one:
`vobu_cat` raw-preserved verbatim, `CprMai` carrying all six on-wire
bytes (`CprMai::raw`) with the byte-0 decode permanently flagged as a
community reconstruction. Both properties are pinned by tests.

## Clean-room sources

This crate was written entirely against:

- `docs/container/dvd/physical/ECMA-267_3rd_edition_april_2001.pdf`
  — DVD-ROM physical layer.
- `docs/container/dvd/physical/ECMA-268_3rd_edition_april_2001.pdf`
  — DVD-ROM file system specification (UDF 1.02 + ISO 9660 bridge
  layer constraints).
- `docs/container/dvd/physical/OSTA_UDF_1.02.pdf` — OSTA UDF profile
  used by DVD-Video.
- `docs/container/bluray/ECMA-167_3rd_edition_june_1997.pdf` — the
  underlying UDF base standard (cross-referenced; UDF 1.02 is a
  strict subset of UDF 2.50 by ECMA-167).
- `docs/container/dvd/application/mpucoder-ifo.html`,
  `mpucoder-ifo_vmg.html`, `mpucoder-ifo_vts.html`,
  `mpucoder-pgc.html`, `stnsoft-vmindx.html` — community
  reverse-engineering references mirrored under
  [`docs/container/dvd/application/`](../../docs/container/dvd/application/)
  for the VIDEO_TS layout, the IFO field layouts (VMGI_MAT /
  VTSI_MAT / TT_SRPT / VTS_PTT_SRPT / VTS_PGCI / VTS_C_ADT /
  VTSM_PGCI_UT / VMGM_PGCI_UT / VMG_VTS_ATRT / VMG_PTL_MAIT /
  VTS_VOBU_ADMAP / VTS_TMAPTI / VTS_TMAP) and the PGC body
  structure (PGC_GI header, audio/sub-picture stream control, the
  16-entry `(0, Y, Cr, Cb)` subpicture colour-LUT at PGC offset
  `0x00A4`, the pre/post/cell command table, program map, Cell
  Playback Information Table, Cell Position Information Table).
  Decoding each `NavCommand` into a typed `NavInstruction` tree
  lives in the `nav` module; executing the decoded form lives in
  the `vm` module.
- `docs/container/dvd/application/mpucoder-vmi.html`,
  `mpucoder-vmi-sum.html`, `mpucoder-vmi-jmp.html`,
  `mpucoder-sprm.html` — the VM instruction set (the full opcode
  table including SET/CMP sub-ops and the link-subset inner table,
  the plain-English instruction-family summary, the jump/call target
  table, and the 24-entry SPRM map) feeding the `nav` module's
  `NavInstruction` decoder.
- `docs/container/dvd/application/mpucoder-spu.html` — the
  Sub-Picture Unit layout (SPUH, the four PXD run-length forms +
  the end-of-line terminator + per-row byte alignment, the eight
  SP_DCSQ command codes including the `LN_CTLI` / `PX_CTLI`
  parameter hierarchy of `CHG_COLCON`, and the 90 kHz/1024 delay
  conversion table) feeding the `spu` module's `SubPictureUnit`
  decoder.
- `docs/container/dvd/application/stnsoft-color_pick.html` — fixes the
  subpicture palette's BT.601 studio-swing luma scale (`Y = 16` 0 % …
  `Y = 235` 100 %) used by the `spu` module's `ycbcr_to_rgb` / RGBA
  compositor.
- `docs/container/dvd/application/mpucoder-packhdr.html`,
  `mpucoder-pes-hdr.html`, `mpucoder-mpeghdrs.html`,
  `mpucoder-pci_pkt.html`, `mpucoder-dsi_pkt.html`,
  `mpucoder-dvdmpeg.html`, `stnsoft-vobov.html`,
  `stnsoft-sys_hdr.html` — VOB MPEG-PS pack header, PES header
  (DVD subset), MPEG-PS stream-ID table, NAV-pack PCI / DSI
  packet layouts, DVD substream allocations, VOBU / cell / VOB
  semantics, and the Program Stream System Header. `mpeghdrs` +
  `dvdmpeg` further feed the `mpeg` module's MPEG-2 video
  elementary-stream header decoders (Sequence Header / Sequence
  Extension / Sequence Display Extension / GOP header / Picture
  Header / Picture Coding Extension) and the
  `scan_video_sequence` walker; `sys_hdr` feeds the typed
  `vob::SystemHeader` (`rate_bound` / `audio_bound` / `video_bound`
  / the lock + restriction flags + the four DVD `StreamBound`
  P-STD buffer entries).
- `docs/container/dvd/application/stnsoft-ass-hdr.html` — the generic
  DVD audio-substream header (`FrmCnt` + `FirstAccUnit`) that prefixes
  every private_stream_1 AC-3 / DTS / SDDS / LPCM payload after the
  substream number, including the worked AC-3 / DTS / LPCM offset
  examples that pin the `access_unit_offset()` = `3 + FirstAccUnit`
  arithmetic in the `vob` module's `AudioSubstreamHeader` decoder.
- `docs/container/dvd/application/dvd-substream-ids-and-copy-protection.md`
  — the full private_stream_1 substream-ID map (the four 8-entry audio
  bands including the reserved SDDS `0x90..=0x97` band, refining the
  coarser `dvdmpeg` table) feeding `DvdSubstream` / `DvdSubstreamKind`,
  plus the CGMS / APS copy-control value tables, the analog-output CCI
  field packing, and the sector `CPR_MAI` byte-0 community
  reconstruction feeding the `copyctl` module (§3a flags that byte-0
  layout as a reconstruction, not an ECMA definition; the `vobu_cat`
  APS bit offset is noted as member-gated and is deliberately left
  undecoded; the §5 second search pass, 2026-07-31, records the
  negative result that ratifies both behaviours as settled).
- `docs/container/dvd/application/mpucoder-lpcm.html` — the 7-byte
  LPCM audio-pack header layout (quantisation / sample-rate /
  channel-count fields, first-access-unit pointer, the X/Y
  dynamic-range coefficients) feeding the `lpcm` module's
  `LpcmHeader` decoder.
- `docs/container/dvd/application/dvd-lpcm-sample-packing.md` — the
  intra-frame 16/20/24-bit sample bit-packing trace (the
  two-sample-frame group, all-highs-then-all-lows, the 20-bit `L01`
  nibble rule and the 24-bit trailing `B` bytes, plus the 400 B/frame
  arithmetic cross-check) feeding `unpack_samples_20bit` /
  `unpack_samples_24bit`; its odd-channel-20-bit uncertainty note is
  honoured as a refusal.
- `docs/container/dvd/application/stnsoft-LimPcmAud.html` — the
  per-`(sample_rate × quantisation × channels)` bitrate table and
  the 6144 kbps DVD-Video ceiling used by
  `LpcmHeader::is_within_dvd_video_limit`.
- `docs/container/dvd/application/stnsoft-ac3hdr.html` — the AC-3
  (Dolby Digital) `syncinfo()` field layout, the `fscod`
  sampling-rate table, the 38-entry `frmsizecod` frame-size /
  nominal-bit-rate table (with separate 32 / 44.1 / 48 kHz word-count
  columns), and the `bsi()` field order (`bsid` / `bsmod` / `acmod`
  with the conditional `cmixlev` / `surmixlev` / `dsurmod` presence
  rules + `lfeon`) feeding the `ac3` module's `Ac3Header` decoder.
- `docs/container/dvd/application/stnsoft-dtshdr.html` — the 10-byte
  DTS Coherent Acoustics core frame-header layout: the `0x7FFE8001`
  sync word, the bit allocation of the nine header fields plus the
  five trailing flags (`mix` / `dynf` / `timef` / `auxf` / `hdcd`),
  the `amode` audio-channel-arrangement table, the `sfreq`
  sampling-rate table, and the two DVD-Video `rate` codes (768 /
  1536 kbps) feeding the `dts` module's `DtsHeader` decoder.
- `docs/container/dvd/application/mpucoder-uops.html` — the 25-row
  User Operation flag table (bit numbers + per-level applicability
  matrix + three-level OR-merge rule) feeding the `uops` module's
  `UserOp` / `UopMask` / `UopLevel` decoder and the typed
  `uop_mask()` / `is_user_op_allowed()` accessors exposed on
  `Pgc`, `PciPacket`, and `DvdTitleEntry`.

The crate is built clean-room from the spec PDFs and the
behavioural-trace HTML pages listed above; no external player or
library source was consulted. The `*-COPYING` / `*-README.md`
files in `docs/container/dvd/` are licence-trail transparency
markers carried by the docs collaborator, not implementation
references.

## License

MIT — see [LICENSE](LICENSE).
