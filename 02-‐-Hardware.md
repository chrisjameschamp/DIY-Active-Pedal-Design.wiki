This page lists the global hardware used throughout the DIY Active Pedal project.  
Most components are sourced from [McMaster-Carr](https://www.mcmaster.com/) or Amazon. Where applicable, alternate sources or notes are included.

> 📌 For hardware specific to an individual part, a more concise hardware list can be found in the README file within that part’s folder in the [Design Files](https://github.com/ChrisJamesChamp/DIY-Active-Pedal-Design/tree/main/Design%20Files) directory.

---

## Master Hardware List

> ⚠️ This wiki is a work in progress. Quantities below are for **one pedal assembly**, except for the power supply enclosure. PSU-related quantities depend on whether you build the **350w** or **600w** enclosure.

| **Item**                      | **Part Number**  | **Qty** | **Source**                  | **Notes** |
|-------------------------------|------------------|--------:|-----------------------------|-----------|
| MEANWELL LRS-350-36 Power Supply | LRS-350-36 | 1* | [Stepper Online](https://www.omc-stepperonline.com/lrs-350-36-mean-well-350w-36vdc-9-7a-115-230vac-enclosed-switching-power-supply-lrs-350-36) | Use for 1-2 pedal builds. |
| MEANWELL LRS-600-36 Power Supply | LRS-600-36 | 1* | [Stepper Online](https://www.omc-stepperonline.com/lrs-600-36-mean-well-597-6w-36vdc-16-6a-115-230vac-enclosed-switching-power-supply-lrs-600-36) | Use for 3 pedal builds. |
| IEC Connector with Power Switch | 5428N118 / 5428N111 | 1 | [McMaster - 5428N118](https://www.mcmaster.com/5428N118/) / [McMaster - 5428N111](https://www.mcmaster.com/5428N111/) | Use `5428N118` for the 350w PSU enclosure; use `5428N111` for the 600w PSU enclosure. |
| 16 Gauge Wire | N/A | As needed | [Amazon](https://a.co/d/feJ6wWT) | IEC inlet wiring and servo motor power leads. |
| 6 Pin PCIe Extension Cable | N/A | 3 / 4 | [Amazon](https://a.co/d/cVutRBN) | Total depends on PSU: 350w uses 2 PSU-side + 1 pedal-side; 600w uses 3 PSU-side + 1 pedal-side. |
| Linear Rail | JKK60-5-P-150-A1-F4-M / JKK60-10-P-150-A1-F4-M | 1 | [JLC MC](https://jlcmc.com/product/s/B16/BQD-JKK60/FA-%E7%9B%B4%E7%BA%BF%E8%BF%90%E5%8A%A8%E9%9B%B6%E4%BB%B6-%E9%92%A2%E5%88%B6%E7%9B%B4%E7%BA%BF%E6%A8%A1%E7%BB%84?productModelNumber=JKK60-5-P-150-A1-F4-M) | `JKK60-5` for brake; `JKK60-10` for throttle/clutch. |
| 130w NEMA 23 Servo Motor | iSV57T-130S | 1 | [Stepper Online](https://www.omc-stepperonline.com/nema-23-integrated-easy-servo-motor-130w-3000rpm-0-45nm-63-73oz-in-20-50vdc-servo-motor-short-shaft-isv57t-130s) | One per pedal. |
| Gilphilbert Control Board | V1.2 | 1 | [GitHub](https://github.com/gilphilbert/DIY-Sim-Racing-FFB-Pedal-PCBs/tree/main/control-board) | Control PCB. |
| Gilphilbert Power Board | V1.1 | 1 | [GitHub](https://github.com/gilphilbert/DIY-Sim-Racing-FFB-Pedal-PCBs/tree/main/power-board) | Power PCB. |
| JST-XH Connector Kit | N/A | 1 kit | [Amazon](https://a.co/d/135aogA) | Includes matching connectors and crimp terminals. |
| 2-pin JST-XH Header | N/A | 3 | [Amazon](https://a.co/d/96Qgd40) | From JST-XH header kit. |
| 3-pin JST-XH Header | N/A | 1 | [Amazon](https://a.co/d/96Qgd40) | From JST-XH header kit. |
| 4-pin JST-XH Header | N/A | 1 | [Amazon](https://a.co/d/96Qgd40) | From JST-XH header kit. |
| 5-pin JST-XH Header | N/A | 1 | [Amazon](https://a.co/d/96Qgd40) | From JST-XH header kit. |
| JST-XH Connectors | N/A | As needed | [Amazon](https://a.co/d/135aogA) | Matching connector housings for servo, board-to-board, and FFC converter wiring. |
| 2-pin 0.1" Pitch PCB Screw Terminal Block | N/A | 1 | [Amazon](https://a.co/d/gwZj4TC) | Servo power leads to Power PCB. |
| RG178 U.FL MHF1 to SMA Coax Cable, 12" / 30cm | N/A | 1 | [Amazon](https://a.co/d/cNCmAZx) | Control PCB antenna extension. |
| Coax Antenna Cable | N/A | 1 | [Amazon](https://a.co/d/crMru0R) | Installed through rear of slider cover. |
| FPC FFC PCB Converter Board 6P | N/A | 2 | [Amazon](https://a.co/d/bPsciNe) | One base-side board and one slider-side board. |
| FFC Ribbon Flat Flexible Cable, 6 Pin 0.5mm Pitch 300mm Long | N/A | 1 | [Amazon](https://a.co/d/6zGifmP) | Between base electronics and slider-side converter board. |
| USB-C Panel Mount Extension Cable | N/A | 1 | [Amazon](https://a.co/d/dT4IqKd) | Rear IO USB-C extension. |
| XT30 Connector Adapter | N/A | 1 | [Amazon](https://a.co/d/eTCltLF) | Rear IO power connector. |
| Kapton Tape | N/A | As needed | [Amazon](https://a.co/d/9xGHyLZ) | PCB insulation and ribbon cable routing. |
| Heat Shrink Tube | N/A | As needed | [Amazon](https://a.co/d/6q7Hp4a) | Wire/shield insulation. |
| Adhesive Silicone Roll | N/A | Optional | [Amazon](https://a.co/d/0RqzMVF) | Optional vibration isolation under base plate. |
| 1/4" Silicone Tubing or PTFE Tubing | N/A | As needed | [Amazon](https://a.co/d/5qUH8Bg) | Load cell wire support. |
| Insulated Female Spade Connector 16-14 AWG | N/A | Optional | [Amazon](https://a.co/d/7r9CMHN) | Optional for IEC inlet wiring; not required by the build instructions. |
| DYLY-107 200KG Load Cell | DYLY-107 | 1 | [Amazon](https://a.co/d/eEIK39s) | Load cell arm sensor. |
| M2.5x0.4 6mm Socket Head Screw | 91292A010 | 4 | [McMaster](https://www.mcmaster.com/91292A010/) | Slider cover to linear rail. |
| M3x0.5mm Heat Set Insert | 94180A333 | 17 | [McMaster](https://www.mcmaster.com/94180A333/) | PSU IO cover, pedal base, slider base, and slider cover inserts. |
| M3 Square Nut | 97258A101 | 2 | [McMaster](https://www.mcmaster.com/97258A101/) | Pedal arm side mounts. |
| M3x0.5 4mm Socket Head Screw | 91292A109 | 2 | [McMaster](https://www.mcmaster.com/91292A109/) | Slider-side FFC converter board. |
| M3x0.5 6mm Socket Head Screw | 91292A111 | 8 | [McMaster](https://www.mcmaster.com/91292A111/) | Control PCB, Power PCB, and base-side FFC converter board. |
| M3x0.5 8mm Flat Head Screw | 92125A128 | 4 | [McMaster](https://www.mcmaster.com/92125A128/) | Base PCB cover and slider PCB cover. |
| M3x0.5 10mm Flat Head Screw | 92125A130 | 2 | [McMaster](https://www.mcmaster.com/92125A130/) | Slider shield to slider base. |
| M3x0.5 14mm Flat Head Screw | 92125A133 | 4 | [McMaster](https://www.mcmaster.com/92125A133/) | PSU IO cover. |
| M3x0.5 16mm Socket Head Screw | 91292A115 | 4 | [McMaster](https://www.mcmaster.com/91292A115/) | Base rear cover top positions and slider cover to rear IO bracket. |
| M3x0.5 16mm Flat Head Screw | 92125A134 | 2 | [McMaster](https://www.mcmaster.com/92125A134/) | Pedal arm side mounts from below. |
| M3x0.5 18mm Flat Head Screw | 92125A135 | 2 | [McMaster](https://www.mcmaster.com/92125A135/) | PSU IO cover PCIe connector side. |
| M3x0.5 20mm Socket Head Screw | 91292A123 | 2 | [McMaster](https://www.mcmaster.com/91292A123/) | Rear IO bracket. |
| M3x0.5 30mm Socket Head Screw | 91292A022 | 1 | [McMaster](https://www.mcmaster.com/91292A022/) | Rear cover bottom center. |
| M4x0.7mm Heat Set Insert | 94180A353 | 14 | [McMaster](https://www.mcmaster.com/94180A353/) | Pedal base inserts. |
| M4x0.7 Standard Nut | 91828A231 | 4 | [McMaster](https://www.mcmaster.com/91828A231/) | Slider mount nuts. |
| M4x0.7 10mm Flat Head Screw | 92125A190 | 10 / 12 | [McMaster](https://www.mcmaster.com/92125A190/) | Total depends on PSU: 350w uses 8 PSU screws + 2 base screws; 600w uses 10 PSU screws + 2 base screws. |
| M4x0.7 14mm Socket Head Screw | 91292A038 | 2 | [McMaster](https://www.mcmaster.com/91292A038/) | Slider side mounting holes. |
| M4x0.7 16mm Flat Head Screw | 92125A196 | 12 | [McMaster](https://www.mcmaster.com/92125A196/) | Base plate perimeter. |
| M4x0.7 18mm Socket Head Screw | 91292A043 | 4 | [McMaster](https://www.mcmaster.com/91292A043/) | Servo motor to linear rail. |
| M4x0.7 30mm Socket Head Screw | 91292A130 | 2 | [McMaster](https://www.mcmaster.com/91292A130/) | Slider side mounts, rear holes. |
| M5x0.8mm Heat Set Insert | 94180A363 | 7 | [McMaster](https://www.mcmaster.com/94180A363/) | One base insert plus six pedal arm inserts. |
| M5x0.8mm Standard Nut | 91828A241 | 2 / 6 | [McMaster](https://www.mcmaster.com/91828A241/) | Machined base plate build uses 2; 3D printed base plate build uses 6. |
| M5x0.8mm Thin-Profile Hex Nut | 90710A037 | 2 | [McMaster](https://www.mcmaster.com/90710A037/) | Pedal face mounting bracket. |
| M5 Undersized Washer | 98689A114 | 8 | [McMaster](https://www.mcmaster.com/98689A114/) | Two washers per linear rail mounting screw. |
| M5 Steel Finish Washer | 98472A300 | 2 | [McMaster](https://www.mcmaster.com/98472A300/) | Arm connection. |
| M5x0.8 10mm Flat Head Screw | 92125A208 | 1 | [McMaster](https://www.mcmaster.com/92125A208/) | Base PCB cover. |
| M5x0.8 12mm Flat Head Screw | 92125A210 | 2 | [McMaster](https://www.mcmaster.com/92125A210/) | Pedal face to mounting bracket. |
| M5x0.8 14mm Socket Head Screw | 91292A058 | 4 | [McMaster](https://www.mcmaster.com/91292A058/) | Pedal arm side mounts to base. |
| M5x0.8 16mm Flat Head Screw | 92125A212 | 2 | [McMaster](https://www.mcmaster.com/92125A212/) | Threads into tapped spacer. |
| M5x0.8 16mm Socket Head Screw | 91292A126 | 2 | [McMaster](https://www.mcmaster.com/91292A126/) | Slider base to linear actuator. |
| M5x0.8 18mm Socket Head Screw | 91292A127 | 2 | [McMaster](https://www.mcmaster.com/91292A127/) | Joins Base Front and Base Rear. |
| M5x0.8 30mm Socket Head Screw | 91292A192 | 4 | [McMaster](https://www.mcmaster.com/91292A192/) | 3D printed base plate to linear rail. |
| M5x0.8 35mm Socket Head Screw | 91292A193 | 4 | [McMaster](https://www.mcmaster.com/91292A193/) | Machined base plate to linear rail. |
| M5x0.8 45mm Socket Head Screw | 91292A195 | 2 | [McMaster](https://www.mcmaster.com/91292A195/) | Slider side mounts, center holes. |
| M8x1.25 18mm Socket Head Cap Screw | 91292A080 | 2 | [McMaster](https://www.mcmaster.com/91292A080/) | Load cell to printed arms. |
| M8x1.25 25mm Hex Cap Head Screw | 92095A286 | 2 | [McMaster](https://www.mcmaster.com/92095A286/) | Pedal arm pivot screws. |
| M8x1.25 Nylon Locking Nut | 93625A300 | 2 | [McMaster](https://www.mcmaster.com/93625A300/) | Pedal arm pivot nuts. |
| 608ZZ Bearing | 608ZZ | 6 | [Amazon](https://a.co/d/8xCCTFy) | Two pedal arm side-mount bearings plus four load cell arm bearings. |
| 8mm x 40mm Dowel Pin | 91585A829 | 1 | [McMaster](https://www.mcmaster.com/91585A829/) | Load cell arm pivot at slider. |
| 30mm Spacer, 8mm OD, 4.2mm ID | 92871A212 | 1 | [McMaster](https://www.mcmaster.com/92871A212/) | Tap both sides for M5x0.8. |

> **\* Note:** Only **one** power supply is required. Choose based on the number of pedals and expected current load.

---

## Tools Required

| **Tool**                | **Purpose**                               | **Suggested Link**               | **Notes** |
|-------------------------|-------------------------------------------|----------------------------------|-----------|
| Soldering Iron          | Wiring connectors and servo leads         | [Amazon](https://a.co/d/bx8bIW9) |           |
| Heat-Set Insert Tip     | Installing heat-set inserts cleanly       |                                  | Recommended for consistent insert depth and alignment |
| Metric Hex Driver Set   | Installing M2.5, M3, M4, M5, M6 screws     | [Amazon](https://a.co/d/4pMsKvy) | Recommended to use a set with **ball ends** — makes certain angles easier to access |
| Phillips Screwdriver    | Used on servo terminals and PSU hardware  | [Amazon](https://a.co/d/51JuKkx) |           |
| Wire Cutter / Stripper  | Cutting and sizing various wire gauges    | [Amazon](https://a.co/d/bDq0bsw) |           |
| Wire Crimpers           | Crimping spade connectors for PSU wiring  | [Amazon](https://a.co/d/4IQGzi9) |           |
| Solder Sucker           | Removing solder from the servo PCB        | [Amazon](https://a.co/d/7CwE0fZ) |           |
| Soldering Flux          | Assist in flowing solder joints on servo PCB | [Amazon](https://a.co/d/gJTm98K) |        |
| Stepper Drill Bit      | Drilling a hole into the servo motor housing | [Amazon](https://a.co/d/5LvPfa7) |        |
| Hot Glue Gun           | Adding strain relief to servo PCB solder joints |  |        |
| Micro Connector Crimper | Crimping the connectors on the JST connectors | [Amazon](https://a.co/d/2UduHEA) |       |
| Heat Shrink Tube        | Sealing connected wires                   | [Amazon](https://a.co/d/6q7Hp4a) |           |
| M5x0.8 Tap              | Tapping the base plate and arm bearing tube | [Amazon](https://a.co/d/2d787B4) |          |
| Blue Loctite          | Securing the screws into the load cell | [Amazon](https://a.co/d/3B1tmcN) |                |
