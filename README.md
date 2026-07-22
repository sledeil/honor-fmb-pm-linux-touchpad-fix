# HONOR MagicBook FMB-PM (Meteor Lake) touchpad fix for Linux/Fedora

This documents a working ACPI workaround for the internal I2C touchpad on an
HONOR MagicBook with the following tested configuration:

| Item | Tested value |
| --- | --- |
| System vendor | `HONOR` |
| Product | `FMB-PM` / board `FMB-PM-PCB` |
| Product version | `M1030` |
| CPU | Intel Core Ultra 5 125H (Meteor Lake) |
| BIOS | `2.07`, dated `2026-04-27` |
| Distribution | Fedora 44 |
| Kernel | `7.1.4-202.fc44.x86_64` |
| Working touchpad | `BLTP7853:00 347D:7853` |

The workaround is firmware-specific. Do not install the supplied AML on a
different model or BIOS version. Dump and patch that machine's own ACPI tables
instead.

## Symptoms

The touchpad was completely absent from `libinput list-devices` and
`/proc/bus/input/devices`. GNOME's touchpad settings were enabled, so this was
not a desktop setting problem.

The kernel log showed that the main DSDT failed to load:

```text
ACPI Error: AE_AML_INTERNAL, [DSDT] table load failed
```

Once the DSDT failed, many downstream ACPI objects disappeared. In particular,
the Intel LPSS I2C controllers could not obtain interrupt routing:

```text
intel-lpss 0000:00:15.0: can't derive routing for PCI INT A
intel-lpss 0000:00:15.0: probe with driver intel-lpss failed
intel-lpss 0000:00:15.1: can't derive routing for PCI INT B
intel-lpss 0000:00:15.1: probe with driver intel-lpss failed
```

This also caused many misleading secondary errors concerning thermal zones,
USB, WMI, PCI interrupts, and missing `PC00`/I2C symbols.

## Root cause

The native DSDT contains a bogus NFC device:

```asl
Device (NFC0)
{
    Name (_HID, "NTAG0001")
    ...
    INT1 = GNUM (0x0014080A)
}
```

Evaluating this device during table loading calls `GNUM`/`GINF` with invalid
GPIO package data. ACPICA aborts loading the entire DSDT, so the I2C touchpad is
never enumerated.

This resembles the issue documented by
[`denis-bb/honor-fmb-p-dsdt`](https://github.com/denis-bb/honor-fmb-p-dsdt),
but this machine is an FMB-PM Meteor Lake model with BIOS 2.07. Prebuilt DSDTs
from other MagicBook generations should not be used.

## Files in this directory

- `dsdt.native.dat`: untouched DSDT dumped from BIOS 2.07.
- `dsdt.native.dsl`: dependency-aware disassembly with the workaround applied.
- `dsdt.native.aml`: compiled replacement DSDT.
- `fmb-pm-bios-2.07.patch`: human-readable patch against a fresh disassembly.
- `acpi_override.cpio`: early uncompressed CPIO archive for the Linux kernel.

The generated `.hex` and `candidate.*` files are build/debugging artifacts and
are not required for installation.

## Required tools on Fedora

```bash
sudo dnf install acpica-tools cpio patch
```

The command names supplied by `acpica-tools` include `acpidump`, `acpixtract`,
and `iasl`.

## Reproducing the patched DSDT from firmware

### 1. Confirm the hardware and BIOS

```bash
cat /sys/class/dmi/id/sys_vendor
cat /sys/class/dmi/id/product_name
cat /sys/class/dmi/id/product_version
cat /sys/class/dmi/id/bios_version
cat /sys/class/dmi/id/bios_date
```

Do not continue with the provided binary unless these values match the tested
configuration above.

### 2. Dump all native ACPI tables

```bash
mkdir -p ~/acpi-dump-work
cd ~/acpi-dump-work
sudo acpidump -b
```

This produces `dsdt.dat` and a collection of `ssdt*.dat` files.

### 3. Decompile with companion SSDTs

The DSDT must be decompiled with its companion SSDTs so iASL can resolve method
argument counts. On the tested BIOS, `ssdt23.dat` must be excluded because it
duplicates `\_SB.PC00.XHCI.RHUB.HS03._UPC` and otherwise causes
`AE_ALREADY_EXISTS` during parsing.

```bash
cd ~/acpi-dump-work

deps=()
for table in ssdt*.dat; do
    [[ "$table" == "ssdt23.dat" ]] || deps+=("$table")
done

iasl -e "${deps[@]}" -d dsdt.dat
```

SSDT numbering is not guaranteed across BIOS versions. If a different dump
reports `AE_ALREADY_EXISTS`, identify and exclude only the table that duplicates
the reported object instead of blindly excluding `ssdt23.dat`.

### 4. Apply the patch

Copy the patch next to the generated `dsdt.dsl`, then run:

```bash
patch -p0 < fmb-pm-bios-2.07.patch
```

The patch makes three kinds of changes:

1. Increases the DSDT OEM revision from `2` to `3`, allowing Linux to replace
   the firmware table.
2. Removes `Device (NFC0)` and its `NTAG0001` definition.
3. Removes disassembler-generated inaccessible `CRFI` externals and four
   inaccessible XHCI `PS0X`/`PS3X` calls required for clean recompilation.

Review the patch before compiling. A patch that applies with offsets or fuzz to
a different BIOS should not be trusted automatically.

### 5. Compile and validate

```bash
iasl -ve -tc dsdt.dsl
```

For the tested source, compilation completed with zero errors. Warnings and
remarks remained, as they also do when round-tripping the vendor table.

Confirm the bad device is gone and touchpad definitions remain:

```bash
strings dsdt.aml | grep -E 'NFC0|NTAG0001'
strings dsdt.aml | grep -E 'TPD0|PNP0C50|BLTP|SYNA|GXTP|ELAN'
```

The first command should produce no output. The second should find touchpad
identifiers.

## Building the early ACPI override archive

Linux only scans `kernel/firmware/acpi` in an early, uncompressed CPIO archive.
Merely adding the AML to `/usr/lib/firmware/acpi` inside a normal compressed
dracut image is not sufficient.

```bash
workdir="$(mktemp -d)"
mkdir -p "$workdir/kernel/firmware/acpi"
cp dsdt.aml "$workdir/kernel/firmware/acpi/DSDT.aml"

cd "$workdir"
find kernel -print0 | sort -z | \
    cpio --null -H newc --create --quiet > ~/acpi_override.cpio
```

Verify the archive:

```bash
cpio -it < ~/acpi_override.cpio
```

It must contain exactly this firmware path:

```text
kernel/firmware/acpi/DSDT.aml
```

## Installing on Fedora/dracut

Back up the current initramfs and prepend the early archive:

```bash
kernel="$(uname -r)"
image="/boot/initramfs-${kernel}.img"

sudo cp "$image" "${image}.before-acpi"
sudo sh -c "cat /home/$USER/acpi_override.cpio \
    '${image}.before-acpi' > '${image}'"
sudo chmod 600 "$image"
sudo restorecon "$image"
```

Adjust the archive path if it is stored elsewhere. Reboot after the command
completes.

### Important: kernel updates

A kernel update creates a new initramfs and will not automatically prepend this
archive. Repeat the backup/prepend operation for the new kernel before booting
it, or implement a carefully tested kernel-install/dracut hook.

Do not prepend the archive repeatedly to the same image. Always start from the
original image or its `.before-acpi` backup.

## Verification after reboot

```bash
journalctl -b -k | \
    grep -Ei 'Table Upgrade|DSDT.*failed|intel-lpss|i2c_hid|touchpad'
```

The successful boot showed:

```text
ACPI: Table Upgrade: override [DSDT- HONOR-     MTL]
intel-lpss 0000:00:15.0: enabling device
intel-lpss 0000:00:15.1: enabling device
input: BLTP7853:00 347D:7853 Touchpad ...
```

There was no `DSDT table load failed` message. The device also appeared in:

```bash
sudo libinput list-devices
grep -i -A8 -B3 touchpad /proc/bus/input/devices
```

## Rollback

If the system still boots, restore the original image:

```bash
kernel="$(uname -r)"
sudo cp "/boot/initramfs-${kernel}.img.before-acpi" \
    "/boot/initramfs-${kernel}.img"
sudo chmod 600 "/boot/initramfs-${kernel}.img"
sudo restorecon "/boot/initramfs-${kernel}.img"
sudo reboot
```

If the system does not boot, select another installed kernel from GRUB, then
restore the affected initramfs using the same commands with its explicit kernel
version.

## Notes about boot parameters

During diagnosis, `pci=nocrs` was removed. It had caused additional confusion
around PCI resource routing and should not be required with a valid DSDT.

The tested command line also contained `i2c_hid.acpi_reset=1`, but kernel 7.1
reported that `acpi_reset` is an unknown `i2c_hid` parameter. It is not part of
this fix and can be removed separately after confirming the system remains
stable.

## Checksums of the documented BIOS 2.07 artifacts

```text
41438fa39151abfd88f649d0eb1839b156313700d53460eba6bfa28d771881aa  dsdt.native.dat
0f0130ecbd0c06902c5b16e1c97e496490996cb337f6d6aec1ae5d5ba260e0be  dsdt.native.aml
7fc260a66e744bda87dc6be44da7f240aa15cc92748e6e64abe1f192ab754616  acpi_override.cpio
```

These hashes identify the tested artifacts; they are not a substitute for
checking the machine model and BIOS version.

## Safety warning

An ACPI override changes the firmware description used by the kernel. An
incorrect table can prevent booting or break power, thermal, PCI, USB, audio,
and input-device handling. Keep a bootable older kernel or rescue medium and an
unaltered initramfs backup. Never install a full DSDT copied from a different
machine generation solely because its marketing name is similar.
