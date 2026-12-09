# Electric Simulator - project notes
## Milestones
- Stage A-C: components library (22 parts), undo/redo, canvas bounds
- Stage D: Circuit Laboratory upgrade (polarity marks, open-terminal rings, current-flow animation, Lab calculations panel); Workbench renamed Circuit Laboratory
- House Wiring Stage A: lighting circuits (Mission 1 one lamp/one switch, Mission 2 two-way staircase, Free build), distribution board with main switch and MCB, live fault detection, XP on pass
## To do
- House Wiring Stage B: sockets, cooker circuit, full board (RCD, MCBs, neutral and earth bars, earthing)
- House Wiring Stage C: test instruments (continuity, insulation, loop impedance, RCD time), fault-finding missions, polish
## Known issues / limits
- Circuit Laboratory: flow dashes only on wires ending alone on a two-terminal part; AC shows magnitude, not direction
- House Wiring: simplified 230 V teaching model, one lighting circuit, thermal trip time is compressed; not a design tool
- On a short phone screen the wiring plan sits below the first screen and needs one scroll
- Not yet tested on a real phone
## Decisions
- 230 V / 50 Hz, IEC colours (brown/black/grey live, blue neutral, green-yellow earth)
- House Wiring lives in index.html (third segment beside Missions and Circuit Laboratory, plus a Home card); progress key electric-simulator.house.v1
- Flow dashes are script-driven because the Circuit Laboratory repaints every frame
