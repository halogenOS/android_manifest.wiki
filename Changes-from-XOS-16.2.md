# Changes from XOS 16.2

Build system and device tree changes between XOS 16.2 and XOS 17.0.

## Product makefile

- Rename `aosp_<device>.mk` to `<device>.mk`.
- Set `PRODUCT_MAKEFILES` in `AndroidProducts.mk` to `$(LOCAL_DIR)/<device>.mk`.
- Set `PRODUCT_NAME := <device>` without the `aosp_` prefix. Name the product after the device directory.
- Drop the `common_full_phone.mk` line from the product makefile. The file and every other `common_*.mk` under
  `product/custom` are gone.
- The lunch target changes from `aosp_<device>-bp4a-<variant>` to `<device>-cp2a-<variant>`.
- To report the stock fingerprint, set `BUILD_FINGERPRINT` and `BUILD_SYSTEM_FINGERPRINT` in the product makefile.
- Set `PRODUCT_CHARACTERISTICS := tablet` and inherit `$(SRC_TARGET_DIR)/product/large_screen_common.mk` for tablets.
  The tablet overlays come from the characteristic.

## Variables removed

- `CUSTOM_PRODUCT_DIR`, `CUSTOM_PRODUCT` and `CUSTOM_VENDOR_DIR` are gone. Remove every reference to them in the device
  tree.

## Board configuration

- `BoardConfigReservedSize.mk` is gone. Set the reserved size of each partition in the device BoardConfig.
- `BoardConfigSoong.mk` is gone. Set Soong config variables directly with
  `$(call soong_config_set,<namespace>,<variable>,<value>)`.
- The compatibility matrices (`framework_compatibility_matrix.lineage.xml`, `framework_compatibility_matrix.custom.xml`)
  are included centrally. Do not add them in the device tree.
- `density_prebuilt_etc` modules select the charger images. Keep `TARGET_SCREEN_DENSITY` (or `PRODUCT_AAPT_PREF_CONFIG`)
  set.
- Only `is-board-platform-in-list`, `is-vendor-board-platform` and `is-platform-sdk-version-at-least` remain
  (`build/custom/board_functions.mk`). `is-vendor-board-platform` accepts only `QCOM`.
- The module type `custom_generator` is gone.
- The modules `prebuilt_kernel_headers`, `prebuilt_kernel_header_defaults` and `with_selinux_permissive_defaults` are
  gone. Kernel headers come from `generated_kernel_headers` or a `kernel_uapi_headers` module.
- The Soong config namespaces `customVarsPlugin` and `customGlobalVars` are gone.

## Kernel

- The kernel builds through Soong (`build/custom/README.md`). `TARGET_KERNEL_*` variables still work. Do not combine
  them with `BOARD_KERNEL_BUILD_MODULE`.
- `TARGET_KERNEL_ADDITIONAL_FLAGS` and other variables stop the build (`product/custom/config/BoardConfigKernel.mk`).
- User builds require a kernel built from source.

## SELinux

- `device/lineage/sepolicy/common/sepolicy.mk` is included for every board.

## Dependencies

- The key in `aosp.dependencies` changes from `branch` to `revision`.
- An entry may set `clone_depth`, how many commits repo fetches, and `upstream`, the repository and branch that the
  repository follows as `<url>#<branch>`.
- `fetch-device <device>` adds a device tree that is not in the tree yet and every repository that the
  `aosp.dependencies` files list to `.repo/local_manifests/roomservice.xml`, and syncs them. `lunch` does the same for
  the device trees and vendor trees used by the product it selects.

## Signing

- `KEYS_DIR` is not set by default and must be an absolute path to a directory with `releasekey.pk8`. Export it from
  `local.conf` to sign with release keys. `KEYS_SUBJECT` is needed only to generate missing keys.

## Device maintainers

- The release flag `RELEASE_DEVICE_MAINTAINERS` and the property `ro.custom.build.device.maintainer` are gone. List
  maintainers in the string array `device_info_device_maintainers` through the `DTSettingsResTarget` overlay. See
  [Porting from other ROMs](Porting-from-other-ROMs), section Settings overlay.

## Release config

- Build id changes from `bp4a` to `cp2a`.
- Delete the device `release/` directory. The `bp4a` config and the `RELEASE_DEVICE_MAINTAINERS` value are unused.
- A release config map file must be named `release_config_map.textproto`.

## Build command

- `build full <device>-cp2a-<variant>` replaces `build full aosp_<device>-bp4a-<variant>`.
- The `bacon` target is gone.
