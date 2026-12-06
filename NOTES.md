# Electric Simulator notes
Structure: js/core (store, router, theme, dialogs, icons), js/engine (MNA DC solver), js/missions (content + measure), js/draw (SVG schematic), js/screens (views), js/main (shell).
Add missions by appending to MISSIONS in js/missions.js (kind series|parallel). Bump CACHE in sw.js on every release.
Not in v1: free-build editor, switches, AC/transients, sound.
Known issues: none verified on real devices yet.
