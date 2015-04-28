<!---
   Copyright (C) 2015 Curt Brune <curt@cumulusnetworks.com>
   SPDX-License-Identifier:     GPL-2.0
-->

## ONIE UEFI Requirements (DRAFT)

This is a draft proposal defining the requirements for the Open
Network Install Environment (ONIE) running on an x86 based Unified
Extensible Firmware Interface
([UEFI](en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface))
system.

These requirements attempt to capture what the ONIE project, hardware
vendors and end customers want to see for ONIE on UEFI.

### Overview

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

### ONIE Requirements

All the existing x86 requirements from
[[x86 HW Requirements|Design-Spec-x86-HW-Requirements]], plus the
following:

- Provide an "UEFI aware" environment for network operating system
  (NOS) installers to perform the installation task.

- Allow multiple operating system installations to coexist.

- Provide ONIE-NOS interfaces in terms of UEFI primitives.

