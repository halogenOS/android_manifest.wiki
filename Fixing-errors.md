Here's a list of errors and their solutions.

# `no member named 'reserved_size' in 'private_handle_t'`

Error:
```
hardware/qcom-caf/sm8150/display/gralloc/gr_buf_mgr.cpp:108:43: error: no member named 'reserved_size' in 'private_handle_t'
  108 |   uint64_t reserved_region_size = handle->reserved_size;
      |                                   ~~~~~~  ^
hardware/qcom-caf/sm8150/display/gralloc/gr_buf_mgr.cpp:127:45: error: no member named 'reserved_size' in 'private_handle_t'
  127 |     uint64_t reserved_region_size = handle->reserved_size;
      |                                     ~~~~~~  ^
hardware/qcom-caf/sm8150/display/gralloc/gr_buf_mgr.cpp:760:41: error: no member named 'reserved_size' in 'private_handle_t'
  760 |   auto meta_size = getMetaDataSize(hnd->reserved_size);
      |                                    ~~~  ^
hardware/qcom-caf/sm8150/display/gralloc/gr_buf_mgr.cpp:802:34: error: no member named 'reserved_size' in 'private_handle_t'
  802 |     buffer->reserved_size = hnd->reserved_size;
      |                             ~~~  ^
hardware/qcom-caf/sm8150/display/gralloc/gr_buf_mgr.cpp:1092:8: error: no member named 'reserved_size' in 'private_handle_t'
 1092 |   hnd->reserved_size = static_cast<unsigned int>(descriptor.GetReservedSize());
      |   ~~~  ^
```

Solution:

Set `TARGET_GRALLOC_HANDLE_HAS_RESERVED_SIZE := true` in BoardConfig

Related:

https://github.com/halogenOS/android_product_halogenOS/commit/b5da4d50707005bae4e1ffbf7e725c69558bd06c

# HAL compatibility matrix errors

```
ERROR: files are incompatible: The following instances are in the device manifest but not specified in framework compatibility matrix:
    vendor.lineage.health.IChargingControl/default (@2)
    vendor.qti.hardware.audiohalext@1.0::IAudioHalExt/default
    ...
```

This error means the device manifest declares HAL interfaces that aren't in the framework compatibility matrix.

## Solutions by HAL type

**LineageOS HALs** (vendor.lineage.health, vendor.lineage.powershare, vendor.lineage.livedisplay, vendor.lineage.touch):
```makefile
PRODUCT_PACKAGES += framework_compatibility_matrix.lineage.xml
```
The matrix is in `hardware/lineage/interfaces/compatibility_matrices/`.

**Qualcomm HALs** (vendor.qti.*):
```makefile
DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE += hardware/qcom-caf/common/vendor_framework_compatibility_matrix.xml
```

**Device-specific HALs**:
Add to `DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE` in BoardConfig.mk, or remove the HAL from your device manifest if it's not actually used.

# Kernel VINTF check fails during OTA packaging

`check_target_files_vintf` can show two kinds of kernel error at build time.

The first means the framework compatibility matrix at that FCM level has no requirement fragment for the kernel version:

```
No kernel entry found for kernel version 5.4 at kernel FCM version 7
```

The second shows kernel configs the defconfig does not set, such as `CONFIG_NET_ACT_BPF`, `CONFIG_NET_ACT_POLICE`,
`CONFIG_NET_CLS_MATCHALL` or `CONFIG_NET_SCH_TBF`.

This check runs for every device. Do not set `PRODUCT_OTA_ENFORCE_VINTF_KERNEL_REQUIREMENTS := false` and do not patch
the release tools to skip the kernel half. Fix the cause instead.

**Missing kernel version entry**: the requirement fragments for that kernel version and Android release belong in
`kernel/configs`, and the matrix level in `hardware/interfaces` lists them.

- https://git.halogenos.org/halogenOS/android_kernel_configs/commit/7a4b8a57a38dae6e9a6f37d7972dacd1bd179c82
- https://git.halogenos.org/halogenOS/android_hardware_interfaces/commit/a8f69aaa3ed8e2f6b60e7d254251651fb3c504e0

**Missing kernel configs**: regenerate or extend the kernel defconfig so it meets the requirements at its FCM level.

- https://git.halogenos.org/halogenOS/android_kernel_nothing_sm7325/commit/b333ff407c7e6252001b1c96ee30e973a88fc122

# `PalApi.h` not found

A commit like this is needed:
* https://github.com/halogenOS/android_hardware_qcom-caf_sm8450_audio_primary-hal/commit/f8a213122f6251d3f80904e5a5755ff7adcb2d41
or
* https://github.com/halogenOS/android_hardware_qcom-caf_sm8450_audio_primary-hal/commit/545c4e70c2655979500941950cae6d9af488cdb0

# `ninja: error: mkdir(out/target/product/guacamole/vendor/odm/etc): No such file or directory`

This can happen when you switch device trees without doing a clean build. While the solution varies from device to device and the path is not always the same, usually this can be fixed by deleting the offending symlink, in this case it is `out/target/product/guacamole/vendor/odm`.

# panic: can't extend property "relative_install_path": failed to find property to extend

```
panic: can't extend property "relative_install_path": failed to find property to extend

goroutine 12061 [running]:
github.com/google/blueprint.(*loadHookContext).createModule(0xc032b92b40, 0xc007a92c90, {0xc0174e29a0, 0x1d}, {0xc004e5f480, 0x3d}, {0xc01f2e6330, 0x3, 0xc01f2e6330?})
	/run/media/simao/romsrc/XOS-15.2/build/blueprint/module_ctx.go:1381 +0x318
github.com/google/blueprint.(*loadHookContext).CreateModuleInDirectory(0xc032b92b40, 0xc007a92c90, {0xc0174e29a0, 0x1d}, {0xc000244070, 0x32}, {0xc01f2e6330, 0x3, 0x3})
	/run/media/simao/romsrc/XOS-15.2/build/blueprint/module_ctx.go:1400 +0x11e
android/soong/android.(*loadHookContext).createModuleInDirectory(0xc007a92c70?, 0x1355482?, {0xc0174e29a0?, 0x15467c8?}, {0xc000244070?, 0x1358abd?}, {0xc01f2e6330?, 0x415a05?, 0x0?})
	/run/media/simao/romsrc/XOS-15.2/build/soong/android/hooks.go:108 +0x2e
android/soong/android.createModule({0x1554208, 0xc002376780}, 0x13b90b8, {0x1358abd, 0xf}, {0x2?, {0xc000244070?, 0xc00d05df20?}}, {0xc00d05df20, 0x2, ...})
	/run/media/simao/romsrc/XOS-15.2/build/soong/android/hooks.go:159 +0x43b
android/soong/android.(*loadHookContext).CreateModuleInDirectory(0x118f9a0?, 0xc0003e30e0?, {0xc000244070?, 0x0?}, {0xc00d05df20?, 0x0?, 0x0?})
	/run/media/simao/romsrc/XOS-15.2/build/soong/android/hooks.go:186 +0x53
android/soong/fsgen.createPrebuiltEtcModulesInDirectory({0x1564f40, 0xc002376780}, {0x134aa30, 0x6}, {0xc000244070, 0x32}, {0xc00024420b, 0x7}, {0xc006183380, 0x4, ...})
	/run/media/simao/romsrc/XOS-15.2/build/soong/fsgen/prebuilt_etc_modules_gen.go:359 +0x984
android/soong/fsgen.createPrebuiltEtcModulesForPartition({0x1564f40, 0xc002376780}, {0x134aa30, 0x6}, {0xc000244070, 0x32}, 0xc0182c7bf0)
	/run/media/simao/romsrc/XOS-15.2/build/soong/fsgen/prebuilt_etc_modules_gen.go:368 +0x185
android/soong/fsgen.createPrebuiltEtcModules({0x1564f40, 0xc002376780})
	/run/media/simao/romsrc/XOS-15.2/build/soong/fsgen/prebuilt_etc_modules_gen.go:382 +0x3a8
android/soong/fsgen.filesystemCreatorFactory.func1({0x1564f40, 0xc002376780})
	/run/media/simao/romsrc/XOS-15.2/build/soong/fsgen/filesystem_creator.go:70 +0x2a
android/soong/android.AddLoadHook.func1({0x1561778, 0xc032b92b40})
	/run/media/simao/romsrc/XOS-15.2/build/soong/android/hooks.go:58 +0x168
github.com/google/blueprint.runAndRemoveLoadHooks(0xc0003cab48, {0x13316c0, 0xc00001a008}, 0xc0320bbb88, 0xc000d81b78)
	/run/media/simao/romsrc/XOS-15.2/build/blueprint/module_ctx.go:1480 +0x2a8
github.com/google/blueprint.(*Context).ParseFileList.func1.1(0xc0320bbb88)
	/run/media/simao/romsrc/XOS-15.2/build/blueprint/context.go:1085 +0x55
github.com/google/blueprint.(*Context).ParseFileList.func1(0xc01122ea00)
	/run/media/simao/romsrc/XOS-15.2/build/blueprint/context.go:1120 +0x3dd
github.com/google/blueprint.(*Context).WalkBlueprintsFiles.func1.1()
	/run/media/simao/romsrc/XOS-15.2/build/blueprint/context.go:1263 +0x29e
created by github.com/google/blueprint.(*Context).WalkBlueprintsFiles.func1 in goroutine 14
	/run/media/simao/romsrc/XOS-15.2/build/blueprint/context.go:1242 +0x334
20:59:53 soong bootstrap failed with: exit status 1
```

Pick at least this commit:
https://github.com/LineageOS/android_build_soong/commit/6f53e1445524b3d2b0519fb14e4652416e65eddd
and all dependent previous commits.

# fatal error: 'gralloc_priv.h' file not found

```
frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:176:10: fatal error: 'gralloc_priv.h' file not found
  176 | #include "gralloc_priv.h"
      |          ^~~~~~~~~~~~~~~~
1 error generated.
```

The file exists at
```
./external/drm_hwcomposer/tests/test_include/gralloc_priv.h
./hardware/google/gchips/gralloc4/src/gralloc_priv.h
./hardware/libhardware/modules/gralloc/gralloc_priv.h
./hardware/qcom-caf/msm8996/display/gralloc/gralloc_priv.h
./hardware/qcom-caf/msm8998/display/gralloc/gralloc_priv.h
./vendor/qcom/opensource/commonsys-intf/display/gralloc/gralloc_priv.h
```

but it can't be found. So it probably needs to be put into the include path somehow.

The change was introduced by `sf: Fix virtual display related issues.` in frameworks/native.

Traditionally, this would be because of a missing change from vendor/lineage about qti display headers.
But they recently (as of Q1 2025) migrated to selects: https://github.com/LineageOS/android_vendor_lineage/commit/c3c770de4421d0a879c0343c746dc23a05f9aa4c

You need this to fix it: https://github.com/LineageOS/android_frameworks_native/commit/856133a31a04ba21ae57bedd9ba6420c13b24570

But also this one: https://github.com/LineageOS/android_frameworks_native/commit/ded9030781aa908257491efe8b137291f99feff2

However, that one is not up to date as it does not use the new select stuff yet. So you don't actually need to apply the Android.bp changes, only the .cpp stuff.

# bionic/libc/include/sched.h:99:8: error: redefinition of 'sched_param'

```
In file included from hardware/qcom-caf/sm8350/display/libdebug/debug_handler.cpp:30:
In file included from hardware/qcom-caf/sm8350/display/libdebug/debug_handler.h:33:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/bitset:140:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/string_view:954:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/algorithm:1842:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/__algorithm/for_each.h:16:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/__ranges/movable_box.h:21:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/optional:1288:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/atomic:590:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/__atomic/aliases.h:12:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/__atomic/atomic.h:12:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/__atomic/atomic_base.h:12:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/__atomic/atomic_sync.h:20:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/__thread/support.h:112:
In file included from prebuilts/clang/host/linux-x86/clang-r547379/include/c++/v1/__thread/support/pthread.h:18:
In file included from bionic/libc/include/pthread.h:41:
bionic/libc/include/sched.h:99:8: error: redefinition of 'sched_param'
   99 | struct sched_param {
      |        ^
../../romout/xos16_0/soong/.intermediates/product/halogenOS/build/soong/generated_kernel_includes/gen/usr/include/linux/sched/types.h:7:8: note: previous definition is here
    7 | struct sched_param {
      |        ^
1 error generated.
```

Fix: https://github.com/halogenOS/android_kernel_nothing_sm7325/commit/ca388de0e057986d5ff4d9e1351b2d148e00812a

# Problems processing genfscon rules

Pick [this](https://review.lineageos.org/c/LineageOS/android_system_sepolicy/+/436465) and rebuild to see what the issue is. You'll need to remove the duplicate from your device tree.

# undefined module "lib_driver_cmd_qcwcn"

```
error: external/wpa_supplicant_8/wpa_supplicant/Android.bp:1356:1: "wpa_supplicant_macsec" depends on undefined module "lib_driver_cmd_qcwcn".
Module "wpa_supplicant_macsec" is defined in namespace "." which can read these 18 namespaces: ["." "." "vendor/qcom/opensource/commonsys/display" "hardware/lineage/interfaces/power-libperfmgr" "vendor/qcom/opensource/usb/etc" "vendor/qcom/opensource/dataservices" "hardware/qcom-caf/thermal-legacy-um" "vendor/qcom/opensource/commonsys-intf/display" "hardware/qcom-caf/wlan" "hardware/google/interfaces" "vendor/qcom/opensource/data-ipa-cfg-mgr-legacy-um" "vendor/qcom/opensource/display" "vendor/nothing/Spacewar" "device/nothing/Spacewar" "hardware/qcom-caf/sm8350" "hardware/google/pixel" "hardware/qcom-caf/bootctrl" "hardware/qcom-caf/common/libqti-perfd-client"]
Module "lib_driver_cmd_qcwcn" can be found in these namespaces: ["hardware/qcom-caf/wlan/qcwcn" "hardware/qcom/wlan/legacy" "hardware/qcom/wlan/wcn6740"]
Or did you mean ["lib_driver_cmd_bcmdhd" "zlib_deflate_fuzzer"]?
error: external/wpa_supplicant_8/hostapd/Android.bp:682:1: "hostapd" depends on undefined module "lib_driver_cmd_qcwcn".
Module "hostapd" is defined in namespace "." which can read these 18 namespaces: ["." "." "vendor/qcom/opensource/commonsys/display" "hardware/lineage/interfaces/power-libperfmgr" "vendor/qcom/opensource/usb/etc" "vendor/qcom/opensource/dataservices" "hardware/qcom-caf/thermal-legacy-um" "vendor/qcom/opensource/commonsys-intf/display" "hardware/qcom-caf/wlan" "hardware/google/interfaces" "vendor/qcom/opensource/data-ipa-cfg-mgr-legacy-um" "vendor/qcom/opensource/display" "vendor/nothing/Spacewar" "device/nothing/Spacewar" "hardware/qcom-caf/sm8350" "hardware/google/pixel" "hardware/qcom-caf/bootctrl" "hardware/qcom-caf/common/libqti-perfd-client"]
Module "lib_driver_cmd_qcwcn" can be found in these namespaces: ["hardware/qcom-caf/wlan/qcwcn" "hardware/qcom/wlan/legacy" "hardware/qcom/wlan/wcn6740"]
Or did you mean ["lib_driver_cmd_bcmdhd" "zlib_deflate_fuzzer"]?
error: external/wpa_supplicant_8/wpa_supplicant/Android.bp:1309:1: "wpa_supplicant" depends on undefined module "lib_driver_cmd_qcwcn".
Module "wpa_supplicant" is defined in namespace "." which can read these 18 namespaces: ["." "." "vendor/qcom/opensource/commonsys/display" "hardware/lineage/interfaces/power-libperfmgr" "vendor/qcom/opensource/usb/etc" "vendor/qcom/opensource/dataservices" "hardware/qcom-caf/thermal-legacy-um" "vendor/qcom/opensource/commonsys-intf/display" "hardware/qcom-caf/wlan" "hardware/google/interfaces" "vendor/qcom/opensource/data-ipa-cfg-mgr-legacy-um" "vendor/qcom/opensource/display" "vendor/nothing/Spacewar" "device/nothing/Spacewar" "hardware/qcom-caf/sm8350" "hardware/google/pixel" "hardware/qcom-caf/bootctrl" "hardware/qcom-caf/common/libqti-perfd-client"]
Module "lib_driver_cmd_qcwcn" can be found in these namespaces: ["hardware/qcom-caf/wlan/qcwcn" "hardware/qcom/wlan/legacy" "hardware/qcom/wlan/wcn6740"]
Or did you mean ["lib_driver_cmd_bcmdhd" "zlib_deflate_fuzzer"]?
```

This is usually a pathmap issue.

Solution for this specific issue: https://github.com/LineageOS/android_hardware_qcom-caf_common/commit/b5edacbb0a9edb23c32b1d55935425afea13bcab

# `MODULE.TARGET.HEADER_LIBRARIES.qti_display_kernel_headers already defined`

```
build/make/core/base_rules.mk:320: error: hardware/google/pixel/kernel_headers: MODULE.TARGET.HEADER_LIBRARIES.qti_display_kernel_headers already defined by hardware/qcom-caf/common.
```

Both `hardware/google/pixel/kernel_headers/Android.bp` and `hardware/qcom-caf/common/Android.bp` define `qti_display_kernel_headers`, causing a conflict.

Solution: Add a soong_namespace to `hardware/google/pixel/kernel_headers/Android.bp` to isolate those modules. LineageOS has this fix:

https://github.com/LineageOS/android_hardware_google_pixel/commit/855637e87a1fc7f8dbc92e68a506bee0c8c182f7

# `panic: unexpected relative path outside directory in removeSrcDirPrefix`

```
panic: unexpected relative path outside directory in removeSrcDirPrefix filepath.Rel(/path/to/source, /path/to/out/target/product/Device)
```

This fsgen panic occurs when using an out-of-tree `$OUT` directory (source and output in different paths) and `BOARD_PREBUILT_DTBOIMAGE` is set at config time to an output path.

Solution: Don't set `BOARD_PREBUILT_DTBOIMAGE` in `BoardConfigKernel.mk` (config time). Instead, set it in `kernel.mk` at task time when `DTBO_OUT` is properly defined.

In `BoardConfigKernel.mk`, only set the defaults:
```makefile
ifeq (true,$(filter true, $(TARGET_NEEDS_DTBOIMAGE) $(BOARD_KERNEL_SEPARATED_DTBO)))
    TARGET_KERNEL_DTBO_PREFIX ?=
    TARGET_KERNEL_DTBO ?= dtbo.img
endif
```

In `kernel.mk`, set the actual path at task time:
```makefile
BOARD_PREBUILT_DTBOIMAGE := $(DTBO_OUT)/arch/$(KERNEL_ARCH)/boot/$(TARGET_KERNEL_DTBO_PREFIX)$(TARGET_KERNEL_DTBO)
```

# `fatal error: 'hardware/audio_amplifier.h' file not found`

```
hardware/qcom-caf/sm8350/audio/hal/audio_hw.h:79:10: fatal error: 'hardware/audio_amplifier.h' file not found
   79 | #include <hardware/audio_amplifier.h>
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

The qcom-caf audio HALs depend on LineageOS's audio amplifier HAL header.

Solution: https://github.com/LineageOS/android_hardware_libhardware/commit/c085e353f96bfef84293bbc6756842854387c4f2

# `fatal error: 'openssl/bio.h' file not found` (kernel build)

```
kernel/.../scripts/extract-cert.c:21:10: fatal error: 'openssl/bio.h' file not found
   21 | #include <openssl/bio.h>
      |          ^~~~~~~~~~~~~~~
```

The kernel build requires OpenSSL headers for `extract-cert` (triggered by `CONFIG_SYSTEM_TRUSTED_KEYRING=y`).

Solution: Add `prebuilts/kernel-build-tools` and `prebuilts/tools-lineage` to the manifest:
- https://android.googlesource.com/kernel/prebuilts/build-tools
- https://github.com/LineageOS/android_prebuilts_tools-lineage

# `unrecognized property "product_variables.eng.init_rc"`

Error:
```
error: system/core/llkd/Android.bp:54:20: unrecognized property "product_variables.eng.init_rc"
```

The `Eng` product variable struct in Soong doesn't include `Init_rc` by default. LineageOS adds it.

Solution: https://github.com/LineageOS/android_build_soong/commit/8736cf081

# `unrecognized property "product_variables.malloc_low_memory_libc32"`

Error:
```
error: bionic/libc/Android.bp:113:27: unrecognized property "multilib.lib32.product_variables.malloc_low_memory_libc32.cflags"
```

The bionic scudo-free 32-bit libc variant requires a corresponding `Malloc_low_memory_libc32` product variable in Soong's `variable.go`.

Solution: Cherry-pick from XOS-16.0 `build/soong` commit `9f7d70bf2` (Add ability to enable scudo-free 32-bit libc variant).

# `libc's ABI has INCOMPATIBLE CHANGES` (header-abi-diff failure)

Error:
```
error: libc's ABI has INCOMPATIBLE CHANGES. Please check compatibility report at: .../libc.so.llndk202404.abidiff
```

GrapheneOS bionic changes (hardening, added symbols like `explicit_bzero`, `get_prog_id`, struct changes like `cpu_set_t`) cause ABI dump mismatches against `prebuilts/abi-dumps/vndk/`.

Solution: Cherry-pick from GrapheneOS `build_soong` — "remove same-version ABI dump difference check" and "remove cross-version ABI dump difference check".

# `aidl/custom/hardware/display/ltpo/ILtpoControl.h` file not found (layertracegenerator)

```
frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:28:10: fatal error: 'aidl/custom/hardware/display/ltpo/ILtpoControl.h' file not found
```

`layertracegenerator` compiles `SurfaceFlinger.cpp` (via `:libsurfaceflinger_sources`) but inherits from `surfaceflinger_defaults` (cflags only), not `libsurfaceflinger_defaults` (which has `custom.hardware.display.ltpo-V2-ndk` in shared_libs). Typically only breaks on emulator builds since `layertracegenerator` isn't built for device targets.

Solution: Add `custom.hardware.display.ltpo-V2-ndk` to `shared_libs` in `frameworks/native/services/surfaceflinger/Tracing/tools/Android.bp`.

# soong bootstrap: siso fails to load `@config//main.star`

Error:
```
Error: failed to load @config//main.star: open main.star: no such file or directory
```

Android 17 made siso the default ninja executor. Siso fails to load its
starlark config when `--config_repo_dir` is an absolute path, which happens
whenever `OUT_DIR` is absolute (for example pointing outside the source
tree). Relative `OUT_DIR` values are unaffected, which is why stock setups
never hit this.

Solution:

https://git.halogenos.org/halogenOS/android_build_soong/commit/3fced42ccd8d3bd439d40e9f803cae4a8fd01c97

# soong analysis: `Path is outside directory` for test_package host tests

Error:
```
error: platform_testing/Android.bp:255:1: module "continuous_native_tests" variant "android_common": Path is outside directory: <OUT_DIR>/host/linux-x86/framework/<jar>
```

With an out-of-tree `OUT_DIR`, host module install paths do not share the
productOut prefix, so ci_tests' zip generation is left with absolute paths
that fail soong path validation.

Solution:

https://git.halogenos.org/halogenOS/android_build_soong/commit/5c1332b8d41f8049057498eeffbb64c72264a704

https://git.halogenos.org/halogenOS/android_platform_testing/commit/51175bc6a66d1945b51416d42d107d7c6040ae27

# soong analysis: `"platform_tests" depends on undefined module "CalendarTests"`

Error:
```
error: platform_testing/Android.bp:21:1: "platform_tests" depends on undefined module "CalendarTests".
```

Happens when the AOSP Calendar app is removed from the manifest without a
replacement. The Etar calendar app provides a test module named
`CalendarTests` that satisfies the reference; alternatively drop the entry
from platform_testing if no calendar app is shipped.

Solution:

https://git.halogenos.org/halogenOS/android_manifest/commit/797bcfcee349e8915758b8a75c024538fba7a9da

# soong bootstrap: `board_kernel_modules_vendor_dlkm` replaces install directory, PRODUCT_COPY_FILES conflict

Error:
```
internal error: board_kernel_modules_vendor_dlkm (android_arm64_armv8-2a-dotprod_cortex-a76) replaces the install
directory out/target/product/<device>/vendor_dlkm/lib/modules as a whole, and the PRODUCT_COPY_FILES entry
"vendor/<vendor>/<device>/proprietary/vendor_dlkm/lib/modules/modules.blocklist:vendor_dlkm/lib/modules/modules.blocklist"
copies a file there. Remove the entry, or copy the file into another directory.
```

The kernel module packaging installs `vendor_dlkm/lib/modules` as one directory, so no PRODUCT_COPY_FILES entry may
copy a file into it. Device trees taken from other ROMs often extract a stock `modules.blocklist` and copy it there
through `proprietary-files.txt`.

Do not carry a blocklist. Find why the blocked modules are built at all and turn their kernel configs off, so they are
never built. Then drop the blocklist from `proprietary-files.txt` and from the vendor tree, and drop the blocked modules
from the device's module load list.

Solution (kernel config, removing blocked modules at their source):

https://git.halogenos.org/halogenOS/android_kernel_nothing_sm7325/commit/c42fa239984b482ba0fef989681649bcd9536df5

Solution (device tree, blocklist out of extracted files):

https://git.halogenos.org/halogenOS/android_device_nothing_Spacewar/commit/024bfec4e81aa096c6ddf58e41e531a68f12ec50

Solution (device tree, dropped modules out of load list):

https://git.halogenos.org/halogenOS/android_device_nothing_Spacewar/commit/7df802bb239c96647a9684dcb34e5f28ec4d56b6
