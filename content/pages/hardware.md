# My Hardware

I am a big fan of Ubiquiti UniFi hardware and its software. UniFi Network lets me manage my gateway, switch, and access points in one place. I use it to check connections, view traffic, and change settings.

I use UniFi Drive on my UNAS Pro to manage storage, shared folders, and users. The NAS stores my files. My Proxmox nodes run the applications, containers, and virtual machines.

This page lists the equipment in my homelab and what I use it for.

## Hardware overview

| Photo | Hardware | Quantity | What I use it for |
| :--- | :--- | :--- | :--- |
| ![UDM SE](/images/hardware/udm-se.webp) | [UDM SE](https://eu.store.ui.com/eu/en/products/udm-se) | 1 device | Internet gateway and network management |
| ![UNAS Pro](/images/hardware/unas-pro.webp) | [UNAS Pro](https://eu.store.ui.com/eu/en/products/unas-pro) | 1 device | Media, backups, and personal files |
| ![Seagate Exos X22 22 TB](/images/hardware/seagate-exos-x22-22tb.png) | [Seagate Exos X22 22 TB](https://tweakers.net/pricewatch/1937676/seagate-exos-x22-sata-standard-model-22tb.html) | 5 drives | Storage in my UNAS Pro; 110 TB raw |
| ![UPS 2U](/images/hardware/ups-2u.webp) | [UPS 2U](https://eu.store.ui.com/eu/en/products/ups-2u-eu) | 1 device | Backup power |
| ![USW Aggregation](/images/hardware/usw-aggregation.webp) | [USW Aggregation](https://eu.store.ui.com/eu/en/products/usw-aggregation) | 1 device | Connecting my Proxmox nodes at 10 Gb/s |
| ![U6 Pro](/images/hardware/u6-pro.webp) | [U6 Pro](https://eu.store.ui.com/eu/en/products/u6-pro) | 2 devices | Wi-Fi at home |
| ![G4 Instant](/images/hardware/g4-instant.webp) | [G4 Instant](https://eu.store.ui.com/eu/en/products/camera-g4-instant) | 1 device | Watching my rack and front door |
| ![Minisforum MS-01](/images/hardware/minisforum-ms-01.png) | [Minisforum MS-01](https://www.minisforum.com/products/minisforum-ms-01) | 4 devices | Proxmox nodes with Intel Core i9-13900H |
| ![SilverStone SST-RCP2B-480](/images/hardware/silverstone-rcp2b-480.jpg) | [SilverStone SST-RCP2B-480](https://www.newegg.com/p/2BA-00BY-00004) | 2 devices | Rack cooling |
| ![Extralink 1U rack shelf](/images/hardware/extralink-shelf-350mm.webp) | [Extralink 1U rack shelf](https://www.amazon.nl/dp/B09X78G288) | 3 shelves | Supporting equipment in my rack |
| ![Crucial 32 GB DDR5 memory](/images/hardware/crucial-32gb-ddr5.jpg) | [Crucial 32 GB DDR5](https://www.amazon.nl/dp/B0BLTDRRLF) | 6 modules | 2 × 32 GB per server in three Proxmox nodes |
| ![Crucial 48 GB DDR5 memory](/images/hardware/crucial-48gb-ddr5.jpg) | [Crucial 48 GB DDR5](https://www.amazon.nl/dp/B0C79K5VGZ) | 2 modules | 2 × 48 GB in one Proxmox node |
| ![Samsung 980 NVMe 1 TB](/images/hardware/samsung-980-1tb.png) | [Samsung 980 NVMe 1 TB](https://www.bol.com/nl/nl/p/samsung-980-m-2-interne-ssd-nvme-1tb/9300000025354350/) | 4 SSDs | One 1 TB SSD in each Proxmox node |

Product photos: Ubiquiti, Minisforum, Seagate, Samsung, SilverStone (via [Newegg](https://www.newegg.com/p/2BA-00BY-00004)), Extralink (via [Batna24](https://www.batna24.com/gb/p/rack-cabinet-accessories/extralink-1u-350mm-black-shelf-19-for-wall-cabinets)), and Crucial (via Amazon). Select a product name to view its product page.

## Network

### UDM SE

The UDM SE connects my home network to the internet. It also runs UniFi Network to manage my network devices.

I use it to change network settings and check my switch, access points, and connected devices. This is also where I look when a connection is not working.

### USW Aggregation

My Proxmox nodes connect to the USW Aggregation at 10 Gb/s using DAC (Direct Attach Copper) cables. These plug into the SFP+ ports without separate transceivers or fibre cables.

I use these connections to move data between the nodes. They give me more bandwidth than a 1 Gb/s connection.

## Storage

### UNAS Pro

My UNAS Pro stores media, backups, and personal files. I also use it to share files over my network.

In UniFi Drive, I create shared folders, manage users, and set folder access. I can also check the drives and available space.

I prefer to keep file storage on the NAS and applications on my Proxmox nodes.

### 5 × Seagate Exos X22 22 TB

The UNAS Pro contains five Seagate Exos X22 drives. Each is a 3.5-inch SATA drive with a capacity of 22 TB.

Together, the five drives give me **110 TB of raw storage**. The space available for files is lower and depends on the storage layout and formatting.

You can find the technical details in the [Seagate Exos X22 datasheet](https://www.seagate.com/content/dam/seagate/en/content-fragments/products/datasheets/exos-x22/exos-x22-DS2080-2209US-en_US.pdf).

## Power

### UPS 2U

I used to have a CyberPower UPS. When the UniFi UPS 2U came out, I bought it straight away because it looks good alongside the rest of my UniFi hardware.

The UPS keeps connected equipment running from its battery during a power cut. How long it lasts depends on the power the equipment uses.

## Wi-Fi

### 2 × U6 Pro

I use two U6 Pro access points for Wi-Fi at home. Both are managed through UniFi Network, together with the rest of my network equipment.

The two access points provide Wi-Fi in different parts of the house. In UniFi Network, I can change settings and see which devices are connected to each one.

## Camera

### G4 Instant

The G4 Instant points at my rack in the hallway. It also shows the front door, so I can keep an eye on the entrance.

I use UniFi Protect to view the camera, watch recordings, and change its settings.

It connects over Wi-Fi and needs a power cable, but no network cable.

## Proxmox nodes

### 4 × Minisforum MS-01 (i9-13900H)

I have four Minisforum MS-01 systems, each with an Intel Core i9-13900H processor. I use them as Proxmox nodes to run my virtual machines and containers.

I chose them to use less power than my older servers. They take up less space and have enough processing power for my services.

I use the built-in 10 Gb/s SFP+ ports to connect them to the USW Aggregation with DAC cables.

In the Proxmox web interface, I manage the VMs and containers, assign resources, and take snapshots before changes. I use separate VMs when I want to test software.

### Memory in my Proxmox nodes

All four MS-01 systems use Crucial DDR5 SO-DIMM memory:

- **Three servers have 64 GB each:** two 32 GB modules per server, so six modules in total.
- **One server has 96 GB:** two 48 GB modules.

That gives me **288 GB of RAM across the four servers**. Each node uses two memory modules.

The two 48 GB modules come from one [96 GB kit, CT2K48G56C46S5](https://www.amazon.nl/dp/B0C79K5VGZ). The memory is rated DDR5-5600.

### SSDs in my Proxmox nodes

Each MS-01 has one Samsung 980 1 TB NVMe SSD. That is four SSDs in total, with 1 TB of local storage per server.

These M.2 SSDs use PCIe 3.0 and NVMe. They are installed inside the servers. The UNAS Pro provides separate file storage.

## Rack shelves

### 3 × Extralink 1U rack shelf

I have three black Extralink shelves in my rack. Each shelf fits a standard 19-inch rack, takes up 1U, and is 350 mm deep.

The steel shelves hold equipment without rack mounts. They have ventilation slots for airflow.

## Cooling

### 2 × SilverStone SST-RCP2B-480

I use two SilverStone SST-RCP2B-480 panels to help move air through my racks. Each panel takes up 2U in a standard 19-inch rack and has four 80mm fans.

Each panel has a speed control knob and an on/off switch. Each fan has a status LED. I adjust the speed to control airflow and noise.

## Hardware I used before

These are some of the devices from my older setups. The photos are my own. Select a photo to open the full image.

| Photo | Hardware | Details | Notes |
| :--- | :--- | :--- | :--- |
| [![X-Case 24-bay storage servers](/images/hardware/previous-xcase-storage-servers.jpeg)](/images/hardware/previous-xcase-storage-servers.jpeg) | X-Case 24-bay storage servers | 2 servers | Storage servers from an older setup |
| [![Ubiquiti EdgeRouter Pro ERPro-8](/images/hardware/previous-edgerouter-pro.jpeg)](/images/hardware/previous-edgerouter-pro.jpeg) | [Ubiquiti EdgeRouter Pro (ERPro-8)](https://dl.ubnt.com/qsg/ERPro-8/ERPro-8_EN.html) | 1 device | An earlier router in my homelab |
| [![UniFi Security Gateway Pro USG-PRO-4](/images/hardware/previous-usg-pro-4.jpeg)](/images/hardware/previous-usg-pro-4.jpeg) | [UniFi Security Gateway Pro (USG-PRO-4)](https://dl.ui.com/datasheets/unifi/UniFi_Security_Gateway_DS.pdf) | 1 device | A gateway managed through the UniFi Controller |
| [![UniFi Cloud Key Gen2](/images/hardware/previous-cloud-key-gen2.jpeg)](/images/hardware/previous-cloud-key-gen2.jpeg) | [UniFi Cloud Key Gen2](https://dl.ui.com/qsg/UCK-G2/UCK-G2_EN.html) | Controller | My earlier UniFi controller |
| [![Ubiquiti EdgeSwitch 24 Lite](/images/hardware/previous-edgeswitch-24-lite.jpeg)](/images/hardware/previous-edgeswitch-24-lite.jpeg) | [Ubiquiti EdgeSwitch 24 Lite](https://dl.ui.com/qsg/ES-24-Lite/ES-24-Lite_EN.html) | Switch | 24 Gigabit ports and two SFP ports |
| [![Synology RT2600ac](/images/hardware/previous-synology-rt2600ac.jpeg)](/images/hardware/previous-synology-rt2600ac.jpeg) | [Synology RT2600ac](https://www.synology.com/en-global/products/RT2600ac) | Router | A router from my earlier home network |
| [![Synology MR2200ac](/images/hardware/previous-synology-mr2200ac.jpeg)](/images/hardware/previous-synology-mr2200ac.jpeg) | [Synology MR2200ac](https://www.synology.com/en-global/products/MR2200ac) | Mesh router | Wi-Fi hardware from an older setup |
| [![Synology DiskStation](/images/hardware/previous-synology-diskstation.jpeg)](/images/hardware/previous-synology-diskstation.jpeg) | Synology DiskStation | 5 bays | One of my earlier NAS systems |
| [![Synology RX1217](/images/hardware/previous-synology-rx1217.jpeg)](/images/hardware/previous-synology-rx1217.jpeg) | [Synology RX1217](https://www.synology.com/en-global/products/RX1217) | 12 bays | An expansion unit for a Synology RackStation |
| [![Synology M2D18](/images/hardware/previous-synology-m2d18.jpeg)](/images/hardware/previous-synology-m2d18.jpeg) | [Synology M2D18](https://www.synology.com/en-us/products/M2D18) | SSD adapter | Two M.2 SSD slots for a supported NAS |
| [![WD Ultrastar DC HC550 18 TB](/images/hardware/previous-wd-ultrastar-hc550-18tb.jpeg)](/images/hardware/previous-wd-ultrastar-hc550-18tb.jpeg) | [WD Ultrastar DC HC550 18 TB](https://documents.westerndigital.com/content/dam/doc-library/en_us/assets/public/western-digital/product/data-center-drives/ultrastar-dc-hc500-series/data-sheet-ultrastar-dc-hc550.pdf) | Hard drive | An 18 TB SATA drive from an older setup |
| [![Minisforum UM773 Lite](/images/hardware/previous-minisforum-um773-lite.jpeg)](/images/hardware/previous-minisforum-um773-lite.jpeg) | [Minisforum UM773 Lite](https://store.minisforum.com/products/minisforum-um773-lite-mini-pc) | Mini PC | An earlier mini PC with a Ryzen 7 7735HS |
| [![ATEN MasterView LCD KVM](/images/hardware/previous-aten-lcd-console.jpeg)](/images/hardware/previous-aten-lcd-console.jpeg) | [ATEN MasterView LCD KVM](https://www.aten.com/global/en/products/kvm/lcd-kvm-switches/) | Rack console | A screen, keyboard, and touchpad in the rack |
| [![OnePlus Android phone](/images/hardware/previous-oneplus-phone.jpeg)](/images/hardware/previous-oneplus-phone.jpeg) | OnePlus Android phone | Phone | A short switch from iPhone to Android |
| [![APC rackmount UPS](/images/hardware/previous-apc-ups.jpeg)](/images/hardware/previous-apc-ups.jpeg) | APC rackmount UPS | UPS | Backup power in an older setup |
| [![Rackmount server case with drive bays](/images/hardware/previous-rackmount-case-open.jpeg)](/images/hardware/previous-rackmount-case-open.jpeg) | Rackmount server case with drive bays | Server case | An older case with a lockable front door |

### X-Case 24-bay storage servers

I bought these two storage server cases from X-Case in the UK. They were made in China and each has 24 drive bays. I used them in an older storage setup.

### Ubiquiti EdgeRouter Pro (ERPro-8)

The EdgeRouter Pro is an older router from Ubiquiti's EdgeMAX range. It runs EdgeOS and has eight Gigabit routing ports. Two of those are combination RJ45/SFP ports. These are 1 Gb/s SFP ports, not the 10 Gb/s SFP+ connections in my current setup.

### UniFi Security Gateway Pro (USG-PRO-4)

The USG-PRO-4 is a rackmount gateway from an earlier UniFi setup. It is managed through the UniFi Controller. It has two Gigabit LAN ports and two Gigabit WAN ports with RJ45/SFP options.

### UniFi Cloud Key Gen2

The Cloud Key Gen2 ran the UniFi controller in an earlier setup. It gave me a separate device for managing the UniFi network. The small display showed its status.

### Ubiquiti EdgeSwitch 24 Lite

I used this EdgeSwitch before my current switches. It has 24 Gigabit Ethernet ports and two 1 Gb/s SFP ports. It is part of Ubiquiti's EdgeMAX range and is managed separately from UniFi.

### Synology RT2600ac and MR2200ac

I also used Synology routers in my home network. The RT2600ac is a dual-band Wi-Fi 5 router with four external antennas. The smaller MR2200ac is a tri-band Wi-Fi 5 mesh router. Both use Synology Router Manager, or SRM, for their settings.

### Synology DiskStation

This five-bay DiskStation was one of my earlier NAS systems. I managed it through Synology's DSM software. It was part of my storage setup before the equipment I use today.

### Synology RX1217

I also used this 12-bay rackmount expansion unit. It adds drive bays to a compatible Synology RackStation. It needs a connected NAS and does not run as a separate server.

### Synology M2D18

This PCIe adapter adds two M.2 SSD slots to supported Synology NAS models. It is used for SSD cache. Support for SATA or NVMe SSDs depends on the NAS model.

### WD Ultrastar DC HC550 18 TB

I used WD Ultrastar drives in an earlier storage setup. The one in the photo is an 18 TB DC HC550, model WUH721818ALE6L4. It is a 3.5-inch hard drive with a SATA 6 Gb/s connection.

### Minisforum UM773 Lite

I bought the UM773 Lite as a test system to see if Minisforum was a good choice for me. It has an AMD Ryzen 7 7735HS processor. I now use four Minisforum MS-01 systems as my Proxmox nodes.

### ATEN MasterView LCD KVM

I used this pull-out console to work on servers at the rack. It combines a screen, keyboard, touchpad, and KVM switch. KVM means keyboard, video, and mouse. It lets one console control several connected computers.

### OnePlus Android phone

I used this OnePlus for a while between iPhones. It was a good Android phone, but I still preferred using Apple devices. In the end, I went back to the iPhone.

### APC rackmount UPS

I also used this APC rackmount UPS in an older setup. It provided backup power during a power cut.

### Rackmount server case with drive bays

This is another rackmount case from my older hardware. With the front door open, you can see the drive bays and the front fan. I no longer know the brand or model.

---

You can read more about my homelab and see photos of my older setups on the [homelab page](/homelab).
