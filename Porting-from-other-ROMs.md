If another ROM with the same or similar Android version as XOS is already available for your device, you can port halogenOS for it.

The first and most basic steps to do that is renaming ROM-named files like for example `cm.mk`, `tesla.mk`, `lineage.mk`, `omni.mk` ... to `XOS.mk`. Then you have to adjust the things inside that file.

Usually you change the ROM name to XOS, so `omni_`, `cm_`, ... becomes `XOS_`.

If you see a line like this:

`$(call inherit-product, vendor/cm/config/common_full_phone.mk)`

You have to change that to

`$(call inherit-product, vendor/xos/config/common.mk)`

Furthermore, make sure to rename the `*.dependencies` file to `XOS.dependencies` accordingly.

Here are examples:
https://github.com/halogenOS/android_device_oneplus_oneplus2/blob/XOS-7.1/XOS.mk

https://github.com/halogenOS/android_device_oneplus_oneplus2/blob/XOS-7.1/XOS.dependencies

**Important:** If you want your device to become official and if you are sure that you can maintain the device, contact one of the lead developers for assistance.