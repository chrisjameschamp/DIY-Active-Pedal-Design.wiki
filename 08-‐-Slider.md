## Assembly

### Prepping the Slider Base

Start by inserting **2 x [M3x0.5mm Heat Set Insert](https://www.mcmaster.com/94180a333/)** into the center-most holes of the slider base.

![SL_1](https://github.com/user-attachments/assets/d3442fa7-caf2-4fa0-874e-cb3e8a0ee846)

Next, flip the slider base over and insert **2 x [M4x0.7 Standard Nut](https://www.mcmaster.com/91828A231/)** into the hexagonal cutouts. Make sure the nuts are fully pressed into the cutouts — they should fit snugly.

![SL_2](https://github.com/user-attachments/assets/8294f439-8e2c-4ca3-ba58-99b017b18750)

> If the nuts are loose, use caution when flipping the slider base over or placing it onto the linear actuator — they may fall out.

![SL_3](https://github.com/user-attachments/assets/31c33637-36dc-4592-ad18-9ffc07c51db9)

---

### Gathering Mounting Hardware

To complete the slider assembly, you'll need the following hardware:

![SL_5](https://github.com/user-attachments/assets/080827dd-10dc-4dd3-9075-7e2528011237)

- 2 x [M5x0.8 45mm Socket Head Screw](https://www.mcmaster.com/91292A195/)
- 2 x [M5x0.8 16mm Socket Head Screw](https://www.mcmaster.com/91292A126/)
- 2 x [M4x0.7 14mm Socket Head Screw](https://www.mcmaster.com/91292A038/)
- 2 x [M4x0.7 30mm Socket Head Screw](https://www.mcmaster.com/91292A130/)
- 4 x [M4x0.7 Standard Nut](https://www.mcmaster.com/91828A231/)
- 2 x [M3x0.5 10mm Flat Head Screw](https://www.mcmaster.com/92125A130/)
- 1 x [8mm x 40mm Dowel Pin](https://www.mcmaster.com/91585A829/)

---

### Assembling the Slider

Begin by attaching the slider base to the linear actuator using **2 x M5x0.8 16mm Socket Head Screw** through the recessed holes on the underside of the slider base.

![SL_6](https://github.com/user-attachments/assets/25bc8f5a-d0bd-42ba-ab28-76fd678aebb9)

Next, attach the slider shield to the top of the slider base using **2 x M3x0.5 10mm Flat Head Screw**.

![SL_7](https://github.com/user-attachments/assets/fbab5ce7-fbfb-4d53-9e22-9f53af25fc93)

Insert both side slider mounts. The **raised center lip should face inward**, and the **angled sides should face the front of the pedal**, as shown in the image below.

Secure each mount using:
- 1 x M5x0.8 45mm Socket Head Screw in the **center** hole
- 1 x M4x0.7 30mm Socket Head Screw in the **rear** hole

![SL_8](https://github.com/user-attachments/assets/0d933034-c837-40fb-9ce0-1e79d71786a6)

---

### Connecting the Load Cell Arm

Start by inserting the **1 x 8mm x 40mm Dowel Pin** into the side of one of the slider mounts. This may be a tight fit — a small hammer or mallet can help tap it into place gently.

Next, align the **shorter end of the load cell arm** between the two mounts and carefully push the dowel pin through both bearings. Some force may be required here as well — just ensure the bearings are properly aligned with the holes.

![SL_9](https://github.com/user-attachments/assets/1616d3a0-1427-4012-9927-b0b1df293e3d)

The dowel pin should sit a few millimeters recessed on each side. Try to center it as evenly as possible.

![SL_10](https://github.com/user-attachments/assets/51f971e7-2220-4fd8-8bee-340be2cc5231)

Now insert the remaining **2 x [M4x0.7 14mm Socket Head Screw](https://www.mcmaster.com/91292A038/)** into the side mounting holes. Use the last **2 x [M4x0.7 Standard Nut](https://www.mcmaster.com/91828A231/)** and thread them into the recessed nut slots using the screws to pull them up into position.

> You don’t need to overtighten — just make sure they’re firmly seated.

![SL_11](https://github.com/user-attachments/assets/29cd87da-aaef-49c7-ae93-c231b31a1eb4)

---

### Load Cell Wiring

To prevent the load cell wire from flopping around, strengthen it by sliding it into **[1/4\" silicone tubing](https://a.co/d/5qUH8Bg)**. For even more rigidity, **PTFE tubing** is also a good option.

Cut the tubing to match the length of the linear rail:

![SL_12](https://github.com/user-attachments/assets/dd90e2a6-98ce-4317-8892-c0e5edd561a5)

Slide the silicone tubing over the load cell wire. Then, use **heat shrink tubing** to secure it in place — make sure it covers the base of the load cell wiring nut:

![SL_13](https://github.com/user-attachments/assets/70a5d296-c9b3-405a-828d-709a6e541e76)

Next, prep a **[6-pin FPC/FFC PCB Converter Board](https://a.co/d/bPsciNe)**. As always, cover the **bottom** of the PCB with **[Kapton tape](https://a.co/d/9xGHyLZ)** and score the mounting hole with a blade.

![SL_14](https://github.com/user-attachments/assets/0c631cd5-c075-45e8-9ee5-af571dc67a84)

Trim the load cell wire so it's approximately **2 inches (5 cm)** longer than the silicone tubing. Be sure to **separate the shielding wire** from the rest and **cover it with its own piece of heat shrink tubing** to prevent shorts.

> **Note:** The pictures in this guide do not show the shielding covered — I later had to disassemble and redo it after encountering shorting issues.

Wire the load cell to the PCB as follows:

| Pin | Wire   |
|-----|--------|
| 1   | Red    |
| 2   | Black  |
| 3   | Shield |
| 4   | Green  |
| 5   | White  |
| 6   | Not connected |

Now grab the ribbon cable that’s been trailing along this whole time — it’s finally ready to be used. Tape it down to the side of the **linear actuator** using **Kapton tape**.

> Wipe off excess oil from the linear rail surface to help the tape stick.  
> If you cover the M2.5 mounting hole with tape, score it with a razor blade so the screw can still pass through later.

Route the ribbon cable **behind the slider base** and around the other side, beneath the slider shield.

![SL_17](https://github.com/user-attachments/assets/cfbfdd07-9498-4318-97f5-58b5001adf6e)

Feed the PCB and load cell wire through the **top of the slider shield**, then mount the PCB to the **slider base** using:

- 2 x [M3x0.5 4mm Socket Head Screw](https://www.mcmaster.com/91292A109/)

![SL_19](https://github.com/user-attachments/assets/47e0b4b8-b506-4788-943c-6af7326a6c59)

Fold the ribbon cable (origami-style) so the contacts are **facing down** and seat it into the socket on the PCB.

![SL_20](https://github.com/user-attachments/assets/23164798-ca5d-4090-a8df-12a1dc9eb2d0)

Secure the folded ribbon cable to the base with additional **Kapton tape**.

---

### Attaching the PCB cover

Now install the **slider PCB cover**, which also locks the load cell wire into position.

This step can be a little fiddly: the cover must press-fit between the **side mount** and the **slider shield**, while also aligning with the **load cell wire** and avoiding pinching any smaller wires.

> Tip: Start by pressing the cover onto the load cell wire, then apply steady pressure to guide it into the shield slot.

Use a flashlight to confirm **no wires are pinched** before securing.

![SL_21](https://github.com/user-attachments/assets/0f50586f-5316-48a4-9110-ec84b02c2f8a)

Secure the cover with:

- 2 x [M3x0.5 8mm Flat Head Screw](https://www.mcmaster.com/92125A128/)

![SL_22](https://github.com/user-attachments/assets/ca36d7c7-0731-43a6-bfcd-d13a38d83201)

---

✅ **Rad!** You’re almost done — just a few more steps left!
