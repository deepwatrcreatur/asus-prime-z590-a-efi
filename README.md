# ASUS PRIME Z590-A OpenCore EFI

This snapshot was captured after macOS Recovery reached the installer on an ASUS PRIME Z590-A with an Intel Core i5-10400, Radeon RX 6600, and Fanxiang S101Q SATA SSD. The monitor was connected to the Radeon. The machine was running DDR4-2666.

The EFI includes firmware-specific EC/USBX and RHUB ACPI tables. The `-radvesa` boot argument disables Radeon acceleration and was needed to reach the installer during testing. Ethernet in Recovery and macOS installation remain unverified.

The repository contains the EFI folder. Recovery media is supplied separately. Before using this config, populate `PlatformInfo → Generic` with your own MLB, ROM, SystemSerialNumber, and SystemUUID for the configured iMac20,1 model.

`Kernel -> Block` excludes `com.apple.iokit.IOBluetoothFamily` for Bluetooth-less builds to prevent a 31 s `BlueTool`/`bluetoothd` `/dev/cu.BLTH` crash loop that leaks Mach ports into `WirelessRadioManagerd` and `audioaccessoryd`. Remove or disable that block entry if you add a Bluetooth card/dongle.
