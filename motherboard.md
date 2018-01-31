# chipset
| feature | comment
| ------- | -------
| BIOS | The BIOS/UEFI firmware must support the CPU.
| DMI (Direct Media Interface) | Link between the northbridge and southbridge (Intel proprietary).
| HSIO lanes | [HSIO lanes are the layer beneath PCIE lanes in the chipset ...](https://www.reddit.com/r/buildapc/comments/74aytc/whats_the_difference_between_pcie_and_hsio_lanes/)
| Hz | The motherboard `Hz` has to be equal to the [RAM](ram) `Hz` and `V`.
| IOMMU (Input-Output Memory Management Unit) | I/O virtualization requires support by the CPU and BIOS/UEFI firmware. Allows "passthrough" of hardware devices.
| IPMI (Intelligent Platform Management Interface) | A network connector that works independently of the operating system. Enables monitoring of e.g. system voltages, temperatures, fans, power supplies. Enables control of e.g. power switch.
| PCIe lanes | How many available? How many can be used simultaneously?
| PCH (Platform Controller Hub) |
| TDP (Thermal Design Power) | The motherboard `TDP` has to be equal or lower than the [CPU TDP](cpu#tdp).

## AMD
## 2018
| model | target | notable differences
| ----- | -------| -------------------
| X370 | Enthusiast | Overclocking, CrossFire, SLI
| B350 | Mainstream | Overclocking
| A320 | Essential |
| X300 | Enthusiast SFF | Overclocking
| A300 | Essential SFF |

## Intel
### 2018
| specification | Z370
| ------------- | ----
|

### 2017
| specification | B150 | B250 | C232 | C236 | H110 | H170 | H270 | Q170 | Q270 | Z170 | Z270
| ------------- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ----
| market | | business | server, workstation | server, workstation | consumer |  | | | | | consumer, gaming
| Bus Speed | 8 GT/s DMI3 | 8 GT/s DMI3 | 8 GT/s DMI3 | 8 GT/s DMI3 | 5 GT/s DMI2 | 8 GT/s DMI3 | 8 GT/s DMI3 |  8 GT/s DMI3  | 8 GT/s DMI3 | 8 GT/s DMI3 | 8 GT/s DMI3
| TDP | 6 W | 6 W | 6 W | 6 W | 6 W | 6 W | 6 W | 6 W | 6 W | 6 W | 6 W
| Overclocking | No | No | No | No | No | No | No | No | No | Yes | Yes
| Embedded Options Available | No | No | No | Yes | Yes | No | No | Yes | No | No | No
| # of DIMMs per channel | 2 | 2 | 2 | 2 | 1 | 2 | 2 | 2 | 2 | 2 | 2
| # of Displays Supported | 3 | 3 | 0 | 3 | 2 | 3 | 3 | 3 | 3 | 3 | 3
| PCI Express Revision | 3.0 | 3.0 | 3.0 | 3.0 | 2.0 | 3.0 | 3.0 | 3.0 | 3.0 | 3.0 | 3.0
| PCI Express Configurations | x1, x2, x4 | x1, x2, x4 | x1, x2, x4 | x1, x2, x4 | x1, x2, x4 | x1, x2, x4 | x1, x2, x4 | x1, x2, x4 | x1, x2, x4 | x1, x2, x4 | x1, x2, x4
| Max # of PCI Express Lanes | 8 | 12 | 8 | 20 | 6 | 16 | 20 | 20 | 24 | 20 | 24
| # of USB Ports | 12 | 12 | 12 | 14 | 10 | 14 | 14 | 14 | 14 | 14 | 14
| USB Revision | 3.0/2.0 | 3.0/2.0 | 3.0/2.0 | 3.0/2.0 | 3.0/2.0 | 3.0/2.0 | 3.0/2.0 | 3.0/2.0 | 3.0/2.0 | 3.0/2.0 | 3.0/2.0
| USB 3.0 | Up to 6 | 6 | Up to 6 | Up to 10 | Up to 4 | Up to 8 | 8 | Up to 10 | Up to 10 | Up to 10 | Up to 10
| USB 2.0 | Up to 12 | Up to 12 | 6 | 4 | Up to 10 | Up to 14 | Up to 14 | Up to 14 | Up to 14 | Up to 14 |  Up to 14
| Max # of SATA 6.0 Gb/s Ports | 6 | 6 | 6 | 8 | 4 | 6 | 6 | 6 | 6 | 6 | 6
| RAID Configuration | N/A | N/A | 0/1/5/10 | 0/1/5/10 | N/A | PCIe* 0,1,5 / SATA 0,1,5,10 | PCIe* 0,1,5 / SATA 0,1,5,10 | PCIe* 0,1,5 / SATA 0,1,5,10 | PCIe* 0,1,5 / SATA 0,1,5,10 | PCIe* 0,1,5 / SATA 0,1,5,10 | PCIe* 0,1,5 / SATA 0,1,5,10
| Integrated LAN | Integrated MAC | Integrated MAC | Integrated MAC | Integrated MAC | Integrated MAC | Integrated MAC | Integrated MAC | Integrated MAC | Integrated MAC | Integrated MAC | Integrated MAC
| Supported Processor PCI Express Port Revision | | | 3 | 3 | | | | | |
| Supported Processor PCI Express Port Configurations | 1x16 | 1x16 | 1x16, 2x8, 1x8+2x4 | 1x16, 2x8, 1x8+2x4 | 1x16 | 1x16 | 1x16 | 1x16 or 2x8 or 1x8+2x4 | 1x16 or 2x8 or 1x8+2x4 | 1x16 or 2x8 or 1x8+2x4 | 1x16 or 2x8 or 1x8+2x4
| Optane Memory Supported | No | Yes |  | Yes | No | No | Yes | No | Yes | No | Yes
| VT-d | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
| vPro | No | No | No | Yes | No | No | No | Yes | Yes | No | No
| ME Firmware Version | 11 | 11 |  | 11 | 11 | 11 | 11 | 11 | 11 | 11 | 11
| HD Audio Technology | Yes | Yes | | | Yes | Yes | Yes | Yes | Yes | Yes | Yes
| Rapid Storage Technology | Yes | Yes | No | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes
| Rapid Storage Technology enterprise | No | No | Yes | Yes | No | No | No | No | No | No | No
| Node Manager | | | No | Yes | | | | | | | |
| Standard Manageability | No | No | No | Yes | No | No | No | Yes | Yes | No | No
| Smart Response Technology | No | No | No | Yes | No | Yes | No | Yes | Yes | Yes
| SIPP | No | No | | | No | No | No | Yes | Yes | No | No
| Rapid Storage Technology for PCI Storage | No | Yes | | | No | Yes | Yes | Yes | Yes | Yes | Yes
| Smart Sound Technology | Yes | Yes | | | No | Yes | Yes | Yes | Yes | Yes | Yes | Yes
| PTT | Yes | Yes | | | Yes | Yes | Yes | Yes | Yes | Yes | Yes
| Trusted Execution Technology | No | No | Yes | Yes | No | No | No | Yes | Yes | No | No
| Boot Guard | Yes | Yes | | | Yes | Yes | Yes | Yes | Yes | Yes | Yes

# connector
* Which [connector](connector) [form factors](connector#form-factor) and [interfaces](connector#interface) are implemented?
* Where are all the [connectors](connector)?;
  * affects the cable management,
  * affects the size and positioning of coolers, expansion cards.

| port | comment
| ---- | -------
| controller | Is port connected to the chipset via a controller?
| chipset | Is port directly connected to the chipset (faster)?
| fan |
| PS/2 | Keyboard and mouse connectors.
| PSU |

## RAM
* [Does the motherboard supports registered (buffered) or unregistered memory (unbuffered)?](memory#dimm)

### Multi-channel memory architecture
* Dual Channel Memory Architecture
* Triple-channel architecture
* Quad-channel architecture
* (Hex) Six-channel architecture
* (Octa) Eight-channel architecture

# form factor
*  [Wikipedia Computer form factor  Comparisons](https://en.wikipedia.org/wiki/Computer_form_factor#Comparisons)

In order of width size.
| variant | variance | implementation | width (mm) | depth (mm)
| ------- | -------- | -------------- | ---------- | ----------
| ATX     | Ultra    |                | 367        | 244
| WTX     |          |                | 356        | 428
| AT      |          |                | 350        | 305
| HPTX    |          |                | 345        | 381
| ATX     | XL       | Microstar      | 345        | 264
| ATX     | XL       | Gigabyte       | ?          | ?
| ATX     | XL       | EVGA           | 343        | 262
| LPX     |          |                | 330        | 229
| AT      | Baby     |                | 330        | 216
| BTX     |          |                | 325        | 267
| EATX    |          |                | 305        | 330
| EATX    |          | #1             | 305        | 257
| EATX    |          | #2             | 305        | 264
| EATX    |          | #3             | 305        | 267
| EATX    |          | #3             | 305        | 272
| SSI     | EEB      |                | 305        | 330
| SSI     | CEB      |                | 305        | 267
| ATX     | standard |                | 305        | 244
| BTX     | Micro    |                | 264        | 267
| NLX     |          |                | 254        | 228
| ATX     | Micro (µATX, mATX, uATX) | | 244       | 244
| ATX     | Flex     |                | 229        | 191
| DTX     |          |                | 203        | 244
| DTX     | Mini     |                | 203        | 170
| EBX     |          |                | 203        | 146
| SSI     | Half     | ASUS           | 174        | 458
| SSI     | Half     | Intel          | 173        | 351
| ITX     | Mini     |                | 170        | 170
| ITX     | Thin Mini |               | 170        | 170
| EPIC (Express) |   |                | 165        | 115
| ATX     | Mini     |                | 150        | 150
| ESM     |          |                | 149        | 71
| STX     | Mini     |                | 140        | 147
| COM Express |      |                | 125        | 95
| ESMexpress |       |                | 125        | 95
| ITX     | Nano     |                | 120        | 120
| ETX     |          |                | 114        | 95
| XTX     |          |                | 114        | 95
| NUC     |          |                | 102        | 102
| ITX     | Pico     |                | 100        | 72
| PC/104  | Plus     |                | 96         | 90
| ESMini  |          |                | 95         | 55
| SMARC   |          |                | 82         | 80
| Qseven  |          |                | 70         | 70
| ITX     | mobile   |                | 60         | 60
| CoreExpress |      |                | 58         | 65

# socket
Determines support for the current and future [CPUs](cpu): [AMD](cpu#amd), [Intel](#intel).

* Ensure that the motherboard factory installed BIOS supports the CPU.
* Recommended feature: PXE boot.
* Recommended feature: BIOS update through BIOS.
