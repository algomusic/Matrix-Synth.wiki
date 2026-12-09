# Matrix Synth User Manual

Matrix Synth is a digital synthesizer inspired by the EMS VCS3. It has three oscillators, two filters, two envelopes, delay and reverb. A patch matrix lets you choose how these elements interact. You can play it using the seven touch pads or a MIDI keyboard on the OnBoard sProject PCB.

This manual describes the current Matrix Synth sketch. Some matrix cells have special control functions, and a few displayed functions are not yet implemented.

## Getting started

1. Connect the stereo audio output to your mixer, headphones amplifier, or other listening equipment. Start with the listening level low.
2. Power on the synth. Leave the touch pads untouched during startup while they calibrate.
3. Touch a pad to play. The initial patch routes **Osc 1 → Env 1 → Output**, with the keyboard controlling Osc 1 pitch and triggering Env 1.
4. Adjust the listening level on your mixer or amplifier. 
5. Hold the encoder button for about a second to open or leave the preset browser.

The initial keyboard-to-oscillator, keyboard-to-envelope and oscillator-to-envelope connections are at 100%. Env 1 → Output starts at 25%. The initial patch is a starting point: change its connections and controls to make your own sound.

## Understanding the matrix

The display shows an 8 × 8 matrix. **Rows are sources** and **columns are destinations**. Select a cell where a source row and destination column meet. For example, selecting the Osc 1 row and Filter 1 column lets you connect Osc 1 to Filter 1.

Each cell can have two independent connections, **A** (circle) and **B** (diamond). Their meanings depend on the source and destination. Each connection has its own level, set with dial 4. A connection at zero contributes no signal or modulation even if its symbol is present.

Turn the encoder to move the source/destination selection within the matrix. Click it to cycle the selected cell through these states:

1. Both A and B active, with A selected for editing.
2. Both active, with B selected for editing.
3. Disconnected.

When both are active, the selected A or B determines which level dial 4 changes; the other connection remains active. Double-clicking also disconnects the cell. Existing presets can contain A-only or B-only connections.

The matrix cursor updates while you turn. The element names and parameter bars update after movement pauses briefly. The displayed process abbreviations, e.g. PI for Pitch, are a guide; consult the table below for the current behavior.

## The seven dials

| Dial | Function |
|---|---|
| 1–3 | Parameters of the source on the selected row |
| 4 | Level of the selected A or B connection |
| 5–7 | Parameters of the destination on the selected column |

The dials use **pickup**: when you select another element or load a preset, turn a dial through its stored setting before it takes control. This prevents a parameter from jumping to the dial's physical position. If a dial appears inactive, turn it slowly through its range until the parameter moves.

At Filter-to-Filter cells, the column selects the source filter for dials 1–3: Filter 1 or Filter 2. A routes that source into Filter 1; B routes it into Filter 2. Dials 5–7 and their destination bars edit that receiving filter. Thus Filter → Filter 2 with A focus displays Filter 2 → Filter 1. At other destinations, the Filter source uses A/B focus to select Filter 1/2.

| Element | Parameter 1 | Parameter 2 | Parameter 3 |
|---|---|---|---|
| Keyboard | Octave | Key transpose | Scale |
| Osc 1, 2 or 3 | Octave | Fine tune | Waveform / morph |
| Filter 1 or 2 | Cutoff | Resonance | Filter type |
| Env 1 or 2 | Attack | Sustain | Decay and release |
| X or Y | Value | Response curve | Automation |
| Output | Delay time | Delay level and feedback | Reverb level |

When the Filter or Env row is selected, the active A/B focus determines which instance's source parameters are shown where applicable. Filter type moves between low-pass, band-pass and high-pass responses. The shared decay/release dial sets both times using a curve that gives finer control at short times. Modulation and the envelope's small release variation can change the actual duration.

## Connection table

Each cell below is written **A / B**. A dash means that connection has no implemented effect for that cell. “Input” means an audio input; “cutoff”, “pitch” and similar terms describe control or modulation. Some functions require another connection, as explained after the table. The final **Output** column lists the A and B connections from each source to the output; scroll horizontally to see it on a narrow display.

| Source ↓ / destination → | Osc 1 | Osc 2 | Osc 3 | Filter 1 | Filter 2 | Env 1 | Env 2 | Output |
|---|---|---|---|---|---|---|---|---|
| Keyboard / MIDI | Pitch / velocity | Pitch / velocity | Pitch / velocity and expression | Pitch tracking / aftertouch and mod wheel | Pitch tracking / aftertouch | Trigger and level / velocity | Trigger and level / velocity | Trigger impulse / expression gain |
| Osc 1 | Phase mod / ring mod | Phase mod / waveshaping | Phase mod / wavefold | Input / cutoff | Input / cutoff | Input / attack time | Input / pitch-tracking enable | Input / delay time |
| Osc 2 | Phase mod / ring mod | Phase mod / waveshaping | Phase mod / wavefold | Input / cutoff | Input / cutoff | Input / sustain | Input / pitch-tracking enable and decay/release | Input / amplitude mod |
| Osc 3 | Phase mod / ring mod | Phase mod / waveshaping | Phase mod / wavefold | Input / cutoff | Input / cutoff | Input / decay/release | Input / pitch-tracking enable and cycle trigger | Input / pan |
| Filter | Filter 1 phase mod / Filter 2 phase and ring mod | Filter 1 phase mod / Filter 2 phase and ring mod | Filter 1 phase mod / Filter 2 phase and ring mod | Filter 1 feedback / Filter 1 into Filter 2 | Filter 2 into Filter 1 / Filter 2 feedback | Filter 1 input / Filter 2 input | Filter 1 input / Filter 2 input | Filter 1 input / Filter 2 input |
| Env | Env 1 pitch / Env 2 phase-mod depth | Env 1 pitch / Env 2 shape depth | Env 1 pitch / Env 2 fold depth | Env 1 audio / Env 1 cutoff follow | Env 2 audio / Env 2 cutoff follow | Env 1 loop / Env 2 input | Env 1 input / Env 2 loop | Env 1 input / Env 2 input |
| X (bipolar) | Pitch / phase-mod depth | Pitch / — | Pitch / — | Cutoff / — | Cutoff / — | Attack time / decay-release time | Attack time / decay-release time | Pan / — |
| Y (bipolar) | Volume / — | Volume / — | Volume / — | Resonance / — | Resonance / — | Sustain / velocity depth | Sustain / velocity depth | Volume / reverb |

### Important details

- **Keyboard pitch:** An A connection to an oscillator controls how strongly its pitch tracks the keyboard. Full level tracks the selected note; lower levels reduce the tracking.
- **Envelope gates:** Keyboard A → Env 1 or Env 2 triggers the matching envelope. Its connection level also sets the envelope's maximum level. Keyboard B can add MIDI velocity response when the A gate is connected.
- **Oscillator modulation:** At audio frequencies, oscillator A connections to oscillators use phase modulation. Below 20 Hz, a connection to a *different* oscillator instead modulates its pitch by up to ±72 semitones at full level. Self-connections keep their phase-modulation behavior.
- **Envelope pitch:** Env A → Osc 1/2/3 raises pitch following Env 1, by up to 96 semitones at full level. The level response is gentle at low settings.
- **Env 2 pitch tracking:** An oscillator's B connection to Env 2 enables that oscillator to follow Env 2's pitch curve. Keyboard B → Env 2 sets the depth; the oscillator's B connection enables the route.
- **Filters:** Connect an audio source to a filter destination, then connect the Filter source row to Output. Filter A normally selects Filter 1 and B selects Filter 2; the two filter destination columns also provide the feedback and cross-routing shown in the table.
- **Envelope-to-filter routing:** A feeds Env 1 audio into Filter 1 and Env 2 audio into Filter 2. B makes Filter 1 cutoff follow Env 1 and Filter 2 cutoff follow Env 2. Each connection has its own level.
- **X and Y:** The sketch provides on-screen value, curve and automation controls. A physical joystick ADC input is not configured in this version.
- **Output B controls:** Osc 1 B changes delay time, Osc 2 B changes output amplitude, Osc 3 B pans, Keyboard B controls expression gain, and Y B changes the reverb return. These are control routes rather than additional audio inputs.

## Making a simple filtered sound

Starting from the initial patch:

1. Select **Osc 1 → Env 1** and disconnect it.
2. Connect **Osc 1 A → Filter 1** and raise its level with dial 4.
3. Connect **Filter A → Env 1** and raise its level.
4. Keep **Keyboard A → Env 1** to trigger the envelope and **Env A → Output** connected.
5. Play a touch pad while adjusting Filter 1 cutoff, resonance and type with its three parameter dials.

To make the cutoff follow an envelope, connect **Env B → Filter 1**, raise its level, and set Env 1's attack, sustain and decay/release. For Filter 2 use Env B → Filter 2 and Env 2. The keyboard-to-envelope connection must be active to trigger it from the pads. A connections carry envelope-processed audio into the matching filter.

## Delay and reverb

Select an Output destination to access delay time, delay level/feedback and reverb. The delay uses a stereo ping-pong pattern before the stereo reverb. The time dial spans approximately 31 ms to 4.5 seconds; at long settings the opposite-channel repeat can take several seconds to arrive. Delay level and feedback share one dial. Turn it down for a dry signal or up for more echoes and repeats. The third dial adds reverb.

## Presets

Press and hold the encoder button for about a second to open or leave the preset browser. Turn to select a factory or user slot, then press to open its actions. Choose **LOAD** to recall it; user slots also offer **SAVE**. Choose **EXIT** to return to the browser, and hold the button again to return to the matrix.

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