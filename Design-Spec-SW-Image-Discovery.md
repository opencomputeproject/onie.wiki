<!---
   Copyright (C) 2013-2015 Curt Brune <curt@cumulusnetworks.com>
   Copyright (C) 2013-2014 Pete Bratach <pete@cumulusnetworks.com>
   Copyright (C) 2015-2016 Carlos Cardenas <carlos@cumulusnetworks.com>
   SPDX-License-Identifier:     GPL-2.0
-->

## Table of Contents

* [Image Discovery and Execution](#image-discovery-and-execution)
* [Platform Name and Identification](#platform-name-and-identification)
* [Installer Discovery Methods](#installer-discovery-methods)
  * [Default File Name Search Order](#default-file-name-search-order)
  * [Static Configuration Method](#static-configuration-method)
  * [Local File System Method](#local-file-system-method)
  * [Ethernet Management Port Configuration](#ethernet-management-port-configuration)
  * [DHCP Requests and Responses](#dhcp-requests-and-responses)
    * [Vendor Class Identifier -- Option 60](#vendor-class-identifier----option-60)
    * [User Class -- Option 77](#user-class----option-77)
    * [Vendor-Identifying Vendor-Specific Information (VIVSO)](#vendor-identifying-vendor-specific-information-vivso)
    * [Parameter Request List -- Option 55](#parameter-request-list----option-55)
  * [HTTP Requests and HTTP Headers](#http-requests-and-http-headers)
  * [Exact Installer URLs From DHCPv4](#exact-installer-urls-from-dhcpv4)
  * [Partial Installer URLs](#partial-installer-urls)
    * [TFTP Waterfall](#tftp-waterfall)
    * [HTTP IPv6 Neighbors](#http-ipv6-neighbors)
* [Execution Environment](#execution-environment)

## Image Discovery and Execution

The primary responsibility of ONIE is to locate a network operating
system (NOS) installer and execute it.

## Platform Name and Identification

For identifying the running platform. ONIE uses the following
definitions:

- arch -- The CPU architecture. The currently supported architectures
    are:
    - arm
    - powerpc
    - x86\_64
- machine -- A string of the form `<VENDOR>_<MODEL>`.
- machine-revision -- A string of the form `r<NUMBER>`, used to track
    different hardware revision of a machine
- platform -- A string of the form
    `<ARCH>-<MACHINE>-<MACHINE-REVISION>`
- switch-silicon-vendor -- A string of one of the following, used to track ASIC silicon vendor

| Silicon Vendor | String |
|----------------|--------|
| Broadcom  | `bcm` |
| Centec | `centec` |
| Mellanox | `mlnx` |
| Nephos | `nephos` |
| Qemu | `qemu` |
| Unknown | unknown |

> **Note**
>
> The above definitions place some restrictions on the valid
> characters allowed for the \<ARCH\>, \<VENDOR\> and \<MODEL\>
> strings.

The allowable characters in the above strings are:

1.  VENDOR - cannot contain `_` (underscore) or `-` (hyphen) characters
1.  MODEL - cannot contain `-` (hyphen) character. `_` (underscore) is OK
1.  ARCH - cannot contain `_` (underscore) or `-` (hyphen) characters

At runtime, ONIE provides the `onie-sysinfo` command, which can be
used to dump this information and more. See the [[System Information|Design-Spec-SW-NOS-Interface#system-information]]
section for more about the `onie-sysinfo` command.

The platform name must remain consistent across all ONIE modes as
described in [[Network Operating System Interface|Design-Spec-SW-NOS-Interface#network-operating-system-interface]].

## Installer Discovery Methods

ONIE attempts to locate the installer through a number of discovery
methods. The first successful method found is used to download and run
an installer.

> **Note**
>
> Even though an installer is successfully found, the installer can
> fail, in which case ONIE moves on to the next discovery method.

The following methods are tried in this order:

1.  Statically configured (passed from boot loader)
1.  Local file systems (USB for example)
1.  Exact URLs from DHCPv4
1.  Inexact URLs based on DHCP responses
1.  IPv6 neighbors
1.  TFTP waterfall

> **Note**
>
> The discovery methods are tried repeatedly, forever, until a
> successful image install occurs.

The general image discovery procedure is illustrated by this
pseudo-code:

```bash
    while (true) {
      Configure Ethernet management console
      Attempt discovery method 1
      Attempt discovery method 2
      ...
      Attempt discovery method N
      Sleep for 20 seconds
    }
```

The subsequent sections describe these methods in detail.

### Default File Name Search Order

In a number of the following methods, ONIE searches for default file
names in a specific order. All the methods use the same default file
names and search order, which are described in this section.

The default installer file names are searched for in the following
order:

1.  `onie-installer-<arch>-<vendor>_<machine>-r<machine_revision>`
1.  `onie-installer-<arch>-<vendor>_<machine>`
1.  `onie-installer-<vendor>_<machine>`
1.  `onie-installer-<cpu_arch>-<switch_silicon_vendor>`
1.  `onie-installer-<arch>`
1.  `onie-installer`

For a hypothetical x86\_64 machine, the default installer file names
would be:

    onie-installer-x86_64-VENDOR_MACHINE-r0
    onie-installer-x86_64-VENDOR_MACHINE
    onie-installer-VENDOR_MACHINE
    onie-installer-x86_64-SWITCH_SILICON_VENDOR
    onie-installer-x86_64
    onie-installer


> **Note**
>
> ONIE 2016.05 introduced `onie-installer-<cpu_arch>-<switch_silicon_vendor>`.
> All previous versions will not include this naming item.

> **Note**
>
> In the case of ONIE *self-update mode*, the file name prefix is
> `onie-updater` instead of `onie-installer`.

> **Note**
>
> For the exact file names used for your specific hardware platform
> please contact your NOS vendor or your hardware vendor.

### Static Configuration Method

This method is intended for engineering use only; for example, during
the porting of ONIE to a new platform. In the boot loader, the user
can statically configure an installer URL that ONIE will use by
setting the `install_url` kernel command line argument.

### Local File System Method

In this method, ONIE searches the partitions of locally attached
storage devices looking for one of the ONIE default installer file
names.

See [[Default File Name Search Order|Design-Spec-SW-Image-Discovery#default-file-name-search-order]] for more information on the default file
names.

This method is intended for the case where the NOS installer is
available on a USB memory stick plugged into the front panel.

Two file system types are supported, the popular `vFAT` partition type
(common on commercially availabe USB sticks) and Linux's `ext2`.

>  *Note**
>  OSX's Disk Utility by default will write out an unsupported partition type.
>  Please use the `diskutil` command line tool for formatting:
>
>  ```bash
>  # Find USB drive
>
>  % diskutil list
>  /dev/disk2
>     #:                       TYPE NAME                    SIZE       IDENTIFIER
>     0:     FDisk_partition_scheme                        *8.1 GB     disk2
>     1:               Windows_NTFS ONIE                    8.1 GB     disk2s1
>
>  # Write out correctly label (wipes all data on drive)
>
>  % sudo diskutil eraseDisk FAT32 ONIE MBRFormat /dev/disk2
>  Started erase on disk2
>  Unmounting disk
>  Creating the partition map
>  Waiting for the disks to reappear
>  Formatting disk2s1 as MS-DOS (FAT32) with name ONIE
>  512 bytes per physical sector
>  /dev/rdisk2s1: 15697944 sectors in 1962243 FAT32 clusters (4096 bytes/cluster)
>  bps=512 spc=8 res=32 nft=2 mid=0xf8 spt=32 hds=255 hid=2 drv=0x80 bsec=15728638 bspf=15331 rdcl=2 infs=1 bkbs=6
>  Mounting disk
>  Finished erase on disk2
>
>  ```

The general algorithm for locating the installer on local storage
proceeds as follows:

```bash
    foreach $partition in /proc/partitions {
      if able to mount $partition then {
        if default file name exists {
          Add partition to found_list
        }
      }
    }

    foreach $partition in found_list {
      Run installer from $partition
    }
```

### Ethernet Management Port Configuration

In order to perform network based image discovery the Ethernet
management console must first be configured. The following
configuration methods are tried in order:

1.  Static configuration -- Set via the `ip` kernel command line
    argument
1.  DHCPv6 -- Planned, but not yet implemented
1.  DHCPv4
1.  Link Local IPv4 address (see [RFC-3927](https://tools.ietf.org/html/rfc3927))

The static configuration uses the `ip`
[Linux kernel command line argument](https://www.kernel.org/doc/Documentation/filesystems/nfs/nfsroot.txt).

The fall back IPv4 address is `192.168.3.10` for the first management
port, with `.11`, `.12`, etc. used for additional management ports if
necessary.

### DHCP Requests and Responses

DHCP provides a powerful and flexible mechanism for specifying the
installer URL exactly. During the DHCP request, ONIE sets a number of
options to help the DHCP server determine an appropriate response.

The following options are set during the request:

| Option | Name | ISC option-name | RFC |
|--------|------|-----------------|-----|
| 60  | Vendor Class Identifier | vendor-class-identifier | [RFC 2132](http://www.ietf.org/rfc/rfc2132.txt) |
| 77  | User Class | user-class | [RFC 2132](http://www.ietf.org/rfc/rfc2132.txt) |
| 125 | Vendor-Identifying Vendor-Specific Information | vivso | [RFC 3925](http://www.ietf.org/rfc/rfc3925.txt) |
| 55  | Parameter Request List | dhcp-parameter-request-list | [RFC 2132](http://www.ietf.org/rfc/rfc2132.txt) |

#### Vendor Class Identifier Option 60

The vendor class identifier option is the concatenation of two
strings, separated by the colon `:` character:

1.  The static string `onie_vendor`
1.  \<arch\>-\<vendor\>\_\<machine\>-r\<machine\_revision\>

For example, using the example x86\_64 machine, the string would be:

    onie_vendor:x86_64-VENDOR_MACHINE-r0

> **Note**
>
> For the exact DHCP Vendor Class Identifier used for your specific
> hardware platform please contact your NOS vendor or your hardware
> vendor.

See the [[Platform Name and Identification|Design-Spec-SW-Image-Discovery#platform-name-and-identification]] table for more about the platform name.

#### User Class -- Option 77

The user class option is set to the static string:

    onie_dhcp_user_class

#### Vendor-Identifying Vendor-Specific Information (VIVSO)

The VIVSO option allows for custom option namespaces, where the
namespace is identified by the
[32-bit IANA Private Enterprise Number](http://www.iana.org/assignments/enterprise-numbers). ONIE
currently uses the enterprise number `42623` to identify its custom
namespace.

The option codes within the ONIE namespace have a size of 1 byte. The
option payload length is also 1 byte.

Within this namespace, the following option codes are defined:

| Option Code | Name | Type | Example |
|-------------|------|------|---------|
| 1 | Installer URL | string | `http://10.0.1.205/nos_installer.bin` |
| 2 | Updater URL | string | `http://10.0.1.205/onie_update.bin` |
| 3 | Platform Name | string | VENDOR\_MACHINE |
| 4 | CPU Architecture | string | x86\_64 |
| 5 | Machine Revision | string | 0 |

See the [[Platform Name and Identification|Design-Spec-SW-Image-Discovery#platform-name-and-identification]] table for more information about the
platform name.

#### Parameter Request List -- Option 55

The parameter request list option encodes a list of requested
options. ONIE requests the following options:

| Option | Name | ISC option-name | Option Type | RFC | Example |
|--------|------|-----------------|-------------|-----|---------|
| 1   | Subnet Mask | subnet-mask | dotted quad | [2132](http://www.ietf.org/rfc/rfc2132.txt) | 255.255.255.0 |
| 3   | Default Gateway | routers | dotted quad | [2132](http://www.ietf.org/rfc/rfc2132.txt) | 10.0.1.2 |
| 6   | Domain Server | domain-name-servers | dotted quad | [2132](http://www.ietf.org/rfc/rfc2132.txt) | 10.0.1.2 |
| 7   | Log Server | log-servers | dotted quad | [2132](http://www.ietf.org/rfc/rfc2132.txt) | 10.0.1.2 |
| 12  | Hostname | host-name | string | [2132](http://www.ietf.org/rfc/rfc2132.txt) | switch-19 |
| 15  | Domain Name | domain-name | string | [2132](http://www.ietf.org/rfc/rfc2132.txt) | cumulusnetworks.com |
| 42  | NTP Servers | ntp-servers | dotted quad | [2132](http://www.ietf.org/rfc/rfc2132.txt) | 10.0.1.2 |
| 54  | DHCP Server Identifier | dhcp-server-identifier | dotted quad | [2132](http://www.ietf.org/rfc/rfc2132.txt) | 10.0.1.2 |
| 66  | TFTP Server Name | tftp-server-name | string | [2132](http://www.ietf.org/rfc/rfc2132.txt) | behemoth01 (requires DNS) |
| 67  | TFTP Bootfile Name | bootfile-name or filename | string | [2132](http://www.ietf.org/rfc/rfc2132.txt) | srv/installer.sh |
| 72  | HTTP Server IP | www-server | dotted quad | [2132](http://www.ietf.org/rfc/rfc2132.txt) | 10.0.1.251 |
| 114 | Default URL | default-url | string | [3679](http://www.ietf.org/rfc/rfc3679.txt) | `http://server/path/installer` |
| 150 | TFTP Server IP Address | next-server | dotted quad | [5859](http://www.ietf.org/rfc/rfc5859.txt) | 10.50.1.200 |

### HTTP Requests and HTTP Headers

All HTTP requests made by ONIE include a set of standard HTTP headers,
which an HTTP CGI automation system could utilize. The headers sent on
each HTTP request are:

| Header | Value | Example |
|--------|-------|---------|
| ONIE-SERIAL-NUMBER: | Serial number | XYZ123004 |
| ONIE-ETH-ADDR: | Management MAC address | 08:9e:01:62:d1:93 |
| ONIE-VENDOR-ID: | 32-bit IANA Private Enterprise Number in decimal | 12345 |
| ONIE-MACHINE: | \<vendor\>\_\<machine\> | VENDOR\_MACHINE |
| ONIE-MACHINE-REV: | \<machine\_revision\> | 0 |
| ONIE-ARCH: | CPU architecture | x86\_64 |
| ONIE-SECURITY-KEY: | Security key | d3b07384d-ac-6238ad5ff00 |
| ONIE-OPERATION: | ONIE mode of operation | `os-install` or `onie-update` |

### Exact Installer URLs From DHCPv4

The DHCP options discussed previously provide a number of ways to
express the **exact** URL of the NOS installer. When interpreting
URLs, ONIE accepts the following URI schemes:

- `http://server/path/....`
- `ftp://server/path/....`
- `tftp://server/path/....`

The following options can be used to form an exact URL.

| Option | Name | Comments |
|--------|------|----------|
| 125 | VIVSO | The *installer URL* option (code = 1) specified in the ONIE VIVSO. Options yields an exact URL. See [[Vendor-Identifying Vendor-Specific Information (VIVSO)|Design-Spec-SW-Image-Discovery#vendor-identifying-vendor-specific-information-vivso]] above. |
| 114 | Default URL | Intended for HTTP, but other URLs accepted. |
| 150 + 67 | TFTP server IP and TFTP bootfile | Both options required for an exact URL. |
| 66 + 67 | TFTP server name and TFTP bootfile | Both options required for an exact URL. Requires DNS. |

### Partial Installer URLs

Configuring a DHCP server for exact URLs may be impractical in certain
situations.

For example, consider an enterprise scenario where the corporate IT
department that controls the DHCP server is separate from the
application development department trying to prototype new Web
services. The application department wants to move quickly and
prototype their new solution as soon as possible. In this case,
waiting for the IT department to make DHCP server changes takes too
much time.

To allow for flexibility in the administration of the DHCP server,
ONIE can find an installer using partial DHCP information. ONIE uses a
default sequence of URL paths and default installer file names in conjunction
with partial DHCP information to find an installer.

See [[Default File Name Search Order|Design-Spec-SW-Image-Discovery#default-file-name-search-order]] for more information on the default file names
and search order.

The following DHCP option responses are used to locate an installer in
conjunction with the default file names:

| DHCP Options | Name | URL |
|--------------|------|-----|
| 67 | TFTP Bootfile | Contents of bootfile [[1](#_1)] |
| 72 | HTTP Server IP | `http://$http_server_ip/${onie_default_installer_names}` |
| 150 | TFTP Server IP | `http://$tftp_server_ip/${onie_default_installer_names}` |
| 54 | DHCP Server IP | `http://$dhcp_server_ip/${onie_default_installer_names}` |

#### Default ONIE image server name `onie-server`

If the default ONIE server name `onie-server` is resolvable by DNS it is included in the search for the default installer file names for both `http` and `tftp` protocols.  The following URLs are attempted:

    http://onie-server/${onie_default_installer_names}
    tftp://onie-server/${onie_default_installer_names}

#### TFTP Waterfall

ONIE includes a classic PXE-like TFTP waterfall. Given a TFTP server
address, ONIE attempts to download the installer using a sequence of
TFTP paths with decreasing levels of specificity.

The TFTP URL name has this format:

    tftp://$tftp_server_ip/$path_prefix/$onie_default_installer_name

The `$tftp_server_ip` comes from DHCP option 66.

The `$path_prefix` is determined in the following manner:

1.  First the `path_prefix` is built using the Ethernet management
    interface's MAC address using lower case hexadecimal with a dash
    separator. For example, with address `55:66:AA:BB:CC:DD` the
    `path_prefix` would be `55-66-aa-bb-cc-dd`.
1.  Next, the `path_prefix` is built using the Ethernet management
    interface's IP address in upper case hexadecimal. For example,
    `192.168.1.178 -> C0A801B2`. If the installer is not found at that
    location, remove the least significant hex digit and try again.
1.  Finally, look for the list of default file names at the root of
    the TFTP server.

Here is a complete list of the bootfile paths attempted using the
example MAC address, IP address and the example x86\_64 platform:

    55-66-aa-bb-cc-dd/onie-installer-<arch>-<vendor>_<machine>
    C0A801B2/onie-installer-<arch>-<vendor>_<machine>
    C0A801B/onie-installer-<arch>-<vendor>_<machine>
    C0A801/onie-installer-<arch>-<vendor>_<machine>
    C0A80/onie-installer-<arch>-<vendor>_<machine>
    C0A8/onie-installer-<arch>-<vendor>_<machine>
    C0A/onie-installer-<arch>-<vendor>_<machine>
    C0/onie-installer-<arch>-<vendor>_<machine>
    C/onie-installer-<arch>-<vendor>_<machine>
    onie-installer-<arch>-<vendor>_<machine>-<machine_revision>
    onie-installer-<arch>-<vendor>_<machine>
    onie-installer-<vendor>_<machine>
    onie-installer-<arch>
    onie-installer

See [[Default File Name Search Order|Design-Spec-SW-Image-Discovery#default-file-name-search-order]] for more information on the default file names
and search order.

#### HTTP IPv6 Neighbors

ONIE also queries its IPv6 link-local neighbors via HTTP for an
installer. The general algorithm follows:

1.  `ping6` the "all nodes" link local IPv6 multicast address,
    `ff02::1`.
1.  For each responding neighbor, try to download the default file
    names from the root of the Web server.

Here is an example the URLs used by this method:

    http://fe80::4638:39ff:fe00:139e%eth0/onie-installer-x86_64-VENDOR_MACHINE-r0
    http://fe80::4638:39ff:fe00:139e%eth0/onie-installer-x86_64-VENDOR_MACHINE
    http://fe80::4638:39ff:fe00:139e%eth0/onie-installer-VENDOR_MACHINE
    http://fe80::4638:39ff:fe00:139e%eth0/onie-installer-x86_64
    http://fe80::4638:39ff:fe00:139e%eth0/onie-installer
    http://fe80::4638:39ff:fe00:2659%eth0/onie-installer-x86_64-VENDOR_MACHINE-r0
    http://fe80::4638:39ff:fe00:2659%eth0/onie-installer-x86_64-VENDOR_MACHINE
    http://fe80::4638:39ff:fe00:2659%eth0/onie-installer-VENDOR_MACHINE
    http://fe80::4638:39ff:fe00:2659%eth0/onie-installer-x86_64
    http://fe80::4638:39ff:fe00:2659%eth0/onie-installer
    http://fe80::230:48ff:fe9f:1547%eth0/onie-installer-x86_64-VENDOR_MACHINE-r0
    http://fe80::230:48ff:fe9f:1547%eth0/onie-installer-x86_64-VENDOR_MACHINE
    http://fe80::230:48ff:fe9f:1547%eth0/onie-installer-VENDOR_MACHINE
    http://fe80::230:48ff:fe9f:1547%eth0/onie-installer-x86_64
    http://fe80::230:48ff:fe9f:1547%eth0/onie-installer

This makes it very simple to walk up to a switch and directly connect
a laptop to the Ethernet management port and install from a local HTTP
server.

See [[Default File Name Search Order|Design-Spec-SW-Image-Discovery#default-file-name-search-order]] for more information on the default file names
and search order.

## Execution Environment

After ONIE locates and downloads an installer, the next step is to run
the installer.

Prior to execution, ONIE prepares an execution environment:

- `chmod +x` on the downloaded installer.
- Export a number of environment variables, usable by the installer.
- Run the installer.

ONIE exports the following environment variables:

| Variable Name | Meaning |
|---------------|---------|
| onie\_exec\_url | Currently executing URL |
| onie\_platform | CPU architecture, vendor and machine name |
| onie\_vendor\_id | 32-bit IANA Private Enterprise Number in decimal |
| onie\_serial\_num | Device serial number |
| onie\_eth\_addr | MAC address for Ethernet management port |

In addition, any and all DHCP response options are exported, in the
style of BusyBox's `udhcpc`. A sample of those variables follows:

| Variable Name | Meaning |
|---------------|---------|
| onie\_disco\_dns | DNS Server |
| onie\_disco\_domain | Domain name from DNS |
| onie\_disco\_hostname | Switch hostname |
| onie\_disco\_interface | Ethernet management interface, like eth0 |
| onie\_disco\_ip | Ethernet management IP address |
| onie\_disco\_router | Gateway |
| onie\_disco\_serverid | DHCP server IP |
| onie\_disco\_siaddr | TFTP server IP |
| onie\_disco\_subnet | IP netmask |
| onie\_disco\_vivso | VIVSO option data |

See [[Network Operating System Interface|Design-Spec-SW-NOS-Interface#network-operating-system-interface]] for more about the NOS installer.

## Footnotes

<a name="_1"/>
[1] Try to intrepret the bootfile as a URL. This is a small abuse of the TFTP bootfile option, which has a precedent in other loading schemes such as [iPXE](http://ipxe.org/howto/dhcpd).

[[&lt;&lt; Previous: Linux Kernel|Design-Spec-SW-Linux-Kernel]] | [[Next: NOS Interface >>|Design-Spec-SW-NOS-Interface]]
