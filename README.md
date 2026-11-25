# Voicebox

Included in the box:
- 1x Circuit with Speaker
- 5x coloured wires (colours may vary from pictured)

![](images/image5.jpg)![](images/image1.jpg)

**Not** included:
- 1x 9V Battery
- Microphone

The basic voicebox functionality uses the wiring seen in the ppicture, with the connections as follows:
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


![](images/image7.jpg)

Also included on the circuit board is a distortion module
which is pictured with two possible wirings, *before* or
*after* the ring modulator.

This is pictured as either:
- Wiring Sig Out to Dist In, then Dist Out to Sig In, before
  continuing with the sequence above; or
- Wiring RM Out to Dist In, then Dist Out to Low-Pass In, and otherwise following the sequence above.

![](images/image8.jpg)

![](images/image3.jpg)


![](images/image6.jpg)

