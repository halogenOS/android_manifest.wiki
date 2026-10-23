# Bringing up a device on XOS 17.0

Use this page to configure a device tree and diagnose a build that does not boot.
[Porting from other ROMs](Porting-from-other-ROMs) describes the porting steps of earlier XOS versions. On XOS 17.0,
name the product as described under [Product](#product).

## Product

- Name the product makefile `<device>.mk`, and set `PRODUCT_NAME := <device>` in it. The lunch target is
  `<device>-cp2a-<variant>`.
- To report the fingerprint of the stock firmware, set `BUILD_FINGERPRINT` and `BUILD_SYSTEM_FINGERPRINT` in the product
  makefile. A `BuildFingerprint=` entry in `PRODUCT_BUILD_PROP_OVERRIDES` changes only the `build.prop` files. It
  changes neither `ro.system.build.fingerprint` nor the fingerprint in vbmeta.

## Board

- On Qualcomm, set `BOARD_USES_QCOM_HARDWARE := true` and `TARGET_BOARD_PLATFORM`. If `BOARD_USES_QCOM_HARDWARE` is
  unset, the build skips the Qualcomm board configuration in the ROM and does not report the omission.
- To replace a platform module, such as an AOSP service with a blob, set the Soong property `replaces` on the
  replacement to `//<directory>:<name>`. Soong excludes the replaced module and resolves its name to the replacement.
  Install both modules into the same partition.

## Kernel

Use the Soong kernel module types documented in `build/custom/README.md`. Choose one configuration method: set the
`TARGET_KERNEL_*` variables, or define a `kernel_build` module and set `BOARD_KERNEL_BUILD_MODULE` to its name. Do not
combine the two methods.

- Build a kernel that supports clang and `LLVM=1`. If kbuild does not support `LLVM=1`, it fails late with a missing
  tool.
- Disable `CONFIG_MODULE_SIG` in the kernel configuration.
- Sync the kernel source as a git checkout with at least one commit.
- Get `dtbo.img` from the kernel build, and set `BOARD_DTBOIMG_PARTITION_SIZE`. Remove `BOARD_PREBUILT_DTBOIMAGE`
  because setting it stops the build.
- Add each `kernel_partition_modules` module to `PRODUCT_PACKAGES`. An unlisted module installs nothing.
- For a user build, configure a kernel built from source.
- On Qualcomm, add an empty `Android.mk` at the top of the kernel repository. Kati then skips the `Android.mk` files in
  the techpack drivers, and the kernel build builds those drivers.

## Legacy ION (Qualcomm)

A device that needs legacy ION stays at the boot logo without adb. The log contains `QISL: Listener registration failed`
from qseecomd, a keymaster abort with `QSEECom_start_app failed`, and init stuck in `exec vdc cryptfs mountFstab`.

For those symptoms, set `$(call soong_config_set_bool,libion,legacy_impl,true)` and include
`device/lineage/sepolicy/libion/sepolicy.mk` in the board configuration. On the built image, check that the 64-bit
`libion.so` in the vendor partition contains the string `/dev/ion`.

## Kernels older than 5.10

The network BPF loader stops on kernels older than 5.10 and logs `Android 25Q4 requires kernel 5.10.`. Init then waits
for the loader.

If the kernel contains the needed BPF backports, set `ro.bpf.kver_override` in the device tree to a version of 5.10 or
newer. The property changes the version check, but the kernel verifier still has to accept each BPF program.

## Signing

The regular build uses the test keys. The signing run that follows it uses the release keys in `KEYS_DIR`, an absolute
path to a directory outside the source tree, or the test keys when `KEYS_DIR` is not set. Add a key for every APEX built
from source.

`generateMissingKeys` creates the keys missing from `KEYS_DIR`, with the certificate subject in `KEYS_SUBJECT`, such as
`/C=US/O=Example/CN=Example`. Neither variable has a default. Export both before running it, for example from
`local.conf` at the top of the source tree.

## When it does not boot

- If the phone stays at the boot logo without adb, it has not reached `zygote-start`. APEX activation must finish before
  adbd starts. On Qualcomm, the USB gadget comes up on `zygote-start`.
- Inspect the init log for an unfinished wait. Before `zygote-start`, init waits without a timeout for properties such
  as `apexd.status`, `keystore.module_hash.sent` and `bpf.progs_loaded`, and for `exec` calls of `vdc`. When a wait
  ends, init logs `Wait for property '<name>=<value>' took ...`.
- On a recovery-as-boot device, start the recovery of the hung slot from the bootloader. If recovery starts, the kernel
  and first-stage init work; investigate second-stage init.
- Use the [serial console over USB](Serial-console-over-USB) to read the kernel log and init log when a build hangs
  before adbd. It also provides a shell on an eng build.
- Before using ramoops, restart through the bootloader and check that the pstore memory survives the restart.
