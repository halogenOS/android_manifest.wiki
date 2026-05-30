> [!NOTE]
> Sandboxed Google Play is a set of features developed by the GrapheneOS developers and contributors, and it holds absolutely no affiliation with halogenOS. This is not an official endorsement or a definitive manual, but rather a simple integration guide for those who would rather not scavenge countless repositories for commits.

## Guide

To integrate Sandboxed Google Play, first determine which branch you need. For example, if you want to integrate it for `android-16.0.0_r1`, use the branch `android-16-sandboxedplay`. Quarterly Platform Releases (QPRs) are denoted accordingly, such as `android-16-qpr2-sandboxedplay`. We will always base off the first tag of the release so that you can merge it without thinking too much about it.

You'll need to either merge following repositories or pick commits committed by us:

* https://git.halogenos.org/halogenOS/android_art
* https://git.halogenos.org/halogenOS/android_bionic
* https://git.halogenos.org/halogenOS/android_build_make
* https://git.halogenos.org/halogenOS/android_frameworks_base
* https://git.halogenos.org/halogenOS/android_frameworks_native
* https://git.halogenos.org/halogenOS/android_frameworks_opt_telephony
* https://git.halogenos.org/halogenOS/android_libcore
* https://git.halogenos.org/halogenOS/android_packages_apps_Settings
* https://git.halogenos.org/halogenOS/android_packages_modules_AppSearch
* https://git.halogenos.org/halogenOS/android_packages_modules_Bluetooth
* https://git.halogenos.org/halogenOS/android_packages_modules_ConfigInfrastructure
* https://git.halogenos.org/halogenOS/android_packages_modules_Connectivity
* https://git.halogenos.org/halogenOS/android_packages_modules_Nfc
* https://git.halogenos.org/halogenOS/android_packages_modules_Permission
* https://git.halogenos.org/halogenOS/android_packages_modules_StatsD
* https://git.halogenos.org/halogenOS/android_packages_modules_Wifi
* https://git.halogenos.org/halogenOS/android_packages_providers_DownloadProvider
* https://git.halogenos.org/halogenOS/android_packages_providers_TelephonyProvider
* https://git.halogenos.org/halogenOS/android_system_core
* https://git.halogenos.org/halogenOS/android_system_sepolicy
* https://git.halogenos.org/halogenOS/android_system_tools_aidl
* https://git.halogenos.org/halogenOS/android_tools_metalava

Then, you'll need to either pick following commits or apply the changes manually:

* https://git.halogenos.org/halogenOS/android_product_halogenOS/-/commit/bcf133c5ab4bf1ed64e9f6dc16a2c1396a5be359

Finally, you'll need to track the following repositories. These are tracked directly from GrapheneOS upstream (you can find the upstream in the XML as well and the branch is specified after the pound sign `#`):

* `external/AppCompatConfig`
* `external/GmsCompatConfig`
* `packages/apps/AppCompatConfig`
* `packages/apps/GmsCompat`

This was done in the following manifest commit:

* https://git.halogenos.org/halogenOS/android_manifest/-/commit/ea05a5b008b9dd3fce7da9530144a1c0ead8f01c

### Recommended commits

These commits are not necessary but recommended:

* https://git.halogenos.org/halogenOS/android_product_halogenOS/-/commit/b87fbc902a84b938520735cca1c8561fcb2d8b82

## Updating

We will do our best to keep the latest `*-sandboxedplay` branch updated. This means you'll have to perform regular picks or merges to stay up to date.

## Need help?

If you're having issues, please create an issue on our [issue tracker](https://github.com/halogenOS/issue-tracker/issues).