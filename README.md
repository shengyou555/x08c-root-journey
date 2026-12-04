# Xiaomi X08C Root Journey

This repository is a sanitized engineering log of rooting, validating, and
recovering a Xiaomi X08C Android smart speaker.

The work was not a one-command root. It required BROM access, an A/B firmware
strategy, a modified boot image, system property changes, an init-domain root
service, verification after every write, and multiple recovery attempts.

## Outcome

The final tested image set provides:

- Working developer options and USB ADB
- `adb shell` as `uid=0(root)` with SELinux context `u:r:su:s0`
- SELinux permissive capability
- A localhost-only root command service as a secondary control channel
- Preserved original kernel in the final modified boot image
- Boot, system, and vendor modifications applied consistently to both A/B slots

The work is specific to an owned X08C test device. It is not a universal
MediaTek or Xiaomi speaker guide.

## Process at a glance

```text
USB and BROM reconnaissance
  -> preloader / security-state discovery
  -> seccfg unlock
  -> original partition backups
  -> userdebug boot and ADB experiments
  -> system property and root-service deployment
  -> full A/B system and vendor flash
  -> final ADB-enabled boot image
  -> cold-boot and root verification
  -> post-root cleanup and launcher research
```

## Timeline

- **2026-12-01:** established reliable BROM access, unlocked `seccfg`, verified
  original boot backups, and tested userdebug/root boot variants.
- **2026-12-01 evening:** deployed system property changes and developed the
  init-domain root command service.
- **2026-12-02 to 2026-12-03:** wrote boot, system, and vendor images to both
  slots. The long system write required a verified resume.
- **2026-12-04:** deployed the final ADB-enabled boot revision, completed the
  vendor flash, cold-booted the device, and confirmed root ADB.
- **After root:** removed selected user-space packages, investigated launcher
  performance, and hid unused content tabs without replacing core apps.

## Main lessons

1. BROM access depends on several independent security flags. A successful USB
   handshake does not imply that memory read, memory write, SBC, or DAA are
   already disabled.
2. A/B devices must be treated as complete slot sets. Writing only one boot or
   system slot can make the next boot depend on fallback behavior.
3. Large partition writes on this device were slow and unreliable. Resumable
   writes with hash verification were safer than restarting the entire flash.
4. The modified boot image must remain structurally valid. The successful final
   boot image kept the original kernel byte-for-byte and changed only the
   intended boot metadata and command line.
5. A root process alone is not sufficient. The process domain, SELinux label,
   executable location, startup class, and command-channel permissions all had
   to agree.
6. Replacing a Realm database or modifying a system app property requires
   preserving file owner, mode, and SELinux context. A valid byte patch with an
   invalid security label can still fail.
7. USB problems were split between physical transport and virtualization. The
   usable workflow required reliable USB passthrough to the VM, a data-capable
   cable, BROM re-enumeration, and a working UsbDk/mtkclient backend.

## Repository layout

- [Root process](docs/01-root-process.md)
- [Problems and solutions](docs/02-problems-and-solutions.md)
- [Verification and recovery](docs/03-verification-and-recovery.md)
- [Post-root changes](docs/04-post-root-changes.md)
- [Sanitization and safety](docs/05-sanitization-and-safety.md)

## Important warning

This device used a vendor-specific preloader, boot layout, and security
configuration. Do not flash these instructions or artifacts to another speaker
model. Keep independent backups of boot, system, vendor, seccfg, and user data.

No proprietary firmware images, vendor APKs, credentials, device-unique
identifiers, or raw personal dumps are published here.
