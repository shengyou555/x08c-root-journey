# Root Process

## 1. Scope and environment

Target:

- Xiaomi X08C smart speaker
- Android 9, API 28
- 32-bit ARM, `armeabi-v7a`
- MediaTek MT8167-class platform
- A/B boot, system, and vendor slots

Host setup:

- Windows host with a VMware guest
- USB passthrough from the physical machine to the VM
- UsbDk runtime
- Python 3.12
- mtkclient
- Android platform-tools / ADB

The first requirement was making the device visible to the VM. The Windows host
could enumerate the speaker while the guest only saw VMware virtual USB
controllers. The device had to be connected to the guest as a removable USB
device before any BROM operation could work.

## 2. Platform reconnaissance

BROM enumeration identified an MT8167/MT8516/MT8362-family target. The security
state showed several protections active:

- SBC enabled
- DAA enabled
- Memory read authentication enabled
- Memory write authentication enabled
- A protected command was blocked

mtkclient selected the MT8167 payload, performed the BROM handshake, disabled
the watchdog, uploaded the stage-1 loader, accepted the DA extension, and brought
up eMMC access.

This step was repeated many times during the project. Two recurring failure
modes were an incomplete handshake and a stale DA state file.

## 3. Bootloader security configuration

The device security configuration was unlocked with the mtkclient `seccfg`
operation using the matching preloader.

The first attempt reported a successful security-configuration write. A later
attempt reported that the device was already unlocked. This eliminated the
earlier lock state as the blocker but did not by itself provide Android root.

Before modifying boot-sensitive partitions, local backup hashes were verified.
The recovery plan depended on exact boot images, not on regenerated or
unverified copies.

## 4. ADB and boot experiments

The stock behavior exposed the classic `orange state` warning and did not
immediately provide stable root ADB.

Several stages were tested:

- Stock or userdebug boot verification
- ADB-enabled boot variants
- Root-service deployment from the init domain
- A Magisk-oriented experiment
- System build property changes
- Final ADB boot image revision

The successful approach used a coherent userdebug system/vendor pair and an
ADB-specific boot image. It did not copy a kernel from another build.

The final boot image:

- Preserved the original kernel byte-for-byte
- Added permissive boot behavior
- Disabled verity mode in the boot command line
- Configured ADB as the USB function
- Used the expected Android 9 userdebug/dev-keys environment

## 5. Root service

Two layers were deployed:

### Init-domain root service

A service named `xroot` was inserted into `/init.rc` on both system slots.

The service used:

- `class late_start`
- `user root`
- `group root`
- A compatible SELinux domain
- A command queue under `/data/local/tmp`

The first attempt used `u:r:su:s0`, which was not sufficient on this init
configuration. The block was changed to an init-compatible domain and finally
to the shell-compatible domain used by the tested firmware.

### Localhost root channel

The service started a loop that consumed a root command file and wrote results
to a separate output file. A localhost-only TCP shell was also used as a
secondary command channel.

Only loopback access was intended. Do not expose a root command listener to the
LAN or internet.

## 6. System property changes

The system slot property blocks were patched to support a development build:

- `ro.debuggable=1`
- ADB security disabled for the test environment
- USB configuration set to ADB
- Developer settings enabled
- USB debugging enabled

Both A and B system slots were patched. Each changed ext4 logical block was
written through the DA layer and read back for byte-level verification.

## 7. Full A/B flash

The final image set contained:

| Component | Target |
|---|---|
| boot | boot_a and boot_b |
| system | system_a and system_b |
| vendor | vendor_a and vendor_b |

The first system write was extremely slow and was interrupted by host/device
instability. Instead of erasing and restarting, a resume payload wrote the
remaining system range and verified the head, resume point, and tail.

The vendor write then completed on both slots.

Final published image hashes:

```text
boot_mod_v5.img
7C22FE1E86D16B9C8AD1FEFA70E136D0E4C564E82F5DF9F4759892ED08106070

system_mod_v1.img
B84FBDC54F5287D3EA999A877A521E5B5D5FCD5F4C726CFE31B543CC194E00D1

vendor_mod_v1.img
305656912731E732F60A3DBBEB4B388EF4D39D98F868720FBCA2AAE10273AA67
```

The final ADB boot image was written to both boot slots and independently
verified by the flash log.

## 8. Final validation

The final cold boot produced a working desktop and reached normal system
services. Validation included:

- ADB device enumerated as an X08C
- `adb shell` returned `uid=0(root)`
- SELinux process context was `u:r:su:s0`
- SELinux could be switched to permissive
- Developer options were enabled
- USB debugging remained enabled
- MicoLauncher and native voice services were still present

The root process was therefore complete, but the device remained a coherent
Android speaker rather than a stripped or unbootable test board.
