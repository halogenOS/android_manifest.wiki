# Porting from other ROMs (16.2)

This guide walks through porting a LineageOS (or similar) device tree to build with XOS. The process is done in steps —
each section is one logical step.

> For the legacy guide (XOS 9 and older), see [Porting from other ROMs (Legacy)](<Porting-from-other-ROMs-(Legacy)>).
>
> For XOS 17.0, see [Porting from other ROMs](Porting-from-other-ROMs).

## Prerequisites

- A working LineageOS device tree for the current Android version (or close to it)
- The XOS source tree synced and ready to build

## Step 1: XOSify the device tree

The first thing to do is adapt the device tree so the build system recognizes it as an XOS device. This is
conventionally done in a single commit titled `<device>: XOSify`.

### 1.1 Rename the product makefile

Rename `lineage_<device>.mk` to `aosp_<device>.mk`. Inside the file, make two changes:

**Change the product config inheritance** from LineageOS to XOS:

```makefile
# Before
$(call inherit-product, vendor/lineage/config/common_full_phone.mk)

# After
$(call inherit-product, $(CUSTOM_PRODUCT_DIR)/config/common_full_phone.mk)
```

`$(CUSTOM_PRODUCT_DIR)` is set by the XOS build environment. Use the variable, not a hardcoded path.

**Change the product name** from `lineage_` to `aosp_`:

```makefile
# Before
PRODUCT_NAME := lineage_<device>

# After
PRODUCT_NAME := aosp_<device>
```

### 1.2 Update AndroidProducts.mk

Point it to the renamed makefile:

```makefile
PRODUCT_MAKEFILES := \
    $(LOCAL_DIR)/aosp_<device>.mk
```

### 1.3 Rename the dependencies file

Rename `lineage.dependencies` to `aosp.dependencies`.

Add the **vendor blob repository** — LineageOS keeps vendor blobs in a separate organization (TheMuppets) so their
dependencies files don't include them:

```json
[
  {
    "repository": "android_vendor_<manufacturer>_<device>",
    "target_path": "vendor/<manufacturer>/<device>",
    "branch": "XOS-16.2"
  }
]
```

Set `branch` to the current XOS version on all entries (roomservice defaults to the current branch, but being explicit
avoids surprises).

If your device uses a shared/common tree, that tree also needs its own `aosp.dependencies` with its vendor blob entry.

### 1.4 Update BoardConfig.mk

Replace `vendor/lineage/config/...` references with `$(CUSTOM_PRODUCT_DIR)/config/...`:

```makefile
# Before
-include vendor/lineage/config/BoardConfigReservedSize.mk

# After
-include $(CUSTOM_PRODUCT_DIR)/config/BoardConfigReservedSize.mk
```

If `DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE` references `vendor/lineage/config/device_framework_matrix.xml`, remove
that line — the HAL compatibility matrices are included centrally via `$(CUSTOM_PRODUCT_DIR)/config/common.mk`.

### 1.5 Remove `overlay-lineage/`

Delete the `overlay-lineage/` directory if it exists, and remove its reference from `DEVICE_PACKAGE_OVERLAYS` in
`device.mk`. These overlays target the LineageOS SDK which XOS doesn't ship.

Commit this as `<device>: XOSify`.

## Step 2: AIDL HALs

XOS defines custom AIDL interfaces in `hardware/custom/interfaces/` that replace LineageOS build-time hacks with proper
runtime HAL queries.

### `custom.media.codec`

**Replaces:**
[`libstagefright: Conditionally disable thumbnail_block_model`](https://github.com/LineageOS/android_frameworks_av/commit/5cad1681747715c3267cf42a678bf6dd1df481d4)

LineageOS uses a makefile flag (`TARGET_DISABLE_THUMBNAIL_BLOCK_MODEL`) that ifdefs out Codec2 block model support in
`FrameDecoder.cpp`. This requires rebuilding `libstagefright` per device configuration.

XOS queries the `ICodecFeatures` HAL at runtime to check `supportsThumbnailBlockModel()`. Devices provide a HAL
implementation that returns the correct value — no framework rebuild needed.

### `custom.hardware.biometrics.fingerprint.udfps`

**Replaces:**
[`surfaceflinger: Add support for Udfps extension lib`](https://github.com/LineageOS/android_frameworks_native/commit/a78f40218e010085a98581aaebd1cc5e9f38bf0d)

LineageOS links a device-specific static library (`surfaceflinger_udfps_lib`) into SurfaceFlinger at build time. The
library provides `getUdfpsZOrder()` and `getUdfpsUsageBits()` functions. This couples device trees to framework builds —
changing UDFPS behavior requires rebuilding SurfaceFlinger.

XOS queries the `IUdfpsExtension` HAL at runtime. The HAL proxy is lazily discovered and cached. Devices provide their
own HAL service implementation instead of a static library.

### `custom.hardware.display.ltpo`

**No LineageOS equivalent.** Controls LTPO panel refresh rates via skip frame mode (SFM). SurfaceFlinger discovers the
HAL lazily and silently no-ops if absent.

______________________________________________________________________

Common sepolicy is in `device/custom/sepolicy/`.

See [AIDL-HALs](AIDL-HALs) for implementation details.
