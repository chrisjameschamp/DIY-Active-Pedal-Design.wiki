![B_1](https://github.com/user-attachments/assets/d7067d96-96af-4c3d-983f-c1d57cebaa17)

## Assembly

The base assembly consists of three main parts: the **Base Front**, **Base Rear**, and **PCB Cover**.

![B_2](https://github.com/user-attachments/assets/466e5eb5-30da-49f7-bac0-1dce42268434)

To get started, you'll need a soldering iron — ideally one with a tip designed for heat set inserts like the one shown above. You can purchase a compatible iron [here](https://a.co/d/bx8bIW9), and the M3 heat set insert tip [here](https://www.mcmaster.com/92160A119/). The M3 tip will work for all inserts used in this project.

Required inserts:
- 2 x [M3x0.5mm Heat Set Insert](https://www.mcmaster.com/94180a333/)
- 2 x [M4x0.7mm Heat Set Insert](https://www.mcmaster.com/94180A353/)
- 1 x [M5x0.8mm Heat Set Insert](https://www.mcmaster.com/94180A363/)

![B_7](https://github.com/user-attachments/assets/e276d69f-90f0-4063-9cc0-336c11e69ea8)

On the **Base Rear**:
- Insert **2 x M3x0.5mm Heat Set Insert** (circled in pink)
- Insert **2 x M4x0.7mm Heat Set Insert** (yellow)
- Insert **1 x M5x0.8mm Heat Set Insert** (green)
- **Do not** insert anything into the red-circled holes — they will be used later

---

### Tips for Using Plastic Heat Inserts

![B_3](https://github.com/user-attachments/assets/8dc6557a-560a-4c47-9a39-ff5b5720018e)

Place the insert on your iron tip and gently press it into the hole. The heat will soften the plastic, allowing the insert to sink in. Apply steady, even pressure to keep it straight.

With **nylon**, inserts sometimes try to back out when the iron is removed. To avoid this:
- Use tweezers or pliers to apply pressure while the insert cools

![B_4](https://github.com/user-attachments/assets/ec90ab3c-555d-4a70-8f1f-396ba51d01e9)

After insertion, you’ll often see excess plastic “mushrooming” around the insert.

![B_5](https://github.com/user-attachments/assets/df05b0e2-7984-4fd3-9353-22738172e4a6)

Use a **razor blade** to trim it flush. If your blade catches on the insert, it's not seated far enough — reheat and push slightly deeper.

![B_6](https://github.com/user-attachments/assets/24663266-a1e2-4f95-a519-960419e0eab5)

---

### Attaching the PCB Cover

![B_8](https://github.com/user-attachments/assets/40b25309-c175-420f-bdce-632820b4eca0)

Align the **PCB Cover** into its cutout on the **Base Rear**. It may require gentle tapping with a hammer, especially if printed in nylon.

> If you're using other materials, be cautious with impact force.

![B_9](https://github.com/user-attachments/assets/d6c694ed-4cd6-4f71-b80e-337cd1b5c5cd)

Install the following:
- 2 x [M3x0.5 8mm Flat Head Screw](https://www.mcmaster.com/92125A128/)
- 2 x [M4x0.7 10mm Flat Head Screw](https://www.mcmaster.com/92125A190/)
- 1 x [M5x0.8 10mm Flat Head Screw](https://www.mcmaster.com/92125A208/)

![B_10](https://github.com/user-attachments/assets/614f576b-63c0-4a16-ba73-37ec3e51b1d7)

Flip the assembly over — it should look like this:

![B_11](https://github.com/user-attachments/assets/a94baa25-d628-4944-a028-3e072a27173b)

---

### Marrying the Base Front and Base Rear

![B_12](https://github.com/user-attachments/assets/e969a73c-4306-4339-a3d3-cd7e95c86ca7)

Grab both the **Base Rear (with PCB Cover)** and **Base Front**.

Use:
- 2 x [M5x0.8 18mm Socket Head Screw](https://www.mcmaster.com/91292A127/)
- 2 x [M5x0.8mm Standard Nut](https://www.mcmaster.com/91828A241/)

> **Warning:** Some CAD files show nylon lock nuts. These create too much friction and can damage the part — use regular nuts only.

![B_13](https://github.com/user-attachments/assets/fa0d8085-92ea-4f0c-965e-b3377fc801ce)

Insert screws from the **Base Rear** side. Seat the nuts in the **Base Front**, using a wrench if needed.

![B_14](https://github.com/user-attachments/assets/a12bed1a-3516-4c39-bb01-c10f10e254dc)

Once the nut is seated properly, you should be able to tighten the screw without a wrench. Alternate tightening each side evenly for a flush fit.

![B_15](https://github.com/user-attachments/assets/5de2da35-d3c7-41e3-8418-89f8a54b2b4a)

---

### Additional Inserts

![B_16](https://github.com/user-attachments/assets/275e0254-e940-4dcf-ac1f-27afac891429)

Install:
- 12 x [M4x0.7mm Heat Set Insert](https://www.mcmaster.com/94180A353/) around the edge of the base
- Leave the 4 **central** holes empty for now

![B_17](https://github.com/user-attachments/assets/2535e3f8-67e2-4c53-9997-82e30a94f063)

Then add:
- 3 x [M3x0.5mm Heat Set Insert](https://www.mcmaster.com/94180a333/) into the three holes on the back of the **Base Rear**

![B_18](https://github.com/user-attachments/assets/260f2d0a-59ce-41ab-9521-a28559145472)

---

### Prepping the PCBs

This build uses the excellent open-source PCB designs by [gilphilbert](https://github.com/gilphilbert), specifically the:

- **V1.2 Control Board**
- **V1.1 Power Board**

You can order both boards pre-assembled from [JLCPCB](https://jlcpcb.com), but a few components must still be soldered manually.

![B_19](https://github.com/user-attachments/assets/e26735f5-0af3-4bca-aa84-69202fba01c6)

Before continuing, you’ll need to set the DIP switches to identify the pedal type: **Throttle**, **Brake**, or **Clutch**.

Locate the **DIP switch** circled in pink in the image below:

![B_68](https://github.com/user-attachments/assets/4d7a5cc1-2e18-4b67-a931-95a93778644e)

While there is a diagram printed on the back of the PCB, **the physical orientation of the switch may make that diagram appear flipped** depending on how you're viewing it. To avoid confusion, follow this chart to configure your DIP switches properly:

| **Pedal Role** | **DIP 1** | **DIP 2** |
|----------------|-----------|-----------|
| Clutch         | ON        | ON        |
| Brake          | OFF       | ON        |
| Throttle       | ON        | OFF       |
| None           | OFF       | OFF       |

Set the switches accordingly **before the PCB is fully installed**, as they will not be accessible after assembly.

> ## ⚠️ STOP! Read Carefully Before Proceeding
>
> **You must flash the Control PCB now** — before fully assembling the pedals.
>
> Once assembled, the buttons on the control board will no longer be accessible without disassembly.
>
> ---
>
> To flash the PCB:
>
> 1. Open [Gilphilbert's firmware flasher](https://gilphilbert.github.io/pedal-flasher/)
> 2. Before connecting the board, **click "Connect"** to see which ports are currently in use.
> 3. While holding the **BOOT** (or **FLASH**) button on the PCB, insert the USB cable into the board.
> 4. Click **"Connect"** again and you should see a new device — **select it**.
> 5. From the dropdowns:
>     - **Board type:** `Control Board`
>     - **Channel:** `Stable`
>     - **Board:** `PCBA v1.x`
>
> Follow the prompts to complete the flashing process. Once complete, you can safely continue with the rest of the assembly.

---

From the [Servo Motor & Linear Rail guide](https://github.com/chrisjameschamp/DIY-Active-Pedal-Design/wiki/04-%E2%80%90-Servo-Motor-&-Linear-Rail), you’ll already have used some parts from this [JST-XH Connector Kit](https://a.co/d/135aogA). For this step, you’ll need:

- 3 x 2-pin JST-XH Header  
- 1 x 3-pin JST-XH Header  
- 1 x 4-pin JST-XH Header  
- 1 x 5-pin JST-XH Header  

All of these are included in the kit above.

![B_20](https://github.com/user-attachments/assets/f4d8c227-48c6-4b40-8096-d10653cc4e54)

Next, grab the Control PCB, a [12" (30cm) coax cable](https://a.co/d/1Ux7UWo), 3 x [M3x0.5 6mm Socket Head Screw](https://www.mcmaster.com/91292A111/), and some [Kapton tape](https://a.co/d/9xGHyLZ).

Apply Kapton tape to the underside of the control board, fully covering any exposed pins or traces.

> This is a safety precaution: although rare, carbon fiber-filled filaments could potentially cause electrical shorts if traces come into contact with the printed surface.

![B_28](https://github.com/user-attachments/assets/b3c08401-e80c-448b-87f0-392a4a09333a)

Repeat this step for the Power PCB. You can set the Power PCB aside for now — we’ll return to it shortly.

If your Power PCB does not already have the **2-pin 0.1" pitch screw terminal block** installed, solder it now. This is where the servo motor power leads will attach later.

> Tip: If the tape covers any mounting holes, you can gently score it with a razor blade to allow screws to pass through cleanly.

---

### Electronics Assembly

Insert the Control PCB into the center cavity of the **Base Rear**, with the Kapton-insulated side facing down.

Secure the board using 3 x [M3x0.5 6mm Socket Head Screw](https://www.mcmaster.com/91292A111/).

![B_22](https://github.com/user-attachments/assets/0f1c0a58-a867-4c1b-92ec-4f4eb34b2f81)

Feed the **coax cable** through both side openings in the base. The smaller end should go in first — the larger SMA connector won't fit through the holes.

> The picture only shows it routed through the left side opening, make sure to route it through both openings.

![B_23](https://github.com/user-attachments/assets/54557744-67ad-4e3c-8800-4ead69412b18)

Connect the small end of the coax cable to the antenna port on the Control PCB.

Place the **servo motor and linear rail** assembly with the PCB housing facing up.

Then place the base assembly over it — the servo wires should pass through the front-side opening. The base should sit flush over the motor housing.

> The base assembly will just rest on the servo and linear rail for now but will be attached together in a later step.

![B_24](https://github.com/user-attachments/assets/e1a28b71-5e77-4de2-ae9c-7927a6f28f44)

Identify the two thickest-gauge wires — these are your **power leads**. Measure them from their origin point to the last cavity opening and trim them to length.

![B_25](https://github.com/user-attachments/assets/bb848da1-832c-4ae0-a1e0-b7f28fb841f1)

Strip about 10mm (~½") of insulation, twist the strands, and tin the ends with solder. Then add heat shrink tubing, leaving ~2–3mm of exposed tip.

![B_26](https://github.com/user-attachments/assets/5a55efe2-834c-4f28-8160-a4fe70f3d115)

Route both wires through the first and second openings in the base.

![B_27](https://github.com/user-attachments/assets/80359d34-d582-4723-8541-c3b8b5b10807)

Attach them to the screw terminal block on the Power PCB — red to **V+**, black to **V-**. Take care not to overtighten the screws, as this can damage the terminal solder joints.

![B_29](https://github.com/user-attachments/assets/ebd49f8d-db63-41ed-bb96-dcf5d0481822)

Secure the Power PCB into the rear cavity using 3 x [M3x0.5 6mm Socket Head Screw](https://www.mcmaster.com/91292A111/).

Grab a [6-pin FFC Converter Board](https://a.co/d/bPsciNe) and a 6-pin ribbon cable.

Trim the ribbon cable to length — it should reach comfortably from the Power PCB cavity to the Control PCB cavity.

![B_30](https://github.com/user-attachments/assets/3dcda3ec-8a1c-4624-9c0c-90bb1acf32cd)

Use a [5-pin JST-XH female connector](https://a.co/d/135aogA) and crimp terminals. For best results, use the [iCrimp IWS-3220M tool](https://a.co/d/2UduHEA).

![B_31](https://github.com/user-attachments/assets/7d45999f-0c22-44c3-80b1-0298cea4cdd8)

Crimp and insert the wires in the following order (left to right):
- Red
- Black
- Yellow
- Blue
- Green

> Double-check orientation: **Red must align with the 5V pin** on the Control PCB header.

Strip and tin the other ends of the wires (~2–3mm), then solder them to the **top side** of the converter board in this order:

- Pin 1 → Red  
- Pin 2 → Black  
- Pin 3 → Yellow  
- Pin 4 → Blue  
- Pin 5 → Green  

> Solder from the **same side as the ribbon cable connector** to avoid excess buildup on the underside.

![B_32](https://github.com/user-attachments/assets/613aa196-e07d-4b35-824d-3248772244f6)

Cover the bottom side of the board with Kapton tape for insulation. Again, score mounting holes if necessary.

Take the [300mm FFC Ribbon Cable](https://a.co/d/6zGifmP). With the connector lock **open**, insert the cable fully — exposed side should face the contacts.

Once the ribbon cable is fully inserted into the connector, close the lock to secure it.

![B_34](https://github.com/user-attachments/assets/d27add82-9b79-4578-b280-79b0f9cca57c)

In the base assembly, there's a slot in the corner of the cavity where you placed the power PCB.  
Feed the ribbon cable through this slot so that it exits cleanly into the adjacent compartment.

![B_35](https://github.com/user-attachments/assets/ac6a53f4-c7d0-4f7f-95d7-f8680064adc7)

Gently move the power and ground servo motor wires aside, and place the ribbon cable PCB into position.  
Use the cutout in the base assembly as a guide and visually confirm alignment with the mounting holes before securing.

Attach the board using 2 x [M3x0.5 6mm Socket Head Screw](https://www.mcmaster.com/91292A111/).

![B_36](https://github.com/user-attachments/assets/01f42548-68aa-4447-af3e-e6f4cf84d1f8)

Carefully feed the attached JST connector through the cable opening into the control PCB cavity.

![B_37](https://github.com/user-attachments/assets/da4fb56e-a1df-4795-bbb5-e6c5506c6b01)

Adjust the cable so there’s even slack between both cavities, then plug it into the **5-pin JST header** on the control PCB.

![B_38](https://github.com/user-attachments/assets/631bdbc7-dc8a-4f9f-827d-f630cee0a033)

Trim the 3-wire ribbon cable (TX/GND/RX) from the servo motor to the correct length, as shown.

![B_39](https://github.com/user-attachments/assets/28f8a4ab-ed2b-4f10-a6dc-7d1f6cb9f9a6)

Crimp on a **3-pin JST-XH connector**.  
**Important:** The pin order differs between the servo motor and the control PCB.

- On the **servo motor PCB**: `TX`, `GND`, `RX`
- On the **control PCB**: `TX`, `RX`, `GND`

> Be sure to match each signal accordingly, even if the physical positions differ.

Now trim and prepare the 4-wire ribbon cable from the servo motor (used for direction/pulse signals).

![B_40](https://github.com/user-attachments/assets/b492f7c0-3c7d-40f6-abf9-ac8b36314de7)

Make sure the wires are inserted into the JST connector in the correct order:
- The **purple wire (DIR–)** should be in the corner position.

![B_41](https://github.com/user-attachments/assets/8d37e75a-3303-47dd-a2a9-1c97ff14a5c9)

Trim two wires (positive and ground) to the length of one cavity, as pictured:

![B_42](https://github.com/user-attachments/assets/0c147397-d052-429f-a09d-a300a5f07c6d)

Crimp **JST connectors** onto both ends of the wires.  
Ensure the orientation is the same on both sides for proper polarity alignment.

![B_43](https://github.com/user-attachments/assets/34bac793-fc17-4c7d-b493-d7efbac46de2)

Connect the wires between the **Control PCB** and the **Power PCB** — this completes the 5V power bridge.

---

### Rear IO Bracket Assembly

![B_44](https://github.com/user-attachments/assets/ea3231f8-7564-4bf1-b6f7-e16d004efa9d)

Begin by gathering the **Rear IO Bracket** and **Rear Cover**. You'll need both for the following steps.

Use a USB-C panel mount extension cable. This guide is designed around this specific [USB-C Extension Cable](https://a.co/d/dT4IqKd).

![B_45](https://github.com/user-attachments/assets/861195cf-4591-453a-baa3-2ecd39015933)

The non-panel mount end of this cable is too bulky to fit inside the enclosure, so we need to reduce its size.

Carefully score the outer rubber sleeve with a **razor blade**, then peel it back to expose the slimmer USB-C connector underneath.

![B_46](https://github.com/user-attachments/assets/61a9087a-cc0b-40cf-9340-d267de506134)

Feed the **USB-C extension cable** through the slot in the **Rear IO Bracket**.

Use a [6-Pin PCIe Extension Cable](https://a.co/d/1YUmfAu). This will be cut and wired into the rear IO bracket as the pedal-side power input.

1. Cut the cable about **75% down the male side**, keeping the **female end** for wiring.
2. Save the male ends for use later.

![B_47](https://github.com/user-attachments/assets/7ef5c097-5c41-4d0c-b093-76b35de64ad2)

If using **braided cables**:
- Carefully melt the braid with a lighter.
- Pull the end off with pliers to clean it up.

Then:
1. Strip each wire ~20mm (¾").
2. Twist the **top three wires** together (clip side = positive).
3. Twist the **bottom three wires** together (opposite side = negative).

![PSU_REF](https://github.com/user-attachments/assets/ac82bb25-c53f-420e-a0c7-5f167df3bdc5)

Grab a female [XT30 Connector](https://a.co/d/eTCltLF) and trim its leads to the same length as one cavity.

![B_48](https://github.com/user-attachments/assets/d8d329ed-865d-48ff-8cdd-417678108734)

Slide a [heat shrink tube](https://a.co/d/6q7Hp4a) over each of the positive and negative wires.  
Use a **hook splice** to solder the:

- **Top 3 wires** to the **red XT30 wire**
- **Bottom 3 wires** to the **black XT30 wire**

![B_49](https://github.com/user-attachments/assets/a877f70f-ef24-4e63-97ca-02bde9f1c03c)

Once soldered:
- Slide the heat shrink tubing over the joint
- Shrink it with a lighter or heat gun for a secure and insulated connection

![B_50](https://github.com/user-attachments/assets/4a3551ee-59ed-4eea-90bf-2b603f022729)

Insert the XT30 connector into the **Rear IO Bracket**.  
**Important:** Make sure the small locking tab is facing up — this will be upside-down during assembly.

![B_51](https://github.com/user-attachments/assets/aa2dbb15-3859-48e8-803d-ac8aee434292)

Feed the XT30 power cable through the **rear-most opening** of the enclosure and plug it into the XT30 header on the **Power PCB**.

![B_52](https://github.com/user-attachments/assets/96e72321-4d2a-46d0-8355-c1c719545f0a)

Now feed the **USB-C cable** through the same rear opening.  
It will be a tight fit but will slide through cleanly with a bit of patience.

![B_53](https://github.com/user-attachments/assets/2986703d-423d-4c1d-b24f-6fd24ecf70b9)

Slowly push the **Rear IO Bracket** into the **Base Assembly**.  
There are a lot of wires to manage, so work carefully and go little by little.  
The power cable should be flexible enough to loop around inside the enclosure, allowing the bracket to fully seat.

> **Important:** Route the **antenna coax cable** through the small cutout in the base assembly as you install the bracket. The cable should route downward in the current orientation.

![B_54](https://github.com/user-attachments/assets/c732c559-7858-4dbc-b942-f4e462ebc179)

Secure the Rear IO Bracket with **2 x [M3x0.5 20mm Socket Head Screw](https://www.mcmaster.com/91292A123/)**.

![B_55](https://github.com/user-attachments/assets/9d9510c1-49f4-4d5f-a6bd-5ff44e94f181)

Take the USB cable and **coil it loosely** as shown below:

![B_56](https://github.com/user-attachments/assets/d492c2c5-87fc-4e0b-a3e4-890216493fd3)

Carefully part the **load cell wires** and **servo power wires**.  
Slide the USB-C connector through the opening and plug it into the **Control PCB**.

![B_57](https://github.com/user-attachments/assets/71ee548b-b2c7-4d8f-aad8-a71fd68d5467)

After plugging it in, **coil the USB cable** neatly and tuck it between the capacitors on the **Power PCB**.

---

### Attaching the Base Plate

If you are using a **machined base plate**, skip this first step.  
If you are using a **3D printed base plate**, you need to insert:

- **4 x M5x0.8mm Standard Nut** into the hex cutouts in the base assembly.

![B_58](https://github.com/user-attachments/assets/e0c61d82-7801-4e1a-a511-fcb1bdbcba4e)

For **machined base plates**:
- Tap the four holes marked with green arrows below using an **M5x0.8 thread tap**.
- The recommended material (6061 aluminum) should tap easily.

![B_59](https://github.com/user-attachments/assets/d2c1907e-0f82-4f49-b95a-3229d202eedc)

Place the base plate onto the **Base Assembly**, aligning the pre-drilled holes.  
Make sure the **countersinks** are facing upward.

![B_60](https://github.com/user-attachments/assets/85a0412a-ccf0-4db5-a355-f9d7e7242b3f)

Install:

- **12 x [M4x0.7 16mm Flat Head Screw](https://www.mcmaster.com/92125A196/)**

Tighten them in a **clockwise pattern**, starting at the center and working outward.

![B_61](https://github.com/user-attachments/assets/22ee93c2-b9a4-44f2-97f3-42ec052a6201)

---

### Optional: Vibration Isolation

This next step is optional, but highly recommended. To help isolate vibrations from the pedals and prevent them from transferring into your sim rig, you can add a thin layer of [adhesive silicone](https://a.co/d/0RqzMVF) underneath the assembly.

![B_69](https://github.com/user-attachments/assets/79f5a856-0334-4b10-a06c-35296dcde067)

Cut a strip of silicone to approximately **15¾ inches × 2¼ inches** (400mm × 57mm).

Apply it centered along the bottom of the base plate:

![B_70](https://github.com/user-attachments/assets/194af7a5-d48e-48f4-8c31-d66eaadb3a79)

> **Note:**  
> It's okay if the silicone covers the **center mounting screws**.  
> However, **do not cover** the screw heads for the **base plate perimeter** — you'll need access to these screws for future maintenance or troubleshooting.

Carefully flip the assembly over.  
**Important:** The linear rail and servo motor are not yet secured, and you must also avoid crushing the hanging ribbon cable.

![B_62](https://github.com/user-attachments/assets/b81f3e27-8354-4f19-91b6-c5471b31c20b)

Depending on your base plate:

| Base Plate Type    | Screw Size | Notes |
|--------------------|------------|-------|
| Machined Plate      | [M5x0.8 35mm Socket Head Screw](https://www.mcmaster.com/91292A193/) | |
| 3D Printed Plate (with nuts) | [M5x0.8 30mm Socket Head Screw](https://www.mcmaster.com/91292A192/) | |

You will also need:

- **8 x [M5 Undersized Washer](https://www.mcmaster.com/98689A114/)** (2 washers per screw)

The washers ensure the screws tighten to the correct depth without damaging the part.

Insert:

- 1 x Socket Head Screw + 2 x M5 Undersized Washer into each linear rail mounting hole
- Tighten firmly, but **do not over-torque**.

![B_63](https://github.com/user-attachments/assets/47e7176c-42af-4c4b-beb2-725dce643fcb)

---

### Attaching the Rear Cover

Now we can install the **Rear Cover** onto the back of the **Base Assembly**.

You will need:
- 2 x [M3x0.5mm Heat Set Insert](https://www.mcmaster.com/94180a333/)
- 2 x [M3x0.5 16mm Socket Head Screw](https://www.mcmaster.com/91292A115/)
- 1 x [M3x0.5 30mm Socket Head Screw](https://www.mcmaster.com/91292A022/)

![B_65](https://github.com/user-attachments/assets/d42d63dd-db05-4292-a1a5-8b9c5a24d572)

First, insert the **2 x M3x0.5mm Heat Set Insert** into the yellow-circled holes on the **Rear IO Bracket**.

![B_66](https://github.com/user-attachments/assets/a1c67569-995f-440c-8d36-d8a2090358b5)

Next, slot the **Rear Cover** over the PCIe connector and position it so that it sandwiches the USB connector between the **Rear IO Bracket** and the **Rear Cover**.

![B_64](https://github.com/user-attachments/assets/0bd26569-702e-4a72-9b1b-d1327e6baf34)

Secure the Rear Cover using:
- 2 x [M3x0.5 16mm Socket Head Screw](https://www.mcmaster.com/91292A115/) (top screw positions — into the new heat set inserts)
- 1 x [M3x0.5 30mm Socket Head Screw](https://www.mcmaster.com/91292A022/) (bottom center position)

![B_67](https://github.com/user-attachments/assets/1a951275-2d0c-49d8-87eb-ad42701e1948)

---

✅ **Congratulations!**  
You’ve successfully completed the full **Base Assembly** — this is the most complex part of the build. From here, it’s all downhill!
