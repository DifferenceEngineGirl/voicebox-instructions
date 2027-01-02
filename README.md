# Voicebox

## Assembly:

Parts provided:
- Circuit
- 3D Printed Outer
- 3D Printed Knob
- Screws

Needed:
- Flathead Screwdriver
- 9V battery
- Microphone

Instructions:

1. Remove the nuts and washers from the microphone jack socket, the power switch, and the volume control.
2. Remove the inner case from the outer case by pushing from the bottom.
3. Slide the microphone jack socket into the angled hole in the back of the inner case and screw the nut back on to secure it.

![](20261214_073531.jpg)

4. Place the circuit board and speaker on top of their posts and secure with the flathead screws. (Note: The speaker isn't quite square so may need rotating until all four line up)
5. Insert the switch in the centre hole below the red nodule, and secure with its nut.
6. Insert the volume control into the remaining hole, lining up the locating feature with the indentation.

![](20261214_073933.jpg)

7. Place the washer on top and secure with the nut.
8. Push the volume knob onto the volume control.
9. If needed, wire up the circuit according to the wiring instructions below these.
10. Place a 9V battery into the rectangular hollow to the right of the speaker and attach the battery connector.
11. Reinsert the inner case into the outer case.
12. Plug the microphone in, and enjoy!

---
## Wiring:

Included in the box:
- 1x Circuit with Speaker
- 5x coloured wires (colours may vary from pictured)

![](Labelled.jpg)![](Wires.JPG)

**Not** included:
- 1x 9V Battery
- Condenser Microphone (such as Sujeetec Microphone Headset Discreet Headworn Earset Over Ear Mic for Portable Voice Amplifier, Ideal for Lectures - Beige https://www.amazon.co.uk/dp/B09877F8FF)

The basic voicebox functionality uses the wiring seen in the picture, with the connections as follows:
- Sig Out to Sig In
- RM Out to Low-Pass In
- Low-Pass Out to High-Pass In
- High-Pass Out to Amp In

``` mermaid
block
    block
        columns 1
        a["Mic Pre amp"]
        b["oscillator"]
    end
    c["Ring Modulator"]
    d["Low Pass Filter"]
    e["High Pass Filter"]
    f["Amplifier"]
    a --> c
    b --> c
    c --> d
    d --> e
    e --> f
```


![](Basic.JPG)

Also included on the circuit board is a distortion module
which is pictured with two possible wirings, *before* or
*after* the ring modulator.

This is pictured as either:
- Wiring Sig Out to Dist In, then Dist Out to Sig In, before
  continuing with the sequence above; ![](Dist-Before.jpg)

  or
  
- Wiring RM Out to Dist In, then Dist Out to Low-Pass In, and otherwise following the sequence above.

![](Dist-After.jpg)


Any questions, please contact Diff at diffsmodelsandmakes@gmail.com
