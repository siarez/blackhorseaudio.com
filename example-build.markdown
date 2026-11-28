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

Use one 36 V supply per cabinet, two for a stereo pair.

- **For casual listening, you can choose the Mean Well LOP-300-36.** This compact supply delivers 180 W without a fan and handles 450 W bursts for up to three seconds. Give the open board room for airflow.
- **If you regularly play music near maximum volume for long stretches, you can step up to the NSP-320-36 or LOP-400-36.** Choose the NSP for an enclosed supply or the LOP for an open-frame board.

Music draws much less power on average than it does on a beat. In the 4 Ω example below, a loud passage draws 31 W per cabinet on average. A more compressed passage with the same woofer peak draws 116 W. Both fit within the LOP-300-36’s fanless rating.

<details markdown="block" id="worked-example-for-one-cabinet-at-36-v">
<summary>Sizing a 36 V supply for 4 Ω drivers</summary>
<div markdown="1">

A 32 V peak across a 4 Ω woofer delivers 256 W at that instant. With a 12 dB crest factor, the woofer averages 16.2 W. [Texas Instruments on music crest factor](https://www.ti.com/lit/an/sloa053/sloa053.pdf)

Let's model the music as pink noise from 62.5 Hz to 16 kHz. An ideal 2 kHz crossover sends five octaves to the woofer and three to the tweeter. With equal gain, two 4 Ω resistive loads and no EQ, the tweeter draws three-fifths of the woofer’s average power. The supply figures include 90% amplifier efficiency and 2 W of idle draw.

| Crest factor | Woofer average | Tweeter average | Average supply draw |
| --- | ---: | ---: | ---: |
| 12 dB | 16.2 W | 9.7 W | 31 W (0.85 A) |
| 6 dB | 64.3 W | 38.6 W | 116 W (3.23 A) |

With a 12 dB crest factor on each channel, simultaneous woofer and tweeter peaks deliver 256 W + 154 W to the drivers. 
  That corresponds to **457 W at the supply**.

</div>
</details>

<details markdown="block">
<summary>Compare Mean Well supply ratings</summary>
<div markdown="1">

| Model | Continuous DC output | Short bursts |
| --- | --- | --- |
| [LOP-300-36](https://www.meanwell.com/Upload/PDF/LOP-300/LOP-300-spec.pdf) | 36 V, 180 W fanless or 300 W with forced airflow | 450 W for 3 s |
| [NSP-320-36](https://medical.meanwell.com/Upload/PDF/NSP-320/NSP-320-spec.pdf) | 36 V, 320 W | 480 W at 100 V AC or 640 W at 200 V AC, each for up to 5 s at 5% duty |
| [LOP-400-36](https://www.meanwell.com/Upload/PDF/LOP-400/LOP-400-spec.pdf) | 36 V, 256 W fanless or 403 W with 23 CFM airflow | 601 W for 3 s |
| [LRS-350-36](https://display.meanwell.com/Upload/PDF/LRS-350/LRS-350-SPEC.PDF) | 36 V, 349 W | 150% for 1 s at 115 or 230 V AC |
| [LRS-350-24](https://display.meanwell.com/Upload/PDF/LRS-350/LRS-350-SPEC.PDF) | 24 V, 350 W | 150% for 1 s at 115 or 230 V AC |

</div>
</details>

### Tweeter protection capacitor

A capacitor in series with the tweeter gives it some protection against low-frequency energy if you send the wrong crossover settings to the board. A 33 µF capacitor is a starting point. Check its effect on your tweeter’s response through the crossover region. If you remove it once you have finalized the design, measure the response again.

### Panel connections

I used a panel-mounted XLR jack for the audio input. I brought USB-C out to the back of each tower so I could close the cabinet, put the speaker in its listening position, and still tune it from my laptop. [Panel-mount USB-C adapter used in this build](https://www.amazon.ca/dp/B0DRVMXWHX)

If your source has single-ended RCA outputs, plug a short RCA-to-XLR adapter into the source, then run an XLR cable to the cabinet. A passive adapter lets the differential input receive the single-ended signal. The source still provides an unbalanced output. [Example RCA-to-XLR adapter](https://www.amazon.ca/dp/B092RZRZYL)

<figure>
  <a class="panel-connections" href="{{ '/assets/images/tower-panel-connections.jpg' | relative_url }}"><img class="zoomable" src="{{ '/assets/images/tower-panel-connections.jpg' | relative_url }}" width="870" height="1200" loading="lazy" alt="Rear panel with a round USB-C socket on the left and an XLR cable plugged into the square jack on the right." /></a>
  <figcaption>Left, the USB-C extension for Sound Designer. Right, the XLR jack with the audio cable plugged in.</figcaption>
</figure>

## Wire and tune one cabinet

### Mount the hardware

Before cutting the back panel, decide where the audio and USB cables will plug in. Fit the module and supply where their cables can reach the panel and drivers.

<figure>
  <a class="cabinet-detail" href="{{ '/assets/images/tower-cabinet-interior.jpg' | relative_url }}"><img class="zoomable" src="{{ '/assets/images/tower-cabinet-interior.jpg' | relative_url }}" loading="lazy" alt="Open tower with the metal power supply beside the port tube and the amplifier mounted below the brace, above the woofer." /></a>
  <figcaption>The Mean Well supply sits beside the port tube. The amp is mounted below the brace, just above the woofer. Open the photo for the full cabinet view.</figcaption>
</figure>

### Wire the cabinet

<figure>
  <a href="{{ '/assets/images/cable-harness.jpg' | relative_url }}"><img class="zoomable" src="{{ '/assets/images/cable-harness.jpg' | relative_url }}" width="1800" height="1031" loading="lazy" alt="Five cable assemblies laid out side by side, each with a white board connector." /></a>
  <figcaption>Each module comes with five cables. The two yellow/blue cables on the left connect the outputs to the drivers. The red/black cable connects the DC power supply to the module. The two black shielded cables on the right carry the analog audio inputs.</figcaption>
</figure>

The board has two differential audio inputs. I wired the cabinet XLR jack to one input and left the other unused. Connect the USB-C extension to the module. In the wiring example, channel A feeds the woofer and channel B feeds the tweeter. Keep the protection capacitor in series with the tweeter during crossover development.

<figure>
  <a href="{{ '/assets/images/example-build-wiring.svg' | relative_url }}"><img class="zoomable" src="{{ '/assets/images/example-build-wiring.svg' | relative_url }}" width="720" height="390" alt="One cabinet with XLR, USB and DC inputs. Output A drives the woofer. Output B drives the tweeter through a series protection capacitor." /></a>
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

