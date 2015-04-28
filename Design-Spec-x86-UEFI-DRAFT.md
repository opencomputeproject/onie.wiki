<!---
   Copyright (C) 2015 Curt Brune <curt@cumulusnetworks.com>
   SPDX-License-Identifier:     GPL-2.0
-->

## ONIE UEFI Support (DRAFT)

This is a draft design specification defining how the Open Network
Install Environment (ONIE) integrates with x86 based Unified
Extensible Firmware Interface
([UEFI](http://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface))
systems.

## Overview

Currently for x86, ONIE supports legacy
[BIOS](http://en.wikipedia.org/wiki/BIOS) firmware or a UEFI system
running in BIOS legacy mode, sometimes called "Compatibility Support
Module"
[CSM](http://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface#CSM_booting).

Supporting UEFI will be a *good* thing, simplifying a number of ONIE
design points on x86 platforms.  Among the benefits:

* UEFI is now a standard for x86 servers.  Requiring ONIE compatible
  systems to support a specific UEFI version, is a very specific
  target for hardware vendors to aim for.

* ONIE and network operating systems (NOS) can interoperate using a
  much less complicated method than the current BIOS based method.

* Easier to support multiple operating systems installed on the same
  machine.

* UEFI is the only way to support future ARM64 platforms.

## ONIE Requirements

All the existing x86 requirements from
[[x86 HW Requirements|Design-Spec-x86-HW-Requirements]], plus the
following:

- Provide an "UEFI aware" environment for network operating system
  (NOS) installers to perform the installation task.

- Allow multiple operating system installations to coexist.

- Provide ONIE-NOS interfaces in terms of UEFI primitives.

These requirements attempt to capture what the ONIE project, hardware
vendors and end customers want to see for ONIE on UEFI.

## Target UEFI Version

At the time of this writing the current UEFI specification version is
2.4 (errata B).
[[Download UEFI 2.4b Specification](http://www.uefi.org/sites/default/files/resources/2_4_Errata_B.pdf)].

As necessary this specification will reference chapters and section
numbers from the UEFI specification, version 2.4 (errata B).

The design described herein targets that UEFI version or later.

## ONIE and UEFI Integration

ONIE is primarily concerned with the life cycle of an operation
system, including:

- installing an OS

- removing an OS

- scheduling which OS to boot

On a UEFI system the Firmware Boot Manager determines the boot order
through a number of UEFI global variables, defined in section 3.2 of
the UEFI specification.

In order for ONIE, which is Linux based, to inter-operate with these
global variables a number of additional software configurations and
programs are required.

### Linux Kernel Support for UEFI

The Linux kernel configuration must enable the following configuration
options:

- `CONFIG_EFI`

- `CONFIG_EFIVAR_FS`

The `CONFIG_EFIVAR_FS` option exports the UEFI global variables in
`/sys/firmware/efi/efivars`.

### UEFI User Space Tools

ONIE requires a few additional user space tools to inter-operate in a
UEFI environment.

#### efibootmgr and efivar

The [efibootmgr(8)](https://github.com/rhinstaller/efibootmgr) utility
is used to manipulate the UEFI global variables.  In particular the
following variables are modified:

- `Boot####` -- A boot load option.  #### is a printed hex value.

- `BootOrder` -- The ordered list of Boot#### load options.  The
  firmware attempts to boot each load option in turn, starting with
  the first entry.

- `BootNext` -- The boot entry to use for the next boot only.  This
  option is used to load a boot option once, then returning to the
  order specified in `BootOrder`.

See section 3.2 of the UEFI specification for more about these
variables.

The efibootmgr utility depends on the
[efivar library](https://github.com/rhinstaller/efivar), which must
also be present in the ONIE runtime.

#### FAT File System Support and Tools

The UEFI specification requires the use of the FAT file system for the
[EFI System Partition (ESP)](http://en.wikipedia.org/wiki/EFI_System_partition).
See section 12.3 of the UEFI specification for more about the ESP.

As such the ONIE image requires tools for creating, maintaining and
mounting FAT file systems.  The following tools are required to be
present:

- `mkfs.vfat`  -- create a FAT file system
- `fsck.vfat`  -- check and repair FAT file systems

## Boot Loader
TBD

## Linux Kernel
TBD

## NOS Interface
TBD
