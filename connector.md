# form factor

## M.2
| key | code | interface | common use
| --- | ---- | --------- | ----------
| A   | `1630`, `2230`, `3030` | `PCIe` x2, `USB 2.0`, `I2C`, `DisplayPort` x4 | `Wi-Fi`, `Bluetooth`, cellular cards
| B   | `3042`, `2230`, `2242`, `2260`, `2280`, `22110` | `PCIe` x2, `SATA`, `USB 2.0`, `USB 3.0`, `audio`, `PCM`, `IUM`, `SSIC`, `I2C` | `SATA` and `PCIe` x2 SSDs
| E   | `1630`, `2230`, `3030` | `PCIe` x2, `USB 2.0`, `I2C`, `SDIO`, `UART`, `PCM` | `Wi-Fi`, `Bluetooth`, cellular cards
| M   | `2242`, `2260`, `2280`, `22110` | `PCIe` x4, `SATA` | `PCIe` x4 SSD

## U.2
The U.2, formerly known as `SFF-8639`, is a 2.5" form factor that implements the [NVMe](NVMe-(Non-Volatile-Memory-Host-Controller-Interface-Specification)) interface. The form factor allows a larger physical size for devices. A larger physical device size allows heat to dissipate better, and provides room for more flash memory chips, which translates to more storage space.

# interface
| name | comment
| ---- | -------
| AHCI (Advance Host Controller Interface) | An interface for [SATA](#sata).
| IEEE 1394 | Also known as `FireWire`, `i.LINK`, `Lynx`.
| NVMe (Non-Volatile Memory Express) | [A NVMe is a HCI (Host Controller Interface) Specification (NVMHCI, NVMHCIS) for accessing non-volatile storage media attached via a PCI Express (PCIe) bus.](https://en.wikipedia.org/wiki/NVM_Express).
| PCI (Peripheral Component Interconnect) | Conventional `PCI` and `PCI-X (Peripheral Component Interconnect eXtended)` are superseded by [PCI Express](https://en.wikipedia.org/wiki/PCI_Express).
| PWM (Pulse Width Modulation) | The fourth pin of a fan control connector that allows more precise control of the fan speed using PWM instead of voltage regulation. Two pins are for ground (-) and live wire (+) respectively. The third connector is for the tachometric (tach) signal, which provides information about the fan RPM (Revolutions Per Minute), that is, the fan speed.

## PCIe
| alias
| ----
| Peripheral Component Interconnect Express
| PCI Express
| PCI-e

| version | transfer rate | throughput per lane
| ------- | ------------- | --------------------
| 5.0 | 32.0 GT/s | 3938 MB/s
| 4.0 | 16.0 GT/s | 1969 MB/s
| 3.0 |  8.0 GT/s | 984.6 MB/s
| 2.0 |  5.0 GT/s | 500 MB/s
| 1.0 |  2.5 GT/s | 250 MB/s

## SATA
| alias
| -----
| Serial Advanced Technology Attachment
| Serial AT Attachment
| Serial ATA

| revision | transfer speed
| -------- | --------------
| 3.2 | `16 Gb/s`, `1969 MB/s`
| 3.0 | `6 Gb/s`, `600 MB/s`
| 2.0 | `3 Gb/s`, `300 MB/s`
| 1.0 | `1.5 Gb/s`, `150 MB/s`

| connector | comment
| --------- | -------
| micro
| power
| slimline
| standard data

### eSATA
| alias
| -----
| external SATA

### eSATAp
| alias
| -----
| Power over eSATA
| Power eSATA
| eSATA/USB Combo
| eSATA USB Hybrid Port/EUHP

### mSATA
| alias
| -----
| smaller size SSDs

### SATAe
| alias
| -----
| SATA Express

The SATAe uses `2` `PCIe` lanes, and is compatible with both [SATA](#sata) and [PCIe](#pcie).

| connector | comment
| --------- | -------
| device cable receptacle
| device plug
| host cable receptacle
| host plug
| host receptacle

## SCSI
| alias
| -----
| Small Computer System Interface

### SAS
| alias
| -----
| Serial Attached SCSI

Replaces `Parallel SCSI`.

| version | transfer speed
| ------- | --------------
| 1 (2005) | `3 Gb/s`
| 2 (2009) | `6 Gb/s`
| 3 (2013) | `12 Gb/s`
| 4 (2017) | `22.5 Gb/s`

### USB
| year | version | speed (bit) | speed (byte) | lanes | modifier
| ---- | ------- | ----------- | ------------ | ----- | --------
| 1996 | 1.0 | `1.5 Mb/s` | `187.5 KB/s` | LS (Low Speed)
| 1996 | 1.0 | `12 Mb/s` | `1.5 MB/s` | | FS (Full Speed)
| 2000 | 2.0 | `480 Mb/s` | `60 MB/s` | | HS (High Speed, Hi-Speed)
| 2008 | 3.0 | `5 Gb/s` | `625 MB/s` | | SS (SuperSpeed)
| 2013 | 3.1 Gen 1 | `5 Gb/s` | `625 MB/s` | | SS (SuperSpeed)
| 2013 | 3.1 Gen 2 | `10 Gb/s` | `1.25 GB/s` | 1 | SS+ (SuperSpeed+)
| 2017 | 3.2 Gen 1x1 | `5 Gb/s` | `625 MB/s` | 1 | SS (SuperSpeed)
| 2017 | 3.2 Gen 1x2 | `10 Gb/s` | `1.25 GB/s` | 2 | SS (SuperSpeed)
| 2017 | 3.2 Gen 2x1 | `10 Gb/s` | `1.25 GB/s` | 1 | SS+ (SuperSpeed+)
| 2017 | 3.2 Gen 2x2 | `20 Gb/s` | `2.5 GB/s` | 2 | SS+ (SuperSpeed+)

| connector | comment
| --------- | -------
| A-Type
| A-Type (3.0)
| B-Type
| B-Type (3.0)
| Type-C
| Micro-A
| Micro B
| Micro B (3.0)
| Mini-b (5-pin)
| Mini-b (4-pin)

## IEEE 802
### IEEE 802.3
| alias
| -----
| Ethernet
| LAN

| standard | date | speed | cable
| -------- | ---- | ----- | -----
| 802.3-2008 (revision) | 2008 | `1 Gb` | copper, fiber, twisted pair
| 802.3ae (introduced) | 2002 | `10 Gb` | fiber
| 802.3u (introduced) | 1995 | `100 Mb` | copper, fiber

| connector | category | comment
| --------- | -------- | -------
| RJ45 (8P8C modular connector) | cat3-6
| GG45 (GigaGate) | cat7 | Backwards compatible with RJ45.

If the LAN controller is connected to the motherboard PCI bus, it will not be able to deliver the full `1000 Mb/s` speed due to the bandwidth limitation (`133 MB/s`) of the PCI bus. The motherboard has to support equal high-throughput expansion slots.

### IEEE 802.11
| alias
| -----
| WiFi
| Wireless LAN
| WLAN
