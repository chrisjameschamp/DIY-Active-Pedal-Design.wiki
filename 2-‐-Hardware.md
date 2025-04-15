# Hardware Overview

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
| IEC Connector with Power Switch | 5428N111 / 5428N118 | 1  | [McMaster - 5428N111](https://www.mcmaster.com/5428N111/) / [McMaster - 5428N118](https://www.mcmaster.com/5428N118/) | Use part number 5428N111 with Power Supply LRS-600-36 and part number 5428N118 with LRS-350-36 |
| M3x0.5mm Heat Set Insert      | 94180A333        | 6       | [McMaster](https://www.mcmaster.com/94180a333/) |  |
| M3x0.5 14mm Flat Head Screw   | 92125A133        | 4       | [McMaster](https://www.mcmaster.com/92125A133/) |  |
| M3x0.5 18mm Flat Head Screw   | 92125A135        | 2       | [McMaster](https://www.mcmaster.com/92125A135/) |  |
| M4x0.7 10mm Flat Head Screw   | 92125A190        | 10      | [McMaster](https://www.mcmaster.com/92125A190/) |  |
| 6 Pin PCIe Extension Cable    |                  | 6       | [Amazon](https://a.co/d/1YUmfAu)                |  |
| 16 Gauge Wire (Various Colors) |                 |         | [Amazon](https://a.co/d/feJ6wWT)                |  |
| Female Spade Connector 16-14 AWG |               | 3       | [Amazon](https://a.co/d/7r9CMHN)                |  |

---

## Tools Required

| **Tool**                | **Purpose**                               | **Suggested Link**               | **Notes** |
|-------------------------|-------------------------------------------|----------------------------------|-----------|
| Soldering Iron          | Wiring connectors and servo leads         | [Amazon](https://a.co/d/bx8bIW9) |           |
| Metric Hex Driver Set   | Installing M2.5, M3, M4, M5, M6 screws     | [Amazon](https://a.co/d/4pMsKvy) | Recommended to use a set with **ball ends** — makes certain angles easier to access |
| Phillips Screwdriver    | Used on servo terminals and PSU hardware  | [Amazon](https://a.co/d/51JuKkx) |           |
| Wire Cutter / Stripper  | Cutting and sizing various wire gauges    | [Amazon](https://a.co/d/bDq0bsw) |           |
| Wire Crimpers           | Crimping spade connectors for PSU wiring  | [Amazon](https://a.co/d/4IQGzi9) |           |
