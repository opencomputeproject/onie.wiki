<!---
   Copyright (C) 2015 Curt Brune <curt@cumulusnetworks.com>
   SPDX-License-Identifier:     GPL-2.0
-->

## UEFI Support (DRAFT)

This is a draft proposal defining how the Open Network Install
Environment (ONIE) integrates with x86 based Unified Extensible
Firmware Interface
([UEFI](http://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface))
systems.

### Overview

Currently for x86 ONIE supports legacy
[BIOS](http://en.wikipedia.org/wiki/BIOS) firmware or a UEFI system
running in BIOS legacy mode, sometimes called "Compatibility Support
Module" [CSM](http://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface#CSM_booting).

Supporting UEFI will be a *good* thing, simplifying a number of ONIE
design points on x86 platforms.  Among the benefits:

* UEFI is now a standard for x86 servers.  Requiring ONIE compatible
  systems to support UEFI 2.4, is a very specific target for hardware
  vendors to aim for.

* ONIE and network operating systems (NOS) can interoperate using a
  much less complicated method than the current GRUB chainload method.

* Easier to support multiple operating systems installed on the same
  machine.

* UEFI is the only way to support ARM64 platforms.

