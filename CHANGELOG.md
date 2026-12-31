# PACE changelog

What changed in each version of PACE, newest first.

## v2.2.1

New:

- Progress is a circle on each graph, with the percentage and the current step inside. It shows during a calibration, after an edit and after a filtering switch, and the graph stays in view behind it.
- Every card shows its target curve and counts its PEQ filters. "(modified)" marks a target curve that was edited.
- The Global card always shows the system slope and the transition frequency.
- PACE has its own icon on Windows and Mac, and Windows shows its version in the file's properties. On Linux, `add-to-apps-menu.sh` in the PACE folder adds PACE to your apps menu.

Changed:

- Crossover override is now called Crossovers. The crossovers are shown only there, no longer on the speaker cards.
- PACE picks crossovers by avoiding dips where the speaker and sub meet, so some picks can differ from 2.2.0.
- Speakers and subwoofers are timed from where their sound first rises, so distances can differ from 2.2.0.
- With several subwoofers, each one's trim and distance are on the one subwoofer card.
- Choosing a speaker or a smoothing in Crossovers keeps that drop-down selected. Click the chart to move the crossover.
- The empty space in the Global, speaker and Crossovers cards is gone.
- The Mac and Linux downloads are smaller.

Fixed:

- Switching between PACE filtering and Audyssey filtering after a calibration no longer makes you wait. PACE prepares both in the background.
- Trims are the same with PACE filtering and Audyssey filtering. With PACE filtering they can differ slightly from 2.2.0.
- With Audyssey filtering, crossovers now update after every PEQ and target curve edit.
- A target curve edited and put back with Audyssey filtering no longer leaves that speaker's PACE filtering EQ made for the edited curve.
- Export to REW with Audyssey filtering on now sends each speaker's measured response and the target curve Audyssey will follow. It used to send the PACE filtering results.
- Export to REW after switching Avoid SW polarity inversion, a speaker's polarity or Dialogue Enhancer now sends the final curves of the switched calibration. It used to send the ones from before the switch.
- The log in the saved report no longer lists the settings from before your changes, such as Dialogue Enhancer off when you turned it on later. The report's Options show the settings of your ADY.

## v2.2.0

New:

- Every speaker has its own card, left and right too, with its own target curve and PEQ.
- Sync on a speaker's card edits speakers together. The front three, the other ear-level speakers and the heights start synced.
- After a PEQ or curve edit, the crossovers and their charts update by themselves.
- A configuration also keeps the crossovers you set in Crossover override and the speakers you inverted.

Changed:

- Auto Target Curves, crossovers and EQ are worked out better, so results can differ from 2.1.0.
- Calibration takes about half the time.
- The cards fill in as soon as the engine has each result, and an open PACE page does no work while nothing changes.
- Crossover override is simpler, with one line of each kind for a left and right pair.
- Removing a tactile transducer asks first.
- The left pane matches the rest of the page, with larger text and more room around it.
- Setup and Tactile Transducer use the same cards as the other pages.
- PACE has a new icon, also shown beside its name.
- Pages start with their cards, without a heading that repeats the left pane, and cards no longer move under the pointer.
- Each global option has a short explanation under it.
- Explanations are on the page instead of in tooltips, and a number shows only its unit.
- Reset setup to defaults asks first.
- The transition line on a speaker's card is quieter, so the After curve stands out.
- Text in buttons is larger.
- Export to REW smooths the responses to 1/6 octave in REW. Filters and target curves stay as they are.
- Downloads shows a loading circle while your latest change goes into the ADY.
- With directional subs, Global shows each sub on its own.

Fixed:

- When an import from REW fails after an earlier one worked, PACE calibrates again from the ADY's measurements.
- The page no longer shows Failed for a moment when a calibration finishes.
- PACE finds REW again when REW is running.
- An import from REW takes each measurement's mic position from its name, in whatever order REW lists them.
- Edit curve: the curve straightens as you remove dots, also after moving the bass or treble grip.
- Raising or lowering part of a target no longer moves the rest of the response.
- Dragging a loaded global curve now also reaches the speakers and subs with a curve of their own, and keeps the loaded file's detail.
- A curve loaded on one side of a pair no longer changes the other side.
- Crossovers you set stay in the ADY when you switch an option afterwards.
- With several subs in standard bass, each sub shows its own trim and distance.
- When the receiver has no free output for a tactile transducer, its step is grayed out and says why.
- Tactile transducers on a system without a subwoofer are written the way the receiver expects.
- Sub cards keep showing the bass fill after an edit.
- Progress bars move steadily to the end without jumping back, and loading circles run until the work is done.
- A file PACE can't use is refused with a plain reason, and a bad ADY no longer clears the one that is loaded.
- If calibrating again fails, your earlier results stay available.
- Sub measurements are drawn all the way, not only up to 320 Hz.
- Edit curve, Crossover override and the calibration summary fit narrow windows and phones.
- Numbers run smoothly while you hold an arrow button or an arrow key.
- If a crossover change fails, Downloads says so instead of offering an ADY without it.

## v2.1.0

New:

- PACE is now one small program. Node.js is no longer needed, and no terminal window opens.
- Tactile transducers have a trim and a distance.
- Speaker cards show the transition frequency, and sub cards show the bass fill.

Changed:

- Auto Target Curves, bass fill and EQ are improved, so results can differ from 2.0.0.
- Changing a target curve or PEQ after a run no longer starts a new calibration.
- The calibration report is shorter and has a dark theme.
- Cards, dialogs and charts are tidier.

Fixed:

- The cards, the report and the downloads always match your latest edits.
- A PEQ change during a calibration no longer starts it again.
- PACE no longer freezes when REW stops answering.
- PACE says why when it can't start, for example from inside its zip file.
- Error messages are in plain words.

## v2.0.0

New:

- A new layout: Setup, Global, Speakers, Subwoofers, Tactile Transducers, Crossovers and Downloads.
- Calibration starts by itself when you load an ADY.
- Live edits: change curves, PEQ and options after a run and see the result right away, with no new run.
- One Download ADY button that always includes your latest edits.
- Edit curve: right-click a dot to type its values, and drag the round grips to raise or lower the bass or treble.
- Drag the crossover line to try another crossover.
- PEQ filters can be switched off without deleting them.
- Each sub has its own card.

Changed:

- Target curves are smoother in the treble.
- One clearer chart per speaker, with colorblind-friendly colors.
- Calibration is faster and uses less memory.

Fixed:

- Calibration no longer stops on some receivers when a speaker's crossover is high.
- Every sub shows its own trim.
- Edit curve no longer counts a speaker's PEQ twice.

## v1.3.0

Changed:

- EQ balances cuts and boosts better, so results can differ from 1.2.3.
- The before and after chart also shows the EQ filter.

Fixed:

- Downloaded files are named after the final ADY.

## v1.2.3

Changed:

- Your PEQ and Dialogue Enhancer now show in the target curve in the MultEQ app.
- Crossovers, sub alignment and EQ are improved, so results can differ from 1.2.2.
- Error messages say what went wrong.
- The run log shows the time on every line.

Fixed:

- Treble is no longer boosted on speakers with uneven treble, such as heights.
- The run log no longer clears when you answer the speaker polarity question.

## v1.2.2

New:

- With several subs in standard bass, you can import REW measurements of each sub on its own.

Changed:

- Subs are always shown as SW1, SW2 and so on, each with its own level, distance and polarity.
- PACE warns you when a trim reaches the receiver's limit.

Fixed:

- With several subs, levels, distances and polarities always go to the right sub.
- An inverted single sub is marked in the report and the file name.
- The calibration summary no longer shows an extra sub row with a tactile transducer.

## v1.2.1

Changed:

- The Auto Target Curve's bass rise is smoother.

Fixed:

- Export to REW shows every result at the right level.
- In directional bass, subs play at the target level.

## v1.2.0

Changed:

- Auto Target Curves follow each speaker's own treble.
- Crossover and sub alignment choices are improved, so results can differ from 1.1.0.
- Crossover override shows less text.

Fixed:

- Final levels are right for very loud measurements.
- Export to REW no longer stops at a target curve with a long name.
- Charts draw correctly for speakers whose measurements don't reach low.

## v1.1.0

New:

- The MultEQ app applies exactly PACE's filter.
- Audyssey filtering works with measurements imported from REW.
- Before and after EQ has Phase and Impulse views.
- Crossover override shows phase.
- Five more Cirrus Logic receivers are recognized.

Changed:

- Trims follow each channel's target curve, PEQ and Dialogue Enhancer.
- Target curves can rise to +20 dB in the editor.
- Crossovers, sub alignment and Auto Target Curves are improved, so results can differ from 1.0.0.
- PACE filtering ADYs no longer show measurement graphs in the MultEQ app.
- Calibration is faster, and the run log is shorter.

Fixed:

- Edited global target curves keep their level.
- The predicted curves no longer shift with PEQ or Dialogue Enhancer.
- You can't start a calibration while REW measurements are importing.

## v1.0.0

New:

- Calibration runs entirely in PACE. REW is only needed to import your own measurements or export results.
- Auto Target Curves: with no curve loaded, PACE makes one from your measurements.
- Tactile transducers can be added on free subwoofer outputs.
- Speaker polarity check: PACE names a speaker that may be wired in reverse and lets you invert it.
- The ADY's measurements can be saved as a ZIP for REW.
- Shelf PEQ filters have a Q.
- Export to REW and Import REW measurements show their progress.

Changed:

- Your own REW measurements work with several subs in standard bass.
- Calibration is much faster.
- Charts scale to fit their curves.
- File names list the important details first and the date last.
- Dragging the global target curve shapes every speaker's own curve.

Fixed:

- Opening PACE in a second tab asks which tab to use.
- REW measurements made at 44.1 or 96 kHz can be calibrated.
- Shut down PACE works again.
- Edit curve keeps every dot you add.
- Back Dolby speakers are recognized.
- Resetting or loading a different ADY clears every customization.
- PACE never turns Dynamic EQ on.

## v1.0.0 beta 3

New:

- PACE calibrates with its own engine by default. It is several times faster, and REW is not needed.
- Your own REW measurements can be imported before a run.
- Results can be exported to REW after a run.
- Before and after EQ has MLP and average views.
- PACE has a logo.

Changed:

- Charts, headings and cards have a consistent look.
- The calibration log is shorter and grouped by stage.
- The log stays available after a run.

Fixed:

- The sub's range is detected correctly on more systems.
- Charts show the curve limits that are written to the ADY.
- Calibrate stays locked until the curves are loaded.

## v1.0.0 beta 2

Changed:

- Crossover override has one Expand / Collapse button.

Fixed:

- Calibration no longer stops with some ADYs that have several subs.
- Very large ADYs can be loaded.
- The sub's Edit curve shows its measurements.
- The results list every sub.
- Your own REW measurements can have more mic positions than the ADY.
- Collapsing Crossover override never undoes your changes.

## v1.0.0 beta 1

- First public beta: one-click calibration from your ADY, a target curve and PEQ for every speaker, Crossover override, Dialogue Enhancer, standard and directional bass, multiple subs, and a report with every calibration.
