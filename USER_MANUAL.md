# Push 3 for Logic Pro user manual

For version 0.15.48. Use Ableton Push 3 over USB to play instruments, mix, edit plug-ins, launch Live Loops and program Logic’s Step Sequencer. When you’re done, release Push from the companion and open Ableton Live as usual.

[Download the latest installer](https://github.com/iamcaptaine/Push3Logic-Releases/releases/latest) · [What changed in v0.15.48](https://github.com/iamcaptaine/Push3Logic-Releases/releases/tag/v0.15.48)

**Already using v0.15.32?** Choose **Push 3 for Logic Pro → Check for Updates… → Download Installer → Install and Relaunch**. Keep your existing Mackie Control setup. If macOS asks for access again, go to **Setup & help → Open Accessibility** and enable the copy in Applications. Click **Connect to Logic** to resume.

| To try the new controls | Start here |
| --- | --- |
| Open or close a group | Press **Mix** and double-tap the colored button **below** the [stack parent](#quiet-track-selection-and-track-stacks). |
| Choose a mixer control or sound view | Press **Mix** or **Device** once. The labels along the top of the display line up with the eight buttons **above** it. |
| See independent left and right levels | Set up [Mackie HUI](#stereo-meters) once alongside Mackie Control. Skip this if you already see two working meters per strip. |
| Choose a pad layout or key | Hold **Layout** or **Scale** to see the [available choices](#play-pads-and-quantize). |
| Keep the companion in the menu bar | Enable **Start at Login** in **Setup & help**. The main window stays closed until you open it. |

### Find a control

- [Install and connect](#install-and-connect)
- [Control Push from the Mac](#control-push-from-the-mac)
- [Sound card without Logic](#sound-card-without-logic)
- [Mixer](#mixer-and-resets) · [Track Stacks](#quiet-track-selection-and-track-stacks) · [Stereo meters](#stereo-meters) · [Reset a value](#reset-a-value)
- [Push settings and battery](#push-settings-and-battery)
- [Smart Controls, instruments and effects](#smart-controls-instruments-and-effects)
- [Browse sounds with the jog wheel](#browse-sounds-with-the-jog-wheel)
- [Play pads and quantize](#play-pads-and-quantize)
- [Transport, recording and project shortcuts](#transport-recording-and-project-shortcuts)
- [Live Loops](#live-loops)
- [Step Sequencer](#step-sequencer)
- [Switch back to Ableton](#switch-back-to-ableton)
- [Updates and troubleshooting](#updates-and-troubleshooting)

## Install and connect

You need an Apple silicon Mac with macOS 13 or later, a compatible installation of Logic Pro and a Push 3 connected via USB. Put Push in **Control Live** mode, including on standalone models. Use the Apple silicon package from Releases. The package is unsigned and unnotarized, so macOS may require explicit approval to open it.

**Optional startup.** Turn on **Start at Login** in **Setup & help** or the Push menu in the Mac menu bar. Approve it in Login Items if macOS asks. When you sign in, the companion starts quietly without opening the main window, launching Logic or taking control of Push. Choose **Show Main Window** in the menu bar or click the Dock icon to open it. Turn the same switch off to stop automatic startup.

1. Open **Push 3 for Logic Pro** from Applications. Allow [Accessibility](https://support.apple.com/guide/mac-help/allow-accessibility-apps-to-access-your-mac-mh43185/mac) for Track Stacks, quiet track selection and Logic editing commands. If the request is missing, choose **Setup & help → Open Accessibility**. You can try the mixer buttons and display with **Use MIDI only** while deciding.
2. In **Manage License…**, choose **Start 15-Day Trial** or enter your Polar license key. The trial needs internet access to start, then works offline until its original expiry. Reinstalling on the same Mac does not restart the trial. The one-time US$39.99 license covers two Macs. First activation requires internet access. Each successful Polar check allows 30 days offline. Connect to the internet to verify again after that. Existing activations and trials need one online check to migrate. The companion sends a hashed device identifier to the Push license service, along with your key and activation details for paid verification. A clock rollback of more than five minutes requires verification. Use **Manage License…** or the [Polar Customer Portal](https://polar.sh/airscape-records/portal) to manage activations.
3. Connect Push. **Overview** shows when the Mac sees its User ports, even before connection. Click **Connect to Logic**. The companion opens Logic if needed, switches Push to User Mode, enables the instrument pads and connects the screen. If prompted, quit Ableton Live so the companion can take over the hardware.
4. Open an existing project or choose one from Logic’s Project Chooser. Locally stored projects are available offline. On first setup, open **Logic Pro → Control Surfaces → Setup**, then **New → Install** and add **Mackie Control**. Click the new surface and set its ports exactly as shown below.
5. Select a software instrument track and play a pad. In **Logic Pro → Settings → MIDI → Inputs**, keep **Push 3 for Logic Pro Pads** enabled. If Logic also listens to **Ableton Push 3 User Port** directly, untick that raw input in Logic to avoid receiving the same performance twice. Keep the User port selected in the companion.
6. Press **Play** on Push, turn one of the eight knobs above the screen in **Mixer → Volume**, then press **Note** and play a pad. These checks cover transport, mixer feedback and instrument routing.

| Logic control surface | Input Port | Output Port |
| --- | --- | --- |
| Mackie Control | Push 3 for Logic Pro Control | Push 3 for Logic Pro Feedback |
| Mackie HUI, for stereo meters | Push 3 for Logic Pro Meter Control | Push 3 for Logic Pro Meter Feedback |
| Launchpad X, for Live Loops | Push 3 for Logic Pro Loops Control | Push 3 for Logic Pro Loops Feedback |

The Mackie ports appear during connection. The Loops ports appear when you first enter **Session**. The companion picks the matching **Ableton Push 3 User Port** for both hardware directions. Use **Advanced → Push ports** if you have several units or need to choose the pair manually.

**Other macOS prompts**

- If macOS 27.3 or later offers [Choose Apps](https://support.apple.com/en-us/149699) under **Privacy & Security → System & App Protection Override**, start with **Logic Pro** alone.
- **Screen details** is optional. Enable it in **Setup & help** for original Logic track artwork and missing Step Sequencer lights. Allow Screen Recording in **System Settings → Privacy & Security** if prompted and relaunch if requested. Switch off **Screen details** to stop those reads. Mixer meters, notes and Live Loops use MIDI with this setting off.

Click the Dock icon or choose **Show Main Window** from the companion’s menu bar icon to reopen the window. **Overview** remembers the last mode you used. Once connected, choose **Push for Logic Pro** or **Sound card only** above the preview to switch. Leaving Logic mode releases held notes. **Overview** shows connection state and a preview of the hardware screen. Use **Mixer**, **Sounds**, **Pads** and **Play & record** during a session. **Setup & help** shows first-run steps and the hardware shortcut guide. **Advanced** contains port selection, display controls, custom button mappings and diagnostics.

### Control Push from the Mac

After you connect, **Overview** shows the same screen as Push. Choose **Mixer**, **Layout** or **Scale** above the preview. The **Push view** menu opens Smart Controls, Instrument and Effects.

- **Mixer** uses the Stage layout. Click a track to select it. Double-click a parent track to expand or collapse its stack. You can also click the arrow beside the selected track’s name. Drag a knob up or down to adjust its assigned control. The colored buttons below follow **Lower Push buttons** in the Mixer sidebar. The slider always adjusts the selected track’s volume. **M** mutes the track and **S** solos it. Open **Mixer → All channel controls** for individual faders and record arms.
- **Layout** and **Scale** use the Studio layout. Click a small pad diagram to choose a layout or click a piano key to set the root. The white keys show the notes in the scale. The orange key marks the root. Hold a pad on the Mac to play the selected instrument or play from Push and watch the matching pads turn green. Use **−** and **+** beside **Octave** to move the map. Changing the root or layout releases held notes.
- Choose **Done** on the screen to close the chooser. Choose **Mixer** to return directly to tracks. For a larger map with note labels, open **Pads → Note names and mapping**.

The screen header shows playback, your note layout and the current root. Tempo appears when Logic reports it. Battery status appears on supported Push models.

## Sound card without Logic

Connect Push by USB in **Control Live** mode. Choose **Use as sound card** on **Overview**. This starts the meters and display and leaves Logic closed if it was closed. Approve microphone and system audio access for the meters when asked. Use **Input controls** or **Output controls** below the preview for quick adjustments. When Push is available, this also connects the hardware knobs. The sidebar opens the same page for on-screen adjustments. The **−** and **+** buttons adjust speakers, headphones, and each analog input in 1 dB steps. Each input has its own **Mute** switch and a digital gain range of 0 to +20 dB. The readings follow the hardware. You can use this page with Logic closed and while Ableton owns the controller.

To use the physical knobs with Logic closed, choose **Use Push knobs** if the knobs are not already connected. Turn the big **Volume** knob for speakers and press it to switch to headphones. The two lit buttons beneath the first and second knobs mark the controls for **Line input 1** and **Line input 2**. Push shows all four gain settings in dB. Press either lit input button to toggle its mute. Blue means unmuted and red means muted. Choose **Release Push** to hand the controller back to Ableton, or **Overview → Connect to Logic** to use the full Logic mappings.

The input gain and mute controls affect the audio arriving from the two analog jacks. For the Line, Instrument, and High preamp settings, use **Setup → Audio** on Push in its native mode.

**Use Push knobs** starts the line-input and playback meters. On first use, allow **Microphone** and **System Audio Recording** when macOS asks. Playback meters require macOS 14.2 or later. The headphone meter follows USB 1/2 by default. If Push is configured for a separate headphone mix, set **Headphone meter source** to **Separate headphone mix (3/4)**. Match this setting to the routing on Push. The horizontal bars show hardware gain.

## Mixer and resets

The eight knobs above the screen, called **encoders**, control the eight visible channel strips. Press a screen button directly under or above the on-screen item you want. In this guide a shortcut written **A + B** means hold A, then press or touch B.

![Mixer in Volume mode with Drums selected. A blue line connects the open parent to Kick, Snare and Hats and stops before Vocals.](docs/manual/mixer.png)

In this example, **Drums** is the open parent. Double-tap the first colored button below the display to hide **Kick**, **Snare** and **Hats**. **Vocals** moves next to **Drums**. Double-tap the same button to bring the three members back.

| On Push | What it does |
| --- | --- |
| **Mix** | Return to the mixer. |
| **Colored buttons below the screen** | Tap once to select a track immediately. If you assigned Mute, Solo or Arm to the row, press **Shift + Lock** to return to Select. |
| **Double-tap a stack parent** | Tap and release the colored button directly below the parent twice in quick succession (within 350 ms). **▲** means closed and **▶** means open. The blue line spans the parent and its visible children. On a regular track the second tap does nothing. |
| **Buttons above the screen** | The label under each button shows its assignment. Choose **Volume**, **Pan** or a send. **More sends ›** shows the second page. **‹ Back** returns to the first. The knobs adjust the chosen setting across the eight tracks. |
| **Shift + Mix** in Mixer | Cycle Volume, Pan and Send Level as an alternative to the top buttons. |
| Turn a screen encoder | Adjust the matching strip’s volume, pan or current send. Configure a send on the Logic channel strip before adjusting it. |
| **Shift + Page Left / Right** in Sends | Move one slot at a time between **Send 1** and **Send 8**. The highlight follows the selected send. |
| D-pad **Left / Up** or **Right / Down** | Tap once for the previous or next track. Hold for continuous scrolling and release to stop. |
| **Page Left / Right** | Move a mixer bank left or right, normally eight strips with one Mackie surface. |
| **Mute** or **Solo** | Toggle on the selected track. Hold either button and press the colored button below a track to target that track directly. |
| **Record + track button** | Toggle record arm for that track. |
| **Lock + Mute / Solo / Record** | Assign that function to the lower row. **Shift + Lock** returns it to Select. |
| **Duplicate + track button** | Duplicate the track with its settings and content. |
| **Delete + track button** | Request removal of that track. Review any native Logic dialog before confirming. |

**Upper buttons, left to right**

| Page | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| First | Volume | Pan | Send 1 | Send 2 | Send 3 | Send 4 | Send 5 | More sends › |
| Second | Volume | Pan | Send 4 | Send 5 | Send 6 | Send 7 | Send 8 | ‹ Back |

The labels sit directly below the buttons they describe. For example, tap button 3 on the first page for **Send 1**, then turn knob 2 to adjust that send on the second visible track. If you reassign a button with MIDI Learn, its custom action appears on both pages.

![Second page of mixer assignments with Send 7 selected, eight send levels and Back at the far right.](docs/manual/sends.png)

For **Send 7**, press **More sends ›**, then the sixth upper button. Press **‹ Back** to see the first page of labels. Press **Volume** to return the knobs to track faders.

In Volume view the green, yellow and red meter shows the signal on each track. The white handle beside it shows the fader position even in silence. The number below it is the fader setting in dB. A dash means Logic hasn’t confirmed the value yet. If it persists, show the Mixer in Logic and check Accessibility under Setup & help.

The colored buttons below the screen follow the track colors in Select mode. The brighter upper button marks the active knob assignment. You can also click the labels at the top of the Mac preview. While a send is highlighted in amber, wait for Logic to confirm it before turning a knob. Changing the page of send labels alone leaves the current assignment in place. The companion only adjusts existing send levels. Choose destinations in Logic.

If you see track names but no stack arrows, check **Overview** for **Enable Logic commands**. In MIDI-only mode, the upper mixer buttons work, but the companion needs **Accessibility** to identify and fold Track Stacks. Choose **Open Settings** and enable the installed copy of **Push 3 for Logic Pro**. Return to the companion and leave Logic’s Tracks area visible. Screen Recording is optional for stacks.

If the stack stays open or closed, finish editing any text in Logic and return to the Tracks area. Check that the arrow is beside the parent track you tapped. A child track can share the same name as its parent.

On macOS 14.2 or later, **Screen details** uses Accessibility and Screen Recording to read the icons in visible Logic track headers and Mixer strips. It keeps small icons in memory for the current bank. Allow a few seconds for icon changes. If a name is ambiguous, a header is hidden or permission is unavailable, Push uses a symbol based on the track name. Unknown names get a waveform. The selected track is highlighted across the entire strip. Pan and Send Level show horizontal value bars. To follow selections made with the mouse, enable **Control surface follows track selection** in Logic’s Control Surfaces settings.

### Push settings and battery

In Logic mode, hold **Shift** and press **Setup**. Turn the knobs above the screen from left to right.

1. **Display** adjusts screen brightness. The app reads the hardware setting when available. **Hardware** means no reading yet.
2. **Pad / LED** adjusts button and pad brightness separately from the display.
3. **MPE** keeps per-note expression on or routes notes to a single channel. Release held notes before changing MPE or Slide.
4. **Velocity** adjusts how hard a strike sounds. Zero preserves the original velocity.
5. **Pressure** adjusts the response to sustained pressure with MPE enabled. Higher values increase sensitivity.
6. **Slide** passes per-note timbre changes through to Logic when MPE is on.

These expression settings affect the companion’s MIDI output. Press **Done** under the eighth knob to return. Setup alone keeps the normal shortcuts. The companion remembers your settings. Release Push restores the original brightness values when Push reported them.

On Push models with a battery, check the percentage in the mixer or Sound Card header. **Battery** means Push is running on its battery. **Plugged in** means it has external power, including at 100%. **Charging** appears with a lightning bolt while Push reports active charging. The seventh settings slot shows the power status or a dash if unavailable.

### Stereo meters

Meter levels come directly from Logic via MIDI even with the Mixer window closed. Push reads new levels independently of the Mac preview. A thin line above each stereo bar briefly marks a peak. Each channel updates independently. Logic sets the resolution and timing of the incoming readings.

To check the connection, turn off **Setup & help → Screen details**, close Logic’s Mixer and play a stereo track. In **Advanced → Connection diagnostics**, look for **Stereo meters from Logic HUI** under **Mixer meters**. The left and right bars on Push should still follow the track. If you see a single bar, check the HUI setup below.

**Display speed** shows frames sent to Push each second and the average time to send a frame over USB. The display targets 60 fps, including repeated frames. Logic can send fresh readings less often, so even at 60 fps a steady signal may change in visible steps.

With Push connected, open **Logic Pro → Control Surfaces → Setup → New → Install**. Add **Mackie Designs HUI** in its own row. Set its input to **Push 3 for Logic Pro Meter Control** and output to **Push 3 for Logic Pro Meter Feedback**. Leave **Meter Control** enabled in **Logic Pro → Settings → MIDI → Inputs** so Logic can receive HUI replies. Meter Control carries a low MIDI note as a heartbeat. Make sure that port belongs to HUI. If you use custom MIDI routing, keep the control ports out of the path to your instruments.

In **Mixer → Volume**, the left and right vertical meters follow the two signals reported by Logic. The white handle on the colored vertical rail shows the track fader. Page and track navigation move the meter bank with the mixer. Some projects send bus assignments in place of track names. The companion then checks the selected strip or the bank’s fader positions. Push shows the single Mackie meter whenever the bank cannot be identified or stereo feedback drops out. Under **Mixer → More mixer options**, check the meter source or click **Align both meters to the first bank** to return to track one.

### Quiet track selection and Track Stacks

**Advanced → Quiet track navigation** is on by default. Give the companion Accessibility access and keep the Tracks area open in Logic. The arrows and track select buttons then select track headers directly. You can leave instrument tracks on All Inputs for navigation. In [Logic’s Control Surfaces settings](https://support.apple.com/guide/logicpro/lgcp1fe673ef/mac), turn on **General → Control surface follows track selection** so Push follows you past the end of a bank. With Accessibility off or quiet navigation disabled, the companion uses the Mackie controls.

The arrow marks the parent in Logic’s Tracks area. Keep the parent visible there. Tap the colored button below the arrow twice to fold or unfold the group. The companion may bring the Tracks window forward. If Push asks for the Tracks area, finish any text edits or dialogs and click the parent in Logic. Try the double-tap again. If you have customized [Logic’s key commands](https://support.apple.com/en-me/guide/logicpro/lgcpe8314fe2/mac), check that **Close Track Stack** uses Control–Command–Left Arrow and **Open Track Stack** uses Control–Command–Right Arrow.

For an already open summing stack, the companion can use the routing in Logic’s Mixer to recognize consecutive tracks feeding that stack. It leaves your routing alone. If the line ends early, close and reopen the stack once so the companion can learn the boundary for this session. This works even when tracks share names. The optional **Setup & help → Screen details** setting can also read the narrow strip beside the track numbers.

### Reset a value

Hold **Delete** and touch the top of the assigned encoder. If touch doesn’t register, keep holding Delete and turn the same encoder slightly. Watch the display or Logic for the result.

| Control | Result |
| --- | --- |
| Track volume encoder | Requests Logic’s fader default. |
| Pan encoder | Returns pan to center. |
| Send encoder | Requests Logic’s default for the assigned send. |
| Big **Volume** knob | Returns **Stereo Out** to **0 dB**. |
| **Tempo** knob | Returns project tempo to **120 BPM**. |
| Smart Control or open plug-in parameter encoder | Requests the native default or toggles a switch according to Logic’s mapping. |
| Step Sequencer pad or encoder | Delete + pad clears a step. Delete + assigned encoder resets the step in the current edit mode. |

The same Delete modifier removes tracks and effects when used with their **lower screen buttons**. Use the encoder gesture for resetting values.

## Smart Controls, instruments and effects

Select a track in Mixer and press **Device** once. Choose a view with the buttons **above** the display, counting from the left. You can also click the same labels in the companion preview.

| Upper button | Action |
|---|---|
| 1 | **Smart Controls** for the selected track |
| 2 | **Instrument** slots |
| 3 | **Effects** on the selected track |
| 4 | **Mixer** with its Volume, Pan and Send buttons |
| 5 and 6 | **Prev page** and **Next page** while editing |
| 7 | **Names/Values** in Smart Controls or **Page info** in a plug-in |
| 8 | **Back to slots** while editing a plug-in, otherwise **Refresh** |

The current view is highlighted. Dim page actions become available when Logic sends the parameters. Custom MIDI Learn assignments take priority and show their own labels. **Shift + Device** still jumps to Effects and **Mix** returns to the mixer.

![Effects on a sample Vocals track. Compressor and Tape Delay are on, Chroma is bypassed and only the three occupied slots show Open.](docs/manual/effects.png)

In this example, press the first button **below** the display to open **Comp**. The eight knobs now control Compressor.

1. In Instrument or Effects, press the button **below** an occupied slot marked **Open**. Smart Controls can be edited as soon as the names and values appear.
2. Turn an encoder to edit its parameter. Use upper buttons 5 and 6 or **Page Left / Right** to change pages. Press the button below a parameter to reset it or toggle a switch.
3. To find Logic Compressor’s Threshold, open **Sounds → Find a parameter → Read all pages** in the companion. Search for **Thresh**, then select the matching page. Logic abbreviates control names. Push keeps the page number visible as the values change.
4. Press **Back to slots** or **Device** to choose another plug-in. Use the D-pad **Up / Down** to change tracks.

![Example Compressor page with Thresh at −12 dB under knob 1, page 2 of 4 in the header and Back to slots at the upper right.](docs/manual/compressor.png)

Here, **Thresh** is under knob 1 on page 2 of 4. Your page and knob can differ. Use the parameter guide for the plug-in on your track.

In the Effects slot list, hold **Mute** and press the button **below** an effect to toggle bypass. Hold **Delete** and press that same lower button to remove it. These commands target existing slots. Load new plug-ins through Logic or use **Add** on Push to open Logic’s plug-in search.

## Browse sounds with the jog wheel

Select the track you want to play. With Accessibility enabled, turn the jog wheel to open Logic’s Browser. Turn clockwise to move down or counterclockwise to move up. The highlighted result appears in white.

![Push Browser showing Instruments, Keyboards, Electric Piano and the highlighted Suitcase Mk I sound. Preview is on and Load is at the top right.](docs/manual/browser.png)

**Check Replace on selection before scrolling.** If Push warns that it’s on, press the wheel once during the warning to turn it off. That press only disables Replace. Press again on a highlighted patch when you’re ready to change the sound on the selected track.

| On Push | What it does |
| --- | --- |
| Nudge left or right | Go back or forward. When Logic has no history buttons, Push remembers visited categories while the Browser stays open. At the start of the history, left moves to categories. |
| **Shift + left** | Jump to categories. Turn the wheel to choose one, then press or nudge right to enter its results. |
| **Shift + right** | Focus results without loading a sound. |
| Upper button **1** | Go back. |
| Upper button **2** | Toggle **Preview** when available. |
| Upper button **8** | Choose **Enter** for a category or **Load** for the highlighted result. Turn off Replace first if prompted. |
| Press the wheel on a result | Load the highlighted patch onto the selected track using Logic’s Command–Return command. |
| **Mix** | Return to the mixer on Push. |

## Play pads and quantize

In **Note** mode, white pads play notes and orange pads mark the root in each octave. Press a pad and every position that plays that same pitch turns green until you release the last one. Choose **Major** or **Minor** for the repeating seven-note pattern. Chromatic and Drums keep their own note positions.

Play, Record and Automate light up white at rest. Play turns green during playback and Record turns red while recording. The current time division is brighter white than the other divisions.

![Layout screen with Major selected, four pad maps, octave controls and the root set to C2.](docs/manual/layout.png)

Hold **Layout** and press button 2 for **Major**. To change the key, open **Scale** and turn knob 1. The orange key marks the root and the white keys show the other notes in the scale.

![Scale screen in C major with C in orange, other scale notes in white, and Root minus, Root plus, Layout and Done along the bottom.](docs/manual/scale.png)

| On Push | What it does |
| --- | --- |
| **Note** | Return to instrument pads from Session or another settings view. |
| Tap **Layout** | Cycle through Chromatic, Major, Minor and Drums. The header shows the layout and root. |
| Hold **Layout** or **Scale** | Choose directly with either row of screen buttons. Use 1–4 for Chromatic, Major, Minor or Drums. Buttons 5 and 6 change octave on Layout or root note on Scale. Button 7 switches between the two pages. Release to return. |
| Tap **Scale** | Keep the choices open. Turn knob 1 for the root or knob 2 for the layout. Tap Scale again or choose Done with button 8. |
| **Octave Up / Down** | Transpose the instrument pads by one octave. The Push header shows the note on the bottom-left pad, for example **Major C2** or **Major C3**. |
| **Accent** | Toggle full-velocity notes. |
| **Repeat** | Retrigger held notes at the selected division and displayed tempo. The companion times the repeats. |
| Right-hand division buttons | Choose the grid for Repeat and Quantize. Hold **Shift** with the **1/4** button for **1/2**. |
| **Quantize** | Apply the grid to the selected region in Logic. Select the region first. |
| Hold **Quantize**, use **Swing**, or press the **Tempo** knob | Open quantize settings. Use screen buttons or encoders to choose a division, use arrows or Page buttons to switch pages, and choose **Apply**. |

The right-hand buttons choose scenes in Session and note rows in Steps, so return to Note for the division shortcuts. The Pads panel also offers layout, root and **Panic** for releasing a stuck note.

Velocity, pressure, pitch bend and MPE expression are routed through the companion Pads port. Set Push expression and the instrument’s MPE member channels and bend range to match. Quantize sets Logic’s Region Inspector quantization for the selection. Logic’s own editors remain available for detailed note editing.

## Transport, recording and project shortcuts

| On Push | What it does |
| --- | --- |
| **Play** | Toggle play/stop. |
| **Record** | Start or stop recording using Logic’s transport. |
| **Stop Clips** | Stop Logic’s transport. In Session, **Lock + Stop Clips** uses the selected-track stop action. |
| Tap **Metronome** | Toggle the click. Hold for Metronome Settings. **Shift + tap** toggles Count In. |
| **Tap Tempo** | Tap twice or more at the desired pace. Turn the Tempo knob for whole BPM or hold **Shift** for tenths. |
| Press the big **Volume** knob | Cycle through **Push Main Output 1/2 → Push Headphones → Logic Master → Browser Preview → Push Main Output 1/2**. Connecting starts on the speakers. |
| Turn the big **Volume** knob | Adjust the selected destination. Speakers and headphones show their hardware gain in dB. Logic Master reads the Master fader’s dB value through Accessibility. Keep Master/VCA visible in Logic’s Mixer. Browser Preview uses Logic’s dB label when available. When Logic supplies only a slider position, **dB rel.** shows a calculated value relative to the maximum (0 dB), with silence shown as −∞. Turning the knob can open the Browser and its Loops & One-Shots preview controls. |
| **Shift + turn** the big **Volume** knob | Adjust Logic’s Stereo Out fader independently of the selected knob destination. |
| **Fixed Length** | Toggle Cycle. **Shift + Fixed Length** opens bounded Tracks recording settings. |
| **Automate** | Toggle Touch/Read. **Shift + Automate** requests Read. Hold **Automate** to choose Read, Touch, Latch or Write, or show automation. Erase automation in Logic’s editor. |
| **Clip** | Open the region controls and Piano Roll. Screen buttons can quantize, repeat, set locators by selection, toggle Cycle or open Steps and Automation. |
| **Double Loop** or tap **Duplicate** | Repeat the selected region once in Logic. |
| **Capture** | Invoke Logic’s Flashback Capture. |
| **New** or **Shift + Add** | Open New Tracks. Choose Software Instrument, Mic or Line, Guitar or Bass, External MIDI, Drummer or Bass Player, then Create or Cancel on Push or in Logic. |
| **Add**, **Swap**, **Convert** | Open plug-in search, open the Browser, or convert selected regions to a new sampler track, respectively. |
| **Select** | Open Logic’s track search. |
| **Undo** / **Shift + Undo** | Undo / redo. |
| **Save** / **Shift + Save** / **Duplicate + Save** | Save / Save As / Save a Copy. |
| **Set** | Open project shortcuts for Save, Save As, Save a Copy, New, Open and Create Marker. |
| **Jog wheel** | [Browse sounds](#browse-sounds-with-the-jog-wheel), preview and load the selected patch. |
| **Help** / **Setup** | Show hardware help or setup shortcuts. |

To record a fixed take in Tracks, stop playback, turn Cycle off and start at a bar line. Press **Shift + Fixed Length**, select **1, 2, 4, 8 or 16 bars**, then press Record. Count In can be turned off for a predictable first test. The companion stops recording based on Logic’s reported playhead, so the stop can land slightly after the target. Choose **Off** on the same page to return to regular recording.

## Live Loops

### Set up once

Press **Session** on Push or use **Pads → Live Loops → Open Live Loops on Push** to expose the two Loops ports. In Logic’s **Control Surfaces → Setup → New → Install**, add **Launchpad X** alongside Mackie Control. Set **Orientation** to **90° Right** and assign the two Launchpad X ports from the table above. Open Logic’s Live Loops grid.

### Play and navigate

| On Push in Session | What it does |
| --- | --- |
| Tap a pad | Launch the cell at that track row and scene column. |
| Right-hand buttons top to bottom, or either screen row left to right | Launch scenes 1–8 in the current window. |
| **Up / Down** | Move one track. **Shift + Up / Down** moves eight tracks. |
| **Left / Right** | Move one scene. **Shift + Left / Right** moves eight scenes. |
| **Shift + Session** | Open Live Loops tools. |
| **Note** | Return to instrument pads. |

Empty cells are dark. Occupied pads show the nearest Push palette match to the clip color Logic sends. Queued cells flash green and playing cells pulse green. Logic handles when launches happen.

### Record and edit cells

Select one cell or scene in Logic. In **Shift + Session**, the arrows move the selection and the screen buttons act on it.

| Page | Controls |
| --- | --- |
| Performance | **Stop Grid**, **Stop Track**, **Queue**, **Retrigger**, **Record**, **Capture**, **Edit**, **Back**. Stop Track needs a visible empty slot on the selected track. Retrigger uses Logic’s default key command and needs the grid in focus. |
| Edit | **Repeat**, **Shift + Clear**, **Loop**, **Rec-Length**, **Rec Mode**, **Rec End**, **Perform**, **Back**. Repeat duplicates content, and Loop toggles looping. |

Use **Record** on an empty cell. To record over an occupied cell, set **Rec Mode** to Replace first. For a bounded cell recording, set its numeric length in Logic, choose **Rec-Length → Cell Length**, then **Rec End → Play Cell**. Numeric cell and loop lengths are edited in Logic’s Cell inspector. To capture a performance to the timeline, use **Capture** to enable Logic’s Performance Recording, press Record, launch clips and scenes, then stop and check the Tracks area.

## Step Sequencer

1. Select a native pattern region in Logic. Press **Shift + Clip** to enter Steps. Keep the Step Sequencer visible. The companion reads the rows and buttons through Accessibility.
2. In Logic’s **On/Off** edit mode, tap a pad to toggle a step. The top-left pad is step 1 of the first visible note row. Active steps are red. Inactive or unreadable steps are dark. Push taps update the lights immediately once the step state is known. If all steps stay dark, Logic may be providing the buttons without their on/off values. Enable **Setup & help → Screen details** to read missing states from the visible step grid, including mouse edits. Leave it off if you prefer to edit without screen access.
3. Use **Up / Down** to scroll one row and **Shift + Up / Down** to scroll eight. Use **Left / Right** or **Page Left / Right** to move eight steps across. Use the right-hand buttons to select a visible note row. The rightmost screen button toggles Preview.
4. Choose **Velocity**, **Gate**, **Chance** or **Start Offset** in Logic. Tap a pad to choose its row, then turn the encoder for the step column. **Delete + pad** clears a step. **Delete + touch** or **Delete + turn** on an encoder resets the current step value when Logic supports it.
5. Press **Note** to play instrument pads again, or **Mix** to return to mixer control.

## Switch back to Ableton

1. Click **Switch to Ableton** in the companion, or use **⌘⇧A** with the companion focused.
2. Wait for the release to finish. The companion sends note-offs, releases its MIDI and USB display connection, and returns Push to Live Mode.
3. Open Ableton Live. Confirm its native display, pads, buttons and lights respond. To go back to Logic, quit Live normally, then click **Connect to Logic** again.

## Updates and troubleshooting

- **Update verification.** Starting with v0.15.32, the companion verifies a separate release signature and the installer checksum for future updates. If verification fails, check your Mac’s date and time and check again. Leave the current version installed if the error continues. Earlier versions only check the download against GitHub’s checksum.
- **Update the app.** When an update appears, click **Download Installer**, then **Install and Relaunch**. The companion releases Push and quits. Approve the macOS administrator prompt to install the update. The updated companion opens from Applications. Click **Connect to Logic** when you’re ready to use Push with Logic again.
- **Install manually.** Click **Show Installer**, quit the companion and open the package in Downloads. Use this route when updating from v0.15.10 or earlier. Automatic checks can be turned off in the Software Updates panel.
- **macOS asks about a saved license.** The companion keeps activation details in Keychain. If you recognize the installed **Push 3 for Logic Pro** app asking to access its saved license, respond in the macOS dialog. You can check activation in **Manage License…**.
- **An update check timed out.** Starting with v0.15.10, the app retries a check or download once after a timeout or a dropped connection. To retry yourself on any version with the updater, open **Push 3 for Logic Pro → Check for Updates…**. Click **Check Again** to look for the release or **Download Installer** to restart a download.
- **Push is detected but Logic has no feedback.** Check the Mackie input and output against the ports table and confirm Logic’s control surfaces are enabled. Keep the Mackie entry assigned to the companion’s Control and Feedback ports. A leftover test surface is unnecessary for this setup. Keep any separate surface you intentionally use for other gear.
- **A stack won’t open or close.** Press **Mix**, then **Shift + Lock** to restore track selection. Look for the arrow beside the parent name. A child can share its name with the parent. If the arrow is missing, check Accessibility, bring Logic’s Tracks area into view and give it a moment to refresh. If the group line is incomplete, fold and reopen the stack once in Logic.
- **A mixer strip says Awaiting or a send doesn’t respond.** Confirm that the send exists on that Logic strip. If Push shows an unavailable send, press its upper button again. You can also use **Mixer → More mixer options → Reapply knob mode**. After switching banks, give Logic time to report the new tracks.
- **Pads don’t play or play twice.** Press Note, select a software instrument and verify that the track receives the companion Pads source. Remove direct raw Push MIDI from the track’s musical input. Use **Panic** if notes get stuck.
- **Changing tracks plays a note.** Check **Advanced → Quiet track navigation** and the companion’s Accessibility permission. If it still happens, open [Logic Pro → Settings → MIDI → Inputs](https://support.apple.com/guide/logicpro/inputs-settings-lgcp418a5bbb/mac) and deselect **Ableton Push 3 User Port** there only. Leave **Push 3 for Logic Pro Pads** enabled. Keep the User Port selected in the companion. If you hear a low repeated note while idle, check the Meter Control assignment under **Stereo meters**. These checks apply across tracks.
- **The screen doesn’t connect.** Verify USB and Control Live mode, quit Live if it’s open, then use the screen reconnect control in Advanced. You can use MIDI controls without the screen.
- **Native actions or Step LEDs stop after an update.** Check Accessibility for the installed copy. For missing step lights, check **Screen details** and the optional Screen Recording permission. Relaunch if macOS asks. The current signing setup can cause macOS to ask again. Open and expose the actual pattern editor for Step LEDs. Some editing actions depend on Logic’s English menu labels or default key commands.
- **Plugging or unplugging the charger.** Leave the USB cable connected. If the connection drops, the companion retries the display, resumes the same mode when the ports return and requests missing mixer information from Logic. Switching to Ableton cancels recovery. If the screen stays off, choose **Advanced → Connect screen**. If track names stay blank, choose **Mixer → More mixer options → Refresh tracks**.
- **The hardware was unplugged or the Mac slept.** Reconnect by USB during an active session to resume automatically. After sleep, choose your mode again. **Advanced → Connection diagnostics** shows which stage has completed.
- **A button behaves differently from the guide.** These are the factory companion mappings. **Advanced → Custom button mappings** offers Learn, Test and Restore Push defaults. Learned mappings override the defaults.
