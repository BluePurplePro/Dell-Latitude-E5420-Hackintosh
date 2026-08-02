# Dell-Latitude-E5420-Hackintosh
OpenCore Bootloader EFI files needed to boot MacOS High Sierra successfully on the Dell Latitude E5420 Laptop

# DISCLAIMER
I do not condone piracy, this is for education purposes only.

# Acknowledgements
- Acidanthera for [OpenCore Bootloader](https://github.com/acidanthera/OpenCorePkg)
- Dortania for [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide)
  -  [Laptop Sandy Bridge](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/sandy-bridge.html)
  
# Deployment
To deploy this project properly, please obtain the EFI from this repository, generate new SystemSerialNumber, MLB, SystemUUID via [GenSMBIOS](https://github.com/corpnewt/gensmbios), then edit config.plist, and place the files onto the appropriate ESP EFI partition in order to boot using OpenCore bootloader and proceed with your installation of macOS.

# Hardware
_The hardware in this Machine is as follows_:
- CPU: Intel Core i5-2450M (Sandy Bridge)
- GPU: Intel HD Graphics 3000
- Mobo: Dell 0675PR
- Memory: 2x4GB DDR3 1333MHz
- Drive: Colorful SL300 128GB SATA III
- Keyboard & Touchpad: PS2
- Ethernet: Broadcom NetXtreme BCM5761 Gigabit Ethernet PCIe
- Wifi: Intel Centrino Advanced-N 6200
- Audio & Microphone: IDT 92HD90BXX
- Camera: USB integrated Webcam
- SD Card Reader: O2 Micro OZ600XXX Memory Card Reader
- Video Output: HDMI (digital) & VGA (analog)
- BIOS version: A14
- Screen resolution: 1366x768

# Result
_Working_:
- iGPU
- Audio & Microphone
- Wifi
- Keyboard
- Touchpad
- USB ports
- Brightness Keys (Fn F3 & Fn Insert)
- Camera
- HDMI
> [!NOTE]
> Laptop with 1600x900 display requires changing ``AAPL00,DualLink`` value to ``01000000`` in DeviceProperties ~> Add ~> PciRoot(0x0)/Pci(0x2,0x0)

_Not working_:
- Battery Status (Working for few days, after that it stop working)
- Power Management (CFG Lock)
- VGA Port
- Ethernet (Self Assign IP error, maybe MAC Address related?)

_Not tested_:
- SD Card reader
- Docking Station
- Express Card Reader

# BIOS Settings
- **General**
  - Boot List Option ~> UEFI (default setting: Legacy)

- **System Configuration**
  - System Management ~> ASF 2.0/DASH (default setting: Disabled)
  - Serial Port ~> Disabled
  - Parallel Port ~> Disabled
  - SATA Operation ~> AHCI (default setting: AHCI)

- **POST Behavior**
  - Fastboot ~> Thorough (default setting: Thorough)

- **Virtualization Support**
  - Virtualization ~> Enable Intel Virtualization Technology ~> Check
  
