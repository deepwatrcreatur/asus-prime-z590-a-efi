# ASUS PRIME Z590-A OpenCore EFI

This snapshot was captured after macOS Recovery reached the installer on an ASUS PRIME Z590-A with an Intel Core i5-10400, Radeon RX 6600, and Fanxiang S101Q SATA SSD. The monitor was connected to the Radeon. The machine was running DDR4-2666.

The EFI includes firmware-specific EC/USBX and RHUB ACPI tables. The `-radvesa` boot argument disables Radeon acceleration and was needed to reach the installer during testing. Ethernet in Recovery and macOS installation remain unverified.

The repository contains the EFI folder. Recovery media is supplied separately. Before using this config, populate `PlatformInfo → Generic` with your own MLB, ROM, SystemSerialNumber, and SystemUUID for the configured iMac20,1 model.

`Kernel -> Block` excludes `com.apple.iokit.IOBluetoothFamily` for Bluetooth-less builds to prevent a 31 s `BlueTool`/`bluetoothd` `/dev/cu.BLTH` crash loop that leaks Mach ports into `WirelessRadioManagerd` and `audioaccessoryd`. Remove or disable that block entry if you add a Bluetooth card/dongle.

### Networking (AppleVTD + Native DriverKit)

`Kernel -> Quirks` sets `DisableIoMapper = false` and `DisableIoMapperMapping = true` so macOS initializes `AppleVTD` (VT-d enabled in BIOS, ignoring Z590 DMAR RMRR entries). With `AppleVTD` active on macOS 26.7.3 (Tahoe), both NICs run on Apple's built-in userspace DriverKit extensions with `AppleIGC.kext` disabled (`Enabled = false`):

- **Mellanox ConnectX-4 Lx (`15b3:1015`):** `com.apple.DriverKit-AppleEthernetMLX5` (tested at line rate on 10GBASE-SR and 25GBASE-SR).
- **Onboard Intel I225-V (`8086:15f3` rev 03):** `com.apple.DriverKit-AppleEthernetE1000` (avoids the Tahoe `AppleVTD` DMA fault in upstream `AppleIGC` v1.9 and the `M_PKTHDR` RX panic in `dr0pmead/AppleIGC` v1.8.1).
