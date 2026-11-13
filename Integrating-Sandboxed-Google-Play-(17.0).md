> [!NOTE]
> Sandboxed Google Play is a set of features developed by the GrapheneOS developers and contributors, and it holds absolutely no affiliation with halogenOS. This is not an official endorsement or a definitive manual, but rather a simple integration guide for those who would rather not scavenge countless repositories for commits.

## Guide

To integrate Sandboxed Google Play, first determine which branch you need. For example, if you want to integrate it
for `android-17.0.0_r1`, use the branch `android-17-sandboxedplay`. We base the branch on the first tag of the
release so that you can merge it into your tree.

You need to either merge the following repositories or pick commits from them:

* https://github.com/halogenOS/android_art
* https://github.com/halogenOS/android_bionic
* https://github.com/halogenOS/android_build_make
* https://github.com/halogenOS/android_frameworks_base
* https://github.com/halogenOS/android_frameworks_native
* https://github.com/halogenOS/android_frameworks_opt_telephony
* https://github.com/halogenOS/android_libcore
* https://github.com/halogenOS/android_packages_apps_Settings
* https://github.com/halogenOS/android_packages_modules_AppSearch
* https://github.com/halogenOS/android_packages_modules_Bluetooth
* https://github.com/halogenOS/android_packages_modules_ConfigInfrastructure
* https://github.com/halogenOS/android_packages_modules_Connectivity
* https://github.com/halogenOS/android_packages_modules_Nfc
* https://github.com/halogenOS/android_packages_modules_Permission
* https://github.com/halogenOS/android_packages_modules_StatsD
* https://github.com/halogenOS/android_packages_providers_DownloadProvider
* https://github.com/halogenOS/android_packages_providers_TelephonyProvider
* https://github.com/halogenOS/android_system_sepolicy
* https://github.com/halogenOS/android_system_tools_aidl

The GmsCompat library is signed with its own key called `gmscompat_lib`. Your build needs that key next to the other
release keys. The commit below adds `gmscompat_lib` to the list of keys created by `generate_missing_keys.sh`:

* https://github.com/halogenOS/android_external_xos/commit/c380e907e7856bd9bd57ecf2f1f9f32dcdcb4a0e

Finally, you need to track the following repositories. These are tracked directly from GrapheneOS upstream. You can
find the upstream and branch in the manifest XML after the pound sign `#`:

* `external/AppCompatConfig`
* `external/GmsCompatConfig`
* `packages/apps/AppCompatConfig`
* `packages/apps/GmsCompat`

These repositories were tracked in the following manifest commit:

* https://github.com/halogenOS/android_manifest/commit/6cd18d0b8b889643fad08b30f68cffea19c7deff

## Updating

We do our best to keep the latest `*-sandboxedplay` branch updated. You have to perform regular picks or merges to
stay up to date.

## Need help?

If you are having issues, please create an issue on our [issue tracker](https://github.com/halogenOS/issue-tracker/issues).
