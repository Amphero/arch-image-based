# arch-image-based

Image-based Arch Linux built with [mkosi](https://github.com/systemd/mkosi),
derived from [ParticleOS](https://github.com/systemd/particleos)
(LGPL-2.1-or-later). You build and sign the image yourself, /usr is
read-only and verity protected, updates install A/B and a failed boot
rolls back on its own.

Every machine builds its own image from the same repo. The desktop, the
Flathub setup and the weekly self rebuild are always in it, a machine
only picks what differs: GNOME or KDE and a few hardware profiles.
Kernel parameters per model are profiles as well, user apps are
flatpaks.

## Layout

| Path | What |
| ---- | ---- |
| `mkosi.conf`, `mkosi.conf.d/` | the image, always on parts (desktop, autobuild, flathub, lockdown) |
| `mkosi.profiles/` | `gnome` or `kde`, device and optional profiles |
| `mkosi.extra/` | files copied into every image |
| `mkosi.scripts/` | the image's build hooks (postinst, finalize, postoutput, clean) |
| `mkosi.repart/`, `mkosi.sysupdate/` | partitions of the image and A/B update definitions |
| `scripts/` | run by hand: `builder-setup.sh`, `builder-update-config.sh`, `build-addon.sh` |
| `addons/` | kernel cmdline addons for `scripts/build-addon.sh` |
| `mkosi.bump` | version for `-B`, mkosi only looks for it at the top |

## Build

```sh
pacman -S mkosi
git clone https://github.com/Amphero/arch-image-based
cd arch-image-based
mkosi genkey
```

`mkosi genkey` creates the signing key. It is the key the machine will
trust for Secure Boot and verity, so keep it. The self rebuild keeps the key
lives on the machine, so use a separate one per machine: a machine that
is taken over can then only sign images for itself, not for all the
others.

`mkosi.local.conf` only holds what differs per machine:

```conf
[Config]
Profiles=gnome,t480
```

| Profile     | When                                                  |
| ----------- | ----------------------------------------------------- |
| `gnome`     | GNOME, or                                             |
| `kde`       | KDE Plasma, exactly one of the two                    |
| `coreboot`  | machines on the custom coreboot/vboot firmware        |
| `swtpm`     | machines without a usable hardware TPM                |
| `tailscale` | Tailscale client and NetworkManager plugin            |
| `syncthing` | Syncthing data sync with desktop notifications        |
| `t480` …    | one device profile, see below                         |

Desktop, Flathub and the self rebuild are not profiles, they live in
`mkosi.conf.d/` and are always on.

Build the installed image, or the stick with the live, installer and
rescue entries (storage target mode, TPM2 clear) on top:

```sh
mkosi -B -f
mkosi --profile=installer -B -f
```

The installed boot menu shows exactly the two image versions. For an
emergency shell boot the stick's "Live System" and unlock with the
recovery key.

## Test in a VM

```sh
mkosi vm --console=gui
```

To exercise the swtpm path, add to `mkosi.local.conf`:

```conf
[Runtime]
TPM=no
```

## Install

```sh
mkosi --profile=installer burn /dev/<usb-stick>
```

Boot the stick with Secure Boot in setup mode and choose "Installer".

On vendor firmware check first whether the machine needs option ROMs
signed by Microsoft (discrete GPUs, some Thunderbolt and NVMe devices).
The auto enrollment only puts your own certificate into db; on such
hardware the screen or the disk can stay dark until the Microsoft UEFI
CA is added back. Set a firmware password so Secure Boot cannot simply
be switched off again.
The first boot of the installed system creates the encrypted partitions
and asks for a user, then the login manager comes up.

Users are systemd-homed users with a LUKS image in `/home`. homed may
grow the image on login but never shrinks it again
(`auto-resize-mode=grow`, set on the first login by
`user@.service.d/10-homed-grow-only.conf`): shrinking a full home on
logout takes longer than a shutdown waits and gets killed.

## Extra software

Software only some machines need is a profile in `mkosi.profiles/`,
`tailscale` and `coreboot` are examples. Units are enabled by preset
files, which the build applies to `/usr` (`systemctl preset-all
--vendor`, systemd 263 or newer), so a later image brings a new unit up
enabled and `/etc` stays what was configured locally. A profile adds its
own file in `mkosi.extra/`:

```sh
usr/lib/systemd/system-preset/20-foo.preset     # enable foo.service
usr/lib/systemd/user-preset/20-foo.preset       # user units
```

The unit needs an `[Install]` section for that. The build presets with
`--preset-mode=enable-only`, so links that packages install below
`/usr` stay in place despite the catch-all `disable *`.

Packages that are not in the Arch repos go into `mkosi.packages/` at
the top of the repo as built packages. Since every machine builds its
own image, there is nothing to rebuild or install separately, and a
rollback always brings the matching software along.

### The coreboot profile

`coreboot` carries what a machine running the
[custom coreboot/vboot firmware](https://github.com/Amphero/coreboot-t480)
needs on the device side:

- `flashrom` for internal updates of the firmware regions
- `vbnv`, a copy of the firmware repo's `scripts/vbnv.py`, to steer the
  A/B slots: `show`, `try-next`, `boot-ok`, `arm-update`
- `vboot-boot-ok.service`, enabled by the profile's preset, reports each successful
  boot. Without it the TPM rollback counter never moves and an armed
  trial slot always falls back
- a modules-load.d entry for the `nvram` module behind `/dev/nvram`,
  which vbnv reads the vboot block through
- `fwupd.conf` behind the `/etc/fwupd` factory symlink: local capsule
  cabs (`OnlyTrusted=false`, the firmware checks the PKCS#7 signature
  itself), no shim with your own Secure Boot keys, and the dual-battery
  power check
- a modprobe blacklist for the `spi-intel` driver. fwupd's Locked-MTD
  checks want block-protection bits in the flash chip, which the SMM
  capsule writer rules out. With no MTD device the checks do not apply,
  and internal flashrom talks PCI directly anyway

`cbmem`, the eventlog reader, is not in the Arch repos. Build it from
the fetched coreboot tree (`make -C util/cbmem`) and put it into
`mkosi.packages/` as a package and add it to the profile. Internal
flashing additionally needs `iomem=relaxed` on the kernel cmdline, put
it in the machine's addon for the flash, see below.

`fwupdx64.efi` is signed with the image's key at build time
(`mkosi.scripts/postinst.chroot`). `/usr` is immutable, so the firmware
repo's runtime `sbctl sign` step cannot work here. The machine's
firmware has to have the mkosi certificate enrolled, same as for the
UKIs. `fwupdmgr install` can race the ESP automount (gpt-auto, 120 s
idle timeout). When UDisks reports the partition as already mounted,
trigger the mount (`stat /efi/EFI`) or restart fwupd and retry.

vbnv expects the vboot non-volatile block at CMOS offset 0x26. That
holds for firmware built from the linked repo; check
`VBOOT_VBNV_OFFSET` before pointing it at anything else.

### The syncthing profile

`syncthing` brings Syncthing as a user service that remembers deletions
forever (`STDBDELETERETENTIONINTERVAL=0`), `sync-notify` for one desktop
notification when a sync starts and one when it is done, and
`syncthing-setup` for the settings: no discovery servers, relays or NAT
traversal, the folders with an ignore list, the pairing. Nothing is
enabled by default, each user who wants it, once:

```sh
systemctl --user enable --now syncthing.service sync-notify.service
syncthing-setup base laptop
syncthing-setup folders ~
syncthing-setup peer <server device id> <name> tcp://<server>:22000
```

The web UI on `http://127.0.0.1:8384` gets a random password from
`syncthing-setup`; set your own through its REST API
(`PATCH /rest/config/gui`).

## Device specific kernel parameters

Each machine model is a profile that only adds kernel parameters, they
go straight into the signed UKI: `t480`, `x270`, `infinitybook`,
`aspire-e5`. A new model is one file:

```conf
# mkosi.profiles/foo/mkosi.conf
[Content]
KernelCommandLine=
        mem_sleep_default=deep
```

`scripts/builder-setup.sh` picks the device profile from the DMI
strings, the stick itself carries none, so the device parameters apply
from the first self rebuild on.

Signed addons in `/boot/loader/addons` are left for temporary
parameters, `debug` for a verbose boot or `flash` for `iomem=relaxed`
while flashing a coreboot machine:

```sh
scripts/build-addon.sh flash
# on the machine, as root, and remove it again afterwards:
mkdir -p /boot/loader/addons
cp mkosi.output/flash.addon.efi /boot/loader/addons/
```

## Self updates

The machine rebuilds its image weekly with current packages and a fresh
tools tree and stages it, the next reboot activates it. The timer runs
daily and builds once the last success is six days old, only on AC
power. Logged in users get a notification when the new image is staged
or the build failed. One time setup, as root on the machine:

```sh
scripts/builder-setup.sh /path/to/keydir    # holds mkosi.key and mkosi.crt
```

It takes over the profiles of the running image, copies the key, adds a
recovery key to root (write it down) and starts the first rebuild. Checkout, package cache, build output and key live in
`/var/lib/builder`, a compressed subvolume on the encrypted root, so the
build shares the free space with the system instead of a fixed
partition.

A boot only counts as good once the login screen is up
(`boot-check-desktop.service`). Three bad boots in a row and the menu
falls back to the previous version by itself.

The weekly build never changes the configuration. Config updates are
manual and take a snapshot first:

```sh
scripts/builder-update-config.sh
```

## Power management

The desktop ships tlp and tlp-pd instead of power-profiles-daemon, on
every machine. tlp-pd serves the same D-Bus interface, so the power mode
menu in GNOME and KDE keeps working, and tlp's defaults need no changes.
`/etc/tlp.conf` is a tmpfiles link to the stock file in the image, tlp
does not start without it.
Switch by hand there or with `tlp performance | balanced | power-saver`.

Device tuning comes with the device profile: `t480`, `x270` and
`aspire-e5` carry their drop-in in `/usr/lib/tlp.d` and link it into
`/etc/tlp.d` via tmpfiles, tlp only reads `/etc`. Being part of the
image, it follows updates and rollbacks and survives a factory reset.
Local changes go into a later drop-in such as
`/etc/tlp.d/50-local.conf`.

## Kernel lockdown

`lockdown=integrity` as in GNOME OS, on every machine without the
`coreboot` profile (`mkosi.conf.d/lockdown`). With Secure Boot on, root
cannot change the running kernel: no unsigned modules, no `/dev/mem`,
`/dev/port`, iopl or MSR writes, no unsigned kexec, no hibernation.
coreboot machines are left out because internal flashrom needs
`/dev/mem` and I/O ports, and an addon cannot lower the lockdown level
again. Check with `cat /sys/kernel/security/lockdown`.

## Swap

Set up as in GNOME OS (its `zswap-generator` in gnome-build-meta):
zswap compresses swapped pages in RAM, up to 35% of it
(`zswap.max_pool_percent=35`, the Arch kernel enables zswap with zstd
and the shrinker by default). What does not fit goes to a sparse file of
four times the RAM on the encrypted root, behind a loop device and
enabled with discard: it only takes the disk space that is actually
written back and gives it back once the pages are freed. The sysctl
tuning (`vm.swappiness=133` and the watermarks) is GNOME OS' as well.

`zswap-generator` only sets this up when zswap is on and / is on disk;
with `zswap.enabled=0` there is no swap file and the sysctl tuning is
masked. Installations from before keep their swap partition in
addition, until a reinstall.

## Factory reset

There is no boot entry for it. From the running system:

```sh
systemctl start factory-reset.target
```

This requests the reset and reboots, the next boot wipes root and
home and starts over like a fresh install. That includes
`/var/lib/builder`, run `scripts/builder-setup.sh` with the key again
afterwards. If the machine no longer boots, reinstall from the stick.

## Update and rollback by hand

```sh
mkosi -B -ff sysupdate -- update --reboot
```

Both the old and the new version stay on disk and in the boot menu. To
go back, pick the older entry in the menu, or set it as the default:

```sh
bootctl list
bootctl set-default ArchLinux_<older version>_x86-64.efi
systemctl reboot
```

Careful: set-default pins that exact version, updates then no longer
become the default. Once done with the rollback, clear the pin, the
menu goes back to booting the newest image on its own:

```sh
bootctl set-default ""
```

Open work: [issues](https://github.com/Amphero/arch-image-based/issues).
