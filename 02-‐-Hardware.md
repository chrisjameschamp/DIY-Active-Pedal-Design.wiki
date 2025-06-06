This page lists the global hardware used throughout the DIY Active Pedal project.  
Most components are sourced from [McMaster-Carr](https://www.mcmaster.com/) or Amazon. Where applicable, alternate sources or notes are included.

> 📌 For hardware specific to an individual part, a more concise hardware list can be found in the README file within that part’s folder in the [Design Files](https://github.com/ChrisJamesChamp/DIY-Active-Pedal-Design/tree/main/Design%20Files) directory.

---

## Master Hardware List

> ⚠️ This wiki is a work in progress. The hardware and tools listed below are only totaled for the sections currently covered in the wiki. As new sections are added, this list will be updated accordingly.

| **Item**                      | **Part Number**  | **Qty** | **Source**                  | **Notes** |
|-------------------------------|------------------|--------:|-----------------------------|-----------|
| MEANWELL LRS-600-36           | LRS-600-36       | 1*       | [Stepper Online](https://www.omc-stepperonline.com/lrs-600-36-mean-well-597-6w-36vdc-16-6a-115-230vac-enclosed-switching-power-supply-lrs-600-36) | ✅ Recommended and tested. Required for builds with **3 pedals**. |
| MEANWELL LRS-350-36           | LRS-350-36       | 1*       | [Stepper Online](https://www.omc-stepperonline.com/lrs-350-36-mean-well-350w-36vdc-9-7a-115-230vac-enclosed-switching-power-supply-lrs-350-36) | ⚠️ Suitable for **1-pedal setups**, acceptable for **up to 2 pedals**. |

> **\* Note:** Only **one** power supply is required.  
> Choose based on the number of pedals and expected current load.


| **Item**                      | **Part Number**  | **Qty** | **Source**                  | **Notes** |
|-------------------------------|------------------|--------:|-----------------------------|-----------|
| Linear Rail                   | JKK60-5-P-150-A1-F4-M / JKK60-10-P-150-A1-F4-M | 1 | [JLC MC](https://jlcmc.com/product/s/B16/BQD-JKK60/FA-%E7%9B%B4%E7%BA%BF%E8%BF%90%E5%8A%A8%E9%9B%B6%E4%BB%B6-%E9%92%A2%E5%88%B6%E7%9B%B4%E7%BA%BF%E6%A8%A1%E7%BB%84?productModelNumber=JKK60-5-P-150-A1-F4-M) | User part number JKK60-5-P-150-A1-F4-M for brake pedals and part number JKK60-10-P-150-A1-F4-M for throttle and/or clutch pedals |
| 130w NEMA 23 Servo Motor      | iSV57T-130S      | 1       | [Stepper Online](https://www.omc-stepperonline.com/nema-23-integrated-easy-servo-motor-130w-3000rpm-0-45nm-63-73oz-in-20-50vdc-servo-motor-short-shaft-isv57t-130s) |  |
| Gilphilbert Control Board     | V1.2             | 1       | [GitHub](https://github.com/gilphilbert/DIY-Sim-Racing-FFB-Pedal-PCBs/tree/main/control-board) |  |
| Gilphilbert Power Board.      | V1.1             | 1       | [GitHub](https://github.com/gilphilbert/DIY-Sim-Racing-FFB-Pedal-PCBs/tree/main/power-board) |  |
| FPC FFC PCB Converter Board 6P  | N/A             | 2       | [Amazon](https://a.co/d/bPsciNe) |  |
| FFC Ribbon Flat Flexible Cable, 6 Pin 0.5mm Pitch 300mm Long | N/A | 1 | [Amazon](https://a.co/d/6zGifmP) |  |
| 6 Pin PCIe Extension Cable      | N/A             | 1       | [Amazon](https://a.co/d/cVutRBN) |  |
| Kapton Tape                     | N/A             |         | [Amazon](https://a.co/d/9xGHyLZ) |  |
| USB-C Extension                 | N/A             | 1       | [Amazon](https://a.co/d/dT4IqKd) |  |
| XT30 Connector Adapter          | N/A             | 1       | [Amazon](https://a.co/d/eTCltLF) |  |
| JST-XH Connectors               | N/A             |         | [Amazon](https://a.co/d/135aogA) |  |
| JST-XH Pin Header Connectors    | N/A             |         | [Amazon](https://a.co/d/96Qgd40) |  |
| RG178 U.FL MHF1 to SMA Coax Cable | N/A           | 1       | [Amazon](https://a.co/d/cNCmAZx) |  |
| 2.54mm 0.1" Pitch PCB Mount Screw Terminal Block | N/A | 1  | [Amazon](https://a.co/d/gwZj4TC) |  |
| IEC Connector with Power Switch | 5428N111 / 5428N118 | 1  | [McMaster - 5428N111](https://www.mcmaster.com/5428N111/) / [McMaster - 5428N118](https://www.mcmaster.com/5428N118/) | Use part number 5428N111 with Power Supply LRS-600-36 and part number 5428N118 with LRS-350-36 |
| M2.5x0.4 6mm Flat Head Screw  | 91292A010        | 4       | [McMaster](https://www.mcmaster.com/91292A010/) |  |
| M3x0.5mm Heat Set Insert      | 94180A333        | 17      | [McMaster](https://www.mcmaster.com/94180a333/) |  |
| M3x0.5 4mm Socket Head Screw    | 91292A109       | 2       | [McMaster](https://www.mcmaster.com/91292A109/) |  |
| M3x0.5 6mm Socket Head Screw    | 91292A111       | 10       | [McMaster](https://www.mcmaster.com/91292A111/) |  |
| M3x0.5 8mm Socket Head Screw    | 91292A112       | 2       | [McMaster](https://www.mcmaster.com/91292A112/) |  |
| M3x0.5 10mm Socket Head Screw    | 92125A130       | 2       | [McMaster](https://www.mcmaster.com/92125A130/) |  |
| M3x0.5 16mm Socket Head Screw   | 91292A115       | 4       | [McMaster](https://www.mcmaster.com/91292A115/) |  |
| M3x0.5 20mm Socket Head Screw   | 91292A123       | 2       | [McMaster](https://www.mcmaster.com/91292A123/) |  |
| M3x0.5 30mm Socket Head Screw   | 91292A022       | 1       | [McMaster](https://www.mcmaster.com/91292A022/) |  |
| M3x0.5 14mm Flat Head Screw   | 92125A133        | 4       | [McMaster](https://www.mcmaster.com/92125A133/) |  |
| M3x0.5 18mm Flat Head Screw   | 92125A135        | 2       | [McMaster](https://www.mcmaster.com/92125A135/) |  |
| M4x0.7mm Heat Set Insert        | 94180A353       | 14      | [McMaster](https://www.mcmaster.com/94180A353/) |  |
| M4x0.7mm Standard Screw        | 91828A241       | 4       | [McMaster](https://www.mcmaster.com/91828A241/) |  |
| M4x0.7 10mm Flat Head Screw   | 92125A190        | 12      | [McMaster](https://www.mcmaster.com/92125A190/) |  |
| M4x0.7 14mm Flat Head Screw   | 91292A038       | 2       | [McMaster](https://www.mcmaster.com/91292A038/) |  |
| M4x0.7 16mm Flat Head Screw   | 92125A196       | 12      | [McMaster](https://www.mcmaster.com/92125A196/) |  |
| M4x0.7 18mm Flat Head Screw   | 91292A043       | 4       | [McMaster](https://www.mcmaster.com/91292A043/) |  |
| M4x0.7 30mm Flat Head Screw   | 91292A130       | 2       | [McMaster](https://www.mcmaster.com/91292A130/) |  |
| M5x0.8mm Nut                    | 91828A241       | 6       | [McMaster](https://www.mcmaster.com/91828A241/) |  |
| M5 Undersized Washers           | 98689A114       | 8       | [McMaster](https://www.mcmaster.com/98689A114/) |  |
| M5x0.8mm Heat Set Insert        | 94180A363       | 5       | [McMaster](https://www.mcmaster.com/94180A363/) |  |
| M5x0.8 10mm Flat Head Screw     | 92125A208       | 1       | [McMaster](https://www.mcmaster.com/92125A208/) |  |
| M5x0.8 16mm Socket Head Screw   | 91292A126       | 2       | [McMaster](https://www.mcmaster.com/91292A126/) |  |
| M5x0.8 18mm Socket Head Screw   | 91292A127       | 2       | [McMaster](https://www.mcmaster.com/91292A127/) |  |
| M5x0.8 35mm Socket Head Screw   | 91292A193       | 4       | [McMaster](https://www.mcmaster.com/91292A193/) |  |
| M5x0.8 30mm Socket Head Screw   | 91292A192       | 4       | [McMaster](https://www.mcmaster.com/91292A192/) |  |
| M5x0.8 45mm Socket Head Screw   | 91292A195       | 2       | [McMaster](https://www.mcmaster.com/91292A195/) |  |
| 8mm x 40mm Dowel Pin   | 91585A829       | 1       | [McMaster](https://www.mcmaster.com/91585A829/) |  |
| 6 Pin PCIe Extension Cable    |                  | 6       | [Amazon](https://a.co/d/1YUmfAu)                |  |
| 16 Gauge Wire (Various Colors) |                 |         | [Amazon](https://a.co/d/feJ6wWT)                |  |
| Female Spade Connector 16-14 AWG |               | 3       | [Amazon](https://a.co/d/7r9CMHN)                |  |
| Adhesive Silicon Roll         |                 | 1       | [Amazon](https://a.co/d/0RqzMVF)                 |  |
| RP-SMA Male Antenna           |                 | 1       | [Amazon](https://a.co/d/crMru0R)                 |  |
| 1/8 by 1/4 Silicone Tubing    |                 | 1       | [Amazon](https://a.co/d/5qUH8Bg)                 |  |

---

## Tools Required

| **Tool**                | **Purpose**                               | **Suggested Link**               | **Notes** |
|-------------------------|-------------------------------------------|----------------------------------|-----------|
| Soldering Iron          | Wiring connectors and servo leads         | [Amazon](https://a.co/d/bx8bIW9) |           |
| Metric Hex Driver Set   | Installing M2.5, M3, M4, M5, M6 screws     | [Amazon](https://a.co/d/4pMsKvy) | Recommended to use a set with **ball ends** — makes certain angles easier to access |
| Phillips Screwdriver    | Used on servo terminals and PSU hardware  | [Amazon](https://a.co/d/51JuKkx) |           |
| Wire Cutter / Stripper  | Cutting and sizing various wire gauges    | [Amazon](https://a.co/d/bDq0bsw) |           |
| Wire Crimpers           | Crimping spade connectors for PSU wiring  | [Amazon](https://a.co/d/4IQGzi9) |           |
| Solder Sucker           | Removing solder from the servo PCB        | [Amazon](https://a.co/d/7CwE0fZ) |           |
| Soldering Flux          | Assist in flowing solder joints on servo PCB | [Amazon](https://a.co/d/gJTm98K) |        |
| Stepper Drill Bit.      | Drilling a hole into the Servo Motor Housing | [Amazon](https://a.co/d/5LvPfa7) |        |
| Micro Connector Crimper | Crimping the connectors on the JST connectors | [Amazon](https://a.co/d/2UduHEA) |       |
| Heat Shrink Tube        | Sealing connected wires                   | [Amazon](https://a.co/d/6q7Hp4a) |           |
| M5x0.5 Tap              | Taping the base plate and arm bearing tube | [Amazon](https://a.co/d/2d787B4) |          |
| Blue Loctite          | Securing the screws into the loadcell. | [Amazon](https://a.co/d/3B1tmcN) |                |
