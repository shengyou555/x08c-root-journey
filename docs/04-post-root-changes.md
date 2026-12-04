# Post-Root Changes

## ADB and developer access

The final image set enabled:

- Developer options
- USB debugging
- ADB as the host-visible USB function
- Direct root shell access for the test environment

This was verified after a cold boot, not only after a warm process restart.

## Application debloating

Selected non-core applications were removed for the primary Android user with
`pm uninstall --user 0`.

Examples included:

- Video and streaming packages
- App store and feedback packages
- Test and engineering packages
- Several bundled children-oriented packages

The system image was not rewritten for each package. The package manager state
was changed, which is easier to reverse with `pm install-existing --user 0`.

Core components such as the launcher, screen saver, account service, settings,
voice services, SystemUI, and vendor drivers were retained.

## Launcher category hiding

The launcher's Realm configuration exposed seven preview tabs:

- Recommendation
- Child recommendation
- Mine
- Entertainment
- Education
- Life
- All

Only the six content tabs were hidden by changing the corresponding
`"inPreview":1` values to `"inPreview":0`. The "Mine" tab remained enabled.

The patch:

- Preserved the Realm file size
- Changed only 26 bytes in the tested export
- Kept a local original backup
- Created a device-side backup
- Preserved owner and mode
- Required a separate repair of the SELinux label

This was a configuration change, not an APK replacement.

## Performance observations

Useful optimizations:

- Disabled window, transition, and animator animation scales
- Kept the screen saver enabled
- Avoided adding a second full launcher
- Kept the native voice and screen-saver dependencies intact

Unsafe optimization:

- Disabling the screen saver caused launcher `ActivityNotFoundException`
  failures and a boot-to-home loop.

The screen saver was restored and the launcher became stable again.

## Root-related development notes

The final state is suitable for further experiments, but production features
should remain separated:

- Do not expose root command sockets beyond loopback.
- Do not replace proprietary system APKs when a package-state change is enough.
- Do not erase partitions without verified backups.
- Revalidate permissions and SELinux context after changing app data files.
- Keep a cold-boot recovery path before testing voice-assistant integrations.
