<!---
   Copyright (C) 2014,2015,2016 Curt Brune <curt@cumulusnetworks.com>
   SPDX-License-Identifier:     GPL-2.0
-->

## U-Boot Platform Architecture Design

This section specifies the ONIE design for switch platforms that are
based on the [U-Boot](http://www.denx.de/wiki/U-Boot) boot loader.

The supported CPU architectures in this category are:

- PowerPC
- ARM 32-bit

Collectively, these CPU architectures are called "U-Boot Platforms"
throughout this specification.

Everything in this section applies to all supported CPU architectures
unless otherwise specified.

* [[HW Requirements|Design-Spec-U-Boot-HW-Requirements]]
* [[Boot Loader|Design-Spec-U-Boot-Boot-Loader]]
* [[Linux Kernel|Design-Spec-U-Boot-Linux-Kernel]]
* [[NOS Interface|Design-Spec-U-Boot-NOS-Interface]]
