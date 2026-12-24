# PACE changelog

What changed in each version of PACE, newest first. Every update gets a new
version number and an entry here.

## v2.1.0 (2026-12-20)

Changed:

- PACE is now one small native program for your computer, with no Node.js inside or needed: `PACE-macOS-arm64.zip`, `PACE-macOS-x64.zip`, `PACE-Windows-x64.zip` or `PACE-Linux-x64.tar.gz`. It opens in your browser with no terminal window, replaces a PACE that is still running, and stops when its browser closes. Config, artifacts and log are in Application Support on macOS and next to the executable on Windows and Linux.
- Auto Target Curve: the treble is a smooth curve through the speakers' own treble, blended in over half an octave either side of the transition frequency, which is now found where the response first meets its baseline.
- Subwoofers' bass rise (the dynamic bass fill) is worked out the way the target level offset is: the magnitude average of the subwoofers' response less that of its baseline, so it is no longer too low.
- PACE filtering: the target is lined up with a response's smoothed baseline, so peaks no longer raise it. The EQ filter is leveled the way MultEQ levels it and no longer lifts a subwoofer where it isn't equalized. Boosts and cuts fade alike along an S curve over half an octave either side of each rolloff point, half at it, and a speaker's detailed correction changes to broad along the same curve over half an octave either side of the transition frequency. A subwoofer has no transition frequency: its EQ is the detailed correction (cuts from the Var-smoothed response, boosts from the Psy-smoothed one) across its whole band, so a smooth subwoofer is no longer equalized like a tone control.
- The room correction (PACE filtering) and a channel's PEQs together (both filtering modes) are each held within +10/−20 dB, easing onto the limit without a corner. The two can add up to more than that, and the ADY is written without a further limit.
- A higher crossover has to beat the current pick by log(its crossover) ÷ log(the starting crossover) percent (1.19 % from 40 to 80 Hz).
- Each channel's mic positions are averaged once, each matched to the main listening position's level, and that one average is used for the system slope, target curves, bass rise, roll-offs, EQ and graphs. It sits at the main listening position's level (it used to sit up to about 1 dB lower), and the other positions are drawn at the level and timing they were measured with.
- Charts and Edit curve draw the calibration's own curves and targets, each speaker as soon as it is ready. Speaker cards show the crossover set in Crossover override, and the Global card has a progress bar.
- Tactile transducers take a trim (±12 dB) and a distance that are written to the ADY.
- The calibration report is shorter, has a dark theme and ends with the run log.
- Tidier cards, dialogs and controls, one ±18 dB chart scale with a line every 6 dB (an end moves out only for a curve that goes past it inside the chart's band, such as a big target boost with PEQ on top; in Edit curve a measurement counts only inside its channel's EQ band, as on the cards, so roll-off tails no longer widen it), and layouts that hold in narrow windows.
- Speaker cards mark the transition frequency of their Auto Target Curve with a line, its frequency at the top as the EQ limits show theirs, and "Transition" in the legend in the same color. The cards no longer list the equalized band: the chart shades what isn't equalized.
- Subwoofer cards draw the system slope and shade the dynamic bass fill between it and the subwoofers' Auto Target Curve, all three starting and ending together, named in the legend ("Bass fill +4.1 dB") while the subwoofers use their Auto Target Curve; with a loaded or edited curve (theirs or a global one) neither is drawn.
- Loading, changing or clearing the global target curve file after a run no longer starts a new calibration: like a dragged curve, it redoes only the trims and the EQ, keeping the run's delays, distances, roll-offs and crossovers.
- A dragged or loaded curve that moves a channel's roll-off no longer starts a new calibration: every curve edit keeps the run's roll-offs and EQ windows.
- A PEQ or curve edit after a run no longer searches the crossovers again once the edits pause: the crossovers stay as the calibration (or a later switch) picked them, and downloads and Export to REW no longer wait for that search.
- Inverting a flagged speaker or switching "Avoid SW polarity inversion" after a run takes the sub's delay and polarity the calibration already found for that choice instead of searching again, and switching the Dialogue Enhancer searches only the sub's delay again: the roll-offs, the sub's EQ and the other speakers' EQ stay as they were; the crossovers are searched again.
- Inverting a flagged speaker or switching the Dialogue Enhancer after a run inverts or shifts that channel's measurements and its average as they are, instead of averaging its mic positions again, and a later curve or trim edit keeps them so.
- With Audyssey filtering on, a PEQ or Global PEQ edit after a run goes into the run as a target edit does, with no new calibration.
- The Dialogue Enhancer's filter (1500 Hz, +3 dB, Q 0.5) is the center's first PEQ filter, made the same way by a calibration and by switching it after a run; the center's run log counts it among its PEQ filters.
- Crossover override calls the low-passed subwoofer just "Sub" ("Sub, 80 Hz low-pass"), and its chart has a fixed +18 to −48 dB scale with a line every 6 dB and the phase at 90° a line.
- PACE's engine and helper now run as one native program (written in Rust) instead of on Node.js. Calibrations give the same ADYs as before, apart from the last printed digits of some numbers (at most 3×10⁻¹⁴ dB in a trim or target point and 10⁻⁹ in a filter coefficient); distances, delays and crossovers are unchanged. Downloads are smaller and PACE uses less memory.
- Every calculation now uses PACE's own math library instead of the one in the operating system, so macOS, Windows and Linux produce the same ADY to the last digit.
- A level or trim exactly halfway between two steps rounds away from zero: −14.25 dB becomes −14.5 dB, not −14.0 dB.
- Downloaded file names have `\` and `:` replaced with `_`, like other characters a file name can't hold.
- The source launchers (`launch-pace.command`, `.sh`, `.cmd`) are gone: from a source checkout, start PACE with `cargo run --release --manifest-path rust/Cargo.toml --bin pace -- --root .`. The downloads start the same way as before.
- `pace --help` prints the options and settings the program reads instead of starting it, and an unknown option is refused.
- PACE's JavaScript is now type-checked with TypeScript on every change (types written as comments, so the code that runs is unchanged).

Fixed:

- Crossover override: an empty or failed answer from PACE's helper shows a plain message, not "Cannot read properties of null" or a doubled "XO override failed".
- The Crossover override chart's screen-reader name says its speakers, sub and crossover instead of starting with "undefined".
- A PEQ change made while a calibration is still running no longer starts the calibration again: it is applied to the result as soon as the run finishes.
- The report shows the crossovers and curve edits in the ADY you download, not those from the first run.
- With PACE left open after a calibration, the run diagnostic is no longer saved again every few seconds, and one setup change no longer switches the configuration or saves the report twice.
- Speaker and sub cards draw the target with the current PEQ and Dialogue Enhancer, not those from when the run started.
- A target with PEQ has its own color on every card, apart from the target without PEQ and the all-speakers average.
- A number typed past its limit (PEQ frequency, gain and Q; a tactile transducer's trim and distance) goes to the nearest limit, and an emptied box goes back to its last value.
- A tactile transducer added, removed or changed after the calibration shows in the summary and the report, and is written to the downloaded ADY.
- A REW that stops answering no longer freezes PACE: PACE gives up on it after five minutes without an answer, and a calibration starts while a REW request is still waiting.
- A calibration that stops on an internal error shows as failed, and the next one starts without restarting PACE.
- Starting PACE stops an older PACE only when its recorded process is a PACE program, never another program that took its process id.
- A `PORT` that is not a whole number from 1 to 65535 stops PACE at start with a message, instead of listening on another port.
- A request that is not allowed or is too large is refused before its body is read.
- PACE started from inside its zip file, or from a folder it can't write to such as Program Files, now says so in a message box and asks you to unzip it into a folder of your own, instead of closing without a word. Any other reason PACE can't start is shown the same way.

## v2.0.0 (2026-12-19)

Changed:

- New layout in seven sections: Setup (load the ADY, Advanced, detected layout), Global (target curve, global PEQ and options), Speakers, Subwoofers, Tactile Transducers, Crossovers and Downloads. The sidebar shows a spinner on a section's number while it is being worked on.
- The calibration starts by itself as soon as the ADY is loaded; there is no Start step. Speaker and sub cards fill in channel by channel while it runs, each with a progress bar and the step it is on. The completion box (Rerun, Start over, duration, channel count) is gone; the trim-limit warning shows in the Calibration summary.
- Live edits after a run, with no new run: each card's target curve and the global one, each card's PEQ and Global PEQ, Dialogue Enhancer, Audyssey filtering, Avoid SW polarity inversion and Invert, directional bass included. Only what an edit changes updates: a card being updated dims with a spinner and then draws PACE's real result, and the center and subwoofer cards and Crossovers show as updating when the sub's delay and the crossovers are worked out again. Edits made before a switch stay on it. The global curve and Global PEQ can be edited while the first calibration runs and go live when it ends. With Audyssey filtering on, target curves are edited live too (the receiver makes the EQ, so there is no After line); PEQ changes then still start a new run.
- One Download ADY: the ADY is made when it is downloaded, with your live edits included, and is the one a run started with those settings gives. The calibration report and log are made again each time they are downloaded, so they show the edits too, and renaming the final ADY renames them with it. Export to REW sends the edited results. Downloads wait while an edit is being applied, the trim-limit warning follows live edits, and Crossovers can't be dragged while the speakers are updating.
- Speaker and sub cards draw one chart: the equalized After response and the Target in full color, Before and the EQ filter dimmed; trim and distance are shown read-only. Every chart (cards, Global, Edit curve) has 0 dB in the middle, lines every 6 dB, one line width for the measured response and the colorblind-friendly Okabe-Ito colors, with no dashed or dotted lines: a curve behind the main one is a dimmer shade of its color.
- Global chart and global Edit curve: the average of all speakers (what the system slope is fitted to) and the slope itself in front, every speaker and sub as faint lines behind. Global follows an import from REW and a return to the ADY's measurements.
- Edit curve: drag dots, double-click to add or remove one, right-click a dot to type its frequency and level (Enter applies, Escape cancels). A round grip just outside each end of the chart raises or lowers the bass or treble along a smooth S curve of its own, whatever dots the curve has: every dot can be removed and the grips still work, and a saved curve opens again with its dots and grips as they were. On a speaker the grips change nothing from 200 Hz to 2 kHz and have their whole effect at 20 Hz and 20 kHz; on a sub both grips pivot at the middle of its equalized band and reach the ends at 10 Hz and 320 Hz, and a tactile transducer pivots at the middle of its 10 Hz to 320 Hz range. The target curve moves at once while you drag and the After line is drawn from PACE's answer a moment later; while Edit curve is open only the curve being edited updates, and the rest follows when it closes (or at once if you download first). PEQ is drawn in its own color, and adding or clearing filters never moves the buttons.
- PEQ: the On box switches a filter off without deleting it; × deletes it.
- Speaker auto target curves above the transition frequency follow a few broad points (2, 4, 8 and 16 kHz and the top of the range), each the speaker's own trend averaged over two octaves, for a smooth slope instead of following every bump. EQ above about 1 kHz can change by up to about 2 dB; subs, crossovers and the bass region are unchanged.
- Crossovers: drag the crossover line or its round handle; every receiver crossover is ready from the run and applies at once.
- Dialogue Enhancer still advances the center by 1 ms (the Haas effect); the speaker polarity check, the sub's delay and the crossovers are now worked out with the advanced center.
- Speaker polarity: a speaker whose polarity may be reversed shows a yellow warning beside its card's title, with an Invert (or Undo invert) button, in place of the separate box.
- With several subs, the combined sub card has the chart and editing, and each sub has its own card below with its trim and distance. Everything that acts on the combined sub in directional bass names it SW1+SW2 (and so on): Edit curve's PEQ list and line, configuration import's list of changes, the report's PEQ summary, the sub delay in Explain, the Crossovers sub curve and the run log. Each sub's own measurements, levels and distances keep SW1, SW2.
- Tactile opens as soon as the ADY is loaded when the receiver has a free subwoofer output, and is hidden when it has none.
- Import configuration and Reset setup to defaults are in Setup > Advanced and work before, during and after a run; the configuration is downloaded from Downloads.
- Importing REW measurements no longer waits for the calibration: the run in progress stops, the measurements are imported, and the run starts again with them (or with the ADY's measurements if the import fails). "Use the ADY's measurements instead" also stops the run first. A run started right after a stop waits for the previous run to finish stopping instead of failing with "A calibration is already running."
- Faster runs: each channel's EQ and the crossover search are computed ahead on the background workers. The PACE helper keeps a limited amount of a finished run's working data, so edits don't grow its memory, and a new calibration lets go of the last one's measurements at once (about 550 MB less while it works).
- New look: dark frosted panels, rounded buttons and fewer explanations.

Fixed:

- A speaker whose ADY crossover is more than four times the receiver's lowest crossover (180 Hz with 40 Hz offered, as on an AVC-X3800H) no longer stops the run in Finalizing crossover frequencies. Crossover override scores a crossover below half the starting one over the octave above it.
- Reopening Edit curve on a speaker with PEQ no longer shows its PEQ twice in the After line.
- With several subs, the second and later subs showed a trim of 0.0 dB; they now show the trim written to the ADY.
- A failed run's message gives its reason once, not twice.

## v1.3.0 (2026-12-10)

Changed:

- The speaker polarity check compares each speaker's two sums, as measured and inverted, by magnitude average instead of power average.
- PACE filtering: before the EQ filter is designed, each averaged response is lined up with its target by magnitude average instead of power average (speakers over 200 Hz–2 kHz, the subwoofer over its measured bandwidth), so the filter balances cuts and boosts better. It used to leave the target high, which favored boosts. Trims and the target's level are worked out as before. Filters, and with them some crossovers, can change.
- PACE filtering: the response is smoothed before the filter is worked out (Psy for boosts, Var for cuts, 1/1 above the transition), instead of smoothing the filter afterwards. Each part is limited to +10 dB and -20 dB, and the fade at each end of the filtered range now comes last, so at the end of the range the filter is never more than +5 dB or -10 dB. Peaks are cut more, and above the transition an uneven response is corrected a little lower.
- Before and after EQ: the SPL view also draws the EQ filter PACE made for the channel, around 0 dB, as it is (the smoothing choice doesn't change it).
- Roll-off points (speaker roll-offs and starting crossovers, subwoofer bandwidth) are read from the baseline response without the extra 1/1-octave smoothing, so they, and some crossovers, can change.

Fixed:

- Downloads follow the final ADY's name: the configuration (completion page and Export configuration) is named `<final ADY name>-config.json`, and its name inside matches, instead of the source ADY's name. A crossover override with no crossover changed is named after the optimized ADY, with no `_XO` part, instead of the source ADY's name.

## v1.2.3 (2026-12-08)

Changed:

- Audyssey filtering: each channel's measured positions are averaged, smoothed at Var and written as one response. Your customizations (PEQ, Dialogue Enhancer) move into the custom target points, the curve the MultEQ app's curve editor shows.
  - Example: a speaker measured at 8 positions used to get 8 responses, each with your PEQ divided out. Now it gets their average, and the PEQ shows in the curve editor beside the target.
- PACE filtering: your customizations move into the custom target points too. The filter written to the ADY is the room correction alone. The curves PACE shows still include your customizations.
- PACE filtering: the filter is the target over the response, faded, smoothed (Psy for boosts, Var for cuts, 1/1 above the transition) and limited to +10 dB and -20 dB. Cuts used to go down to -60 dB.
- PACE filtering: the handover from detailed to broad correction is seamless.
  - Example: a speaker 6 dB short everywhere used to get 6.9 dB just below the transition and 5.5 dB just above it. It now gets 6 dB through it.
- The trim takes back the level your customizations add the same way in both modes, measured against the response the receiver reads.
- A channel with no target of its own uses a flat target, named "Flat", instead of a room curve pivoting at 630 Hz.
- Crossover: each candidate's score is the magnitude average of the speaker+subwoofer sum (its linear amplitude averaged), with soft edges at half the starting crossover and twice that candidate. It used to average the power, so a peak counted for more. The pick is unchanged: a higher crossover must beat the current pick by (its crossover − the pick's) ÷ the starting crossover, as a percentage of the pick's score.
- Subwoofer alignment (sub to speaker and sub to sub) averages its dips by amplitude instead of power, so a deep, narrow notch no longer outweighs the rest of the band. Subwoofer delays can change.
  - Example: over a band 90% at 0 dB and 10% in a -20 dB notch, the dip score is -5.6 dB. It used to be -10.4 dB.
- Auto Target Curve: the subwoofer's bass rise spans the subwoofer's whole band: full at its low -3 dB point, half at the middle, gone at its high -6 dB point. It used to always rise over one octave around the high -6 dB point.
- Errors say what went wrong. A failed calibration names the step that failed and why (for example "Finalizing crossover frequencies failed: …") in the message, the live log and the calibration log, instead of "PACE could not complete the calibration." Other failures (saving a package, a download, a custom target curve, diagnostics, XO Override, reading from REW) add their reason too.
- One standard frequency grid: every response PACE reads (measurements, averages, filters, targets, sums) sits on the same 96-points-per-octave grid from 0.37 Hz to 24 kHz, and every measurement is held at 48 kHz. Responses can no longer be compared on mismatched grids, the cause of the Audyssey filtering failure fixed in this version. Final filters can differ by a few hundredths of a dB.
- Run log: every line shows its time. With directional bass or subwoofers measured on their own, each subwoofer's level is shown step by step.
- Run log: every channel line follows MJ Custom's format, the name right-aligned with dots, then label and value.
  - Example: `.FL - initial trim: -2.50dB`, `.FL - distance: 3.21m`, `..FL & FR - roll-off: 45.20Hz → Initial XO: 60hz`.

Fixed:

- Auto Target Curve: on speakers with jagged treble (heights, surround backs), the target no longer sits a few dB above the speaker's treble, so the EQ no longer boosts treble the speaker doesn't have.
- The run log no longer clears and refills when you answer the speaker polarity question.

## v1.2.2 (2026-12-07)

Added:

- Import from REW: with a standard-bass ADY that has several subwoofers you can now measure the subwoofers each on its own, as well as together. This works whether the ADY calls its subwoofer SWMIX, SWMIX with a number, or SW1, and PACE detects which kind you measured from the REW titles. End every title with its position number (SW20 is SW2, position 0), using the same positions as the speakers:
  - Together: the ADY's own subwoofer name, or SW1+SW2 (SW1+SW2+SW3 for three, and so on).
  - Each on its own: SW1, SW2 and so on, one for every subwoofer. SW1 is the receiver's first subwoofer output.
  - Any other subwoofer title (a number the ADY does not have, a "+" name that does not match the number of subwoofers, or a "+" name beside single subwoofers) is named as a measurement that belongs to no channel, and a subwoofer left out is named as a missing channel.
  - If the ADY calls its subwoofer SW1 and REW holds only SW1 titles, PACE reads them as the subwoofers measured together.
- Subwoofers measured on their own are time aligned, leveled and combined by PACE. Each gets its own level and distance in the ADY, which stays a standard-bass ADY. The ADY's old subwoofer level and delay adjustments are set to zero first, so they cannot add to the new ones, and are then written relative to SW1. A subwoofer that needs its polarity switched is named in the run log. With Audyssey filtering, the ADY gets the combined response made from your measurements.
- All imported measurements must share one timing reference; PACE assumes they do.
- With subwoofers measured together, the ADY's subwoofer level and delay adjustments are kept, as before.
- With one subwoofer, REW titles may use SWMIX or SW1.

Changed:

- SWMIX is no longer shown anywhere. Subwoofers show as SW1, SW2 and so on, and a combined subwoofer shows as SW1+SW2, also for ADY files that call it SW1, in the measurements ZIP and in Export to REW.
- The run log lists each subwoofer on its own line, SW1, SW2 and so on, in standard and directional bass: its initial trim, its final level, its distance and its polarity, each the value written to the ADY for that subwoofer (with standard bass, including its own trim and delay adjustments). The combined SW1+SW2 lines and the one-line list of subwoofer levels are gone.
- Subwoofers are ordered by the receiver's subwoofer outputs (the ADY's channel type) in every bass mode, not by name or by where they are listed in the ADY.
- A trim cut to the receiver's limits ("trim limited by hardware"), for a speaker or any subwoofer, is now a warning in the run log instead of an info line.

Fixed:

- ADY files that number their SWMIX entries (such as SWMIX1 or SWMIX4) can be exported, and their imported subwoofer measurements are no longer dropped.
- A combined subwoofer that is not listed first in the ADY is now read from the correct entry.
- The calibration summary no longer shows an extra SWMIX row when a Tactile Transducer is added.
- A single inverted subwoofer is now marked inverted in the report and in the ADY file name (_invSW1).
- The trim-limit warning no longer lists a Tactile Transducer as a subwoofer.
- Directional bass: an ADY that lists its subwoofers out of order (SW2 before SW1) no longer has their levels, distances and polarities written to each other's entries.
- Standard bass: numbered SWMIX ids (SWMIX3, SWMIX4), a MultEQ bug, are now corrected to SWMIX in the written ADY, as directional bass already did, and the run log again says so ("Subwoofer channel ID corrected: SWMIX4 → SWMIX").
- The run log no longer renames physical subwoofer 1 as the combined subwoofer (SW1 shown as SW1+SW2) in an ADY that calls its subwoofers SW1, SW2, and keeps the position numbers of REW measurement titles.

## v1.2.1 (2026-12-07)

Changed:

- The subwoofer's bass rise is now its bass fill itself: the subwoofer's Auto Target Curve is the system line raised by the fill, easing to nothing one octave above the subwoofers' high -6 dB point. It is a smooth step, so the change is rounded half an octave either side. The rise is no longer solved to a sub-weighted level or held at a cap.

Fixed:

- Export to REW now shows every result at the level PACE uses. REW ignores the level of an imported impulse whose samples go above 10, so averaged, equalized and final responses came in about 3 dB too loud and the LFE outputs lost their +10 dB. Results with large samples are now written at full scale, with their level in REW's data offset.
- Directional bass: on a 343 m/s receiver the combined subwoofer is now the subwoofers' vector average instead of their vector sum. On every receiver each subwoofer's trim now moves by the shift that brings the combined subwoofer's main listening position to its target, so the subwoofers play at the target level.

## v1.2.0 (2026-12-04)

Changed:

- The Auto Target Curve's system slope is now read over the speakers' bandwidth (low -3 dB point to high -6 dB point) instead of a fixed 200 Hz to 2 kHz.
- Above the room's transition (Schroeder) frequency each speaker pair's Auto Target Curve now follows that pair's own natural response, all the way up, including a speaker that rolls off early. The treble knee search is gone. Every channel's finished Auto Target Curve, subwoofer included, is then smoothed to 1/1 octave, and that smoothed curve is the one PACE levels, equalizes to and shows on Customize cards and Edit curve.
- The subwoofer's bass rise now starts at the sub's high -6 dB point and ends at its low -3 dB point.
- Sub alignment keeps choosing the delay and polarity with the best dip score.
- Crossover choice scores each candidate by the mean level of the combined speaker+subwoofer response from half the starting crossover up to twice that candidate. A higher crossover is picked only if it beats the current pick by (its crossover − the pick's) ÷ the starting crossover, as a percentage.
- Crossover override shows less text: the summary, per-speaker and chart heading lines and the pick note are gone.
- EQ magnitude calculations now use the prepared 1/48-octave response directly, without redundant smoothing or minimum-phase conversions.
- Magnitude EQ now accepts target curves directly and drops the unused impulse-target input path.
- Audyssey target curves stay at their native 1/48 grid through final-response previews.
- The speaker polarity check compares each speaker from its -3 dB low-frequency point to its -6 dB high-frequency point.
- Import from REW and Export to REW stay available. PACE no longer checks REW in the background; it asks REW only when you click one of them, and if REW's API server does not answer a message names the port it tried.
- The test suite is smaller and faster, and CI runs it once.

Fixed:

- The subwoofer delay search now tries every delay in its range, including the upper limit, which rounding could skip.
- IR peaks above 1.0 now retain their sample amplitudes and SPL offsets during DSP processing and REW export, preventing incorrect final levels.
- The LFE + Main receiver guidance for a tactile transducer on an ADY without a subwoofer now appears below the subwoofer output note.
- After a speaker polarity prompt, the run log no longer shows "Writing final ADY…" under Setup.
- Export to REW no longer stops at a target curve with a long title: REW shortened the name it gave the imported curve, so PACE could not find it. Every result is now added under its full title.
- When a speaker's measurements do not reach low, the chart starts higher; its target curve points below that are no longer piled up on the chart's left edge in Edit curve, and the Customize card's curve no longer turns up at that edge.

## v1.1.0 (2026-12-01)

New:

- PACE filtering now makes the Audyssey MultEQ app apply exactly PACE's filter.
- Audyssey filtering now works with measurements imported from REW.
- Before and after EQ adds Phase and Impulse views.
- Crossover override adds phase to its SPL chart.
- Five more Cirrus Logic receivers are recognised.

Changed:

- Every mic position starts at 75 dB.
- Trims follow each channel's target curve, PEQ and Dialogue Enhancer.
- Mic positions are averaged equally by magnitude.
- Auto Target Curves use one room slope and one bass fill.
- Target curves can now rise to +20 dB in the editor.
- Crossovers and subwoofer alignment are scored differently, so results can change.
- Speaker polarity detection is more closely based on each speaker's own response.
- PACE filtering .ady files no longer show measurement graphs in the MultEQ app.
- Calibration is faster.
- The run log is shorter.

Fixed:

- PEQ and Dialogue Enhancer level offsets no longer shift the predicted curves.
- Crossover search now reads the true equalized responses.
- Edited global target files now keep their level.
- You can no longer start a calibration while REW measurements are importing.

## v1.0.0 (2026-11-16)

Added:

- Setup's "Calibration engine" card is now "Advanced". It imports your own
  REW measurements when REW is open with its API on, and has a new Export ADY
  measurements (ZIP) button that saves the loaded ADY's impulse responses, one
  file per channel and mic position, ready to import into REW. The ZIP is made
  only when you press the button, so large ADYs load faster and the run log no
  longer lists a captured ZIP.
- Export to REW shows a progress bar while it works, with the step (clearing
  REW, then adding the results), how many measurements are done of the total,
  and the one being sent, so it no longer looks frozen.
- Tactile transducers: Customize can add one on each free subwoofer output
  of the receiver, including on systems without a subwoofer. Each starts
  with a flat curve of its own that you can edit, and is written into the
  ADY at 0 m with its curve's level moved into its trim. Tactile transducers
  are not measured or calibrated, and receiver outputs have no limiter, so
  start your tactile amp's gain low.
- Low and high shelf PEQ filters have a Q you can set. A shelf with no Q
  keeps the standard shelf shape (Q 0.707), so saved setups are unchanged.
- Speaker polarity check: after time alignment and leveling, PACE sums each
  speaker with every other speaker at the main listening position, as wired
  and inverted (each pair's excess phase sum over one octave either side of
  the two speakers' -3 dB points). If a speaker sums better inverted with more
  of them than as wired, PACE pauses and names it, and you choose Ignore (keep
  the measurements as they are, with a warning in the log) or Invert (PACE
  inverts every measurement of that speaker; swap its + and − wires to match).
  When the speakers split into two equal groups out of phase with each other
  (for example a stereo pair), PACE can't tell which group is wired in
  reverse, so it asks which group to invert. Inverted speakers are marked in
  the results and the report, listed in the run log, and added to the file
  name like inverted subs (for example _invC). Subwoofers keep their own
  polarity handling.

Changed:

- Your own REW measurements now work with standard-bass ADYs that have
  several subwoofers; PACE calibrates the combined sub as Audyssey does.
- ADY file names put the most important flags first: CLIP, then REW, then
  each inverted subwoofer and speaker, then the XO Override's crossovers,
  then the tactile transducers, with the date and time last (for example
  Room-CLIP-REW_invSW1_invC_XO-FLFR90-TR1-20261119-1030.ady). Names in the
  old order are still read correctly, so a renamed or re-run file never
  doubles or drops a flag.
- The REW calibration engine is removed. Calibration always runs on PACE's
  built-in engine. REW is still used for importing your own measurements and
  for exporting results.
- Progress, logs, the calibration log and diagnostics no longer mention REW
  during calibration, which runs entirely on PACE's built-in engine: the EQ
  step reads "Generating EQ filters", the calibration log says "Filtering:
  Built-in", and saved run logs drop the empty REW call totals.
- With no target curve loaded, PACE builds an Auto Target Curve (until now
  called the fitted default slope) from your measurements: one slope,
  averaged from every speaker's full-range response. Each speaker pair
  follows that slope up to the frequency where its own treble starts to
  fall, then follows the treble's own slope above it, with a rounded
  transition. The subwoofer adds a gentle bass rise sized by its own bass fill (how far
  its response sits above its smoothed baseline): more fill gives more bass
  lift, and none follows the slope. Customize, the logs, the report and the
  curves sent to REW all call it the Auto Target Curve. Customize draws the same curves
  the run uses, and shows them much faster because they are worked out
  straight from your measurements.
- Every target stays between +10 dB and -20 dB of its 200 Hz-2 kHz level,
  including any PEQ you add on top of it: an Auto Target Curve, a curve you load,
  or one you edit is held at those limits, and so is the target plus its
  PEQs. The subwoofer's bass rise stops when its 30-80 Hz level reaches
  +10 dB. A curve eases onto a limit over about half an octave instead of
  meeting it at a sharp corner, the same way the ADY correction does, so
  Customize, the curve editor and the target sent to REW all show the same
  smooth curve.
- A target curve's values between its points are read along log frequency in
  the run, the same way Customize draws them, so a custom target with few
  points no longer comes out differently from the preview. An edited curve
  levels off smoothly past its first and last dot.
- A target curve that goes past Audyssey's +10 dB boost or -20 dB cut limit
  eases into the limit instead of meeting it at a sharp corner. The ADY, the
  Customize cards and the charts all show the same rounded shape.
- EQ uses every mic position, while delays, levels, subwoofer delay and
  polarity, and the crossover choice come from the main listening position
  (MLP), as in beta 3.
- Custom XO, XO Override and the calibration search offer the same crossovers
  for your receiver. Custom XO includes 180 Hz and 70 Hz on receivers that
  support them, and no longer offers a crossover the receiver does not have.
- Calibration uses several CPU cores, so a run takes a fraction of the time.
  The roll-off, subwoofer bandwidth and EQ steps are also worked out from the
  magnitude alone and run faster. Speakers are unchanged; subwoofer bandwidth
  edges can move slightly, and target points can differ from beta 3 by up to
  about 0.1 dB.
- Every graph's dB scale fits what is drawn: the top and bottom each move out
  to the next 5 dB line on their own, so a curve no longer sits in a thin band
  of a zoomed-out chart.
- The averaged (AVG) curves after EQ carry the positions' real phase and
  timing and sit at the level of the positions they average. Export to REW
  sends the AVG responses with that arrival time (the subwoofer's AVG used to
  sit about 40 ms away from its MLP), along with the final and LFE outputs
  built from them. Levels and the calibration are unchanged.
- A stalled run says there has been no recent calibration activity and to
  check the calibration log before resetting.
- Dragging the global target curve now shapes each speaker's own curve like
  PEQ, and changes dragged on a speaker card stack on top in any order; loaded
  curves still replace it.

Fixed:

- Opening PACE in a second tab or window now asks whether to use PACE there,
  which closes the other tab, or keep the other tab. Only one tab can change
  PACE at a time, so two tabs no longer mix up the same run. While the other
  tab is calibrating, it stays in charge and the new tab can only be closed.
- Reloading the PACE tab keeps it in charge right away instead of sometimes
  asking which tab to use.
- Shut down PACE works again. Since only one tab may control PACE, the
  helper refused it (error 423) because the request did not say which tab
  sent it. Starting a run with a custom target curve had the same problem
  and works again too.
- With a custom target curve on only some channels, the calibration log
  says what the other speakers use: the global target curve by name, or the
  Auto Target Curve. It used to say they fell back to HYBRID.
- A run no longer fails with "The built-in engine cannot do this step yet:
  Arithmetic" when a subwoofer's target plus its PEQ goes past +10 dB. The
  PEQ held at the limit could not be added to a speaker for the crossover
  check; it now is.
- Internal clean-up: the built-in engine's leftover "hold" checks are gone.
  Every run already skipped them, so calibration results are unchanged.
- Measurements imported from REW that were made at 44.1 or 96 kHz now
  calibrate: PACE reads them from REW at 48 kHz, the rate every calibration
  step uses. Before, such a run stopped with "The built-in engine cannot do
  this step yet". 48 kHz measurements are read exactly as before.
- Tactile Transducer: the Add button stays on the section heading and each
  TR's remove button (×) on its own heading at any window width; only the
  explanations wrap. With no subwoofer output left, the note just says
  "Every subwoofer output is in use." The section heading drops its
  explanation line, and the Start calibration review lists each tactile
  transducer with its curve (or Flat).
- Customize cards now float above the page with a soft shadow, a lit top
  edge and a shaded bottom edge, and a little more room between them, so each
  card stands apart from the background.
- A calmer, more modern Customize screen: lighter chart labels and grid with a
  faint fill under each curve; sentence-case "Preview" and "PEQ" labels;
  Edit curve is now the filled main button beside a quieter Load curve; PEQ
  status turns amber only when over the filter limit; the repeated "Edit with
  Edit curve above" hint is gone; the sidebar's closing-tab note is quieter;
  and screens fade in when you switch steps (off with reduced motion).
- Import REW measurements shows a progress bar like Export to REW. A failed
  import now opens a dialog that names every REW measurement that doesn't
  match the ADY's channels and lists those channels. Imported measurements
  are dropped when you refresh the page, reset, start over or load another
  ADY, and "Use the ADY's measurements instead" is no longer offered with no
  ADY loaded.
- The calibration log shows each channel's auto-level offset after EQ again,
  for example "C   EQ filters generated | auto-level offset: 3.62dB ->
  6.21dB (+2.59dB)".
- The Audyssey filtering, Dialogue Enhancer and Avoid SW polarity inversion
  switches use PACE's colors, and the run summary marks added tactile
  transducers with their own icon.
- A crossover you choose in Custom XO is snapped to the receiver's nearest
  crossover by ratio, the same way the run snaps its own roll-offs. A value
  exactly between two crossovers (for example 135 Hz between 120 and 150 Hz)
  goes to the higher one.
- Before and after EQ: the chart's level range grows to fit the subwoofer's
  part of a speaker's predicted curve, so it no longer runs off the top of the
  chart.
- Back Dolby speakers (BDL/BDR, Dolby Enabled on the surround backs) are
  recognized: the layout counts them as heights, the room map shows them, and
  they get their own Customize card.
- Customize cards always label both ends of their dB scale; on narrower cards
  the bottom label used to be hidden.
- Edit curve keeps every dot you add. With more than 13 dots, reopening Edit
  curve used to redraw the curve with a dot every octave, losing your edit.
- PACE never turns Dynamic EQ on; turn it on in the AVR or the MultEQ app if you want it.
- The global target curve preview on Customize now draws the global PEQ
  filters as one "Global" PEQ line, as the speaker previews already did.
- The global card's Edit curve button is disabled while Auto Target Curves
  are loading, as on the speaker cards, and the global editor won't open
  until they are ready.
- A dragged global curve keeps its change (the delta) from when you save it.
  A later REW import or re-fit no longer changes it: the preview and the
  editor show the current Auto Target Curve plus your change, and saved
  setups keep it.
- Dragging over an uploaded global target curve file that is invalid now adds
  your edit on top of each speaker's own curve instead of a loaded file
  replacing every curve.
- Standard bass with several subwoofers: the summary and file name now tell you
  to invert every subwoofer, not only the first.
- XO Override now shows curves for speakers whose crossover range doesn't
  overlap the sub's (such as the top front speakers on some setups). It draws
  the kept crossover and redraws as you pick others, and the scorecard no
  longer says "Tried undefined–undefined Hz"; it says no crossover was in
  range of both the speaker and the sub.
- Reset session, Reset run, Start over and loading a different ADY now clear
  every Customize setting, including the global target curve, tactile
  transducers, PEQ filters and options.
- Reset run now stops the calibration in progress, so starting a new one no
  longer says a calibration is already running.

## v1.0.0 beta 3 (2026-11-12)

Changed:

- The live log, saved log, and calibration report share the same timeline.
  Setup, progress, warnings, and results stay available after a run finishes.
  Failed-run downloads include that timeline alongside helper diagnostics.
- Axis labels, legends, and chart controls use consistent sizes in Customize,
  Before/After EQ, and Crossover Override. Narrow charts keep the grid and
  show fewer labels to avoid overlap.
- Headings, cards, and controls use a tighter, more consistent scale across
  Setup, Customize, and Calibrate.
- Internal clean-up that removed about a quarter of the code without changing
  calibration results. Calibration steps and safety checks that could never
  run or never fail were removed, repeated code was merged, and the built-in
  data tables and automated checks take far less space.
- Crossover search stops early for both engines: PACE walks up from the starting crossover and keeps the current one as soon as the next step improves less than the previous step.
- The Crossover override section no longer has its own "View before/after EQ"
  button; the before/after EQ stays in the calibration results.
- In the before/after EQ chart, the Before EQ line is softer again so the
  after-EQ line stands out.
- The before/after EQ chart shows only the MLP's before and after curves (with
  the target and crossover) in its MLP view; the other positions' lines and
  the "Other positions" legend item are gone. The "Average" button is now
  "AVG", and the chart opens on AVG; MLP is one click away.
- The calibration log, on screen and in the saved and failed-run logs, is
  grouped by stage (Setup, Averaging, Crossovers, Timing, Filters, Output)
  with compact one-line entries and no blank lines inside a group. The long
  "****" banners are gone, and the saved file appears as one "Saved:" line.
- The "Mic positions" and "Other positions" toggles are gone; other mic
  positions are always drawn faintly, except in the before/after EQ MLP view.
- The Setup card is headed "Calibration engine" with two choices, "Built-in
  (no REW needed)" and "REW (needs REW open)". With the built-in engine
  chosen, REW's status, import and ZIP controls are hidden, and REW extras sit
  in the collapsed "Manual measurements REW (optional)" group.
- With the built-in engine, the Setup heading reads "Load your ADY", and
  status and step messages no longer mention REW.
- Export to REW sends every response that has phase as an impulse response,
  including responses after EQ, final curves (also at an applied crossover
  override) and filter curves, so REW shows their phase, group delay and
  spectrograms the way it does after a REW-engine run. Only magnitude-only
  data is still sent as a frequency response.

Fixed:

- The browser tab shows the PACE logo in Safari too, instead of "1".
- The AVG after-EQ curve (built-in engine, and Export to REW with a crossover
  override) is now the average of each position's speaker plus sub sum, so it
  no longer shows false cancellations around the crossover.
- The built-in engine's position averages now carry the same default 1/48
  smoothing as a REW-engine run. This corrects the subwoofer bandwidth (a sub
  whose low end tipped to 10 Hz now gets its real roll-off), and with it the
  sub delays and polarities, on sets with an infrasonic rise.
- With the built-in engine, "Settings for this run" no longer says
  "Measurements: Action required" once an ADY is loaded; it reads "From the
  ADY" with the measurement count. With the REW engine, "Action required" now
  says what is needed.
- Calibrate stays locked, and Start disabled, until Customize has finished
  loading the curves and default target curves.
- When a target curve goes past Audyssey's +10 dB (or -20 dB) limit, the
  Customize cards, the before/after EQ chart and the Crossover override chart
  now draw it limited, as the Edit curve dialog and the written ADY do. With
  Audyssey filtering on, the curve is drawn as it is, since it is not limited
  then.

Added:

- Before and after EQ shows the MLP and the average again, with the MLP and
  AVG buttons under the chart.
- A loading circle shows on the Customize cards and in the Edit curve dialog
  while their curves load, as on the Crossover override chart.
- PACE now calibrates with its own engine by default. It is several times
  faster and REW is not needed: load an ADY, customize and calibrate with REW
  closed. The REW engine is still available and works as before, apart from
  how crossovers are chosen.
- With the built-in engine, an optional Setup section "Manual measurements REW
  (optional)" can import the measurements REW holds, so a calibration from
  your own REW measurements no longer needs REW during the run. The section
  shows whether REW is reachable. The import takes only the measurements
  titled after the loaded ADY's channels and says how many others it left out,
  naming the first three. It still runs the other checks a calibration does
  (every channel measured, Audyssey filtering off, not several subs in
  standard bass); if one fails nothing is imported and PACE uses the ADY's
  measurements. The import button waits until an ADY is loaded, and asks you
  to import again after you load a different ADY. "Use the ADY's measurements
  instead" undoes an import.
- Built-in engine: speakers are time aligned on each speaker's first
  significant impulse peak, and the sub delay and polarity search is faster.
- Built-in engine: every mic position is kept. EQ uses a power average of the
  positions, and the before/after and crossover override charts draw the other
  positions faintly behind the main listening position, except in the
  before/after MLP view. Each channel's delay, level, polarity and EQ,
  including the sub's delay and polarity, apply to every position, so the
  other positions' curves show what they will get.
- Customize, before/after EQ and crossover override charts share one look: the
  main listening position, target, filters and crossover in front, other
  positions faintly behind, except in the before/after MLP view. The Customize
  Edit curve chart shows the main listening position (not the average) and has
  a smoothing menu.
- The crossover scorecard, the calibration report's crossover table and the
  run log explain the choice the same way for both engines, with "Change from
  previous (dB)" and "Change per octave (dB)" columns and the picked crossover
  marked "Picked".
- Customize default slopes now work without REW, and the live log and progress
  bar update during a built-in run.
- Built-in engine: after a calibration, Downloads and records has an "Export
  to REW" button. With REW open and its API server on, PACE clears REW's
  measurements (it asks first if REW holds any) and adds the same measurements
  a REW-engine run leaves in REW: the final MLP and average outputs, the LFE
  outputs, the filter curves and the target traces. It then tells you how many
  it sent; save them in REW if you want them. If a step fails, PACE says which
  one.
- After you apply an XO Override, before/after EQ draws the after-EQ curve at
  the new crossover, blending into the run's own curve above the crossover's
  range.
- Crossover override curves for crossovers the run did not score now work
  without REW.
- PACE remembers the engine choice in the browser and locks it during a run;
  the run log and diagnostics show "Calibration engine: …".
- Built-in engine: the REW Workspace row in Downloads and records reads "Not
  available for a built-in engine run", and saving all artifacts no longer
  fails on it.
- PACE has a logo: a "P" whose bowl is a response curve settling onto a flat
  target line. It shows in the browser tab, including in Safari (which
  showed "1" before), and no longer sits beside the PACE name in the sidebar.
- File names: the timestamp is always last. Inverted-sub and "-CLIP" keywords
  come before "-REW" and the timestamp. A calibration from REW measurements
  adds "-REW". Crossover override ADYs keep the optimized ADY's keywords and
  get their own timestamp.
- The run log has fewer blank lines.

## v1.0.0 beta 2 (2026-11-10)

Fixed:

- Standard bass with several subwoofers whose ADY numbers the sub entries (for
  example SWMIX4, SWMIX3, SWMIX4, SWMIX4 from some Denon receivers) no longer
  stops right after Calibrate.
- Standard bass with repeated sub names (SWMIX, SWMIX): the calibration now
  starts from the sub entry that holds the measurements.
- Very large ADYs (for example 16 mic positions, over 64 MB) could not be
  imported into REW or calibrated: PACE refused them with "Request body
  exceeds the allowed size". ADYs up to 16 positions on 19 channels now fit.
- Customize: the subwoofer card's Edit curve was blank (no measurements behind
  the curve) for standard bass ADYs that number their sub entries; it now
  draws the subwoofer measurements.
- The results table and calibration report show every subwoofer on its own
  row (Subwoofer 1, 2, 3, 4), with what was written for it.
- Your own REW measurements with more mic positions than the ADY can now be
  calibrated (they were blocked as "extra measurements"). Fewer positions
  already worked.
- Customize with your own REW measurements: the default curves are worked out
  from them, and Edit curve draws them behind the curve.
- A single surround back speaker is drawn behind the listener, and PACE no
  longer warns that its pair is missing.
- Crossover override: Collapse now always collapses the section, and
  collapsing or expanding it never undoes your crossover changes.

Changed:

- An ADY with several subwoofers in standard bass can't be used with your own
  REW measurements, because standard bass combines the subs into one channel.
  PACE says so before you start: measure again in directional bass, or import
  the ADY's own measurements.
- Crossover override: the toggle reads Expand / Collapse, and the "PACE picks"
  label beside it is gone (the Crossover list already stars PACE's pick).

Testing:

- Every test ADY's configuration (47 receivers and speaker layouts) is checked
  automatically on every change.
- Standard bass sets the subwoofers' starting levels just as directional bass
  does (the documentation said otherwise); this is now checked automatically.

## v1.0.0 beta 1 (2026-11-09)

- First public beta: one-click calibration from your ADY's measurements in REW,
  a target curve for every speaker with points and PEQ, Crossover Override,
  Dialogue Enhancer, standard and directional bass, multiple subs, and a run
  log and report with every calibration.
