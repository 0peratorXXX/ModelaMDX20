# Modela MDX-20
## How to use the Roland Modela MDX-20

Welcome to the Modela MDX-20 guide, made by ____________. This guide will walk you through designing and engraving your very own creations.

*It's like a printer, except instead of adding ink, it removes stuff. It's basically Ctrl+Z for real life.*

---

# 1. Engraving!

For engraving, we use a piece of software called **Dr. Engrave**.

This software allows you to design your own engraved items, from simple text and shapes to more complicated designs. It also has some slightly 3D capabilities, but we'll get to those another time!

## Setting up your design

**Step 1.** Launch Dr. Engrave.

**Step 2.** Select the rectangle tool from the toolbar.

![Rectangle Button](PHOTOS/rectangle.png)
image from digitaldovetail

**Step 3.** Draw a rectangle anywhere on the workspace.

**Step 4.** Right-click the rectangle you just created.

**Step 5.** Select **Properties**.

**Step 6.** Set the rectangle's dimensions to match the size of your material.

![Rectangle properties window](PHOTOS/properties.png)
image from sharon moore

This rectangle represents your material.

**Step 7.** Select the rectangle tool again.

**Step 8.** Draw another rectangle.

**Step 9.** Right-click the new rectangle.

**Step 10.** Select **Properties** and set its dimensions to match the machine's build area.

**Machine build area dimensions:** 203.2 mm × 152.4 mm

This second rectangle represents the entire usable build area of the machine.

**Step 11.** Move the largest rectangle (the machine build area) to the bottom-right corner of the workspace, exactly.

**Step 12.** Move the smaller rectangle (your material) to the position where your material will sit on the build plate. This is normally the bottom-left corner.

Make sure the rectangles accurately represent the physical positions of the machine and material!

---

## 2. Design time!

Now for the fun part!

Inside the smaller rectangle, you can put pretty much whatever you want. :)

You can add:
- Text
- Shapes
- Logos
- Patterns
- Custom designs

![Example Dr. Engrave design](PHOTOS/exampledesign.jpeg)
image from rolanddgasupport
![Finished engraved example](PHOTOS/example.jpeg)
image from woodman.pt

Make sure your design fits inside the smaller rectangle. Anything outside of it might not end up where you expect!

**Step 13.** Once you're happy with your design, remove both of the rectangles we created at the beginning.

Make sure you only delete the two guide rectangles, not your actual design!

---

# 3. Setting up the engraving

Now we need to tell the machine what material we're using and how to engrave it.

**Step 14.** Go to:

**File → Print Setup → Properties**

![Print Setup menu](PHOTOS/printsetup.jpeg)
image from ua blogs

**Step 15.** Set the material to whatever material you're using.

For example:
- Acryl = Acrylic

**Step 16.** Select the colour of your design (normally black).

This takes you into the engraving specifications for that particular colour.

**Step 17.** Leave the other settings at their defaults, except for:
- Z Down
- Z Engraving Pitch

### Understanding the Z settings

These two settings are important!

**Z Down** controls how far down the spindle is instructed to move.

**Z Engraving Pitch** controls the vertical spacing between engraving passes and determines how the machine works through the material.

If the engraving pitch is set to 0, nothing will be engraved. You could set Z Down to 970587402384750384572078 and it still wouldn't do anything!

**Step 18.** Set Z Down and Z Engraving Pitch to the same value, using the appropriate verified settings for your material and job.

### Using different colours for different engraving depths

Dr. Engrave allows you to use different colours to separate parts of your design into different engraving groups.

Each colour can have its own engraving specifications. This means you can engrave different parts of the same design to different depths.

For example:

- **Black:** Shallow engraving.
- **Red:** Medium engraving.
- **Blue:** Deeper engraving.

These are example colour assignments. The actual engraving depths must be selected and checked for the material and job being used.

**How it works**

**Step 1.** Select an object in your design.

**Step 2.** Change its line colour to the colour you want to use for that engraving group.

**Step 3.** Repeat this for the other objects in your design, assigning colours according to the depth you want each group to have.

**Step 4.** Open:

**File → Print Setup → Properties**

**Step 5.** Select the colour you want to configure.

**Step 6.** Set the appropriate engraving specifications for that colour, using settings verified for the material and job.

**Step 7.** Repeat for each colour used in your design.

**IMPORTANT:**

- Every colour used in the design must have its engraving specifications checked.
- Objects with the same colour are assigned to the same engraving group.
- The colour itself does not determine the depth. The engraving specifications assigned to that colour do.
- Always check that the correct specifications are associated with each colour before sending the job to the machine.

Using different colours allows you to create designs with multiple engraving depths, giving your finished design more detail and dimension.

### IMPORTANT: Start conservatively!

Always make sure your intended engraving depth is less than the maximum amount of material you actually need to remove.

You can always engrave a little deeper, but you can't put material back once you've removed it!

If you're unsure, start with a shallower engraving and check the result before going deeper.

**Step 19.** Click OK to save your settings.

Then click OK on all the other windows.

And then OK.

And OK again.

And maybe another OK.

There are quite a few of them.

---

# 4. Machine time!

Now it's time to prepare the actual machine.

**Step 20.** Add the metal interlock (the chunk of metal to press down the safety switch into the interlock mechanism).

**Step 21.** Make sure the correct cutting bit is installed.

Different bits are used for different materials and types of engraving.

Move the head up so you can take out the milling bit. You can’t release the grub screws and let the milling bit fall out 
because it will break. Hold one finger against the milling bit, undo the grub screws and take it out in a controlled way. 
Make sure to **PUT IT BACK IN ITS CONTAINER**. Then put the new bit in and tighten.

**Step 22.** Check the View LED.

If the View LED is on, press the View button to switch it off.

**Step 23.** Position the bit slightly above the surface of your material.

Make sure the starting position is correct before continuing.

**Step 24.** Remove the temporary interlock arrangement.

**Step 25.** Install the acrylic safety cover.

**Step 26.** Put on your mask.

**Step 27.** Put on your safety glasses.

Double-check that everything is ready before starting the job.

---

# 5. Engraving!

The moment we've all been waiting for.

**Step 28.** On the computer, press **Ctrl + P**.

Click OK, Yes, Print, or whatever confirmation button Windows decides to show you.

**Step 29.** Be ready to turn the machine off immediately if something goes wrong.

**Step 30.** Watch the machine carefully as it begins engraving.

Pay particular attention to the cutting depth:

- **Going too deep?** Turn the machine off immediately.
- **Not going deep enough?** Stop the machine and check your settings.
- **Looking correct?** Let it continue!

Never leave the machine unattended while it is running.

**Step 31.** If everything is working correctly, wait for the engraving to finish.

Congratulations! You're almost there.

---

# 6. What if something goes wrong?

Sometimes the engraving doesn't go quite to plan. If you have to turn the machine off, there's a recovery procedure.

**IMPORTANT:** Only use this recovery procedure when the machine is in a safe state and the original job can be resumed without creating an unexpected movement or cutting path.

### Recovery procedure

**Step 1.** Turn the machine back on using the normal recovery procedure.

**Step 2.** Check the View button.

The View LED should be green.

**DO NOT PRESS VIEW YET!**

**Step 3.** Cancel the print queue on the laptop.

Make sure the queued job has actually been cancelled.

**Step 4.** Once the job has been cancelled, press View.

According to the usual recovery procedure, the machine may briefly continue its previous movement.

**Step 5.** Press View once, wait approximately 10 seconds, then press it again as required by the machine's recovery procedure.

**Step 6.** Check that the spindle is in the bottom-left position before attempting to start the job again.

If the spindle isn't in the correct position, don't just try again. Check the machine's position and setup first.

**Step 7.** Once everything has been checked and the machine is ready, restart the job using the normal procedure.

---

# 7. Finished!

And that's it! You've successfully used the Modela MDX-20.

Remember:
- Check your material dimensions.
- Check your build area.
- Make sure you have the correct bit.
- Double-check your Z settings.
- Start with a conservative engraving depth.
- Always watch the machine while it is operating.
- Don't panic if something goes wrong!

**Happy engraving!**

*And remember: Ctrl+Z doesn't work on acrylic.*
