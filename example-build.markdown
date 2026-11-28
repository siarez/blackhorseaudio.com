---
layout: page
title: "Example build · An active 2-way speaker"
description: "Plan the wiring, power supply, and active crossover for a 2-way speaker with a Black Horse Audio amplifier module."
permalink: /example-build/
body_class: example-build
toc: true
sitemap: false
---

# Building an active 2-way speaker

One Black Horse module can run both drivers in a cabinet. The woofer gets one amplifier channel, the tweeter gets the other, and the DSP splits the signal between them. For stereo, build the same arrangement twice and feed each cabinet its own left or right signal.

This guide uses a typical woofer and tweeter for the wiring example. The cabinet and power supply examples come from my [Purifi and Scan-Speak tower build](https://www.diyaudio.com/community/threads/current-drive-purifi-scan-speak-towers.440669/).

<figure class="tower-front">
  <img src="{{ '/assets/images/tower-front.jpg' | relative_url }}" width="620" height="1000" alt="Oak tower with a Scan-Speak tweeter above two Purifi woofers." />
  <figcaption>My tower uses two Purifi woofers. The wiring example below uses a single woofer to show the connections for a typical 2-way cabinet.</figcaption>
</figure>

## Choose your components

### Drivers and amplifier

I used Purifi PTT4.0X08-NFC woofers and Scan-Speak R3004/602000 tweeters in the towers. For your own 2-way, choose a woofer and tweeter that can both cover the intended crossover region. Allow one two-channel module per cabinet, with its input, output and power cables.

### Power supply

I used a 36 V Mean Well NSP-320-36 supply in the towers. When choosing a supply for another build, start with the driver loads and the output you need from each channel.

Music often has a high crest factor. A drum hit can demand several times the average power of the passage around it. Size the supply’s **continuous output** for the sustained DC demand of both channels together, including amplifier losses. Then check that its **peak output** covers the loudest bursts for long enough and as often as they occur. A sustained bass tone or a bench test at full output needs a different continuous rating than occasional music peaks.

<details markdown="block" id="worked-example-for-one-cabinet-at-36-v">
<summary>Sizing a 36 V supply for 4 Ω drivers</summary>
<div markdown="1">

Suppose a loud passage produces a **32 V peak across a 4 Ω woofer**. Its instantaneous peak power is 32² / 4 = **256 W**. We’ll use 12 dB as a representative music crest factor for the woofer signal. That puts its peak power about 16 times above its average, so the woofer takes about **16.2 W on average** during that passage. The 32 V swing and the crest factor are assumptions for this example. [Texas Instruments on music crest factor](https://www.ti.com/lit/an/sloa053/sloa053.pdf)

How much does the tweeter add? Approximate the music spectrum as pink noise, with equal average power per octave. For an easy count, use a 62.5 Hz to 16 kHz passband and an ideal crossover at 2 kHz. That gives the woofer five octaves and the tweeter three. With a 4 Ω resistive load on each channel, equal passband gain and no EQ, the tweeter takes **3/5 of the woofer’s average power**, or about **9.7 W**. Real driver impedances, tweeter level trim and bass boost will change that split.

The table keeps the same woofer peak and spectrum but changes the crest factor. To estimate current at the supply, assume 90% conversion efficiency plus 2 W of idle draw. Average supply current is **[(woofer watts + tweeter watts) / 0.90 + 2 W] / 36 V**. These are illustrative values for one cabinet.

| Woofer crest factor | Woofer average | Tweeter average | Average draw at 36 V |
| --- | ---: | ---: | ---: |
| 12 dB | 16.2 W | 9.7 W | 0.85 A |
| 6 dB (more compressed) | 64.3 W | 38.6 W | 3.23 A |

**Check bursts separately.** If the tweeter band also has a 12 dB crest factor in the first example, its 9.7 W average corresponds to roughly 154 W peak. If that peak coincides with the woofer’s 256 W peak, the two channels briefly deliver about 410 W together. 
That is roughly **12.7 A at 36 V** under the same efficiency assumption. This assumes you are blasting at full power!
For supply selection, check how long the high demand lasts and how often it repeats against the manufacturer’s peak-load curve.

</div>
</details>

Here are three Mean Well examples. The figures are DC power available to the amplifier. The power delivered to the drivers also depends on the supply voltage, driver impedance and amplifier limits.

- **NSP-320-36** (used in the towers) delivers 36 V at 8.9 A continuously, about 320 W. Mean Well lists up to 640 W for up to five seconds. The permitted duty cycle depends on peak load and AC input voltage, so check the peak-power curve for your mains supply. [NSP-320 datasheet, Peak Power section](https://medical.meanwell.com/Upload/PDF/NSP-320/NSP-320-spec.pdf)
- **LRS-350-36** delivers 36 V at 9.7 A continuously, about 349 W. Its peak allowance is 150% for up to one second at 115 or 230 V AC. It offers more continuous current than the tower supply but a shorter burst window. [LRS-350 datasheet, note 7](https://display.meanwell.com/Upload/PDF/LRS-350/LRS-350-SPEC.PDF)
- **LRS-350-24** delivers 24 V at 14.6 A continuously, about 350 W, with the same one-second peak allowance. It illustrates why voltage matters even at the same wattage. A 24 V rail gives the amp less voltage swing into a given driver than a 36 V rail. [LRS-350 datasheet](https://display.meanwell.com/Upload/PDF/LRS-350/LRS-350-SPEC.PDF)

### Tweeter protection capacitor

A capacitor in series with the tweeter gives it some protection against low-frequency energy if you send the wrong crossover settings to the board. A 33 µF capacitor is a starting point. Check its effect on your tweeter’s response through the crossover region. If you remove it once you have finalized the design, measure the response again.

### Panel connections

I used a panel-mounted XLR jack for the audio input. I brought USB-C out to the back of each tower so I could close the cabinet, put the speaker in its listening position, and still tune it from my laptop. [Panel-mount USB-C adapter used in this build](https://www.amazon.ca/dp/B0DRVMXWHX)

If your source has single-ended RCA outputs, plug a short RCA-to-XLR adapter into the source, then run an XLR cable to the cabinet. A passive adapter lets the differential input receive the single-ended signal. The source still provides an unbalanced output. [Example RCA-to-XLR adapter](https://www.amazon.ca/dp/B092RZRZYL)

<figure>
  <a class="panel-connections" href="{{ '/assets/images/tower-panel-connections.jpg' | relative_url }}"><img src="{{ '/assets/images/tower-panel-connections.jpg' | relative_url }}" width="870" height="1200" loading="lazy" alt="Rear panel with a round USB-C socket on the left and an XLR cable plugged into the square jack on the right." /></a>
  <figcaption>Left, the USB-C extension for Sound Designer. Right, the XLR jack with the audio cable plugged in.</figcaption>
</figure>

## Wire and tune one cabinet

### Mount the hardware

Before cutting the back panel, decide where the audio and USB cables will plug in. Fit the module and supply where their cables can reach the panel and drivers.

<figure>
  <a class="cabinet-detail" href="{{ '/assets/images/tower-cabinet-interior.jpg' | relative_url }}"><img src="{{ '/assets/images/tower-cabinet-interior.jpg' | relative_url }}" loading="lazy" alt="Open tower with the metal power supply beside the port tube and the amplifier mounted below the brace, above the woofer." /></a>
  <figcaption>The Mean Well supply sits beside the port tube. The amp is mounted below the brace, just above the woofer. Open the photo for the full cabinet view.</figcaption>
</figure>

### Wire the cabinet

The board has two differential audio inputs. I wired the cabinet XLR jack to one input and left the other unused. Connect the USB-C extension to the module. In the wiring example, channel A feeds the woofer and channel B feeds the tweeter. Keep the protection capacitor in series with the tweeter during crossover development.

<figure>
  <a href="{{ '/assets/images/example-build-wiring.svg' | relative_url }}"><img src="{{ '/assets/images/example-build-wiring.svg' | relative_url }}" width="720" height="390" alt="One cabinet with XLR, USB and DC inputs. Output A drives the woofer. Output B drives the tweeter through a series protection capacitor." /></a>
  <figcaption>Connections for one cabinet. Each driver has its own output pair. The cabinet XLR carries audio and the USB jack is for setup.</figcaption>
</figure>

### Set the current-drive transition frequency

The board’s **transition frequency** slide switch sets where each amplifier channel transitions from voltage drive toward current drive. I set the switch to 200 Hz on the Purifi woofer and 2 kHz on the Scan-Speak tweeter. A good rule of thumb is to set the transition frequency to ~4x the driver's resonance frequency. 

<aside class="switch-warning" aria-label="Warning">
  <strong>Warning</strong>
  <p>Always power down the amp before moving the slide switch. After moving it, give it a gentle wiggle to make sure it is fully seated in the new position before powering the amp back on.</p>
</aside>

### Configure the crossover in Sound Designer

The **crossover frequency** determines where the woofer and tweeter hand the sound over to each other. Set the filters in Sound Designer to suit the drivers in your cabinet. (note: The current-drive transition frequency and crossover frequency can have different values because they do different jobs)

In the **Input Mixer** tab, route the cabinet’s XLR input to both output channels. In the Crossover tab, set a low-pass filter on the woofer path and a high-pass filter on the tweeter path. Verify the routing and filters on the selected module before connecting the tweeter for a low-level test. See the [Sound Designer guide]({{ '/sound-designer/' | relative_url }}) for the controls.

<figure>
  <a href="{{ '/assets/images/sound-designer-crossover.png' | relative_url }}"><img class="zoomable" src="{{ '/assets/images/sound-designer-crossover.png' | relative_url }}" width="3128" height="1956" loading="lazy" alt="Sound Designer’s Crossover tab with the electrical response curves above the low-pass and high-pass filter settings." /></a>
  <figcaption>In this 3 kHz crossover example, blue shows the woofer path (Channel A), orange shows the tweeter path (Channel B), and white shows their electrical sum.</figcaption>
</figure>

### Measure the handover

Keep the microphone and level fixed while measuring the filtered woofer on its own, then the filtered tweeter on its own. Measure both together from that same position. The app shows the electrical filters. The microphone picks up the drivers’ acoustic response, including how they add through the crossover.

<figure>
  <a href="{{ '/assets/images/Purifi_ScanSpeak_preliminary_crossover.png' | relative_url }}"><img class="zoomable" src="{{ '/assets/images/Purifi_ScanSpeak_preliminary_crossover.png' | relative_url }}" width="1200" height="637" loading="lazy" alt="REW plot of the filtered woofer and tweeter responses crossing between 1 and 2 kHz, with their sum above both traces through the crossover region." /></a>
  <figcaption>Preliminary crossover, measured in-room with REW. Green shows the Purifi woofer section, blue shows the Scan-Speak tweeter, and magenta shows their sum.</figcaption>
</figure>

<figure>
  <a href="{{ '/assets/images/Purifi_ScanSpeak_final_FR.png' | relative_url }}"><img class="zoomable" src="{{ '/assets/images/Purifi_ScanSpeak_final_FR.png' | relative_url }}" width="1200" height="665" loading="lazy" alt="Final REW frequency response after EQ, with a gradual downward slope from bass to treble." /></a>
  <figcaption>Final in-room response of the Purifi and Scan-Speak towers after EQ.</figcaption>
</figure>

Once you’re happy with how the drivers sum through the crossover, save your Sound Designer project alongside the final REW measurement. 
That gives you a reference if you revisit the tuning later. 
Then put on an album you know well and give the finished pair a listen from your usual seat.

At this stage, I go back and forth between listening and measuring, making small EQ adjustments until the tonal balance feels right.

