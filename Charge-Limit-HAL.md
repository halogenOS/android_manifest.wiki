# Charge Limit HAL

The charge limit HAL sets the charger so the battery stays at the level the user chose, or inside a band that starts
at that level. The framework reads the settings and publishes a target through a flow. The device HAL receives the
target and controls the charger hardware so the battery stays at that level or inside that band.

The framework side is in `frameworks/base/services/charging` and requires no device work. A maintainer writes only
the HAL, its init service, its VINTF fragment and its SELinux policy.

## Part 1: Making the HAL for a New Device

### Interface

The interface is `custom.hardware.health.charging.IChargeLimit` (version 2, frozen). It has one method:

```aidl
void attach(IChargeLimitFlow flow);
```

The system calls `attach` once the HAL registers, and again after every restart of the HAL. The HAL calls
`flow.collect(collector)` with a collector. The system calls `collector.emit(target)` with the current target first,
then again on each change. A null target means the HAL returns to normal charging.

`ChargeLimitTarget` has two fields:

- `levelPercent`: the limit, from 1 to 99.
- `variationPercent`: the width of the band above the limit, from 0 to 100 minus `levelPercent`. The battery stays
  between `levelPercent` and `levelPercent` plus `variationPercent`. With a limit of 60 and a variation of 2, the
  battery stays between 60 and 62 %. A variation of 0 means the battery stays at the limit.

Version 2 added `variationPercent`. A version 1 HAL skips the field, so the target is the limit alone. That limit lies
inside the band.

### Build file

Create a `rust_binary` in the device tree. The binary installs into `vendor/bin/hw` and depends on the AIDL library
`custom.hardware.health.charging-V2-rust`. Add `libbinder_rs` for the binder runtime.

```
rust_binary {
    name: "custom.hardware.health.charging-service.<device>",
    relative_install_path: "hw",
    vendor: true,
    init_rc: ["custom.hardware.health.charging-service.<device>.rc"],
    vintf_fragments: ["custom.hardware.health.charging-service.<device>.xml"],
    crate_root: "src/main.rs",
    srcs: ["src/*.rs"],
    rustlibs: [
        "custom.hardware.health.charging-V2-rust",
        "libbinder_rs",
    ],
}
```

Add other crates as the implementation needs them (async runtime, uevent listener, logging).

### VINTF fragment

Declare the HAL in a manifest fragment so the framework discovers it.

```xml
<manifest version="1.0" type="device">
    <hal format="aidl">
        <name>custom.hardware.health.charging</name>
        <version>2</version>
        <fqname>IChargeLimit/default</fqname>
    </hal>
</manifest>
```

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

If the HAL listens for kernel uevents, allow the netlink socket:

```
allow hal_custom_hardware_health_charging_default self:netlink_kobject_uevent_socket create_socket_perms_no_ioctl;
```

### Implementing the service

Register the binder service with the descriptor `custom.hardware.health.charging.IChargeLimit/default`, then start
the binder thread pool.

The `attach` implementation stores the flow and calls `flow.collect(collector)`. The collector receives each emitted
target. The rules for the collector:

- A null target means normal charging. Return the hardware to whatever state it has without a limit.
- Use only the latest target. Earlier targets are superseded.
- Monitor the flow binder for death (`link_to_death`). When the framework process dies, the HAL returns to normal
  charging.
- The system sends the band. The HAL sets how the battery moves between the limit and the top of the band. It can
  charge to the top and then allow the battery to fall back to the limit, or rest at one level inside the band for as
  long as the hardware allows. Both paths stay within the target.
- Read a variation outside 0 to 100 minus the limit as 0.
- With a variation of 0, the band is the limit alone. The HAL applies its own margins around it: a hold mode (power the
  phone without charging and without draining) and a drain mode when the battery is above the limit. How wide the
  margins are and which driver nodes implement each mode depend on the hardware.

The controller reacts to two events: a new target from the flow, and a hardware change (a power supply uevent). On each
event it reads the battery level, compares it to the band of the target and sets the charger to charge, hold or drain.
When the process exits, it restores normal charging.

The controller limits every input the device has, cable and wireless alike. On a wireless pad, drain stops the inflow
while the receiver keeps its link to the pad. The controller never ends the Qi power transfer, because some pads
restart only after the phone is lifted off the surface. A limit built on ending the transfer can leave the phone
draining below the target with no way to resume.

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

The old HAL exposed its hardware access through Soong config variables. In the new HAL, that logic moves into the Rust
service.

- `charging_control_charging_path`: the sysfs node that enables or disables charging. In the new HAL, the service
  reads and writes this node directly in Rust.
- `charging_control_supports_toggle` / `charging_control_supports_bypass`: the old HAL toggled charging on or off and
  optionally bypassed the battery. The new HAL does the same through its charge/hold/drain modes, chosen by comparing
  the battery level to the target.
- `charging_control_supports_limit` / `charging_control_limit_start_path` / `charging_control_limit_stop_path`: the
  old HAL wrote start and stop levels to sysfs. In the new HAL, the service computes when to charge and when to stop
  from the target level and its variation.
- `charging_control_supports_deadline` / `charging_control_deadline_path`: deadline-based control is outside the scope
  of the charge limit interface, which works with battery levels only.

After removing the old HAL, follow Part 1 to write the new one. The device-specific sysfs paths that the Soong
config variables named go into the Rust service.
