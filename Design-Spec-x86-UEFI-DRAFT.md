<!---
   Copyright (C) 2015 Curt Brune <curt@cumulusnetworks.com>
   SPDX-License-Identifier:     GPL-2.0
-->

## UEFI Support (DRAFT)

This is a draft design specification defining how the Open Network
Install Environment (ONIE) integrates with x86 based Unified
Extensible Firmware Interface
([UEFI](http://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface))
systems.

As input to this specification see the related
[[ONIE UEFI Requirements|Requirements-x86-UEFI-DRAFT]].

### Requirements

All the reqs from
[[x86 HW Requirements|Design-Spec-x86-HW-Requirements]].  Plus:

- UEFI version - 2.4 (latest errata)

- New tools
  - 9c37fc5 x86_64-uefi: add dosfstools package
  - 2331446 x86_64-uefi: add support for efibootmgr tool


### Boot Loader
TBD

### Linux Kernel
TBD


### NOS Interface
TBD
