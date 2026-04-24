# Studio Apartment — FreeCAD BIM Base Plan

3D BIM base plan for a ~20 m² studio apartment with sloped ceiling,
mezzanine bedroom, and estrade workspace.

## Dimensions

| Element | Value |
|---|---|
| Floor plan | 448 × 465 cm (≈ 20.8 m²) |
| Ceiling (tall side, left) | 443 cm |
| Ceiling (short side, right) | 268 cm |
| Flat ceiling zone | 164 cm from left wall |
| Mezzanine platform | 230 cm above floor |
| Estrade | 50 cm high, 300 × 130 cm |

## Layout

```
┌─────────────────────────────────────────────┐
│ Back wall  (window, estrade, desk, storage) │
│                                             │
│   main living / circulation area            │
│                                             │
│ ┌──────────┐                                │
│ │ Bathroom │  Door    Kitchen ──────────────│
│ │ (mezz ↑) │                                │
└─┴──────────┴────────────────────────────────┘
```

- **Back wall**: high window with Velux above, estrade + desk below, storage shelves left of window, AC unit, sconces
- **Front wall**: entry door + full kitchen (counter, fridge, cabinets, microwave)
- **Front-left corner**: enclosed bathroom (shower, WC, sink, washing machine)
- **Above bathroom**: mezzanine with bed, accessed by ladder
- **Sloped ceiling**: Velux skylight

## How to Run

1. Open **FreeCAD** (0.21+)
2. **Macro → Execute Macro…** → select `studio_apartment.FCMacro`
3. The BIM model opens in isometric view with all elements labeled

## BIM Features

- Arch Walls, Structures (Slabs, Columns), Windows, Doors, Equipment
- IFC classification on all elements
- Site → Building → Floor hierarchy
- Ready for IFC export

## Customisation

All dimensions are constants at the top of the macro — edit and re-run.
