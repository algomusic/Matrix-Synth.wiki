# Matrix Synth User Manual

Matrix Synth is a monophonic digital synthesizer that runs on the sProject PCB powered by an ESP32 microcontroller. The EMS VCS3 inspired its synthesis architecture, use of a grid matrix for patching, and somewhat gritty sound. It has three oscillators, two filters, two envelopes, delay and reverb. A virtual patch matrix lets you choose how these elements interact. Connections can carry either audio signals or modulation amounts, and some matrix cells have special control functions (see the table below). You can play it using the seven touch pads on the sProject PCB or with a MIDI keyboard. Via MIDI it will respond to aftertouch, pitch and mod wheel controls.

## Getting started

1. Connect the stereo audio output to your mixer, headphones, or other listening equipment. Start with the listening level low.
2. Power on the synth via USB. Leave the touch pads untouched during startup while they calibrate.
3. Touch a pad to play. The initial patch routes **Osc 1 → Env 1 → Output**, with the keyboard controlling Osc 1 pitch and triggering Env 1.
4. Adjust the listening level on your mixer or amplifier. 
5. Hold the encoder button for about a second to open or leave the preset browser.
6. The volume level can be adjusted using dial 4, the level control, when the preset browser is open.

At startup, the initial connections; keyboard-to-oscillator, keyboard-to-envelope and oscillator-to-envelope are at 100%. Env 1 → Output starts at 25%. The initial patch is a starting point: change its connections and controls to make your own sound.

## Understanding the matrix

The display shows an 8 × 8 matrix. **Rows are sources** and **columns are destinations**. Select a cell where a source row and destination column meet by rotating the central encoder. For example, selecting the Osc 1 row and Filter 1 column lets you connect Osc 1 to Filter 1.

Each cell can have two independent connections, **A** (circle) and **B** (diamond). Their meanings depend on the source and destination. Click the encoder to toggle between connections. Each connection has its own level, set with dial 4, which shows visually by filling in the connection shape. A connection at zero level contributes no signal or modulation even if its symbol is present.

Turn the encoder to move the source/destination selection within the matrix. Click it to cycle the selected cell through these states:

1. Both A and B active, with A (circle) selected for editing.
2. Both active, with B (diamond) selected for editing.
3. Disconnected.

When both are active, the selected A or B connection determines which level dial 4 changes; the other connection remains active. Double-clicking also disconnects the cell. Adjusting the level of a disconnected cell switches it to an A connection. Existing presets can contain A-only, B-only or A+B connections.

The matrix cursor updates while you turn. The element names and parameter bars for the current source and destination are displayed at either the bottom or top of the display and update after movement pauses briefly. The displayed process abbreviations shown between source and destination parameters, e.g., PI for Pitch, are a guide to the current connection's function; consult the table below for the various cell behaviours.

The matrix allows flexible patching which can result in multiple signals sent to the same location, so care is required around gain staging to manage distortion or excessive modulation ranges.

## The seven dials

| Dial | Function |
|---|---|
| 1–3 | Parameters of the source on the selected row |
| 4 | Level of the selected A or B connection |
| 5–7 | Parameters of the destination on the selected column |

The dials use **pickup**: when you select another element or load a preset, turn a dial through its stored setting before it takes control. This prevents a parameter from jumping to the dial's physical position. If a dial appears inactive, turn it slowly through its range until the parameter moves.

Turning a parameter dial updates its individual level bar. Keyboard Octave,
Key and Scale edits also retune the current touch note, without clearing and
redrawing the source/destination panel. Full panels redraw when selection or
the control layout changes.

At Filter-to-Filter cells, the column selects the source filter for dials 1–3: Filter 1 or Filter 2. A routes that source into Filter 1; B routes it into Filter 2. Dials 5–7 and their destination bars edit that receiving filter. Thus Filter → Filter 2 with A focus displays Filter 2 → Filter 1. At other destinations, the Filter source uses A/B focus to select Filter 1/2.

For Filter → Env 2, A carries Filter 1 audio and B carries Filter 2 audio into
Env 2. A B-only connection shows FLT 2 and its source dials edit Filter 2,
including after preset loading; A+B follows the selected A/B focus. The title,
parameter bars and pickup banks all identify the same source filter.

| Element | Parameter 1 | Parameter 2 | Parameter 3 |
|---|---|---|---|
| Keyboard | Octave | Key transpose | Scale |
| Osc 1, 2 or 3 | Octave | Fine tune | Waveform / morph |
| Filter 1 or 2 | Cutoff | Resonance | Filter type |
| Env 1 or 2 | Attack | Sustain | Decay and release |
| X or Y | Value | Response curve | Automation |
| Output | Delay time | Delay level and feedback | Reverb level |

When the Filter or Env row is selected, the active A/B focus determines which instance's source parameters are shown where applicable. Filter type moves between low-pass, band-pass and high-pass responses. The shared decay/release dial sets both decay and release times using a curve that gives finer control at short times. Modulation and the envelope's small release variation can change the actual duration.

The envelope source title identifies the edited instance as ENV 1 or ENV 2.
For Env → oscillator cells, A shows ENV 1 and B shows ENV 2. Filter destinations
retain their matching envelope selection: Filter 1 shows ENV 1 and Filter 2
shows ENV 2 under either A/B focus.

## Connection table

The envelope attack dial uses a cubic response for finer control of short attacks and reaches the same 5-second maximum. Halfway gives approximately 625 ms. Existing presets retain their dial positions, so intermediate attack times become shorter under this curve.

Each cell is **A / B**. A dash means no implemented effect. **In** = audio input, **PM** = phase modulation, **RM** = ring modulation, **WS** = waveshaping, **WF** = wavefolding, **CF** = cutoff follow/modulation, **PT** = pitch tracking, **AT** = aftertouch, **MW** = mod wheel, **Vel** = velocity, **Expr** = expression, **D/R** = decay/release. F1/F2 and E1/E2 mean Filter 1/2 and Env 1/2. See the details below for special routes.

| From ↓ / To → | Osc 1 | Osc 2 | Osc 3 | Filt 1 | Filt 2 | Env 1 | Env 2 | Out |
|---|---|---|---|---|---|---|---|---|
| Kbd/MIDI | Pitch / Vel | Pitch / Vel | Pitch / Vel+Expr | PT / AT+MW | PT / AT | Gate+level / Vel | Gate+level / Vel | Impulse / Expr |
| Osc 1 | PM / RM | PM / WS | PM / WF | In / CF | In / CF | In / Attack | In / PT | In / Delay |
| Osc 2 | PM / RM | PM / WS | PM / WF | In / CF | In / CF | In / Sustain | In / PT+D/R | In / Amp mod |
| Osc 3 | PM / RM | PM / WS | PM / WF | In / CF | In / CF | In / D/R | In / PT+Trigger | In / Pan |
| Filter | F1 PM / F2 PM+RM | F1 PM / F2 PM+RM | F1 PM / F2 PM+RM | F1→F1 / F1→F2 | F2→F1 / F2→F2 | F1 In / F2 In | F1 In / F2 In | F1 In / F2 In |
| Env | E1 Pitch / E2 PM | E1 Pitch / E2 WS | E1 Pitch / E2 WF | E1 In / E1 CF | E2 In / E2 CF | E1 Loop / E2 In | E1 In / E2 Loop | E1 In / E2 In |
| X (±) | Pitch / PM depth | Pitch / — | Pitch / — | Cutoff / — | Cutoff / — | Attack / D/R | Attack / D/R | Pan / — |
| Y (±) | Volume / — | Volume / — | Volume / — | Res / — | Res / — | Sustain / Vel depth | Sustain / Vel depth | Volume / Reverb |

### Important details

- **Keyboard pitch:** An A connection to an oscillator controls how strongly its pitch tracks the keyboard. Full level tracks the selected note; lower levels reduce the tracking.
- **Envelope pitch and FM:** Env A → oscillator adds the Env 1 pitch contour;
  level zero adds no pitch offset and leaves oscillator-to-oscillator FM intact.
  A connected Env B → Osc 1 makes incoming FM depth follow the Env 2 curve;
  its nonzero connection level sets the maximum depth. While B level is nonzero,
  zero envelope means no FM. B level zero or a disconnected B route bypasses
  envelope FM control, preserving ordinary FM alongside Env A pitch following.
- **Envelope gates:** Keyboard A → Env 1 or Env 2 triggers the matching envelope. Its connection level also sets the envelope's maximum level. Keyboard B can add MIDI velocity response when the A gate is connected.
- **Oscillator modulation:** At audio frequencies, oscillator A connections to oscillators use phase (frequency) modulation. Below 20 Hz, a connection to a *different* oscillator slowly modulates its pitch by up to ±72 semitones at full level. Self-connections keep their phase-modulation behaviour.
- **Envelope pitch:** Env A → Osc 1/2/3 raises pitch following Env 1, by up to 96 semitones at full level. The level response is gentle at low settings.
- **Env 2 pitch tracking:** An oscillator's B connection to Env 2 enables that oscillator to follow Env 2's pitch curve. Keyboard B → Env 2 sets the depth; the oscillator's B connection enables the route.
- **Filters:** Connect an audio source to a filter destination, then connect the Filter source row to Output. Filter A normally selects Filter 1 and B selects Filter 2; the two filter destination columns also provide the feedback and cross-routing shown in the table.
- **Envelope-to-filter routing:** A feeds Env 1 audio into Filter 1 and Env 2 audio into Filter 2. B makes Filter 1 cutoff follow Env 1 and Filter 2 cutoff follow Env 2. Each connection has its own level.
- **Envelope source controls at filters:** For both A and B, dials 1–3 and the source panel edit Env 1 at Filter 1 and Env 2 at Filter 2. Dials 5–7 edit the destination filter.
- **X and Y:** The sketch provides on-screen value, curve and automation controls. A physical joystick ADC input is not configured in this version.
- **Output B controls:** Osc 1 B changes delay time, Osc 2 B changes output amplitude, Osc 3 B pans, Keyboard B controls expression gain, and Y B changes the reverb return. These are control routes rather than additional audio inputs.

## Making a simple filtered sound

Starting from the initial patch:

1. Select **Osc 1 → Env 1** and disconnect it.
2. Connect **Osc 1 via A (circle) → Filter 1** and raise its level with dial 4.
3. Connect **Filter via A (circle) → Env 1** and raise its level.
4. Keep **Keyboard via A (circle) → Env 1** to trigger the envelope and **Env via A (circle) → Output** connected.
5. Play a touch pad while adjusting Filter 1 cutoff, resonance and type with its three parameter dials.

To make the cutoff follow an envelope, connect **Env via B (diamond) → Filter 1**, raise its level, and set Env 1's attack, sustain and decay/release. For Filter 2 use Env via B (diamond) → Filter 2 and Env 2. The keyboard-to-envelope connection must be active to trigger it from the pads. A (circle) connections carry envelope-processed audio into the matching filter.

## Delay and reverb

Select an Output destination to access delay time, delay level/feedback and reverb. The delay uses a stereo ping-pong pattern before the stereo reverb. The time dial spans approximately 31 ms to 4.5 seconds; at long settings the opposite-channel repeat can take several seconds to arrive. Delay level and feedback share one dial. Turn it down for a dry signal or up for more echoes and repeats. The third dial adds reverb.

## Presets

While dial 4 changes master volume, the title shows **VOL XXXX** (0000–1024). After 0.5 seconds without a volume change, **PRESETS** returns. This also works in the preset action dialog.

While the preset browser or its action dialog is open, dial 4 controls master volume from mute to unity. It uses pickup at the current volume. The encoder navigates presets and actions; holding and turning it no longer changes volume. Returning to the matrix restores dial 4's connection-level control.

Press and hold the encoder button for about a second to open or leave the preset browser. Turn to select a factory or user slot, then press to open its actions. Choose **LOAD** to recall it; user slots also offer **SAVE**. Choose **EXIT** to return to the browser, and hold the button again to return to the matrix.

The last factory entry is **Random**. Select it and click to generate and load a fresh patch immediately; click again for another. 

On load, the synth mutes briefly. Loading changes the parameter values and matrix connections, so dials may need to pass through their recalled values before they respond.

## MIDI and touch performance

The Matrix Synth defaults to MIDI channel 1 for notes and expression. It responds to note on/off, pitch bend, aftertouch and modulation wheel. MIDI velocity and expression affect a patch only where the relevant B connections are active. Touch pads use full velocity. When several notes are held, the latest note has priority; releasing it returns to the newest remaining held note.

MIDI CCs 16–79 on channel 1 control matrix levels, with pickup; the same CC numbers on channel 2 provide matrix selection/click actions. MIDI routing and channel settings are defined in the sketch.

## Arpeggiator

Holding more than two notes brings up the arpeggiator controls and starts the arpeggio. Its six controls use dials 1–3 and 5–7 for tempo, direction, octave range, hold, gate and subdivision; dial 4 remains the matrix connection-level control. Release notes to return to the matrix parameter panel.

## If you hear no sound

- Check volume and the external audio connections.
- Follow an audio path from an oscillator through any filter or envelope to Output, and raise each required connection level.
- If using an envelope, connect Keyboard A to that envelope and play a pad or MIDI note.
- If a dial does not move a parameter, sweep it through the stored value to pick it up.
- A connection symbol can be active at zero level, and some cells have no B function. Check the table and the selected A/B focus.
- Long delay settings produce echoes several seconds later. Reduce delay time when checking the stereo pattern.