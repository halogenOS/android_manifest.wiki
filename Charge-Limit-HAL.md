# Charge Limit HAL

The charge limit HAL sets the charger so the battery stays at the level the user chose, or inside a band that starts
at that level. The framework reads the settings and publishes a target through a flow. The device HAL receives the
target and controls the charger hardware so the battery stays at that level or inside that band.

The framework side is in `frameworks/base/services/charging` and requires no device work. It also collects the mode
the HAL applied, which the battery icon shows. A maintainer writes only the HAL, its init service and its SELinux
policy.

## Part 1: Making the HAL for a New Device

### Interface

The interface is `custom.hardware.health.charging.IChargeLimit` (version 3, frozen). It has two methods:

```aidl
void attach(IChargeLimitFlow flow);
IChargeModeFlow getModeFlow();
```

The system calls `attach` once the HAL registers, and again after every restart of the HAL. The HAL calls
`flow.collect(collector)` with a collector. The system calls `collector.emit(target)` with the current target first,
then again on each change. A null target means the HAL returns to normal charging.

`ChargeLimitTarget` has two fields:

- `levelPercent`: the limit, from 1 to 99.
- `variationPercent`: the width of the band above the limit, from 0 to 100 minus `levelPercent`. The battery stays
  between `levelPercent` and `levelPercent` plus `variationPercent`. With a limit of 60 and a variation of 2, the
  battery stays between 60 and 62 %. A variation of 0 means the battery stays at the limit.

`getModeFlow` returns the flow of the modes the HAL set the charger to. The system calls `collect(collector)` on it
after each registration of the HAL. The HAL calls `collector.emit(report)` with the current mode first, then again on
each change. Each `collect` replaces the collector of the call before. `ChargeModeReport` has two fields:

- `mode`: `CHARGE`, `HOLD` or `DRAIN`.
- `chargerPresent`: in `DRAIN`, whether a cable or pad is connected. It is false in the other modes, and where the
  device cannot read it.

A null report means the mode is unknown: the HAL has not set the charger yet, or setting it failed.

Version 2 added `variationPercent`. A version 1 HAL skips the field, so the target is the limit alone. That limit lies
inside the band. Version 3 added `getModeFlow`. The system collects modes only from a version 3 HAL, and the battery
icon shows the stock state with an older one. `libcharge_limit_hal` implements version 3.

### Build file

Create a `rust_binary` in the device tree. The binary installs into `vendor/bin/hw` and depends on
`libcharge_limit_hal`, the library that runs the service.

```
rust_binary {
    name: "custom.hardware.health.charging-service.<device>",
    relative_install_path: "hw",
    vendor: true,
    init_rc: ["custom.hardware.health.charging-service.<device>.rc"],
    vintf_fragment_modules: ["custom.hardware.health.charging-service.xml"],
    crate_root: "src/main.rs",
    srcs: ["src/*.rs"],
    rustlibs: ["libcharge_limit_hal"],
}
```

### VINTF fragment

`libcharge_limit_hal` has a manifest fragment that declares the HAL, so the framework discovers it. The fragment is the
`vintf_fragment` module `custom.hardware.health.charging-service.xml` next to the library. It declares the AIDL version
the library links. The binary lists it in `vintf_fragment_modules`, as in the build file above.

### Init service

Start the HAL as a `hal`-class service under a vendor user of its own, so it can write only the charger nodes and
nothing else that a shared user such as `system` owns.

Declare the user in the `config.fs` of the device tree (`TARGET_FS_CONFIG_GEN`), with a free value in the vendor
range 2900 to 2999:

```
[AID_VENDOR_CHARGE_LIMIT]
value:<free value>
```

```
service vendor.charge-limit-<device> /vendor/bin/hw/custom.hardware.health.charging-service.<device>
    class hal
    user vendor_charge_limit
    group vendor_charge_limit
```

Kernel drivers create the charger nodes owned by root. Give the group write access with ueventd rules in the device
tree:

```
/sys/class/power_supply/<supply>  <node>  0660  system  vendor_charge_limit
```

### Product makefile

Add the binary name to `PRODUCT_PACKAGES` in the device makefile.

```makefile
PRODUCT_PACKAGES += \
    custom.hardware.health.charging-service.<device>
```

### SELinux policy

The shared policy in `device/custom/sepolicy/common` already declares the attribute, the service type, the service
context and the binder rules. A device adds only the domain file and the file context.

**Device domain** (`sepolicy/vendor/hal_custom_hardware_health_charging_default.te`):

```
type hal_custom_hardware_health_charging_default, domain;
hal_server_domain(hal_custom_hardware_health_charging_default, hal_custom_hardware_health_charging)

type hal_custom_hardware_health_charging_default_exec, exec_type, vendor_file_type, file_type;
init_daemon_domain(hal_custom_hardware_health_charging_default)

binder_call(hal_custom_hardware_health_charging_default, servicemanager)
```

Add allow rules for every sysfs node the HAL reads or writes. The HAL needs at least the battery capacity and the
charger control node of the hardware.

**File context** (`sepolicy/vendor/file_contexts`):

```
/vendor/bin/hw/custom\.hardware\.health\.charging-service\.<device>    u:object_r:hal_custom_hardware_health_charging_default_exec:s0
```

The library listens for kernel uevents. Allow the netlink socket:

```
allow hal_custom_hardware_health_charging_default self:netlink_kobject_uevent_socket create_socket_perms_no_ioctl;
```

### Implementing the charger

The library `libcharge_limit_hal` in `hardware/custom/interfaces/health/charging/aidl/default` registers the service and
collects the targets emitted by the flow. It follows the battery level through power supply uevents and returns to
normal charging when the HAL stops. The library reads the battery level from `/sys/class/power_supply/battery/capacity`.
The device must expose its battery power supply as `battery`. The device implements `charge_limit_hal::Charger` and
calls `serve` with it:

```rust
pub trait Charger {
    fn set(&mut self, mode: ChargeMode, reason: &SetReason) -> Result<AppliedMode, Error>;

    fn interval_to_set_again(&self, applied: AppliedMode) -> Option<Duration> {
        None
    }
}
```

```rust
fn main() -> ExitCode {
    charge_limit_hal::serve(DeviceCharger::new())
}
```

The library calls `set` on each new target, each power supply uevent and when the interval from
`interval_to_set_again` elapses. When the HAL stops, it calls `set` with `ChargeMode::Charge`. `reason` is
`SetReason::Target` for a new target, at the start and at the stop of the HAL. It is `SetReason::PowerSupply` with the
name of the supply for a power supply uevent, and `SetReason::UnknownPowerSupply` when the kernel dropped uevents or a
uevent came without a supply name. It is `SetReason::AskedToSetAgain` when that interval has passed. The modes:

- `Charge`: the charger charges the battery.
- `Hold`: the charger powers the phone without charging the battery.
- `Drain`: the phone runs on battery while the charger is plugged in.

The library sets `Drain` above the band and `Hold` at its top. Below the top, the library sets `Charge` when the battery
is at the bottom of the band or lower, or when the last mode was `Charge`. The last mode is `Charge` after the battery
drops to the bottom, at the start of the HAL and when a target replaces normal charging. Otherwise the library sets
`Hold`. The battery stays at the top and charges again from the bottom. The charger switches less often than it would
for a single level. With a variation of 0, the library sets `Charge` below the limit, `Hold` at it and `Drain` above it.

Which driver nodes implement each mode depends on the hardware. `charge_limit_hal::sysfs` has `Attribute` for nodes with
a numeric value and `Switch` for nodes with a 0-or-1 value. `Switch::set` writes only when the value changes. When a
node fails, `set` returns the error, and the next power supply uevent calls `set` again, with the reason from that
uevent. The library also calls `set` again after the interval from `interval_to_set_again`. The library then reports
the mode as unknown until a call succeeds. To log an `Error`, `charge_limit_hal::describe(&error)` returns its text
followed by every error that caused it.

`set` returns the mode the hardware followed, and the library publishes it through the mode flow. It can differ from
`mode`, for example `Hold` where the charger cannot drain. `AppliedMode` is `Charge`, `Hold` or
`Drain { charger_present }`:

- `charger_present` is true while a cable or pad is connected, also when the charger switched off the input it is
  connected to. The battery broadcast then reports the phone as unplugged, and the battery icon reads the charger from
  this field.
- It is false where the device cannot read it, such as a cable on an input that is switched off and reports no
  presence.

`AppliedMode::from(mode)` returns the mode as followed, with `charger_present` false in `Drain`. A device that reads
whether a charger is connected builds `Drain` itself.

`interval_to_set_again` is for charger changes that no power supply uevent reports. It returns the interval between
repeated calls of `set` while the mode is `applied`, or `None` by default. The library calls it after each successful
call of `set` and uses the returned interval until a later call returns a different one, including across calls of
`set` for other reasons and calls that fail. A device that does not implement it gets calls only for targets and
uevents.

The charger limits every input of the device, cable and wireless alike. On a wireless pad, drain stops the inflow while
the receiver still has its link to the pad. Some pads restart the Qi power transfer only after the phone is lifted off
the surface. A charger that switches off the receiver must read whether the link survived, and use `Hold` when it did
not, returning `AppliedMode::Hold` then. Otherwise the phone can keep draining below the target with no way to resume.

## Part 2: Porting from the LineageOS Charging Control HAL

The LineageOS HAL is `vendor.lineage.health.IChargingControl`. It uses a different model: the framework calls
`setChargingEnabled`, `setChargingLimit` or `setChargingDeadline` on every change, and the HAL writes to sysfs once
per call. The device configures sysfs paths and supported modes through Soong config variables in the `lineage_health`
namespace.

The new HAL replaces that call-per-change model with a flow. The HAL subscribes to targets and manages the hardware
continuously instead of writing a node once.

### Removing the old HAL

1. Remove `vendor.lineage.health-service.default` from `PRODUCT_PACKAGES`.
2. Remove the VINTF fragment that declares `vendor.lineage.health`.
3. Remove the Soong config variables the device set for the `lineage_health` namespace. These are calls like
   `$(call soong_config_set, lineage_health, charging_control_charging_path, ...)` or
   `$(call soong_config_set_bool, lineage_health, charging_control_supports_toggle, true)` in the device makefile.
4. Remove the rules the device added for the `hal_lineage_health_default` domain, such as allow rules and file
   contexts for its sysfs nodes.

### Mapping old configuration to the new HAL

The old HAL exposed its hardware access through Soong config variables. In the new HAL, the library compares the battery
level with the target, and the `Charger` implemented by the device maps the three modes to driver nodes.

- `charging_control_charging_path`: the sysfs node that enables or disables charging. In the new HAL, the charger of the
  device reads and writes this node.
- `charging_control_supports_toggle` / `charging_control_supports_bypass`: the old HAL toggled charging on or off and
  optionally bypassed the battery. The new HAL does the same through its charge/hold/drain modes, chosen by comparing
  the battery level to the target.
- `charging_control_supports_limit` / `charging_control_limit_start_path` / `charging_control_limit_stop_path`: the old
  HAL wrote start and stop levels to sysfs. In the new HAL, the library compares the battery level with the target and
  sets the charger to `Charge`, `Hold` or `Drain`.
- `charging_control_supports_deadline` / `charging_control_deadline_path`: deadline-based control is outside the scope
  of the charge limit interface, which works with battery levels only.

After removing the old HAL, follow Part 1 to write the new one. The device-specific sysfs paths from the Soong config
variables go into the `Charger` implementation, which returns the applied mode from each call of `set`.
