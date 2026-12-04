# Problems and Solutions

## USB device not visible inside VMware

Symptoms:

- The speaker charged or booted.
- The host heard the USB connection sound.
- The VM still showed an empty ADB device list.

Observations:

- Windows inside the VM only listed VMware virtual USB controllers.
- No Xiaomi or MediaTek USB device instance was present until passthrough was
  completed.

Resolution:

- Use a data-capable cable.
- Attach the actual USB device to the VM through the VMware removable-device
  menu.
- Replug while the VM window is active.
- Restart ADB after the device appears.
- Confirm the expected Xiaomi or MediaTek USB vendor ID before attempting a
  flash.

## BROM handshake failures

Symptoms:

- Repeating `Handshake failed` messages.
- The port appeared and disappeared.
- A stale DA state caused fallback attempts to fail immediately.

Resolution:

- Power-cycle the speaker and re-enter BROM.
- Reconnect USB after the power state change.
- Remove stale mtkclient DA state.
- Keep UsbDk healthy.
- Allow the fallback backend when the default backend reports access denied.
- Use the matching preloader for operations that require it.

The exact BROM button timing was sensitive. Releasing the buttons too early or
powering the USB connector before the DC connector produced inconsistent
results.

## `orange state` and boot loops

The unlocked device displayed the orange verified-boot state. Some early image
combinations booted only to a static screen or looped.

Causes included:

- Incomplete or mismatched A/B slot contents
- An unsuitable boot image
- Init service security-domain mismatch
- System changes that expected a different system slot state

The stable path was to restore a matching userdebug kernel/boot environment,
then apply only the intended boot metadata changes and deploy the same component
to both slots.

## Slow and interrupted large writes

Large system writes ran at roughly 200 KB/s in the observed environment. The
first attempt did not finish cleanly.

A full restart would have wasted hours and increased risk. The safer method was
to split the remaining write:

- Verify the system image hash.
- Resume from the first unwritten range.
- Read back the partition head, resume point, and tail.
- Write and verify vendor only after the system resume completed.

Any interrupted flash campaign should be treated as an unknown partial state
until the written ranges are read back and compared.

## Root service context mismatch

The root executable was valid, but several SELinux labels were tested:

- `u:r:su:s0`
- `u:r:init:s0`
- `u:r:shell:s0`

The wrong domain caused the service to start without the required access or be
rejected during domain transition. The final service configuration used the
label that matched the tested init and shell policy.

This demonstrates an important recovery principle: an executable running as UID
0 is not automatically unrestricted under SELinux.

## ADB unavailable after boot

A boot image can contain an Android kernel and ramdisk but still fail to expose a
usable ADB session.

The final boot image revision addressed this by keeping the expected kernel and
adjusting the tested boot configuration and USB state. The successful revision
was then written separately to both boot slots.

## APK removal versus Android package removal

Deleting an APK file is not the same as uninstalling a package. The system
package manager can retain code paths, data directories, optimized code, and
A/B copies outside the visible APK location.

For user-space debloating, the safer operation was:

```text
pm uninstall --user 0 <package>
```

This changes the package state for the user without rewriting the read-only
system image.

## Realm file patch accepted but SELinux label invalid

A launcher configuration patch preserved the file length and changed only the
intended bytes. A later metadata check showed that the device's `stat`
implementation did not return an SELinux context as expected.

The file owner and mode were correct, but the resulting label was invalid.
The label was repaired to:

```text
u:object_r:app_data_file:s0:c512,c768
```

The launcher then restarted and remained stable.

Lesson: when replacing an app data file, verify all four properties:

- Owner
- Group
- Permission mode
- SELinux context
