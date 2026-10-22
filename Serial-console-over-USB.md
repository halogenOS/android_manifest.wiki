A phone that hangs early in boot, before adbd starts, can still be reached through a USB serial port. The kernel log and
a shell go to a CDC ACM port that the phone sets up during `on init`, and the host reads it as `/dev/ttyACM0`. Use it in
eng builds only.

## Kernel

Enable the ACM function of the configfs gadget and the console on its port:

```
CONFIG_USB_CONFIGFS_ACM=y
CONFIG_U_SERIAL_CONSOLE=y
```

Add to the kernel command line, for eng builds only:

```makefile
ifeq ($(TARGET_BUILD_VARIANT),eng)
BOARD_KERNEL_CMDLINE += console=ttyGS0,115200n8 androidboot.console=ttyGS0
endif
```

`console=` sends the kernel log, and with it init's log, to the port. `androidboot.console=` makes init run its
`console` shell there.

## Init script

The port exists only once a gadget with the ACM function is bound to the USB controller. Install this script to
`/vendor/etc/init` in eng builds (for example as a `prebuilt_etc` module in `PRODUCT_PACKAGES_ENG`). Recovery does not
read it, so adb in recovery keeps working.

```
on init
    mkdir /config/usb_gadget/g1 0770
    write /config/usb_gadget/g1/idVendor 0x1d6b
    write /config/usb_gadget/g1/idProduct 0x0104
    mkdir /config/usb_gadget/g1/strings/0x409 0770
    write /config/usb_gadget/g1/strings/0x409/serialnumber ${ro.serialno}
    write /config/usb_gadget/g1/strings/0x409/product "serial console"
    mkdir /config/usb_gadget/g1/functions/acm.console
    mkdir /config/usb_gadget/g1/configs/b.1 0770
    symlink /config/usb_gadget/g1/functions/acm.console /config/usb_gadget/g1/configs/b.1/f1
    wait /sys/class/udc/${ro.boot.usbcontroller} 10
    write /config/usb_gadget/g1/UDC ${ro.boot.usbcontroller}
    wait /dev/ttyGS0 5
    start console
```

`ro.boot.usbcontroller` comes from `androidboot.usbcontroller=` on the kernel command line. `start console` starts the
shell again, because init tried it before the port existed. Vendor scripts run as `vendor_init`, which may not look at
`console_device` nodes, so the `wait` always runs its full five seconds and logs denials; that delay is what gives
ueventd time to create the node.

The shell runs in the `shell` domain, which may use `console_device`. Label the port in the vendor `file_contexts`:

```
/dev/ttyGS[0-9]*    u:object_r:console_device:s0
```

## Host

Opening the port needs the `dialout` group, or for one session:

```bash
sudo setfacl -m u:$USER:rw /dev/ttyACM0
```

Interactive:

```bash
picocom -b 115200 /dev/ttyACM0
```

Logging only:

```bash
stty -F /dev/ttyACM0 raw -echo
cat /dev/ttyACM0 >> serial.log
```

The `-echo` matters: with echo on, the host sends every received line back to the phone's shell.

## Limits

- Until the host opens the port, the kernel keeps only 8 KB of console output. Start reading before the phone boots, so
  init's early lines are not lost.
- The USB configuration at `zygote-start` replaces the gadget, so the port disappears there. A port that stays means the
  boot hangs before `zygote-start`.
- The shell runs as `shell`. `dmesg` is closed to it, while `logcat -d -b all` and `getprop` work.
