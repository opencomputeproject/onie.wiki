<!---
   Copyright (C) 2014,2015,2016 Curt Brune <curt@cumulusnetworks.com>
   Copyright (C) 2014 Pete Bratach <pete@cumulusnetworks.com>
   SPDX-License-Identifier:     GPL-2.0
-->

## U-Boot Platform Hardware Requirements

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

For general switch hardware requirements see the
[[Switch Hardware Requirements|Design-Spec-HW-Requirements#switch-hardware-requirements]] section.

The hardware requirements for U-Boot Platforms are:

| Required Hardware                    | Purpose                                  |
|--------------------------------------|------------------------------------------|
| U-Boot compatible CPU complex        | The CPU complex must be supported by U-Boot. |
| 1GB (min) CPU DRAM                   | The DRAM used by the CPU.                |
| Boot flash 8MB (min), 32MB+ (rec) | U-Boot and the ONIE kernel and applications reside in the flash.   Although 8MB is the minimum size of this flash, 32MB is the recommended size.  NOR or NAND flash is required.|
| Non-volatile board information       | An EEPROM (or NOR / NAND flash) to store board information and manufacturing data, like the device serial number and network MAC address. |
| Ethernet management port             | Required to download an operating system installer. |

[[&lt;&lt; Previous: x86 Virtual Machine|Design-Spec-x86-Virtual-Machine]] | [[Next: U-Boot Platform Boot Loader >>|Design-Spec-U-Boot-Boot-Loader]]
