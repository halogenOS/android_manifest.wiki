# Integrating librehup

`librehup` (`org.halogenos.librehup`) builds as a privileged product app with Soong from Rust and Kotlin, bundling its privapp permissions allowlist, default runtime permissions, and static `config_systemAutomotiveProjection` role overlay in `packages/apps/librehup/Android.bp`.

All repositories and commit links below come from the `XOS-17.0` tree (`XOS-17.0.2` for `frameworks/base`) targeting AOSP 17 (`android-17.0.0_r1`) on `https://git.halogenos.org/halogenOS`.

## Repositories

`librehup` and `lavashell` use Rust 2024 features requiring Rust `1.98` or newer. Both `prebuilts/rust-toolchain/*` forks track AOSP `1.98.1.p1` prebuilts with AOSP 17 Soong compatibility fixes already applied ([6a7c2f88](https://git.halogenos.org/halogenOS/android_prebuilts_rust-toolchain_linux-x86/commit/6a7c2f88add2ab5bf652d166c96ba237341bff58), [f44a5a18](https://git.halogenos.org/halogenOS/android_prebuilts_rust-toolchain_linux-musl-x86/commit/f44a5a18fe45c4abfcac036bb1367b88596664fe)).

As one way to pull the app, `lavashell`, `lucide-icons`, Rust `1.98.1.p1` prebuilts, and the 37 additional Rust crates outside `external/rust/android-crates-io` (including `external/rust/prost`), a manifest snippet can track them from `https://git.halogenos.org/halogenOS` (`refs/heads/XOS-17.0`):

```xml
<remote name="XOS" fetch="https://git.halogenos.org/halogenOS" revision="refs/heads/XOS-17.0" />

<!-- Rust 1.98.1.p1 prebuilts -->
<remove-project name="platform/prebuilts/rust-toolchain/linux-x86" />
<remove-project name="platform/prebuilts/rust-toolchain/linux-musl-x86" />
<project path="prebuilts/rust-toolchain/linux-x86" name="android_prebuilts_rust-toolchain_linux-x86" remote="XOS" />
<project path="prebuilts/rust-toolchain/linux-musl-x86" name="android_prebuilts_rust-toolchain_linux-musl-x86" remote="XOS" />

<!-- App, UI toolkit, and Lucide SVG icons -->
<project path="packages/apps/librehup" name="android_packages_apps_librehup" remote="XOS" />
<project path="external/lavashell" name="android_external_lavashell" remote="XOS" />
<project path="external/lucide-icons" name="android_external_lucide-icons" remote="XOS" />

<!-- Additional Rust crates in external/rust/ -->
<project path="external/rust/accesskit" name="android_external_rust_accesskit" remote="XOS" />
<project path="external/rust/ash" name="android_external_rust_ash" remote="XOS" />
<project path="external/rust/bit-set" name="android_external_rust_bit-set" remote="XOS" />
<project path="external/rust/bit-vec" name="android_external_rust_bit-vec" remote="XOS" />
<project path="external/rust/codespan-0.12" name="android_external_rust_codespan-0.12" remote="XOS" />
<project path="external/rust/core_maths" name="android_external_rust_core_maths" remote="XOS" />
<project path="external/rust/exif-rs" name="android_external_rust_exif-rs" remote="XOS" />
<project path="external/rust/foldhash-0.1" name="android_external_rust_foldhash-0.1" remote="XOS" />
<project path="external/rust/fontations" name="android_external_rust_fontations" remote="XOS" />
<project path="external/rust/harfrust" name="android_external_rust_harfrust" remote="XOS" />
<project path="external/rust/hashbrown-0.15" name="android_external_rust_hashbrown-0.15" remote="XOS" />
<project path="external/rust/hexf" name="android_external_rust_hexf" remote="XOS" />
<project path="external/rust/icu4x" name="android_external_rust_icu4x" remote="XOS" />
<project path="external/rust/image-png" name="android_external_rust_image-png" remote="XOS" />
<project path="external/rust/inventory" name="android_external_rust_inventory" remote="XOS" />
<project path="external/rust/jni-rs" name="android_external_rust_jni-rs" remote="XOS" />
<project path="external/rust/jni-sys" name="android_external_rust_jni-sys" remote="XOS" />
<project path="external/rust/miniz_oxide-0.8" name="android_external_rust_miniz_oxide-0.8" remote="XOS" />
<project path="external/rust/moxcms" name="android_external_rust_moxcms" remote="XOS" />
<project path="external/rust/mutate_once-rs" name="android_external_rust_mutate_once-rs" remote="XOS" />
<project path="external/rust/ndk" name="android_external_rust_ndk" remote="XOS" />
<project path="external/rust/num-rational" name="android_external_rust_num-rational" remote="XOS" />
<project path="external/rust/prost" name="android_external_rust_prost" remote="XOS" />
<project path="external/rust/pxfm" name="android_external_rust_pxfm" remote="XOS" />
<project path="external/rust/raw-window-handle" name="android_external_rust_raw-window-handle" remote="XOS" />
<project path="external/rust/roxmltree" name="android_external_rust_roxmltree" remote="XOS" />
<project path="external/rust/rspirv" name="android_external_rust_rspirv" remote="XOS" />
<project path="external/rust/rspirv-spirv-0.3" name="android_external_rust_rspirv-spirv-0.3" remote="XOS" />
<project path="external/rust/rustc-hash-1" name="android_external_rust_rustc-hash-1" remote="XOS" />
<project path="external/rust/simd_cesu8" name="android_external_rust_simd_cesu8" remote="XOS" />
<project path="external/rust/simdutf8" name="android_external_rust_simdutf8" remote="XOS" />
<project path="external/rust/syn-3" name="android_external_rust_syn-3" remote="XOS" />
<project path="external/rust/synstructure-0.14" name="android_external_rust_synstructure-0.14" remote="XOS" />
<project path="external/rust/thiserror-1" name="android_external_rust_thiserror-1" remote="XOS" />
<project path="external/rust/wgpu" name="android_external_rust_wgpu" remote="XOS" />
<project path="external/rust/zune-image" name="android_external_rust_zune-image" remote="XOS" />
<project path="external/rust/zune-image-zune-core" name="android_external_rust_zune-image-zune-core" remote="XOS" />
```

Reference commits in `android_manifest`:

* [f5a3d96f](https://git.halogenos.org/halogenOS/android_manifest/commit/f5a3d96fe0f7f9f64147a5f49bd00c1c37238f95): `external/lucide-icons`
* [db3516e1](https://git.halogenos.org/halogenOS/android_manifest/commit/db3516e1b640b19784db9ca7eda2ddfb48b60e42): `external/rust/prost`
* [26f3e352](https://git.halogenos.org/halogenOS/android_manifest/commit/26f3e3523192661de57bf87352576e7511d6627b): remaining `external/rust/*` crates and `external/rust/android-crates-io`
* [035c2199](https://git.halogenos.org/halogenOS/android_manifest/commit/035c2199f8e4fd5bc51cf8bd110e5012223e8b32): `external/lavashell`
* [d9f51a3f](https://git.halogenos.org/halogenOS/android_manifest/commit/d9f51a3fac5b79b3a3589827c3761d2b9d1cba76): `prebuilts/rust-toolchain/linux-x86` and `linux-musl-x86`
* [794f3126](https://git.halogenos.org/halogenOS/android_manifest/commit/794f31262bf48c08f79dacad12ae85fbf41b8add): `packages/apps/librehup`

## Build and toolchain commits

### `build/soong` (`XOS-17.0`)

* [2653bd640f](https://git.halogenos.org/halogenOS/android_build_soong/commit/2653bd640f7a3cd7cfe65e9fa9c1fdc73a370e26): `rust: update default toolchain version to 1.98.1.p1` (updates `RustDefaultVersion`, `-Z debuginfo-for-profiling`, and `defaultClippyLints` for stock AOSP 17 crates under Rust `1.98.1`)

### `external/rust/android-crates-io` (`XOS-17.0`)

Either pick these commits or track `android_external_rust_android-crates-io`:

* [9e75e3dfe8](https://git.halogenos.org/halogenOS/android_external_rust_android-crates-io/commit/9e75e3dfe81985bdf0d6186bcb519c6b87e3db3f): `Expose device support, features, and visibility on reused crates`
* [8ca347cf51](https://git.halogenos.org/halogenOS/android_external_rust_android-crates-io/commit/8ca347cf5137a7f28b947967d8b20a18e3a1f3b9): `rustix: enable thread feature`
* [ae0cfa01bf](https://git.halogenos.org/halogenOS/android_external_rust_android-crates-io/commit/ae0cfa01bf0fad633f6797dade282e19763a4ab7): `rustix: enable process feature`

### `external/icu` (`XOS-17.0`)

* [17f94cd98c](https://git.halogenos.org/halogenOS/android_external_icu/commit/17f94cd98c60066b52c0cb290a3185da93610e37): `icu: export ppucd.txt as a public filegroup` (`//external/icu:icu_ppucd`)

### `packages/inputmethods/LatinIME` (`XOS-17.0`)

* [9935691dc8](https://git.halogenos.org/halogenOS/android_packages_inputmethods_LatinIME/commit/9935691dc8fee9eafbc5faed9f88f39a02db57d1): `LatinIME: export keyboard layout XML resources as a filegroup` (`//packages/inputmethods/LatinIME:latinime_keyboard_layout_res`)

## Framework, audio, SELinux, and networking commits

### `frameworks/av` (`XOS-17.0`)

Per-app direct audio sink HAL, AudioFlinger ring plumbing, and AudioPolicy routing:

* [873539acb7](https://git.halogenos.org/halogenOS/android_frameworks_av/commit/873539acb7f96016eae181cb80aaceb77380b7b7): `libaudiohal: add app sink module with shared-memory ring outputs`
* [e1505fc8c9](https://git.halogenos.org/halogenOS/android_frameworks_av/commit/e1505fc8c9868b61c8d09d5a3f568c77d1435d57): `audioflinger: expose sink output rings to the audio policy`
* [b1e25f159e](https://git.halogenos.org/halogenOS/android_frameworks_av/commit/b1e25f159e8ee6395287d1f2e0608799eab44b4d): `audio: add per-app direct output flag to AudioMix`
* [68a47b0451](https://git.halogenos.org/halogenOS/android_frameworks_av/commit/68a47b0451b4f413b38154309429f33c285d01b8): `audiopolicy: send app sink device events to the mix owner`
* [c25ebc55d4](https://git.halogenos.org/halogenOS/android_frameworks_av/commit/c25ebc55d4aa9d24f90b287818c50e044637b966): `audiopolicy: route each matched track to its own app sink device`
* [6f62556772](https://git.halogenos.org/halogenOS/android_frameworks_av/commit/6f62556772c66111b6376f73ed7303bfaf8fbdfd): `audio: add app sink device name to AudioMix`
* [c58d195cf5](https://git.halogenos.org/halogenOS/android_frameworks_av/commit/c58d195cf524eb2bf229e2d81317a42f457d7e5e): `audiohal, audioflinger: add closed-ring pacer and closeAppSinkRing`
* [ed06d0839a](https://git.halogenos.org/halogenOS/android_frameworks_av/commit/ed06d0839a7d938896884faae79ef43a38dfbbc1): `audiopolicy: expose named bus device, stream IDs, and drain state for app sinks`

### SELinux policy (`device/custom/sepolicy`, `XOS-17.0`)

* [25d7bdb59e](https://git.halogenos.org/halogenOS/android_device_custom_sepolicy/commit/25d7bdb59e7543ca5febe125ab4aba4df963d8cc): `sepolicy: register custom_car_app_host_broker_service`

Equivalent private sepolicy entries (`service.te` and `service_contexts`):

```text
type custom_car_app_host_broker_service, system_api_service, system_server_service, service_manager_type;
```

```text
custom.car.projection.ICarAppHostBroker u:object_r:custom_car_app_host_broker_service:s0
```

### `frameworks/base` (`XOS-17.0.2`)

The app-sink commits (`346d03ff9d`, `fb22e6c130`, `223ade41fa`) include `core/api/system-current.txt` updates required at build time by `aosp/app/src/aospcustom/kotlin/org/halogenos/librehup/DirectOutputs.kt`. The remaining commits add `CarAppHostBroker`, FGS/location elevation for bound car apps, Output Switcher routing, and virtual-display IME subtype preservation:

* [346d03ff9d](https://git.halogenos.org/halogenOS/android_frameworks_base/commit/346d03ff9d1852d14797a449ac68cbca349149d7): `media: add per-app direct output flag to AudioMix`
* [fb22e6c130](https://git.halogenos.org/halogenOS/android_frameworks_base/commit/fb22e6c130d7576950070ec597191df7d61af392): `media: deliver per-app direct output events to the policy`
* [a8c285886a](https://git.halogenos.org/halogenOS/android_frameworks_base/commit/a8c285886a6c2630655dcbd03da2a93f9c13ca5e): `services: add CarAppHostBroker for automotive projection hosts`
* [004aba49ec](https://git.halogenos.org/halogenOS/android_frameworks_base/commit/004aba49ec19b6af3b6867f7f0b937c5dd006076): `media: avoid fdsan ownership collision when wrapping app sink fd`
* [223ade41fa](https://git.halogenos.org/halogenOS/android_frameworks_base/commit/223ade41fa4a12c927be90d1a88e98231283a8a1): `audio: expose named app sink device, stream callbacks, and becoming-noisy drain`
* [eec72fea5b](https://git.halogenos.org/halogenOS/android_frameworks_base/commit/eec72fea5b6521d9c51fee7aab6b4f45623f48e1): `media: show named app sink devices in the system output switcher`
* [eabb3f6fa0](https://git.halogenos.org/halogenOS/android_frameworks_base/commit/eabb3f6fa0f833d444d7a528e1f1e20dcf07182a): `services: carprojection: elevate bound car app services for FGS and location`
* [553c4af987](https://git.halogenos.org/halogenOS/android_frameworks_base/commit/553c4af9875ba1c03514edbf96a98fc01a8b0b83): `services: inputmethod: preserve default device subtype across virtual device switches`

### `packages/modules/Connectivity` (`XOS-17.0`)

* [a6ec8305cd](https://git.halogenos.org/halogenOS/android_packages_modules_Connectivity/commit/a6ec8305cd18f9704d9503817e731ada4799262c): `ConnectivityService: keep system-protected non-VPN sockets across VPN updates` (prevents non-bypassable VPN updates from closing local Wi-Fi projection sockets)

## Product inclusion

A handheld product makefile can inherit `packages/apps/librehup/aosp/handheld_product.mk` (reference in `product/custom`: [476af00a](https://git.halogenos.org/halogenOS/android_product_custom/commit/476af00a735bd2d64b5cb2efb688d874704234cf)):

```makefile
$(call inherit-product, packages/apps/librehup/aosp/handheld_product.mk)
```

`PRODUCT_PACKAGES += librehup` pulls in the product APK, `aosp/preinstall/privapp-permissions.xml`, `default-permissions-librehup.xml`, and `LibrehupProjectionRoleOverlay` automatically via `packages/apps/librehup/Android.bp`. The app does not require an extra release signing key.

## Updates and help

Later integration commits across `XOS-17.0` repositories include the `Category: librehup` trailer (`git log --grep="Category: librehup"`).

For integration issues, open an issue on the [issue tracker](https://github.com/halogenOS/issue-tracker/issues).
