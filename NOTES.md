# Electric Simulator - project notes
## Milestones
- Stage A-C: components library (22 parts), undo/redo, canvas bounds
- Stage D: Circuit Laboratory upgrade (polarity marks, open-terminal rings, current-flow animation, Lab calculations panel); Workbench renamed Circuit Laboratory
- House Wiring Stage A: lighting circuits (Mission 1 one lamp/one switch, Mission 2 two-way staircase, Free build), distribution board with main switch and MCB, live fault detection, XP on pass
- House Wiring fix 1: wires could not be drawn by finger on phones (page scrolled instead of drawing); added touch-action:none to the House Wiring plan, service worker cache bumped to v6
- House Wiring fix 2: wire drawing refused only while the supply was ON (late toast); now refused at drag start with a clear message, drops snap to the nearest terminal within 26 plan units, snap target ring shown; service worker cache v7
- House Wiring Stage 1 (realism + declutter): one-row mode selectors; collapsed brief; compact colour swatches with Delete wire; plan first on screen; Board and faults bottom sheet (Close, scrim, Escape, system Back, focus trap); realistic consumer unit with levers, wall plates, bulbs with glow; 8 unit terminals; cache v8
## To do
- House Wiring Stage 2 (was Stage B): sockets, cooker circuit, full board (RCD, MCBs, neutral and earth bars, earthing)
- House Wiring Stage 3 (was Stage C): test instruments (continuity, insulation, loop impedance, RCD time), fault-finding missions, polish
## Known issues / limits
- Circuit Laboratory: flow dashes only on wires ending alone on a two-terminal part; AC shows magnitude, not direction
- House Wiring: simplified 230 V teaching model, one lighting circuit, thermal trip time is compressed; not a design tool
- Not yet tested on a real phone (fix 1 verified only in a headless touch-emulated browser)
- Because the plan does not scroll the page, swipe on the areas around it to scroll
- House Wiring terminals are small on a phone (about 26 px across); a larger-target pass is a candidate improvement
- Not yet tested on a real phone: Stage 1 layout, sheet, Back gesture
- Switching theme while the sheet is open leaves one extra history entry (Back then re-renders the screen and isolates the supply)
- Mode selector shows the full names on a wrapped line ("Circuit Laboratory" wraps to two lines)
## Decisions
- 230 V / 50 Hz, IEC colours (brown/black/grey live, blue neutral, green-yellow earth)
- House Wiring lives in index.html (third segment beside Missions and Circuit Laboratory, plus a Home card); progress key electric-simulator.house.v1
- Flow dashes are script-driven because the Circuit Laboratory repaints every frame
