---
name: umg-widgets/hf-ui-material-library
description: How to use the HF_Common UI-material library (WI-1641, DEC-5685) in any HF project — the MF_HF_Ui* material functions and M_HF_UiSurface / M_HF_UiMeter / M_HF_UiTile masters (tile = rarity ramp, corner arc, bottom strip) with every parameter, the 7-MIC rest set and the python table that generates a style set, the three one-owner-per-brush modes and which HF_Common base uses which (UHF_StateSlotButtonBase + UHF_UiMaterialStateDriver, UHF_MaterialFillBase, anim-owned UHF_SlotButtonBase), driver lifecycle (OnInitialized, Snap on bind, Release on entry release, reduced motion), the list-entry recipe when a slot cannot inherit the base, when to use a plain brush instead, cost rules, a step-by-step decorate-a-slot recipe pointing at WBP_HFUIMaterialExample, and the PrjEfz UIMaterialLab as the worked inventory example.
---

# HF_Common UI-material library: how to use it

Library = `HF_Common` (engine fork `Engine/Plugins/HF_Plugins/HF_Common`, no project types, no `/Game` refs). Patterns and the
measured drive rule: `ui-materials.md` §3-4; engine facts (alpha, aspect, Time, batching): `ui-material-engine-facts.md`.
Every fact below is tagged **[WI-1641 measured]** (ran on the UE 5.8.3 fork: compile, editor Python readback or
`capture_preview_state` pixels) or **[pending p4-pie]** (needs a real PIE run, not yet measured). Nothing here was
measured in a shipped PIE build.

## 1. Material functions `/HF_Common/Materials/Functions/UI` (category "HF UI")

Contract as built (read from the assets and the builder scripts; matches DEC-5685 except where "drift" is noted).

| Function | Inputs | Outputs | Notes |
|---|---|---|---|
| `MF_HF_UiPixelSpace` | none | `PixelPos` (v2), `HalfSizePx` (v2) | reads `GetUserInterfaceUV` PixelSize (TexCoord 3): aspect-correct at any widget size, device pixels (DPI scaled). Never use TextureCoordinate/ViewSize for this [WI-1641 measured] |
| `MF_HF_UiBoxSdf` | `PixelPos`, `HalfSizePx`, `RadiusPx` | `DistPx` | rounded-box SDF in px, negative inside; radius clamped to the smaller half-size |
| `MF_HF_UiFWidth` | RTMSDF DefaultFWidth copy | | helper of the two below |
| `MF_HF_UiEdgeMask` | `SDF`, `PixelRange`, `Offset`, `Width` | `EdgeMask` | copy of RTMSDF `EdgeMask_Absolute`; feed SDF in px, `PixelRange` 1, `Width` 1 for a 1 px antialiased edge. Drift: DEC-5685 listed no pins; these are the built ones |
| `MF_HF_UiStroke` | `SDF`, `PixelRange`, `Offset`, `Width` | `StrokeMask` | copy of RTMSDF `Stroke_Absolute`; the band is CENTRED on SDF = 0, so for an inner stroke of width w feed `SDF + w/2` (this is what M_HF_UiSurface does) |
| `MF_HF_UiGradient` | `UV`, `ColorA`, `ColorB`, `AngleRad` | `Color` | linear gradient, corners hit exactly A/B; angle 0 = left to right, pi/2 = top to bottom; linear colours |
| `MF_HF_UiSegmentMask` | `U`, `Fill`, `Segments`, `GapPx` | `Mask` | lit segments = `floor(Fill*N + 1e-4)`, identical to `HF_UiFillRules::QuantizeSegments`; `Segments` 0 = continuous; reads the widget pixel width itself; gaps centred on boundaries, none at the outer ends |
| `MF_HF_UiLinearRamp` | `UV`, `AngleRad`, `Stop0`, `Stop1` | `T` | smoothstep ramp 0..1 along the angle (pi/2 = top to bottom; T = 0 at the top edge). Returns a scalar, unlike `MF_HF_UiGradient` (colour). Tile piece [WI-1641 measured: capture] |
| `MF_HF_UiCornerArc` | `PixelPos`, `HalfSizePx`, `RadiusPx`, `ThicknessPx`, `SweepRad`, `InsetPx`, `Corner` (sign pair), `Taper` (0 = even line, 1 = true crescent) | `DistPx` | round-capped ring segment hugging one corner; `Corner` (1,-1) = top-right; `Taper` 1 makes it thickest on the corner diagonal with pointed ends. Feed into EdgeMask/Stroke like a box SDF. Tile piece |
| `MF_HF_UiEdgeBand` | `PixelPos`, `HalfSizePx`, `HeightPx`, `LinePx`, `EdgeSign` (1 = bottom, -1 = top) | `BandDistPx`, `LineDistPx` | band along the bottom (or top) edge plus a separator line above it. Tile piece |
| `MF_HF_UiStateLerp` | `From`, `To`, `Start`, `Duration` | `Value` | `lerp(From, To, saturate((Time - Start) / max(Duration, 1e-4)))`, Time = UI clock. `Start` default -1e6 so a MIC shows `To` |

RTMSDF copies are MIT (Richard Meredith AB 2022-2025): notice in each asset Description and in `Content/Materials/Functions/UI/NOTICES.md`
[WI-1641 measured: grep shows no `/RTMSDF` or `/Game` dependency].

## 2. Masters `/HF_Common/UI/Materials`

Both are MD_UI, Translucent, straight alpha: colour chain -> Final Color (`MP_EMISSIVE_COLOR`), coverage -> Opacity. Neither has a VertexColor
node: Slate multiplies `Image.ColorAndOpacity` once after the material, so a static tint works on a shared MIC (drift from DEC-5685,
which asked for a VertexColor multiply) [WI-1641 measured: tint applied once].
`M_HF_UiTile` exception, static switch `UseVertexAccent` (default off = `AccentColor`): on, the accent IS the vertex colour
(`ColorAndOpacity` x brush tint, linear), so one rest MIC per state serves every accent and those cells batch together; the master
pre-divides its RGB by the vertex colour because Slate still multiplies the output by it (`SlateElementPixelShader.usf` `GetColor`), so
a tint-as-data material without that divide draws accent x accent (darker, oversaturated) [PrjEfz WI-1645 measured: 63 -> 14 MICs,
idle inventory capture pixel-identical]. Accent channels must stay > 0; vertex alpha (widget opacity) still fades as usual.

**`M_HF_UiSurface`** (rounded box + inner stroke):
- Shape: `CornerRadiusPx` 8, `StrokePx` 2.
- State: `HoverAmount/HoverFrom/HoverStart`, `SelectedAmount/SelectedFrom/SelectedStart` (Start default -1e6), `DragSourceAmount`, `EligibleAmount`,
  `InvalidAmount`, `StateDuration` 0.12, plus `StateFillMix` 0.35 and `HoverMix` 0.3 (added in P1; not in DEC-5685).
- Colours (LINEAR; alpha = opacity of the fill/stroke): `FillColor`, `StrokeColor`, `HoverColor`, `SelectedColor`, `DragSourceColor`, `EligibleColor`, `InvalidColor`.
- Composite order: base -> Selected -> DragSource -> Eligible -> Invalid by Amount, Hover overlay on top, suppressed while a drag state is on. DragSource also dims
  opacity to 55 %. Invalid reads by SHAPE too: a diagonal hatch (8 px period) over the fill, so it is not colour only.

**`M_HF_UiTile`** (rarity-tinted inventory tile; a SEPARATE master, not options on the surface, so plain surfaces stay at 130 pixel-shader
instructions and the tile reads 201 in the editor stats [WI-1641 measured: ps_instr; GPU cost not measured]). Same state scalars, colours, composite order and
lerp contract as `M_HF_UiSurface`, so `UHF_UiMaterialStateDriver` / `UHF_StateSlotButtonBase` drive it unchanged (no AngelScript change). Tile defaults differ:
`CornerRadiusPx` 6, `StrokePx` 1, `StateFillMix` 0.2, `HoverMix` 0.15 (surface 0.35 / 0.3 washed the ramp out). Extra parameters (group "Tile"):
- Rarity: vector `AccentColor` (LINEAR; default 0.10, 0.42, 0.95). One rarity = one accent = one MIC set.
- Ramp: `GradAngle` 1.75 rad (pi/2 = straight top-down), `GradStop0` 0, `GradStop1` 0.45, `GradStrength` 0.55; accent weight = `GradStrength * (1 - smoothstep(Stop0, Stop1, t))`.
- Arc / crescent (top-right): `CrescentRadiusPx` 13, `CrescentThicknessPx` 3.5 (thickest point), `CrescentSweep` 1.9 rad, `CrescentInsetPx` 4, `CrescentTaper` 1 (0 = even line), `CrescentBright` 0.35 (mix of the accent toward white so it reads on a low-contrast rarity such as Common), `CrescentStrength` 1 (0 hides it; an empty slot's MIC set uses 0). Tuned in the 68 px Variation lab: the earlier 9 / 1.5 / 3 even line peaked only +30 luma over its background, the crescent +90 [WI-1641 measured: capture, diagonal luma profile].
- Hover cue (group "State"; applied while the Hover amount is up and no drag state is on): the stroke grows by `HoverRimGrowPx` 1, the stroke tends to a rim colour = AccentColor mixed `HoverRimWhite` 0.4 toward white by `HoverRimMix` 0.95 (not applied while Selected, so a selected tile keeps the Selected stroke), the ramp strength gains `HoverGradBoost` 0.45, and the panel lifts `HoverLift` 0.02 toward white (linear space: 0.06 washed the rarity colour to grey). The old tint-only hover (HoverColor 0.15 + a 0.6 stroke mix toward a dark token) measured +4 luma on the body and -3 on the rim [WI-1641 measured].
- Strip (bottom): `StripHeightPx` 14 (includes the 1 px stroke row), `StripLinePx` 1, `StripDarken` 0.1 (strip = AccentColor * StripDarken), `StripLineMix` 0.5 (separator); `StripHeightPx` 0 plus `StripLinePx` 0 removes the strip (empty slot).
- Size scaling (group "Tile"): `SizeRefPx` 0 (default = the strip and crescent numbers above are absolute DEVICE px, the original behaviour). With `SizeRefPx` > 0 (the widget height in px the numbers were authored for) `StripHeightPx`, `CrescentRadiusPx`, `CrescentThicknessPx` and `CrescentInsetPx` are multiplied by (real widget height / `SizeRefPx`), so the strip and arc keep their proportion at any DPI scale or widget size; stroke, separator line and the Invalid hatch stay absolute px. The MIC authoring rule: set the numbers for the 1x size and `SizeRefPx` to that size [WI-1641 measured: strip 26 / 17 / 19 px at 112 / 75 / 85 px tiles, DPI 1.0 / 0.666 / 0.7606].
State tints are applied to the panel UNDER the rarity art, so rarity stays readable while Selected/Eligible; the Invalid hatch, hover overlay and stroke stay on top.
Measured on the fork (capture + pixel probe, Rare 80x80): 7 panel rows, a 1 px separator, 13 strip rows, stroke row. Px numbers are design px times the master's `UiDpiScale` scalar (section 11); at its default 1.0, which every shared MIC keeps, they are device px, so the arc and rim do not follow the UI scale and a
smaller UI scale makes them proportionally larger; raise `CrescentRadiusPx` / `CrescentThicknessPx` for a larger tile. Without `SizeRefPx` the arc and strip are device px at `UiDpiScale` 1.0: at a smaller UI scale they grow in proportion to the tile and at DPI 1.5 a strip authored for 1x ends up short of its text; set `SizeRefPx` to fix that (with `SizeRefPx` > 0, `UiDpiScale` is not applied to the strip and arc). The category icon is NOT drawn by the material: see the rest-MIC rule in section 3.

**`M_HF_UiMeter`** (track + fill along width): `FillAmount` 1, `SegmentCount` 0 (0 = continuous), `SegmentGapPx` 2, `CornerRadiusPx` 4, `TrackColor`, `FillColor`.

Regenerate both: `Content/Python/hf_ui_masters.py` via `ue_driver.py py` (idempotent, deletes and recreates; `hf_ui_matlib.py` is the shared graph builder; route every reused or long-wired value through its `G.named` named reroutes, per the `materials` skill rule "Named Reroutes Are Graph Variables").
Authoring traps [WI-1641 measured]: `set_*_static_switch` always returns False (read pixels, not getters); never pass LAYER_PARAMETER for a non-layered
material (crashes the editor); verify a parameter by capture + `img_check`.

## 3. The 7-MIC rest set and generating a style

Seven rest MICs per style: `<Style>_{Idle,IdleHover,Selected,SelectedHover,DragSource,Eligible,Invalid}`. These names are the `StateMics` map keys
(`HF_UiStateRules::Key*`). Base axis precedence Invalid > Eligible > DragSource > Selected > Idle; Hover is an overlay suppressed in drag states. Only
Hover and Selected animate; drag states snap.

Generate (editor Python, `ue_driver.py py`), one table to seven instances:

```python
import hf_ui_styles   # HF_Common/Content/Python
paths = hf_ui_styles.make_surface_mics("/Game/UI/Materials/MyStyle", "MI_My",
        vectors={"FillColor": (r, g, b, a), "StrokeColor": (...), "SelectedColor": (...)})   # LINEAR values
meters = hf_ui_styles.make_meter_mics("/Game/UI/Materials/MyStyle", "MI_MyMeter", vectors={"FillColor": (...)})
```

- Rarity tiles: `hf_ui_tile.make_tile_mics(dest, prefix, accent=<linear>, vectors={...})` (HF_Common `Content/Python/hf_ui_tile.py`) wraps `make_surface_mics`
  with `M_HF_UiTile` as parent and sets `AccentColor`; call it once per rarity (7 MICs each; neutral set `MI_HF_UiTile_*`). The PrjEfz worked script is
  `Content/Python/efz_ui_variation_mics.py` (42 MICs `MI_EfzUI_VarTile_<Rarity|Empty>_<State>`: 112 px cell, StripHeightPx 26, CrescentRadiusPx 21.5 / 5.75 thick / inset 6.5, `SizeRefPx` 112; the in-place upsert never deletes a referenced MIC).
- Rest-MIC rule for per-item data: a rest MIC carries only rarity and state. The category icon, the item art and the count are SEPARATE Images/Text over the
  tile (icon over the strip, art in `ItemIcon`); never push per-slot data into a shared MIC or give the slot its own MID (a driver brush gets no per-instance data).
  An empty cell uses its OWN rest set (`..._Empty_<State>`: `CrescentStrength` 0, `StripHeightPx` 0, `StripLinePx` 0, `GradStrength` 0, `HoverGradBoost` 0, accent = the style's accent for the hover rim): a plain neutral tile (flat fill + border) that keeps hover, selected, drag and invalid cues, with no tint, glyph or count. Filled-to-empty on a recycled entry is a rest-MIC set swap (`StyleTile`), still no per-widget MID.
- Colours are LINEAR: convert sRGB tokens first (PrjEfz: `EfzInventoryStyle::FromSRGB`; the PrjEfz worked script is `Content/Python/efz_ui_style_mics.py`).
  Hex written as linear renders wrong [WI-1641 measured: PrjEfz idle fill matched its token within 0 levels after conversion].
- `make_neutral()` makes the HF grey/blue set `MI_HF_UiSurface_*`, `MI_HF_UiMeter_Linear`, `MI_HF_UiMeter_Segmented`.
- Regenerating deletes and recreates the instances (same paths); keep paths stable. Create the MICs in your project, not in HF_Common.
- Editor asset creation lands in the Perforce DEFAULT changelist: reopen the new files into your item CL.

## 4. Three ownership modes (one owner per brush)

| Mode | Owner of the brush | HF_Common base | Use when |
|---|---|---|---|
| anim-owned | a WBP animation track (the only writer of the state scalar; script only plays it) | `UHF_SlotButtonBase` / `UHF_MaterialButtonBase` (`Anim_Hover`, `Anim_Equip`) | few instances (a button, a panel) |
| script value re-fetched | script writes one value through an uncached `Image.GetDynamicMaterial()` each time | `UHF_MaterialFillBase` (`FillParamName`, `SetFill`), `HF_UiMaterial::Set*` | per-instance data (fill amount, item texture) on few instances |
| driver-owned | `UHF_UiMaterialStateDriver`: rest = shared MIC, a transient MID only while tweening | `UHF_StateSlotButtonBase` (derives `UHF_SlotButtonBase`) | many instances (grids, tile views) |

Rules: a driver brush never gets per-instance data (put the item texture on a SEPARATE image, `ItemIcon`; static tint via `Image.ColorAndOpacity`);
never call `HF_UiMaterial::Set*` on a driver brush (on a MIC brush it silently creates a MID); `UHF_StateSlotButtonBase` logs a warning if any `Anim_*` is
bound (a second writer) [WI-1641 measured: no warning on the example slots].

## 5. The driver API and lifecycle

`UHF_UiMaterialStateDriver : UObject`, in `Script/UI/Material/HF_UiMaterialStateDriver.as`; pure rules in `HF_UiStateRules.as` (unit-tested).

```angelscript
// FHF_UiStateFlags { bHovered, bSelected, bDragSource, bDragEligible, bDragInvalid }  -- callers pass flags, never channel names
Driver = Cast<UHF_UiMaterialStateDriver>(NewObject(this, UHF_UiMaterialStateDriver));   // OnInitialized, Outer = the widget
Driver.Setup(StateImage, StateMics, 0.12f);          // TMap<FName, UMaterialInterface>; missing Idle key logs a warning
Driver.Snap(Flags);                                  // show now: MIC only, no MID (Construct / list-entry bind)
Driver.SetFlags(Flags, true);                        // hover / select tween; drag-state changes always snap
Driver.SetReducedMotion(true);                       // animation off = always snap
Driver.Release();                                    // clear timer, drop MID, show Idle (list-entry release)
```

- First `SetFlags` after `Setup`/`Release` snaps. An unknown `FromPreviewName` name -> idle flags.
- Tween = a transient MID (parent = target-state MIC) gets `<X>From/Amount/Start`; Start = `Gameplay::GetAccurateRealTime` (the UI Time clock); the
  master lerps; a one-shot `System::SetTimer` (duration + 0.02 s) swaps back to the MIC. No Tick, no looping timer, no world-timer tween.
- Retarget mid-tween starts from the in-flight value (`HF_UiStateRules::LerpAt`), so nothing jumps.
- Measured [WI-1641 measured, editor preview world, not PIE]: with `Log HF_Ui Verbose`, a forced tween logs `tween start IdleHover hover 0.0->1.0 ...` and
  `tween finish IdleHover` 72 ms later (editor preview; the real length is `TransitionDuration + 0.02` = 140 ms for 0.12, see the PIE numbers in s8); idle 4 s after: 0 `HF_Ui` lines. A resting slot's `Background.Brush.ResourceObject` class is `MaterialInstanceConstant`
  (31 of 31 readbacks), never `MaterialInstanceDynamic`. Pool of 64 cells after `Release()+Snap()`: "MID brushes 0".
- **Pending p4-pie**: the real hover tween with a real pointer, the swap-back timer in a PIE world (world resolves through the widget Outer: source-read only),
  pause behaviour, drag states via `SetDragState`, the hybrid as one measured unit, GPU cost, real DPI.

`UHF_StateSlotButtonBase` surface (callers pass state): `StateMics`, `TransitionDuration`, optional `ItemIcon`, `SetDragState(bSource, bEligible, bInvalid)`,
`SetReducedMotion`, `ForceState(FName)` (a forced slot ignores pointer events until `ReleaseEntry`), `ApplyStyle(Mics, Duration)` (palette swap; pass the same
map contents to every slot so brushes still batch), `Snap(Flags)`, `ReleaseEntry()`, `IsBackgroundBrushDynamic()` (diagnostic). `PreConstruct` does not write
`SlotMaterial` (it would fight the Idle MIC).

HF_Log: one category `n"HF_Ui"`. A category registers lazily on first use, so a console `Log HF_Ui Verbose` typed before any HF_Log call is lost:
set `[Core.Log] HF_Ui=Verbose` or `-LogCmds="HF_Ui Verbose"`, or register the category at module load with a global initializer (PrjEfz does:
`GEfzUiMatLabLogCategoryRegistered` in `EfzUiMatLabTypes.as`) [WI-1641 measured].

## 6. List entries: recycle correctly

- `Snap` on bind (`OnListItemObjectSet` / `SetItemStack`), `Release` on `OnEntryReleased` / `ClearSlot`. Skipping the reset leaks hover/selected state onto
  reused entries for the anim, cached-MID and Time-lerp drives (measured in the P0 spike; the state-MIC drive did not reproduce it, cause not investigated).
- AngelScript cannot implement `UserObjectListEntry`: the tile-view entry WBP stays a Blueprint that forwards the two events to AS. Entry slot that CAN
  inherit `UHF_StateSlotButtonBase`: call `Snap(flags)` from the forwarded bind and `ReleaseEntry()` from the release.
- Slot that CANNOT inherit the HF base (existing project class): COMPOSE the driver. Keep `UPROPERTY(Transient) UHF_UiMaterialStateDriver Driver` on your class,
  `NewObject(this, ...)` + `Setup(Background, StateMics, duration)` in `OnInitialized`; call `Driver.Snap(...)` at the end of your bind function and
  `Driver.Release()` in your clear function. PrjEfz wired recipe (WI-1643, `Script/UI/EfzInventoryWidgets.as` `UEfzInventorySlotWidgetBase`): the frame is the existing `SelectedOutlineImage`; `bUseMaterialStateFrame` (AS default false, slot WBP CDO true) plus a CDO `TMap<FName, UMaterialInterface> FrameMics` (7 hard refs so the MICs cook) and `FrameTransitionDuration`; `FrameDriver` is `UPROPERTY(Transient)`. `SyncFrame(bAnimate)` is the ONLY writer of that image's brush and visibility while the flag is on: flags = hover (`bHoverFillActive`), selected (`bSelectedVisual || bNavFocused`); neither set = Snap and Collapse (snap out, no cost at rest), else HitTestInvisible first, then `SetFlags(flags, true)`; `bAnimate = false` calls `Snap`. Feeds: end of `ApplyCellFill` (hover) and `ApplySelectedOutline` (selected). `SetItemStack` ends with `SyncFrame(false)` (current flags, never Idle: it runs on every refresh); `ClearSlot` and `Destruct` call `Release()` LAST, then Collapse. Traps [WI-1643 measured]: (1) set `Brush.DrawAs = Image` (the WBP brush is a RoundedBox outline); (2) the WBP brush `TintColor` had alpha 0 and Slate multiplies the material by it: set it and `ColorAndOpacity` to white, else the frame is invisible; (3) the BP Event OnInitialized did not reach the AS `OnInitialized` for `capture_preview_state` instances, so build the driver lazily on first use (`InitFrame`) as well; (4) a capture renders on a frozen material clock, so a tween shows its first frame: the capture hook calls `SyncFrame(false)` (Snap); (5) Python `set_selected_visual` was a silent no-op on a live instance: use `call_method("SetSelectedVisual", (True,))`.

## 7. When to use a plain brush instead

- A single static panel or border with no state (one `Border`/RoundedBox brush is cheaper and designer-editable).
- Anything that needs a texture-backed look the SDF cannot give (artwork, 9-slice textures), or a retained/blurred effect (use RetainerBox, `ui-material-engine-facts.md` §6).
- Gradients and rounded rectangles that never change at runtime and appear once or twice.
- Rule of thumb (WI-1641): use the material when it earns its cost by (a) crisp aspect-correct rounded corners/strokes at any size and DPI, (b) a state tween
  across many instances on shared MICs, or (c) a meter with exact segment quantization. Otherwise brush. The material-vs-brush GPU cost is **pending p4-pie** (CPU Slate cost of the frame measured in s8).

## 8. Cost rules

- Distinct MIDs never batch in Slate; a shared MIC can [WI-1641 measured, P0 spike: 64 slots, baseline 12 batches; state MICs +4 for 4 MICs, per-slot MIDs +64].
- Rest every instance on a shared MIC; own a MID only while tweening. Do not set per-slot scalars; use the 7 MICs plus `Image.ColorAndOpacity` for static tints.
- A style tweak (stroke, radius, intensity) for a whole list: hand EVERY cell the SAME shared set of MIDs (the PrjEfz lab does this), never one per slot.
- Idle cost is 0 per frame (no Tick, no timer at rest) [WI-1641 measured]. CPU Slate numbers in the editor were noise; GPU not measured.
- PrjEfz inventory pilot, PIE, 8x9 player grid, frame ON vs OFF [WI-1643 measured: p2-pie, PIE window, Insights `stat slate`]: 0 slot MIDs at rest (132 entries, frame_shown 0, frame_mids 0); process MIDs after GC 327 ON vs 328 OFF (transient-outer 74 both); Slate batches idle 75 / 1176 vertices ON and OFF, steady hover (with tooltip) ON 86 / 1752 vs OFF 85 / 1748 = +1 batch, +4 vertices while a cell is hovered.
- Tween timing in PIE [WI-1643 measured]: by design `FrameTransitionDuration + 0.02` = 140 ms (0.12 s tween); measured finish 127 / 144 ms on real hover and 85 ms on a programmatic select, so the swap-back can fire up to about one frame early (cause unresolved, finding filed); the earlier "72 ms" was an editor-preview figure, not the real length. The game is not paused with the inventory open, so the swap-back timer runs.

## 9. Decorate a slot in a new project (step by step)

Open the worked example first: `/HF_Common/UI/MaterialExamples/WBP_HFUIMaterialExample` (base `UHF_UIMaterialExampleWidget`), with `WBP_HFUIStateSlot`
(base `UHF_StateSlotButtonBase`) and `WBP_HFUIMeter` (base `UHF_MaterialFillBase`, `FillParamName = FillAmount`).

1. Enable HF_Common. Generate your MIC set into your project (§3) from your style tokens (linear).
2. Make a slot WBP parented to `UHF_StateSlotButtonBase` (no Blueprint variables; the AS base owns every variable). Tree: Overlay root (not a CanvasPanel), an `Image` named
   `Background` (Slot alignment Fill/Fill, so a larger size scales the material), an optional `Image` named `ItemIcon`, optional `Label`.
3. On the CDO set `StateMics` (the 7 keys) and `TransitionDuration`. Set a `CommonButtonStyle` with NoDrawType on the CDO AND on every instance (CDO Style does not
   reach instances). Bind no `Anim_*`.
   Text and borders: use `CommonTextBlock` / `CommonBorder` (CommonUI), not plain `TextBlock` / `Border` (standing rule, Scott 2026-10-29), so CommonUI text/border styles and theme assets can apply. The AS base keeps declaring `UTextBlock` (a `UCommonTextBlock` is a `UTextBlock`, `BindWidget` still binds): no AS type change and no BindWidget-type WBP rebuild. To convert an existing widget in place call `WidgetService.replace_widget_class(wbp, name, "/Script/CommonUI.CommonTextBlock")` then compile and save: measured on 81 widgets, name, slot, text, font (family, typeface, size), colour, shadow, justification, visibility and `bIsVariable` all survive (only `bOverride_Cursor` flips to True) and the lab tabs render pixel-identically (img_diff of State/Meter/Inspector before vs after, only the later-added Variation tab button differs) [WI-1641 measured]. Leave `Style` empty when a look is measured per widget (a style overwrites font, colour, shadow and margin in `UpdateFromStyle`); the editor-only `PostLoad` conversion to the CommonUI template text style does nothing unless the project sets a template style in `CommonUIEditorSettings` [source read]. A `CommonBorder` can carry a UI-material brush (`set_brush(wbp, name, "Background", brush)` read back the MIC and drew it; a `Border` or `CommonBorder` has NO intrinsic size from its brush the way an `Image` does, so size it with a Fill slot or a `SizeBox`, otherwise it collapses to its padding) [WI-1641 measured, capture on a scratch WBP; no PrjEfz lab or example widget contains a `Border`: the brush owners are `Image`s, so nothing was converted]. One owner per brush still applies to a `CommonBorder` brush.
4. Decorative images `HitTestInvisible`; the slot itself is the clickable (a `UCommonButtonBase`).
5. List entry: bind -> `Snap`, release -> `ReleaseEntry` (§6). Drag verdict: `SetDragState(source, eligible, invalid)`.
6. Verify with `capture_preview_state` + `img_check` (no PIE): the slot WBP accepts normal/hovered/pressed/focused/disabled/selected only, so drag/eligible/invalid
   are checked as forced slots on a panel (as the example does with `ForceState`). First capture after an editor start can be blank (shader warm-up): repeat once.
7. Reduced-motion/animation-off: `SetReducedMotion(true)`.

Meter: WBP parented to `UHF_MaterialFillBase`, `FillImage` bound to an Image with a Fill/Fill slot alignment (a Left/Top image ignores a SizeBox width), a
`MI_*Meter_*` MIC as `FillMaterial`, `FillParamName = FillAmount`; call `SetFill(0..1)`. A meter owns a MID by design (script value re-fetched mode).
Note the base's default `FillParamName` is `Fill amount` (the Epic-pack name): set it to `FillAmount` for `M_HF_UiMeter`.

## 10. Worked inventory example: the PrjEfz UIMaterialLab

PrjEfz keeps an isolated lab (never cooked: `/Game/Editor/UIMaterialLab`, `Config/DefaultGame.ini`; no shipping referencer [WI-1641 measured]): map `L_EfzUiMatLab`,
root `WBP_EfzUiMatLab` (`UEfzUiMatLabWidget`, `Script/UI/Editor/UIMaterialLab/`), stations State (candidate material slot vs plain-brush baseline, 6 states, 8x8 grid,
recycle), Card/Socket (loadout card, socket row), Meter (linear and 8-/5-segment bars at 120 and 320 px) and Inspector (gradient backdrop, header accent tween,
item well). Efz style MICs (31) in `/Game/UI/Materials/EfzUI` from `efz_ui_style_mics.py`. Measured there [WI-1641 measured, capture/editor only]: Efz idle fill
within 0 levels of the token; inner stroke 1.00 px at all measured sizes; `0.6 * 8 = 4` lit segments, `0.6 * 5 = 3`; recycle readback "MID brushes 0".
Lab traps worth copying: changing a BindWidget UPROPERTY type then recompiling the WBP with the editor open crashed the editor (restart first); `set_font` resets the
colour to transparent (always pass a colour); Overlay children default to Left/Top (set Fill/Fill). The lab is the worked inventory example; production adoption
is a one-slot pilot owned by a separate item.

Variation tab (p5): `UEfzUiMatLabVariationStation` (`EfzUiMatLabVariation.as`, `WBP_EfzUiMatLab_VariationStation`) with slot `UEfzUiMatLabVariationSlot`
(`UHF_StateSlotButtonBase`, `WBP_EfzUiMatLab_VariationSlot`) shows 5 rarities x 5 categories, the six forced states per tier, a 4-column x 6-row mixed grid, a text-heavy vs tile
comparison row and a hover line (name | rarity | category | count; the tile itself carries only the count). Palette/geometry as built (DEC-5695, rescaled in p5b after Scott's second review): tile 112x112 (was 68; all
groups at one size: 15 tile columns + labels is what fits 1920 px wide), item art 72 px (was 36), corner radius 4, stroke 1 (unchanged), strip 26 px (was 16) with a 20 px glyph + 16 pt count (was 12 px + 10 pt), crescent R 21.5 / 5.75 thick / inset 6.5 (was 13 / 3.5 / 4), `SizeRefPx` 112, empty slots = plain neutral tile (own `Empty` MIC set), one rest-MIC set per rarity, category glyph
bottom-left and count bottom-right of the strip as separate widgets, lab-local rarity hues (Common 7D8B97, Uncommon C2A878, Rare 2FB5A8, Epic 8E7CE8, Legendary E9A23A;
PrjEfz has no rarity UI colour source: `UArcItemRarity` has none and `EfzInventoryStyle` has no rarity tokens). Measured [WI-1641 measured, capture only]: at 68 px strip 15 rows + 1 stroke row and a 1 px stroke at DPI 1.0 / 0.666 / 0.7606 (device px: `UiDpiScale` 1.0, measured before the runtime writer existed, section 11); at the 112 px cell (p5b) strip 26 / 17 / 19 px at tile heights 112 / 75 / 85 (DPI 1.0 / 0.666 / 0.7606, following the widget through SizeRefPx), stroke exactly 1 px at all three, an empty tile one flat colour with no crescent or strip; Invalid is separable in greyscale (hatch stddev 20.8 vs 0.0 for
every other state, min mean gap 17.5). Visual check of `lab_var_1920x1080`: count-only slots, rarity ramp, strip and Invalid hatch clear; after the tuning pass the crescent reads at 68 px at 1920x1080 and at the 1280x720 capture (DPI 0.666) on every rarity including Common (diagonal luma 189 against a ~100 ramp, vs 130 before)
and Hover is a clear step from Idle (rim luma 62 -> 191-207 and body 33 -> 56 on the Efz tokens, vs -3 / +4 before); Hover stays separable from Selected (88), Eligible (66) and Drag source (45) by body luma and by its bright rim, and Invalid keeps its hatch (stddev 20.8 vs 0.0). Not measured: tile tween in PIE, real hover/click, DPI 1.5/4K, GPU cost of 124 tiles.

Third review (p5c, Scott: icon too high, counts without "x"; all PIE-free captures on the fork) [WI-1641 measured]:
- Item icon centring. Centre = the tile BODY (the area above the 26 px strip), not the whole cell: the strip is a footer, so a whole-cell centre pushes a 72 px icon down to y 56 +/- 27 and leaves 3 px to the strip against 29 px at the top. Method: the 5 category tiles of one tier row share rarity and state, so the per-pixel median of those 5 is the art-free background and the bbox of pixels that differ from it is the visible art (`meas_art2.py` in the item scratch). Visible art bbox centre vs body centre (device px, 25 tiles): 1920x1080 -10.6 before, -0.6 after; 1280x720 (DPI 0.666) -6.3 before, -1.4 after; 1920x822 (DPI 0.7606) -7.4 before, -0.7 after; horizontal -8.2 before, -0.2 after at 1080. Cause: the icon sat in an Overlay slot with `VAlign_Center` plus Padding (Top 3, Right 8, Bottom 26), and Slate moved the art by about the FULL padding (bottom 26 moved it 24.7 px, bottom 14 moved it 12.7 px, top 3 moved it +3 px, right 8 moved it -8 px; measured with the same method), not half of it. Do not centre inside an Overlay slot with an asymmetric Padding: use `VAlign_Top` / `HAlign_Center` with Padding Top = (body height - icon) / 2 = (86 - 72) / 2 = 7 and no other padding, then read the art bbox back (the formula is then exact, offset -0.6 px). Cause: Slate's centre rule, next bullet.
- Slot padding under `Center` alignment shifts the child by the FULL difference `Pre - Post`, not half (FND-02067, WI-2081) [source read, 5.8.3 fork]. `SOverlay::OnArrangeChildren` calls `ArrangeUtils::AlignChild<Orient_Horizontal/Vertical>` (`SlateCore/Public/Layout/LayoutUtils.h`), whose `HAlign_Center` / `VAlign_Center` case returns offset `(AllottedSize - ChildSize) / 2 + MarginPre - MarginPost` with `ChildSize = min(Desired, AllottedSize - (Pre + Post))`. So the child is centred in the WHOLE slot and then moved by `Pre - Post`; it is NOT centred in the padded box (that CSS-like expectation gives `(Pre - Post) / 2`). Prediction for the 72 px icon in the 112 px Overlay: Bottom 26 -> -26, Bottom 14 -> -14, Top 3 -> +3, Right 8 -> -8 (Left/Right swap under right-to-left flow via `LayoutPaddingWithFlow`); measured -24.7 / -12.7 / +3 / -8, so the rule holds and the 1.3 px residual on the bottom cases (art bbox / pixel snap) is not isolated. Every slot that arranges through `AlignChild` shares the rule (Overlay, Border, Box/SizeBox, the cross axis of Horizontal/Vertical Box, grid panels). To centre a child in the area above a footer of height F, use `Center` with Padding Top 0 and Bottom F/2, or `Top` with Padding Top = (body - child) / 2 as above.
- Count format lives in one place, `EfzUiMatLabVariation::CountLabel(Count)` -> `x<N>` (x1, x4, x12, x57); the tile strip and the hover line both call it (the text-heavy comparison slot keeps its own "xN"). Fit at 16 pt (widest label x57): text 33 / 22 / 25 px wide, 15 / 11 / 12 px high, right gap to the tile edge 10 / 7 / 7 px, 3 / 1 / 2 px under the strip separator at 1920x1080 / 1280x720 / 1920x822; the count starts at x >= 68 / 44 / 51 px while the 20 px glyph ends near x 28, so a 3-digit count still fits.
- Text widgets are `CommonTextBlock` now (81 across the lab and the HF_Common example widgets): see section 9 for the conversion recipe and the measured result.
- After a cold editor start the first captures render the tile and meter masters blank until their shaders are compiled (the tile backgrounds and meter bars were missing in the first two captures, present after ~60 s): wait and recapture before judging.

## Pending p4-pie (not measured)

GPU cost (material vs brush), real DPI (1.5x; `capture_preview_state dpi_scale` works, WI-2081; capture at a fixed `desired_size`, FND-02055), the runtime `UiDpiScale` writer in a game viewport (unit-tested only, section 11) and whether a UI material reads an MPC in a game viewport (section 11), the hybrid driver as one unit in a pooled tile view (PrjEfz slot measured: recycle leaves no frame, 0 MIDs at rest),
real click (hover, drag and recycle measured in WI-1643; nav focus frame not observed in live PIE, FND-02010; socket/tray selection, `DragVerdictOutlineImage` and a real item move not exercised), the tile master (`M_HF_UiTile`) tween on a driven slot and its GPU cost vs the surface, 124-tile Variation grid cost,  float32 Time coarseness after long uptime (reasoned only).

## 11. DPI parameter and the regeneration rule (WI-2081)

- **The parameter.** Every HF UI master (`M_HF_UiSurface`, `M_HF_UiMeter`, `M_HF_UiTile`, `M_HF_UiPlate`, `M_HF_UiBandMeter`) has a scalar `UiDpiScale` (group `Dpi`, default 1.0) behind one named reroute `DpiScale`. The master multiplies every `*Px` parameter by it, including the 8 px hatch period. The exception is the Tile strip and arc while `SizeRefPx` > 0, which already follow the widget height. At 1.0 nothing changes: captures before and after the rebuild are pixel-identical at widget DPI 1.0 and 1.5 [WI-2081 measured, img_diff 0.000]. A MIC with `UiDpiScale` 1.5 draws the Surface stroke 3 px instead of 2 [WI-2081 measured]. The runtime writer is `UHF_UiMaterialStateDriver` (next bullet); a brush outside a driver (`UHF_MaterialFillBase` meters, a hand-set MIC) still draws at 1.0.
- **Why a scalar and not an MPC.** An `MPC_HF_Ui.UiDpiScale` CollectionParameter was built first. A value of 1.5, set as the collection default (in memory, then saved and recompiled) or on the editor-world instance, left the `capture_preview_state` render unchanged (2 px). The same graph fed by a plain scalar at 1.5 drew 3 px. So an MPC-driven scale cannot be proven PIE-free. Whether a game viewport would read the MPC is unmeasured; it is a final-validation PIE check.
- **The writer (WI-2081 t220, `HF_Common/Script/UI/Material/HF_UiDpi.as`).** `UHF_UiDpiSubsystem` (one per world) owns a `UHF_UiDpiScale` and sets it from `WidgetLayout::GetViewportScale()` on world BeginPlay and on a 0.25 s poll, because no viewport-resized or DPI-changed delegate is script-callable. `SetScale` does nothing when the value is unchanged, so nothing is written per frame. Every `UHF_UiMaterialStateDriver` binds to it in `Setup` (`BindDpi`) and re-shows its rest material on a change. At scale 1.0 the rest material is the shared MIC itself, so the at-rest cost does not change. At any other scale it is ONE shared MID per state MIC (`UHF_UiDpiScale.RestFor`), handed to every driver, so all idle brushes of one look still share one material (DOC-0133: shared MIDs batch like MICs). A brush with `SetScalarScales`, and a transition tween, already own a MID and get `UiDpiScale` written on it. Never give each brush its own MID only for DPI: that costs one batch per brush. Unit tests `HF_UiDpi_Test.as` bind a fake scale; build MIDs with `HF_UiDpi::NewMid`, not `Material::CreateDynamicMaterialInstance`, which fails without a world (unit tests, Designer).
- **Regeneration rule (FND-02062).** A `MaterialFunctionCall` matches its inputs by the FunctionInput Id GUID only (`UpdateFromFunctionResource`, `FindInputById`). Regenerating an MF therefore rotates those Ids and disconnects every caller that was not rebuilt and committed with it. The break only shows on a fresh load, as `Missing function input`.
  1. Rebuild masters and MFs in place (`hf_ui_matlib.begin_master` / `new_function`), never `delete_asset`: deleting a master nulls the parent of every child MIC.
  2. Run `hf_ui_matlib.verify_master_inputs()`. It prints `verify: N disconnected inputs` and a `COMMIT-ALL:` list, and raises on any problem.
  3. Commit EVERY path on the `COMMIT-ALL:` list.
  4. Prove the fix with an editor restart: grep the log for `Failed to compile Material` and `Missing function input` (both 0), then rerun `verify_master_inputs()`.
