# Verification and Recovery

## Verification principles

Every irreversible or boot-critical operation should have a read-back check.
The project used SHA-256 for local artifacts and byte-for-byte comparison for
individual ext4 blocks.

Before a write:

1. Verify the source image hash.
2. Confirm the target partition and slot.
3. Confirm the intended sector or byte offset.
4. Check that the target is not `userdata` unless data erasure is intended.

After a write:

1. Read back the written range.
2. Compare hashes or bytes.
3. Boot once before making the next risky change.

## Final root checks

Useful read-only checks:

```sh
adb devices -l
adb shell id
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell getprop ro.product.cpu.abi
adb shell getprop ro.debuggable
adb shell getenforce
```

The tested final state returned UID 0 and an `su` SELinux context.

## Recovery order

When the device fails to boot, recover in this order:

1. Confirm USB and BROM connectivity.
2. Restore boot A and B from independently verified backups.
3. Test the stock or known-good userdebug boot.
4. If boot still fails, inspect the current system/vendor slot pair.
5. Restore the matching original system and vendor images.
6. Only then consider user-data recovery.

Do not erase `userdata` as the first troubleshooting step.

## Boot restoration properties

A boot restore is only useful if the image matches the installed system/vendor
build and slot layout. Keep:

- `boot_a.img`
- `boot_b.img`
- system images for both slots
- vendor images for both slots
- security-configuration backup
- a record of the current active slot

Store hashes together with the backups. A filename alone does not prove that a
backup is complete.

## When to stop

Stop and re-evaluate rather than continuing to flash when:

- The device changes USB identity repeatedly.
- BROM connects but DA memory access fails.
- A source image hash is unknown.
- The active slot cannot be determined.
- A previous write has not been read back.
- Boot fails with a new error after a system/vendor change.

Continuing to write without a known-good checkpoint increases the chance of
turning a recoverable mismatch into a multi-partition unknown state.

## User data

The reported flash sequence did not intentionally erase `userdata`. Keep a
separate user-data backup policy for any future migration. A bootloader or
system recovery procedure should not be assumed to preserve user data.
