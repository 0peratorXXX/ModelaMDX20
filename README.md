# Modela MDX-20
![Modela MDX-20 Milling Machine](PHOTOS/modela.jpeg)
## A Beginner's Guide to Making PCBs

This guide explains how to use the Roland Modela MDX-20 milling machine to make printed circuit boards (PCBs).

---

## Credits

A huge thank you to **Waag/FabLab Amsterdam**! This guide is based on their original documentation:

https://fablab.waag.org/PCB%20Milling/How%20to%20use%20the%20Modela%20MDX-20/

Licensed under Creative Commons Attribution-NonCommercial.

---

# 1. Before You Start

### Software

We use [Mods](https://modsproject.org/) to control the Modela MDX-20.

### PCB Material

We use FR1 copper boards. These boards have a paper-based material between their copper layers.

**Do not use FR4 boards.** FR4 contains fibreglass, which quickly wears down milling bits and can damage the machine. Milling fibreglass also produces fine glass dust that is dangerous to breathe in or get in your eyes.

### Machine Precision

The Modela MDX-20 has a theoretical precision of 0.006 mm.

---

# 2. Setting Up the Machine

## Step 1: Turn on the Modela

1. Turn on the Modela MDX-20.
2. The machine will automatically move to its home position.
3. It will enter View Mode, indicated by a green light next to the View button.
4. Press the View button to exit View Mode. The green light should turn off.

## Step 2: Prepare the Copper Board

Check whether there is enough space on the existing copper board for your PCB.

If there isn't enough space, install a new copper board:

1. Remove the machine bed by unscrewing the screws on the sides.
2. Clean the bed and the back of the copper board. You can use sticker remover or isopropyl alcohol to remove dirt and adhesive.
3. Cover the back of the copper board with double-sided tape.
4. Make sure the tape covers the entire surface evenly. The pieces of tape should not overlap, as this would make the board uneven.
5. Press the copper board firmly onto the sacrificial MDF layer.
6. Use a clean cloth to press the board down. This helps prevent scratches.
7. Check that the board is completely flat and firmly attached.

**Important:** The board must be flat. If it isn't, the milling depth will vary across the surface.

## Step 3: Install the Milling Bit

Check that the correct milling bit is installed.

To replace it:

1. Use the UP button on the machine to raise the milling head.
2. Hold the milling bit with one finger so it cannot fall out.
![Modela MDX-20 Milling Machine](PHOTOS/bitinmachine.jpeg)
![Modela MDX-20 Milling Machine](PHOTOS/bitinhand.jpeg)
4. Loosen the small grub screw that holds the bit in place.
5. Carefully remove the old bit.
6. Insert the new bit fully into the holder, leaving a small amount of the bit sticking out.
7. Tighten the grub screw.

**Important:** Always hold the milling bit when loosening the grub screw. If it falls, it can break.

**Bits used for milling traces (NEEDS CONFIRMATION):**
- 0.4 mm milling bit (one or two flutes).
- 0.25 mm conical milling bit.

---

# 3. Connecting to the Machine

## Step 4: Open Mods

1. Open Chrome or Chromium.
2. Go to https://modsproject.org/
3. Right-click anywhere on the page.
4. Navigate to:

   Programs → Open Program → Roland → MDX Mill → PCB

This opens the PCB milling workflow.

## Step 5: Connect to the Modela

1. Find the WebSerial module in Mods.
2. Click **Get Device**.
3. Select the Modela from the list of available devices at the bottom.
4. Try moving the machine to its origin to check that the connection works.

If the machine responds, the connection is working.

---

# 4. Positioning and Setting the Milling Depth

## Step 6: Set the Starting Position (X and Y)

First, decide where on the copper board you want the PCB to be milled.

1. Look at the machine from above.
2. Choose the bottom-left corner of the area where you want to start milling.
3. In Mods, enter the desired X and Y coordinates.
4. Click **Move to Origin**.
5. Write down or take a picture of the X and Y values.

These coordinates define the starting position of your PCB.

**Important:** If you change the origin later, you must repeat the Z-axis alignment process.

## Step 7: Set the Z-Axis (Milling Height)

The Z-axis controls how high or low the milling bit sits. Setting it correctly is essential for getting consistent milling depth.

1. Make sure the milling bit is fully raised.
2. Use the physical buttons on the Modela (not Mods) to lower the milling head towards the board.
3. Lower it until it is close to the copper surface.
4. Raise it slightly again.
5. Carefully lower the milling bit by hand until its tip just touches the copper surface.
6. Gently wiggle the bit if necessary to make sure it is resting on the surface and not on a piece of dust.
7. Tighten the grub screw to secure the bit.

**Important:**
- The milling bit must touch the copper board itself, not the MDF sacrificial layer.
- Be careful not to push the bit into the board.
- Tighten the grub screw securely, but don't overtighten it.

The machine is now ready for milling.

**Remember:** If you change the X/Y origin, repeat the Z-axis alignment. This helps compensate for small imperfections and unevenness in the copper board.

---

# 5. Preparing the PCB File in Mods

## Step 8: Import Your Traces

You can use either a PNG or an SVG file.

Import one image at a time.

**Colour guide:**
- White = the copper you want to keep.
- Black = the copper you want to remove.

### If you're using a PNG:

- Set the DPI to 1000.
- If some traces aren't being recognised correctly, try adjusting the image threshold.

The threshold controls how Mods interprets light and dark areas of the image.

### If you're using an SVG:

Make sure the DPI is correct. You can check the resulting dimensions (width and height) in the first module of Mods.

Recommended DPI settings:

| SVG source | DPI |
|---|---:|
| Directly exported from KiCad | 90 |
| Exported from Illustrator | 72 |

**When exporting from Illustrator:**

1. Open the SVG export settings.
2. Make sure **Responsive** is unchecked.
3. Set the decimal precision to 7.
4. Save the SVG.

Otherwise, the file might not work correctly in Mods.

---

# 6. Milling the PCB Traces

## Step 9: Choose the Milling Preset

In Mods, select:

- PCB defaults
- Units: mm
- Operation: Mill traces (1/64")

## Step 10: Enter the Milling Settings

Use the following settings for milling the copper traces:

| Setting | Value | Explanation |
|---|---:|---|
| Tool diameter | 0.4 mm | Use this value even with the 0.25 mm conical bit. |
| Cut depth | 0.002–0.00325 inches | How deep the bit cuts into the board. |
| Max depth | 0.002–0.00325 inches | Maximum milling depth. |
| Offset number | 4 | Number of passes around the traces. |
| Offset stepover | Half the tool diameter | Distance between milling passes. |
| Direction | Climb | Leave at the default setting. |
| Path merge | 1 | Set to the tool diameter. |
| Path order | Forward | Leave at forward. |
| Sort distance | Enabled | Check this option. |
| Cut speed | 4 mm/s | Milling speed. |

### Understanding the Offset Number

The offset number determines how much copper is removed around your traces.

- **0:** Removes almost all copper except the traces themselves.
- **4:** Removes some copper around the traces while leaving more space for soldering. This is a good balance between milling time and usability.

### Important Notes

- The cut depth should be enough to remove the top copper layer.
- If you need to mill deeper, reduce the milling speed.
- The stepover determines how far the bit moves between passes.

After changing any settings, always click **Calculate** again to generate the updated milling paths.

## Step 11: Start Milling

1. Check that the machine is connected.
2. Check that the correct milling bit is installed.
3. Check the X, Y and Z positions.
4. Make sure the copper board is firmly attached.
5. In Mods, find **WebSocket Serial**.
6. Click **Send File**.

The machine will start milling immediately.

**Stay next to the machine while it is running.**

## Step 12: Check the Milling Process

Keep an eye on the machine while it works.

You need to make sure the milling bit is cutting through the copper layer properly.

Signs that the milling might not be deep enough:

- Very little dust is being produced.
- Copper is still visible in areas the bit has already passed over.

If you notice a problem:

1. Press the View button on the machine to pause the milling.
2. Check the milled area.
3. If the milling depth needs correcting, stop the job completely before making adjustments.

### Stopping a Milling Job

To stop a job completely (rather than just pausing it):

1. Hold down the UP and DOWN buttons on the Modela for a few seconds.
2. Close the Mods connection by stopping the server or refreshing the browser tab.
3. Wait for the machine's lights to stop flashing. The flashing indicates that its memory is being erased.
4. Reload the milling job.
5. Repeat the Z-axis alignment before starting again.

---

# 7. Finishing the PCB Traces

## Step 13: Check the Result

Once the machine has finished:

1. Vacuum the milling dust.
2. Inspect the PCB carefully.
3. Check that all traces have been milled correctly.
4. Make sure there are no unwanted copper connections between traces.

If some areas haven't been milled properly, they may need additional milling.

---

# 8. Cutting Out the PCB

Now that the traces are finished, you can cut the PCB out of the copper board.

## Step 14: Change the Milling Bit

You will need a larger milling bit for cutting out the PCB:

- 0.8 mm or 1 mm milling bit.

Replace the bit using the same procedure described in Step 3.

## Step 15: Import the Cut-Out File

1. Load the separate file containing the PCB outline.
2. Check that the position matches the PCB traces.
3. Make sure the correct milling bit and settings are selected.

## Step 16: Enter the Cut-Out Settings

Use the following settings:

| Setting | Value |
|---|---:|
| Cut speed | 4 mm/s |
| Cut depth | 1.55 mm (or more, depending on board thickness) |
| Depth per layer | 0.6 mm |

The machine will cut the PCB outline in multiple passes.

After changing any settings, click **Calculate** again.

When everything is ready, click **WebSocket Serial → Send File** to start milling.

---

# 9. Removing and Cleaning the PCB

## Step 17: Remove the PCB

Once the machine has finished cutting:

1. Carefully remove the PCB from the copper board.
2. Use a small screwdriver to help lift it if necessary.

## Step 18: Clean Up the Edges

If the milled edges or traces are rough, you can smooth them using sandpaper.

If there are areas where copper should have been removed but wasn't, make sure to clean those areas up.

## Step 19: Wash the PCB

Before soldering:

1. Rinse the PCB with water and soap.
2. Remove any remaining dust, dirt and grease.
3. Let the PCB dry completely.

Your PCB is now ready for soldering!

---

# Quick Checklist

Before starting a milling job, make sure:

- [x] The machine is turned on.
- [x] The copper board is clean, flat and securely attached.
- [x] The correct milling bit is installed.
- [x] Mods is open and connected to the machine.
- [x] The X/Y origin is correct.
- [x] The Z-axis is properly calibrated.
- [x] The correct PNG or SVG file is loaded.
- [x] The milling settings are correct.
- [x] You have clicked Calculate after changing settings.
- [x] You are ready to monitor the machine while it is running.

**Always stay with the machine while milling.**
