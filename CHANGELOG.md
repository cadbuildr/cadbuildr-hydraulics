# Changelog

## 0.1.0 — 2026-11-28

First release (developed in the CADbuildr monorepo, `py/packages/cadbuildr/hydraulics`).

- Ports: SAE J1926-1 / ISO 11926-1 ORB, ISO 6149-1, ISO 1179-1 BSPP and NPTF ports cut into
  any part (spot face, O-ring counterbore, cosmetic thread, drill point, passage) with a
  `HydraulicPort` interface; port test block; AS568 / ISO 6149 O-rings.
- Tube fittings: ISO 8434-1 24° cone L / S series, SAE J1453 ORFS, SAE J514 JIC bodies
  (straight, stud, elbow, tee, bulkhead), nuts, cutting rings, ORFS / JIC sleeves, bulkhead lock
  nuts, made-up fittings; stud ends refuse ports of another standard or thread.
- Tube and hose: EN 10305-4 straight and routed tubes rated by DIN 2413 Barlow; EN 853 /
  EN 857 / SAE J517 hoses, crimp stems, hose fittings and hose assemblies; bend-radius,
  pressure and velocity checks.
- Cylinders: ISO 6020-2 tie-rod cylinders (25–200, MP1 / MP3 / ME5 / MS2) with the rod on a
  slider joint; ISO 6022 mill-type envelope; force and buckling checks.
- ISO 4401 sizes 03 / 05 / 07 / 08 mounting surfaces, subplates, multi-station manifolds with
  drilled galleries, solenoid valve keep-outs.
- Power unit: reservoir, SAE J744 gear pump, IEC B5 motor, bell housing, coupling, suction
  strainer and return filter envelopes.
- Demo: `HydraulicPowerUnit`.
