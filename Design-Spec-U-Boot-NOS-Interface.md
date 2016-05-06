<!---
   Copyright (C) 2014,2015,2016 Curt Brune <curt@cumulusnetworks.com>
   Copyright (C) 2014 Pete Bratach <pete@cumulusnetworks.com>
   SPDX-License-Identifier:     GPL-2.0
-->

## Table of Contents

* [U-Boot Interface Details](#u-boot-platform-interface-details)
* [U-Boot Adding Kernel Command Arguments](#u-boot-platform-adding-kernel-command-arguments)
* [U-Boot NOS Interface](#u-boot-platform-nos-interface)
  * [U-Boot NOS Installer](#u-boot-platform-nos-installer)
  * [U-Boot Reinstalling or Installing a Different NOS](#u-boot-platform-reinstalling-or-installing-a-different-nos)
  * [U-Boot NOS Uninstall](#u-boot-platform-nos-uninstall)
  * [U-Boot Rescue and Recovery](#u-boot-platform-rescue-and-recovery)
  * [U-Boot Updating and Embedding ONIE](#u-boot-platform-updating-and-embedding-onie)
* [U-Boot Hardware Diagnostics Interface [Optional]](#u-boot-platform-hardware-diagnostics-interface-optional)

## U-Boot Platform Interface Details

> **Note**
>
> The supported U-Boot Platform CPU architectures are:
>
> - PowerPC
> - ARM 32-bit
>
> Collectively, these CPU architectures are called "U-Boot Platforms"
> throughout this specification.
>
> Everything in this section applies to all supported CPU architectures
> unless otherwise specified.

This section describes the U-Boot platform specific methods used to implement
the NOS interface. See the
[[Network Operating System Interface|Design-Spec-SW-NOS-Interface#network-operating-system-interface]]
section for more about the NOS interface.

## U-Boot Platform Adding Kernel Command Arguments

In the case of U-Boot and Linux, the user can set additional kernel
command line arguments by setting the `onie_debugargs` U-Boot
environment variable.

The `install_url` kernel command line argument can be used to boot
into ONIE and automatically use the URL as an install URL. For
example:

    => setenv onie_debugargs 'install_url=http://10.0.1.249/nos_installer.bin'
    => run onie_bootcmd

## U-Boot Platform NOS Interface

On U-Boot platforms, ONIE communicates with the NOS via U-Boot
environment variables. Both ONIE and the NOS must be able to read and
write U-Boot environment variables. See the
[[Network Operating System Interface|Design-Spec-SW-NOS-Interface#network-operating-system-interface]]
section for more about the NOS interface.

### U-Boot Platform NOS Installer

The only requirement ONIE has for the NOS installer is that the NOS
**must** update the `nos_bootcmd` U-Boot environment variable
described in
[[Platform-Independent Environment Variables|Design-Spec-U-Boot-Boot-Loader#platform-independent-environment-variables]]. This
signals U-Boot to load the NOS on subsequent boots, bypassing ONIE.

What goes into the `nos_bootcmd` is entirely up to the NOS vendor, but
generally it will contain commands to load and boot the NOS image from
NOR flash, an SD card or embedded USB drive.

See the [[NOS Installer|Design-Spec-SW-NOS-Interface#nos-installer]] section for more about the NOS installer
interface.

### U-Boot Platform Reinstalling or Installing a Different NOS

To invoke the install operation, the running NOS sets the
`onie_boot_reason` U-Boot environment variable to the value `install`
(see
[[Platform-Independent Environment Variables|Design-Spec-U-Boot-Boot-Loader#platform-independent-environment-variables]]),
and then reboots the system. When the system starts up again, ONIE
will see the `onie_boot_reason` and restart the discovery and
installation phase.

> **Note**
>

> From the U-Boot prompt, you can also boot ONIE into the discovery
> and installation phase by typing:
>
>     => run onie_bootcmd

See the
[[Reinstalling or Installing a Different NOS|Design-Spec-SW-NOS-Interface#reinstalling-or-installing-a-different-nos]]
section for more about the NOS reinstaller interface.

### U-Boot Platform NOS Uninstall

ONIE has an uninstall operation that wipes out the unused portions of
NOR flash and the attached mass storage device (like an SD card or USB
NAND flash). The only thing untouched is ONIE itself. This is a "reset
to factory defaults"-like operation.

To invoke the uninstall operation, the running NOS sets the
`onie_boot_reason` U-Boot environment variable to the value
`uninstall` (see
[[Platform-Independent Environment Variables|Design-Spec-U-Boot-Boot-Loader#platform-independent-environment-variables]]),
and then reboots the system. When the system starts up again, ONIE
will see the `onie_boot_reason` and start the uninstall process.

Following the uninstall process, the system returns to the discovery
and installation phase.

> **Note**
>
> From the U-Boot prompt you can also boot ONIE into the uninstall
> mode by typing:
>
>     => run onie_uninstall

See the [[NOS Uninstall|Design-Spec-SW-NOS-Interface#nos-uninstall]]
section for more about the NOS uninstall interface.

### U-Boot Platform Rescue and Recovery

To invoke the rescue operation, the running NOS sets the
`onie_boot_reason` U-Boot environment variable to the value `rescue`
(see
[[Platform-Independent Environment Variables|Design-Spec-U-Boot-Boot-Loader#platform-independent-environment-variables]]),
and then reboots the system. When the system starts up again, ONIE
will see the `onie_boot_reason` and enter rescue mode.

> **Note**
>
> From the U-Boot prompt you can also boot ONIE into rescue mode by
> typing:
>
>     => run onie_rescue

See the [[Rescue and Recovery|Design-Spec-SW-NOS-Interface#rescue-and-recovery]] section for more about the NOS rescue
interface.

### U-Boot Platform Updating and Embedding ONIE

On U-Boot platforms, only the `update` operation is supported; there
is no `embed` command on the U-Boot platform. The `update` operation
is **not** descructive to the currently installed NOS.

The update operation installs a new version of ONIE in the boot flash
flash, including:

- An updated U-Boot image
- An updated ONIE kernel and initramfs

To invoke the ONIE update operation, the running NOS sets the
`onie_boot_reason` U-Boot environment variable to the value `update`
(see
[[Platform-Independent Environment Variables|Design-Spec-U-Boot-Boot-Loader#platform-independent-environment-variables]]),
and then reboots the system. When the system starts up again, ONIE
will see the `onie_boot_reason` and enter ONIE self-update mode.

> **Note**
>
> From the U-Boot prompt you can also boot ONIE into ONIE self-update
> mode by typing:
>
>     => run onie_update

See the
[[Updating and Embedding ONIE|Design-Spec-SW-NOS-Interface#updating-and-embedding-onie]]
section for more about the NOS update interface.

## U-Boot Platform Hardware Diagnostics Interface [Optional]

This section describes a method for providing a hardware diagnostic
for U-Boot platforms. See the
[[Hardware Diagnostics [Optional]|Design-Spec-HW-Diagnostics#hardware-diagnostics-optional]]
section for more about providing a hardware diagnostic.

The preferred storage location for the hardware diagnostic image is in
a boot flash flash partition. See the
[[NOR Flash Partitioning|Design-Spec-U-Boot-Linux-Kernel#nor-flash-partitioning]]
section for more information on the NOR flash partitioning.

The diag image is located in the boot flash in a specific `diag`
partition. This allows the NOS installer to clearly identify the
partition and avoid overwriting it.

In order to boot the diagnostic image, the implementation must create
a new U-Boot environment variable called `boot_diag`. This variable
contains all the U-Boot commands necessary to load and boot the
diagnostic image.

To invoke the diagnostic image the user would type `run boot_diag`
from the U-Boot loader prompt.

[[&lt;&lt; Previous: U-Boot Platform Linux Kernel|Design-Spec-U-Boot-Linux-Kernel]]
