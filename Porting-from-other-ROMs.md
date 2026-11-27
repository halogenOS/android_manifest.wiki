# Porting from other ROMs

This guide walks through porting a LineageOS (or similar) device tree to build with XOS 17.0. Each section is one
logical step.

> For XOS 16.2, see [Porting from other ROMs (16.2)](<Porting-from-other-ROMs-(16.2)>). For the legacy guide (XOS 9 and
> older), see [Porting from other ROMs (Legacy)](<Porting-from-other-ROMs-(Legacy)>).
>
> For device configuration and boot diagnosis on 17.0, see
> [Bringing up a device on XOS 17.0](Bringing-up-a-device-on-XOS-17.0).
>
> For a summary of build system differences from 16.2, see [Changes from XOS 16.2](Changes-from-XOS-16.2).

## Prerequisites

- A working LineageOS device tree for the current Android version (or close to it)
- The XOS source tree synced and ready to build

## Step 1: XOSify the device tree

Adapt the device tree so the build system recognizes it. This is conventionally done in a single commit titled
`<device>: XOSify`.

### 1.1 Rename the product makefile

Rename `lineage_<device>.mk` to `<device>.mk`. Name the product after the device. The build finds the device's
`release/` directory and builds the version string from this name.

**Change which product makefiles the device inherits.** Drop every `inherit-product` line for `vendor/lineage` or
`product/custom`. Keep the AOSP and device inheritances (for example `core_64_bit.mk`, `full_base_telephony.mk`,
`device.mk`). The device does not inherit the ROM layer. The stock AOSP product makefiles load it.

```makefile
# Before (LineageOS)
$(call inherit-product, vendor/lineage/config/common_full_phone.mk)

# After (XOS 17.0)
# Line removed. Nothing replaces it.
```

**Set the product name** without a prefix:

```makefile
# Before
PRODUCT_NAME := lineage_<device>

# After
PRODUCT_NAME := <device>
```

The lunch target is `<device>-cp2a-<variant>`.

### 1.2 Update AndroidProducts.mk

Set `PRODUCT_MAKEFILES` to the renamed makefile:

```makefile
PRODUCT_MAKEFILES := \
    $(LOCAL_DIR)/<device>.mk
```

### 1.3 Rename the dependencies file

Rename `lineage.dependencies` to `aosp.dependencies`.

Add the **vendor blob repository**:

```json
[
  {
    "repository": "android_vendor_<manufacturer>_<device>",
    "target_path": "vendor/<manufacturer>/<device>",
    "revision": "XOS-17.0"
  }
]
```

If the device uses a shared tree, that tree also needs its own `aosp.dependencies` with its vendor blob entry.

An entry may also set:

- `remote`, a remote that a manifest defines
- `clone_depth`, how many commits repo fetches, for a repository that the build needs only at its tip
- `upstream`, the repository and branch that the repository follows, as `<url>#<branch>`

`fetch-device <device>` adds the device tree and every repository that the `aosp.dependencies` files list to
`.repo/local_manifests/roomservice.xml`, and syncs them. After that, `lunch` adds and syncs every repository that the
device trees and vendor trees used by the selected product list and the tree does not have yet.

### 1.4 Update BoardConfig.mk

Remove every `vendor/lineage/config/...` include. `vendor/lineage` does not exist in 17.0.

Remove references to these files, which no longer exist:

- `BoardConfigReservedSize.mk`: set the reserved size of each partition in the device BoardConfig when needed.
- `device_framework_matrix.xml`: the ROM includes the HAL compatibility matrices centrally.

### 1.5 Remove overlay-lineage/

Delete the overlays that target the LineageOS SDK. Convert overlays for packages XOS ships (SystemUI, Aperture and
similar) to runtime resource overlays as in Step 3, then delete the `overlay-lineage/` directory. Remove the
`DEVICE_PACKAGE_OVERLAYS` entry for it in `device.mk`.

Commit this as `<device>: XOSify`.

## Step 2: AIDL HALs

XOS defines custom AIDL interfaces in `hardware/custom/interfaces/` that replace LineageOS build-time workarounds with
proper runtime HAL queries.

### `custom.hardware.biometrics.fingerprint.udfps`

**Replaces:**
[`surfaceflinger: Add support for Udfps extension lib`](https://github.com/LineageOS/android_frameworks_native/commit/a78f40218e010085a98581aaebd1cc5e9f38bf0d)

LineageOS links a device-specific static library (`surfaceflinger_udfps_lib`) into SurfaceFlinger at build time. The
library provides `getUdfpsZOrder()` and `getUdfpsUsageBits()` functions. This couples device trees to framework builds —
changing UDFPS behavior requires rebuilding SurfaceFlinger.

XOS queries the `IUdfpsExtension` HAL at runtime. The HAL proxy is lazily discovered and cached. Devices provide their
own HAL service implementation instead of a static library.

### `custom.hardware.display.ltpo`

**LineageOS does not have an equivalent.** The HAL controls LTPO panel refresh rates via skip frame mode (SFM).
SurfaceFlinger discovers the HAL lazily and skips it when the HAL is absent.

______________________________________________________________________

Common sepolicy is in `device/custom/sepolicy/`.

See [AIDL-HALs](AIDL-HALs) for implementation details.

## Step 3: Settings overlay

Settings resources overridden by the device tree go into a separate runtime resource overlay named `DTSettingsResTarget`
(DT for device tree). The device's existing runtime resource overlays for Settings, such as the `*SettingsResTarget`
packages from LineageOS device trees, do not change. The priority of `DTSettingsResTarget` is above theirs, so its
values replace theirs where both set the same resource.

`overlay/DTSettingsResTarget/Android.bp`:

```
runtime_resource_overlay {
    name: "DTSettingsResTarget",
    device_specific: true,
}
```

`overlay/DTSettingsResTarget/AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          package="com.android.settings.overlay.dt">
    <overlay android:targetPackage="com.android.settings"
             android:isStatic="true"
             android:priority="400" />
</manifest>
```

Add the overlay to `device.mk`:

```makefile
PRODUCT_PACKAGES += \
    DTSettingsResTarget
```

The resources go into `overlay/DTSettingsResTarget/res/values/`.

### Device maintainers

The Android version screen shows the device maintainers from the string array `device_info_device_maintainers`. Settings
ships the array empty, and the screen hides the row while the array is empty. Add one item for each maintainer. Settings
shows each name on its own line, up to ten lines, and titles the row "Device maintainer" or "Device maintainers" by the
number of items.

`overlay/DTSettingsResTarget/res/values/arrays.xml`:

```xml
<resources>
    <string-array name="device_info_device_maintainers" translatable="false">
        <item>Your Name (your-username)</item>
    </string-array>
</resources>
```
