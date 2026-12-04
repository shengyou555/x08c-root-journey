# Sanitization and Safety

This repository is intentionally sanitized.

## Removed or excluded

- Device serial numbers
- Wi-Fi SSIDs and BSSIDs
- LAN and public IP addresses
- Account names and authentication tokens
- MediaTek and eMMC unique identifiers
- Raw partition dumps
- Proprietary firmware and vendor applications
- Bootloader, preloader, DA, and exploit payload binaries
- Personal chat logs and screenshots

## Public technical data

The repository may contain:

- Generic hardware and Android versions
- Partition names
- High-level flash and verification methodology
- Non-sensitive SHA-256 values of locally produced, modified artifacts
- Descriptions of failures and recovery decisions

## Safety boundaries

This work applies only to an owned test device. The documented security bypass
and partition writes are hardware-specific and can permanently brick another
device.

Keep backups offline and verify every artifact before writing it. Use only a
data-capable cable, a reliable power source, and a known-good BROM workflow.

Nothing in this repository grants permission to modify a device you do not own
or to bypass controls on third-party hardware.
