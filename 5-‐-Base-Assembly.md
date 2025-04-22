![B_1](https://github.com/user-attachments/assets/d7067d96-96af-4c3d-983f-c1d57cebaa17)

## Assembly

The base assembly consists of three main parts: the **Base Front**, **Base Rear**, and **PCB Cover**.

![B_2](https://github.com/user-attachments/assets/466e5eb5-30da-49f7-bac0-1dce42268434)

To get started, you'll need a soldering iron — ideally one with a tip designed for heat set inserts like the one shown above. You can purchase a compatible iron [here](https://a.co/d/bx8bIW9), and the M3 heat set insert tip [here](https://www.mcmaster.com/92160A119/). The M3 tip will work for all inserts used in this project.

Required inserts:
- 2 × [M3 Heat Set Inserts](https://www.mcmaster.com/94180a333/)
- 2 × [M4 Heat Set Inserts](https://www.mcmaster.com/94180A353/)
- 1 × [M5 Heat Set Insert](https://www.mcmaster.com/94180A363/)

![B_7](https://github.com/user-attachments/assets/e276d69f-90f0-4063-9cc0-336c11e69ea8)

On the **Base Rear**:
- Insert **2 M3** inserts (circled in pink)
- Insert **2 M4** inserts (yellow)
- Insert **1 M5** insert (green)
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
- 2 × [M3x8mm Flat Head Screws](https://www.mcmaster.com/91292A112/)
- 2 × [M4x10mm Flat Head Screws](https://www.mcmaster.com/92125A190/)
- 1 × [M5x10mm Flat Head Screw](https://www.mcmaster.com/92125A208/)

![B_10](https://github.com/user-attachments/assets/614f576b-63c0-4a16-ba73-37ec3e51b1d7)

Flip the assembly over — it should look like this:

![B_11](https://github.com/user-attachments/assets/a94baa25-d628-4944-a028-3e072a27173b)

---

### Marrying the Base Front and Base Rear

![B_12](https://github.com/user-attachments/assets/e969a73c-4306-4339-a3d3-cd7e95c86ca7)

Grab both the **Base Rear (with PCB Cover)** and **Base Front**.

Use:
- 2 × [M5x18mm Socket Cap Screws](https://www.mcmaster.com/91292A127/)
- 2 × [M5 Hex Nuts](https://www.mcmaster.com/91828A241/)

> **Warning:** Some CAD files show nylon lock nuts. These create too much friction and can damage the part — use regular nuts only.

![B_13](https://github.com/user-attachments/assets/fa0d8085-92ea-4f0c-965e-b3377fc801ce)

Insert screws from the **Base Rear** side. Seat the nuts in the **Base Front**, using a wrench if needed.

![B_14](https://github.com/user-attachments/assets/a12bed1a-3516-4c39-bb01-c10f10e254dc)

Once the nut is seated properly, you should be able to tighten the screw without a wrench. Alternate tightening each side evenly for a flush fit.

![B_15](https://github.com/user-attachments/assets/5de2da35-d3c7-41e3-8418-89f8a54b2b4a)

---

### More Heat Set Inserts

![B_16](https://github.com/user-attachments/assets/275e0254-e940-4dcf-ac1f-27afac891429)

Install:
- 12 × [M4 Heat Set Inserts](https://www.mcmaster.com/94180A353/) around the edge of the base
- Leave the 4 **central** holes empty for now

![B_17](https://github.com/user-attachments/assets/2535e3f8-67e2-4c53-9997-82e30a94f063)

Then add:
- 3 × [M3 Heat Set Inserts](https://www.mcmaster.com/94180a333/) into the three holes on the back of the **Base Rear**

![B_18](https://github.com/user-attachments/assets/260f2d0a-59ce-41ab-9521-a28559145472)

---

### Prepping the PCBs

Next, we need to prep the PCBs. This build uses the excellent open-source PCB designs by [gilphilbert](https://github.com/gilphilbert) — specifically the **V1.1 Power Board** and **V1.2 Control Board**, available here: [DIY-Sim-Racing-FFB-Pedal-PCBs](https://github.com/gilphilbert/DIY-Sim-Racing-FFB-Pedal-PCBs).

These boards can be ordered **mostly pre-assembled** through [JLCPCB](https://jlcpcb.com/), but there are still a few components that will need to be soldered by hand to complete the build.

![B_19](https://github.com/user-attachments/assets/e26735f5-0af3-4bca-aa84-69202fba01c6)

In the [Servo Motor & Rail Assembly guide](https://github.com/chrisjameschamp/DIY-Active-Pedal-Design/wiki/4-%E2%80%90-Servo-Motor-&-Rail-Assembly), we used ribbon cables from the [JST-XH connector kit](https://a.co/d/135aogA).

For the PCB connection, you’ll now need:
- 3 × 2-pin headers  
- 1 × 3-pin header  
- 1 × 4-pin header  
- 1 × 5-pin header  

These are all included in the JST-XH kit listed above.

---

More coming soon...

