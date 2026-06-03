![Header](https://github.com/user-attachments/assets/f88d6839-07ec-4238-9079-26d3697f634e)

## Choosing the Correct Power Supply

There are two compatible power supplies for this project. These instructions are shown with the **LRS-600-36**, but the process is very similar for the **LRS-350-36**. Differences between the two power supplies are noted where they matter.

| **MEANWELL LRS-600-36** | **MEANWELL LRS-350-36** |
|-------------------------|-------------------------|
| ![600W](https://github.com/chrisjameschamp/DIY-Active-Pedal-Design/blob/main/Design%20Files/600w%20Power%20Supply/Images/Champ_600w_PowerSupply_V1.png) | ![350W](https://github.com/chrisjameschamp/DIY-Active-Pedal-Design/blob/main/Design%20Files/350w%20Power%20Supply/Images/Champ_350w_PowerSupply_V1.png) |
| If you're building a **full 3-pedal setup**, you'll need to use the [LRS-600-36](https://www.omc-stepperonline.com/lrs-600-36-mean-well-597-6w-36vdc-16-6a-115-230vac-enclosed-switching-power-supply-lrs-600-36). It's tested and recommended. | For builds with **1–2 pedals**, the [LRS-350-36](https://www.omc-stepperonline.com/lrs-350-36-mean-well-350w-36vdc-9-7a-115-230vac-enclosed-switching-power-supply-lrs-350-36) may be sufficient. Use at your discretion. |

The two PSU enclosures use different IEC inlets:
- **LRS-600-36 enclosure:** [McMaster 5428N111](https://www.mcmaster.com/5428N111/)
- **LRS-350-36 enclosure:** [McMaster 5428N118](https://www.mcmaster.com/5428N118/)

---

## Assembly

### Mounting the PSU into the Enclosure

![PSU Placement](https://github.com/user-attachments/assets/9a1147b5-4225-4bea-a0ef-4d07301ccc9d)

1. Place the power supply into the enclosure.
2. Align the mounting holes in the PSU with the countersunk holes in the case.

![Screws](https://github.com/user-attachments/assets/f96cc434-4c1d-4158-884f-bebcec042e3e)

- Use [M4x0.7 10mm Flat Head Screw](https://www.mcmaster.com/92125A190/).
- The LRS-600-36 uses **10 x M4x0.7 10mm Flat Head Screw**; the LRS-350-36 uses **8 x M4x0.7 10mm Flat Head Screw**.
> ⚠️ **Important:** Screws for the bottom of the PSU must not exceed **10mm** in length — longer screws may damage the internal PCB.

![Underside](https://github.com/user-attachments/assets/5a10e7ca-0e7e-4632-a7ad-47e60773efa4)

---

### Wiring the IEC Power Connector

Use **16-gauge wire** to connect the IEC inlet to the PSU.

> ⚠️ **AC mains voltage can cause electric shock, fire, equipment damage, or serious injury.**  
> Do not work on the power supply while it is plugged in. Verify live, neutral, and ground connections before applying power. If you are not comfortable wiring AC mains safely, get help from someone qualified.

Wire color convention:
- **Black** → Live (L)
- **White** → Neutral (N)
- **Green** → Ground (⏚)

![IEC Wiring](https://github.com/user-attachments/assets/44a1b113-5e50-4f3b-8a3f-8924bf2cea09)

> Optional: Insulated female spade connectors may make the IEC-side connections easier to install and remove, but they are not required.

1. Connect the IEC-side wire ends to the IEC inlet terminals.
2. Make sure each IEC-side connection is secure and that no bare conductor is exposed.
3. Strip the PSU-side wire ends (~10mm / 1/2") and twist the strands.
4. Feed all three wires through the **rightmost hole** on the rear of the enclosure.
5. Attach each to its corresponding terminal on the PSU. If using the suggested colors:
   - Black → **L**
   - White → **N**
   - Green → **⏚** (ground symbol)

> The extra slack can sit to the left of the terminals inside the housing.

---

### PCIe Cable Prep & Installation

Use [6-Pin PCIe Extension Cables](https://a.co/d/1YUmfAu). Each will be cut and wired into the PSU.

- The **LRS-600-36** enclosure uses **3** PCIe cables.
- The **LRS-350-36** enclosure uses **2** PCIe cables.

1. Cut the cable about **75% down the female side**, keeping the male end for wiring.
2. Save the female ends — you’ll use them later.

![Cable Prep](https://github.com/user-attachments/assets/9b3279dd-b3b8-45bc-96bb-92b6dc8aa4ab)

If your cables are braided:
- Use a lighter to carefully melt the end of the braid.
- Pull the melted portion off with pliers.

1. Strip each wire (~10mm / ½").
2. Twist the **three top wires together** (clip side = positive), and **three bottom wires together** (opposite = negative).

![Cable Strip](https://github.com/user-attachments/assets/c23adeb1-7e74-4d6b-ba38-79b09d92d0eb)

Wire to PSU as follows:
- Positive bundle (top/clip side) → **V+**
- Negative bundle (bottom) → **V-**

> 💡 Tip: Tuck each wire under the **left edge** of the screw clamp so the tightening action pulls the wire **into** the terminal instead of pushing it out.

![Terminal Wiring](https://github.com/user-attachments/assets/e2553602-b1df-4c1a-aca6-b0c90ed91448)

Once wired, insert the plastic PCIe connector into the rectangular cutout in the PSU housing. It should press fit securely in place.

Repeat for the remaining PCIe cables.

![Cable Inserted](https://github.com/user-attachments/assets/feeefe3a-4e47-4b18-bc8c-933364701294)

---

### Installing the IO Cover

The rear panel (IO cover) secures the IEC and PCIe connectors in place.

1. Insert 6 x [M3x0.5mm Heat Set Insert](https://www.mcmaster.com/94180a333/) into the printed holes around the rear IO and top side of the PSU housing.

![Heat Set Prep](https://github.com/user-attachments/assets/bb3cb38d-2663-4bde-8b7b-c5a51c4b8153)

**Tips for inserting:**
- Use a soldering iron or heat-set insert tip.
- Allow the insert to sink in naturally with light pressure.
- If plastic mushrooms up around the insert, trim it flush with an X-Acto or razor blade.
- **For nylon prints**: Hold the insert in place with tweezers as it cools — they can try to pull out otherwise.

---

2. Align and install the IO cover onto the enclosure.

- The **IEC and PCIe connectors are "sandwiched"** in place by the inside cutouts of the IO cover.
- It should be obvious when seated correctly.

![IO Fit](https://github.com/user-attachments/assets/0c95248e-63d0-4cad-9126-075ba073f201)

3. Install the IO cover screws:
- Use 2 x [M3x0.5 18mm Flat Head Screw](https://www.mcmaster.com/92125A135/) on the PCIe connector side
- Use 4 x [M3x0.5 14mm Flat Head Screw](https://www.mcmaster.com/92125A133/) for the other positions

![Final Assembly](https://github.com/user-attachments/assets/f88d6839-07ec-4238-9079-26d3697f634e)

---

✅ **Congratulations — you've successfully completed the power supply assembly!**
