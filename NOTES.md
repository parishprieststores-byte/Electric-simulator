# Electric Simulator - project notes
## Milestones
- Stage A-C: components library (22 parts), undo/redo, canvas bounds
- Stage D: Circuit Lab upgrade on the Circuit Laboratory (polarity marks, open-terminal rings, current-flow animation on wires, Lab calculations panel, series/parallel detection)
## Known issues / limits
- Current flow dashes show only on wires that end alone on a two-terminal part; wires between two branch points show none
- With an AC source, flow dashes show current magnitude, not direction
- Series/parallel detection covers resistors and bulbs only
- Not yet tested on a real phone
## Decisions
- Flow dashes are driven from script (not CSS) because the workbench repaints every frame; they stop with Settings > motion off or reduced-motion
