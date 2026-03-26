# Configurable Dark Mode Tones (Black Theme Architecture)

## Problem

The `custom.theme.black` overlay only overrides a subset of `system_*` color resources. Many surfaces remain non-black because the Material You dynamic color pipeline generates surface colors from the wallpaper palette, and any surface color not explicitly overridden uses the generated non-black values.

Other ROMs work around this with hacky `if (blackMode) Color.BLACK` checks scattered throughout SystemUI (e.g., [DerpFest](https://github.com/DerpFest-AOSP/android_frameworks_base/commit/45f7ce5a63282c18e9ab84d77c99494c4b464f8f), [LineageOS](https://github.com/LineageOS/android_frameworks_base/commit/002a97c99265177c706c5a8c7c7ccc2dcbf52e60)). These don't scale and require per-location patches.

## Solution

Make the tone values configurable via framework resources that themes can overlay. The defaults match current AOSP behavior exactly. A theme like `custom.theme.black` overrides them to produce proper black.

## Architecture

### Layer 1: Framework Resources (the primitives)

In `frameworks/base/core/res/res/values/`, define two resource sets:

**Palette shade tones** — controls what HCT tone each shade stop (0–1000) resolves to:
```xml
<!-- Tone (0–100) for each palette shade. Indices map to:
     0, 10, 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 1000 -->
<integer-array name="config_paletteShadeTones">
    <item>100</item>  <!-- shade 0 -->
    <item>99</item>   <!-- shade 10 -->
    <item>95</item>   <!-- shade 50 -->
    <item>90</item>   <!-- shade 100 -->
    <item>80</item>   <!-- shade 200 -->
    <item>70</item>   <!-- shade 300 -->
    <item>60</item>   <!-- shade 400 -->
    <item>50</item>   <!-- shade 500 -->
    <item>40</item>   <!-- shade 600 -->
    <item>30</item>   <!-- shade 700 -->
    <item>20</item>   <!-- shade 800 -->
    <item>10</item>   <!-- shade 900 -->
    <item>0</item>    <!-- shade 1000 -->
</integer-array>
```

These are the current AOSP defaults (formula: `tone = (1000 - shade) / 10`).

**Dark surface tones** — controls the tone used for each semantic surface level in dark mode:
```xml
<integer name="config_darkToneSurface">4</integer>
<integer name="config_darkToneSurfaceDim">4</integer>
<integer name="config_darkToneSurfaceBright">18</integer>
<integer name="config_darkToneSurfaceContainerLowest">0</integer>
<integer name="config_darkToneSurfaceContainerLow">6</integer>
<integer name="config_darkToneSurfaceContainer">9</integer>
<integer name="config_darkToneSurfaceContainerHigh">12</integer>
<integer name="config_darkToneSurfaceContainerHighest">15</integer>
```

These go in `core/res/res/values/config.xml` (or a dedicated file) and are added to the overlayable definition so `custom.theme.black` can target them.

### Layer 2: Monet Bridge (consuming the primitives)

**`frameworks/libs/systemui/monet/` — `TonalPalette.java`**

Currently `getAtTone(float shade)` does:
```java
return mMaterialTonalPalette.tone((int) ((1000.0f - shade) / 10f));
```

Change it to accept a tone mapping table:
```java
private int[] mToneMapping; // nullable, null = default formula

public void setToneMapping(int[] toneMapping) {
    this.mToneMapping = toneMapping;
    // Recompute allShades and allShadesMapped
    this.allShades = SHADE_KEYS.stream()
        .map(key -> getAtTone(key.floatValue()))
        .collect(Collectors.toList());
    this.allShadesMapped = SHADE_KEYS.stream()
        .collect(Collectors.toMap(key -> key, key -> getAtTone(key.floatValue())));
}

public int getAtTone(float shade) {
    if (mToneMapping != null) {
        int index = SHADE_KEYS.indexOf((int) shade);
        if (index >= 0 && index < mToneMapping.length) {
            return mMaterialTonalPalette.tone(mToneMapping[index]);
        }
    }
    return mMaterialTonalPalette.tone((int) ((1000.0f - shade) / 10f));
}
```

**`DynamicColors.java`** — `generatePaletteColors()`

The tone lambda for each palette color needs to use the mapping table instead of the hardcoded formula. Accept the `int[]` and look up the shade index:
```java
(s) -> (double) toneMapping[shadeIndex]
```
instead of:
```java
(s) -> (double) ((1000.0f - shade) / 10f)
```

### Layer 3: ThemeOverlayController (reading resources, wiring it up)

In `ThemeOverlayController`, when building `ColorScheme` instances:

1. Read `config_paletteShadeTones` from framework resources
2. Read `config_darkToneSurface*` from framework resources
3. Pass the shade tone array to `ColorScheme`, which passes it to each `TonalPalette`
4. For the semantic surface tones: override the resolved tone values before they go into the `FabricatedOverlay`, or inject them into a custom `DynamicColor` that reads from the config instead of using the hardcoded `ColorSpec2025` value

The semantic surface overrides could be handled in `assignColorsToOverlay()` — after resolving each `DynamicColor`, check if a dark-mode surface tone override exists for that token, and if so, recompute the color at the overridden tone.

### Layer 4: The black theme overlay

`custom.theme.black` already targets `android`. It adds:

```xml
<!-- Compress the dark end: shade 900 becomes pure black -->
<integer-array name="config_paletteShadeTones">
    <item>100</item>  <!-- shade 0: unchanged -->
    <item>99</item>   <!-- shade 10: unchanged -->
    <item>95</item>   <!-- shade 50: unchanged -->
    <item>90</item>   <!-- shade 100: unchanged -->
    <item>80</item>   <!-- shade 200: unchanged -->
    <item>70</item>   <!-- shade 300: unchanged -->
    <item>60</item>   <!-- shade 400: unchanged -->
    <item>50</item>   <!-- shade 500: unchanged -->
    <item>40</item>   <!-- shade 600: unchanged -->
    <item>25</item>   <!-- shade 700: was 30, darker -->
    <item>12</item>   <!-- shade 800: was 20, darker -->
    <item>0</item>    <!-- shade 900: was 10, now pure black -->
    <item>0</item>    <!-- shade 1000: unchanged -->
</integer-array>

<!-- Surfaces: push everything toward black -->
<integer name="config_darkToneSurface">0</integer>
<integer name="config_darkToneSurfaceDim">0</integer>
<integer name="config_darkToneSurfaceBright">10</integer>
<integer name="config_darkToneSurfaceContainerLowest">0</integer>
<integer name="config_darkToneSurfaceContainerLow">2</integer>
<integer name="config_darkToneSurfaceContainer">4</integer>
<integer name="config_darkToneSurfaceContainerHigh">6</integer>
<integer name="config_darkToneSurfaceContainerHighest">8</integer>
```

## Data Flow

```
Wallpaper → seed color
                ↓
ThemeOverlayController reads config_paletteShadeTones + config_darkToneSurface*
                ↓
ColorScheme created with tone mappings
                ↓
TonalPalette.getAtTone() uses mapping instead of formula
                ↓
DynamicColors generates palette tokens with mapped tones
                ↓
Surface DynamicColors use overridden dark tones
                ↓
FabricatedOverlays built with correct ARGB values
                ↓
OverlayManager applies → entire system gets proper black
```

## Benefits

- Any theme can tune the dark-mode palette without code changes
- The black theme gets proper cascading black everywhere — no `if (blackMode)` hacks
- Light mode is unaffected (could add light-mode overrides later with the same pattern)
- Other creative themes become possible (e.g., a "dim AMOLED" theme with intermediate values)
- The exact tone values for the black theme need tuning on a real device — the ones above are a starting point

## Key Source Files

| File | Purpose |
|------|---------|
| `external/libmonet/dynamiccolor/ColorSpec2025.java` | Hardcoded tone values for semantic colors (surface=4, surfaceContainer=9, etc.) |
| `external/libmonet/palettes/TonalPalette.java` | Core HCT tone→color conversion |
| `frameworks/libs/systemui/monet/TonalPalette.java` | Bridge layer wrapping libmonet, shade-to-tone mapping |
| `frameworks/libs/systemui/monet/DynamicColors.java` | Maps palettes to `system_accent1_*`, `system_neutral1_*` resource names |
| `frameworks/libs/systemui/monet/ColorScheme.java` | Creates DynamicScheme from seed color + style |
| `frameworks/base/packages/SystemUI/.../ThemeOverlayController.java` | Reads resources, creates FabricatedOverlays, applies via OverlayManager |
| `packages/overlays/accents/CustomBlackTheme/` | The black theme overlay (targets `android`) |

## Overlay System Interactions

### Overlay Categories and Fabricated Overlays

ThemeOverlayController creates three fabricated overlays: `neutral`, `accent`, and `dynamic`. These are placed in overlay categories (`OVERLAY_CATEGORY_SYSTEM_PALETTE`, `OVERLAY_CATEGORY_ACCENT_COLOR`, `OVERLAY_CATEGORY_DYNAMIC_COLOR`). Only one overlay per category can be active — if a static RRO uses the same category, it displaces the fabricated overlay.

**The black theme overlay must NOT use `android.theme.customization.system_palette` category** — this would displace the fabricated neutral overlay, removing all wallpaper-derived tinting and making surfaces gray. Instead, it should be a plain category-less overlay that only provides config resources.

### Listening for Overlay Changes

`ACTION_OVERLAY_CHANGED` is sent with a data URI (`package:<target>`). To receive it:

```java
IntentFilter overlayFilter = new IntentFilter(Intent.ACTION_OVERLAY_CHANGED);
overlayFilter.addDataScheme("package");
overlayFilter.addDataSchemeSpecificPart("android", PatternMatcher.PATTERN_LITERAL);
mContext.registerReceiver(receiver, overlayFilter, null, handler);
```

Note: `BroadcastDispatcher` won't work because it doesn't handle data schemes. Use `mContext.registerReceiver` directly.

**Avoid infinite loops**: applying fabricated overlays triggers `ACTION_OVERLAY_CHANGED` too. Guard by comparing non-fabricated overlay state before re-evaluating.

## Known Limitation: lStar Colors

Material library dynamic colors (e.g., `m3_ref_palette_dynamic_neutral6`) use `android:lStar` in `ColorStateList` XML:

```xml
<selector>
  <item android:color="@android:color/system_neutral1_600" android:lStar="6"/>
</selector>
```

This takes the hue/chroma from the base color (`system_neutral1_600`) but **forces lightness to the lStar value** (6) via `ColorStateList.modulateColor()` using Zcam color space. The tone mapping cannot affect these colors because:

1. The base color's brightness is overridden by `lStar`
2. Only hue and chroma from the base color survive
3. The resolution happens in `frameworks/base/core/java/android/content/res/ColorStateList.java`, completely outside the monet pipeline

This means apps using Material library dynamic colors (Settings via SettingsLib, Calculator, etc.) have their surface lightness hardcoded by `lStar` values. The tone mapping still affects their hue/chroma tinting but cannot make them darker.

To fully control these colors, `ColorStateList.modulateColor()` would need to remap `lStar` values when a theme is active — but this is a deeper framework change.
