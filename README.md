# Waydroid Stealth

Minimal Waydroid spoof and hardening for apps that detect emulators, containers, or cloud device farms. It applies a device profile, spoofs the container's `/proc/cmdline` and `/proc/cpuinfo`, disables the native bridge, and filters container keywords from `getprop` for normal app UIDs.

## Requirements

- Linux with Waydroid, root access, Python 3.9+, and loop-mount support.
- Waydroid's `system.img` and `vendor.img` must be readable.
- Waydroid's UI/session and container service must be stopped before install
  or uninstall:

```bash
waydroid session stop
sudo systemctl stop waydroid-container.service
```

## Usage

```bash
# Preview the changes without writing anything
./waydroid-stealth install --dry-run

# Install (uses profile.conf by default)
sudo ./waydroid-stealth install

# Start Waydroid, then check the result
sudo systemctl start waydroid-container.service
waydroid session start
sudo ./waydroid-stealth verify

# Restore the files backed up at install time
sudo ./waydroid-stealth uninstall
```

`install` is idempotent and backs up every file it touches under `<workdir>/.waydroid-stealth/`. `uninstall` restores those backups and regenerates Waydroid's configuration; manual edits made after installation are replaced by the backups.

## Configuration

`profile.conf` contains the device properties, the `getprop` filter keywords, and the `/proc/cpuinfo` hardware name. The shipped profile targets a Pixel Tablet build of Android 17. Adjust the fingerprint and properties to match the Android image you are using.

## What it changes

- `waydroid.cfg`: applies `[properties]` and enables overlay mounts.
- LXC configuration: adds bind mounts for `proc/cmdline` and `proc/cpuinfo`.
- Overlay: installs a getprop wrapper that hides matching lines from UIDs `>= 10000` while leaving root and system UIDs untouched.
- Overlay: patches `vendor/bin/waydroid-init` so `libndk_translation.so` is not advertised, and rewrites build.prop copies extracted read-only from the images. Partition-specific identity and build fields are derived from the main profile values.
- Host files: creates `fake_cmdline` and `fake_cpuinfo` in the Waydroid work directory.

## Limitations

- This targets property, `/proc`, native-bridge, and `getprop` checks. It does not fix Play Integrity, DRM, hardware attestation, or apps that call the native property API directly.
- Apps that inspect raw implementation files, packages, mount paths, or SELinux contexts may still detect Waydroid.
- The profile must match the Android image's release and ABI. The shipped profile is ARM64; other image layouts are handled best-effort, and the installer aborts if the required images or tools are missing.
- A Waydroid upgrade can overwrite image overlays; re-run the installer after upgrading the image.

## License

MIT. See [LICENSE](LICENSE).
