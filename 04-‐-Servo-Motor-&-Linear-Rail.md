![S_00](https://github.com/user-attachments/assets/05c55205-c3f8-4ea4-a7cb-3178f18e158c)

## Servo Motor Modifications

The servo motor comes with pre-attached headers to accommodate included cables, which is great — if you didn’t care about space efficiency. Since we do, we’ll be modifying the servo by removing the unused headers and adding only the cables we need, routed in a more compact path.

> ⚠️ This modification involves desoldering and soldering directly on the servo PCB. It can permanently damage the servo, lift PCB pads, or void any warranty if done incorrectly. Only proceed if you are comfortable working on small electronics.

For this section, you’ll need:

- Soldering iron
- Solder sucker or other desoldering tool
- Soldering flux
- Wire cutter / stripper
- Step drill bit
- Hot glue gun
- JST-XH connector kit
- 16 AWG wire for power leads

![S_01](https://github.com/user-attachments/assets/f844fa80-1ac5-4a4b-9bf2-b0b3ac76ebb5)

### Disassembly

Start by removing the **6 x Phillips head screw** from the rear of the servo motor.

![S_02](https://github.com/user-attachments/assets/1defeb7f-806d-4b3e-a4e8-83fed1e5e33d)

Once the screws are removed, the rear housing should slide off. You might feel some resistance — this is usually due to the **thermal pads** sticking to internal components. Apply gentle, even pressure to remove the housing.

There’s also a sticker on the internal header cover that may stick to the rear housing. If it does, gently lift the edge of the sticker to help release it.

![S_03](https://github.com/user-attachments/assets/87aded18-579e-41df-90ad-5acb7fac0ae3)

With the rear housing removed, you’ll find **2 x Phillips head screw** securing the rear PCB (circled in pink above). Go ahead and remove those.

![S_04](https://github.com/user-attachments/assets/ad7f8c66-59fc-41bf-8f83-f0f4e3abd95b)

Next, carefully **separate the rear PCB from the side PCB**. The two are connected via header pins, and the side PCB slots into the rear PCB.  

Gently wiggle or slide them apart — no excessive force should be needed. Once separated, remove the side PCB from its housing and set the rest of the servo motor aside.

---

### Wiring

![S_05](https://github.com/user-attachments/assets/a2c738b6-0a73-4c13-ba70-f43117314d80)

Grab your soldering iron and a [solder sucker](https://a.co/d/7CwE0fZ) or similar tool.  
It may also help to use [solder flux](https://a.co/d/gJTm98K). Apply a small amount to the joints circled in pink in the image below — there are 13 in total.

![S_06](https://github.com/user-attachments/assets/3d596783-fbe3-4ca1-814a-90dc6b89a388)

![S_07](https://github.com/user-attachments/assets/fc44e72a-ca43-4047-9fb4-b947e8190ff4)

To remove the solder:

1. Heat the solder joint with your iron until it flows.
2. Use the solder sucker to remove it.  
3. Repeat as needed from different angles.

Once all solder is removed, the headers should lift off. Use pliers if needed, but avoid pulling too hard — lifting a pad will ruin the board.

![S_08](https://github.com/user-attachments/assets/8fb1cfac-88a3-4cb5-8c00-2ed87c6db25e)

Now attach your new wires to the pads where the headers were.

Use [JST-XH connectors](https://a.co/d/135aogA) and some included 24 AWG wire, plus two 16 AWG wires for power. Strip a small amount off the end of each wire — for 16 AWG, you may need to remove a few strands to fit the holes.

Hold each wire in place, ensure no stray strands are sticking out, and solder from the underside.

#### Wiring Pinout

**Power Wires**
- 16 AWG Red – Positive (V+)
- 16 AWG Black – Negative (V-)

**Ribbon Cable 1 (3-pin)**
- Brown – TX  
- Green – GND  
- Blue – RX  

**Ribbon Cable 2 (4-pin)**
- White – Pul+  
- Orange – Pul-  
- Gray – Dir+  
- Purple – Dir-

> This is the **servo-side** pinout. The connector order may differ on the control PCB, and it will be adapted during the base wiring steps.

![S_09](https://github.com/user-attachments/assets/c77902c2-f66a-428b-994b-607b44dd739a)

Now drill a hole in the center of the side housing (with the PCB removed). The hole should fit all cables — ½ inch (12.7 mm) works well. A [step drill bit](https://a.co/d/5LvPfa7) makes this easy.

> **Tip:** Add hot glue over the solder joints to relieve stress on the wires. This helps prevent mechanical strain from damaging the board.

---

## Reassembly

![S_10](https://github.com/user-attachments/assets/503d8a36-be5b-47c8-b682-3c4db7bcd208)

Feed the wires through the hole you drilled and carefully slide the side PCB back into the side housing. It should go in without force.

![S_11](https://github.com/user-attachments/assets/426bb357-c483-4d45-81a1-991e5e76ab98)

Now connect the rear PCB to the side PCB. The header pins and notches should align easily.

![S_12](https://github.com/user-attachments/assets/426bb357-c483-4d45-81a1-991e5e76ab98)

Reattach the **2 x PCB screw** and align the housing cover. It should snap back into place using the LED cutouts as guides.

![S_13](https://github.com/user-attachments/assets/1ce28763-07ba-4353-b2c5-f37fc707cbb0)

Finally, reinstall the **rear cover** and fasten the **6 x Phillips head screw** you removed earlier.

---

**Congrats!** You've successfully modified your servo motor. Now let’s attach it to the linear rail.

---

## Attaching the Servo Motor to the Rail

![S_14](https://github.com/user-attachments/assets/643ce760-b70e-4731-85cc-f554dd6c8e31)

Grab your rail from JLC MC — either [JKK60-5-P-150-A1-F4-M](https://jlcmc.com/product/s/B16/BQD-JKK60/FA-%E7%9B%B4%E7%BA%BF%E8%BF%90%E5%8A%A8%E9%9B%B6%E4%BB%B6-%E9%92%A2%E5%88%B6%E7%9B%B4%E7%BA%BF%E6%A8%A1%E7%BB%84?productModelNumber=JKK60-5-P-150-A1-F4-M) (recommended for brake pedals) or JKK60-10-P-150-A1-F4-M for throttle/clutch.

![S_15](https://github.com/user-attachments/assets/6b60b829-99c7-4873-81ef-b6b7d318ae19)

Start by loosening the screw on the **coupling** so it can slide off the shaft.

![S_16](https://github.com/user-attachments/assets/e663712f-0595-4da1-8fd3-8dda7b28f973)

If it gets stuck on the motor adapter bracket, you’ll need to remove that too — there are 4 x adapter bracket screw holding it to the rail.

![S_17](https://github.com/user-attachments/assets/f287a12e-56cf-4b87-97c2-ba799356afe4)

Now slide the coupling onto the **servo shaft**. It won’t seat fully, just make sure an equal amount of both shafts are inserted into it.

![S_18](https://github.com/user-attachments/assets/d6872aed-b795-4296-9e79-b93a1573404d)

Reattach the adapter bracket to the rail, then slide the servo motor into place. If needed, loosen the coupling slightly to help it pass through the bracket.

![S_19](https://github.com/user-attachments/assets/d0c16fa5-92c2-4025-9c2b-a695d5977582)

Check the orientation: the **top of the servo** (with the side PCB housing) should align with the **bottom of the linear rail**.

Secure the servo motor using **4 x [M4x0.7 18mm Socket Head Screw](https://www.mcmaster.com/91292A043/)**.

![S_20](https://github.com/user-attachments/assets/e079efae-0396-4d44-84c3-0fc4b071ceb0)

---

**✅ Boom!** You’ve successfully modified, wired, and assembled the **Servo Motor and Linear Rail Assembly**.
