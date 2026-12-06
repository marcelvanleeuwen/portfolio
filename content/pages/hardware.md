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

---

You can read more about my homelab and see photos of my older setups on the [homelab page](/homelab).
