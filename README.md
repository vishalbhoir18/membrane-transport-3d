# Membrane Transport in 3D

Interactive 3D and augmented-reality (AR) models that accompany the lecture notes and animations on **membrane transport** for undergraduate microbiology.

**Open the viewer:** https://vishalbhoir18.github.io/membrane-transport-3d/

| # | Model | Syllabus topic | Direct link |
|---|---|---|---|
| 1 | Aquaporin Z tetramer, *E. coli* (PDB 1RC2) | Diffusion through membranes: water channels | [#aqpz](https://vishalbhoir18.github.io/membrane-transport-3d/#aqpz) |
| 2 | KcsA K⁺ channel with K⁺ in the filter (PDB 1K4C) | Diffusion of ions: ion channels | [#kcsa](https://vishalbhoir18.github.io/membrane-transport-3d/#kcsa) |
| 3 | MscL mechanosensitive channel (PDB 2OAR) | Mechano-gated channels | [#mscl](https://vishalbhoir18.github.io/membrane-transport-3d/#mscl) |
| 4 | LacY lactose permease with TDG (PDB 1PV7) | Active transport: H⁺ symport | [#lacy](https://vishalbhoir18.github.io/membrane-transport-3d/#lacy) |
| 5 | Na⁺/K⁺-ATPase, E1 state with 3 Na⁺ (PDB 3WGU) | ATPases and transport | [#nak-atpase](https://vishalbhoir18.github.io/membrane-transport-3d/#nak-atpase) |
| 6 | Maltose transporter MalFGK₂ with MalE (PDB 2R6G) | Shock-sensitive system: the binding protein | [#maltose](https://vishalbhoir18.github.io/membrane-transport-3d/#maltose) |
| 7 | Enzyme I (N-terminal domain) with HPr (PDB 3EZA) | Phosphotransferase system | [#ei-hpr](https://vishalbhoir18.github.io/membrane-transport-3d/#ei-hpr) |
| 8 | IIA<sup>Glc</sup> with HPr (PDB 1GGR) | Phosphotransferase system | [#iia-hpr](https://vishalbhoir18.github.io/membrane-transport-3d/#iia-hpr) |

Each model also has a QR code in [`qr/`](qr) that opens its direct link; [`qr/site.png`](qr/site.png) opens the whole viewer.

## Using the models

- **Computer:** drag to rotate, scroll to zoom, click a numbered pin to read its label.
- **Android (Chrome):** tap *View in your room* to place the model on a table with Google Scene Viewer.
- **iPhone / iPad (Safari):** tap *View in your room* to open AR Quick Look (uses the `.usdz` files).
- **Offline:** the `.glb` files in [`models/`](models) open in any glTF viewer, such as Windows 3D Viewer or Blender.

Scale: 1 nm in the protein is 4 cm in the model, so a model stands 20–60 cm tall on a desk. Membrane proteins sit in a pale disc that marks the hydrophobic core of the bilayer, with the outside of the cell at the top.

## Credits

Built in Blender with the Molecular Nodes add-on and shown with Google's `<model-viewer>`. Protein structures are from the RCSB Protein Data Bank (membrane orientations from OPM): 1RC2, 1K4C, 2OAR, 1PV7, 3WGU, 2R6G, 3EZA and 1GGR.

Vishal Bhoir · notes, animations and more: https://linktr.ee/thebioway
