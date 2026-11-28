---
name: cadbuildr-hydraulics
description: Hydraulic fluid power with cadbuildr.hydraulics — SAE J1926 ORB / ISO 6149 / ISO 1179 BSPP / NPTF ports cut into any part, ISO 8434-1 24° cone (L/S), SAE J1453 ORFS and SAE J514 JIC tube fittings (straight, stud, elbow, tee, bulkhead; nuts, cutting rings, sleeves), EN 10305-4 tube (straight or bent along a route, Barlow rating), EN 853 / EN 857 / SAE J517 hose assemblies, ISO 6020-2 tie-rod cylinders (MP1/MP3/ME5/MS2) and ISO 6022 envelopes with a sliding rod, ISO 4401 CETOP 03/05/07/08 subplates, manifolds and valve keep-outs, SAE J744 pumps, IEC B5 motors, bell housings, reservoirs, filters; pressure / velocity / bend-radius / buckling checks.
---

# cadbuildr-hydraulics

Use it for oil hydraulics: ports, fittings, tube, hose, cylinders, valves on
manifolds and the power unit. Never draw a port as a plain hole or a fitting as
a hex prism, never guess a thread, a cone or a CETOP pattern: the library has the
standard dimensions and typed interfaces that refuse mismatches. Needs
`cadbuildr-foundation`, `cadbuildr-stdlib`.

```python
from cadbuildr.foundation import Assembly, show
from cadbuildr.hydraulics import ISO6020Cylinder, TubeFitting, BentTube, ManifoldBlock, SolenoidValveEnvelope

asm = Assembly()
man = ManifoldBlock("03", stations=2, port_type="BSPP")           # CETOP 03, G1/4 ports
asm.ground(man)
asm.connect(SolenoidValveEnvelope("03", 2).interface("face"), man.interface("seat_1"))
fit = TubeFitting("24DEG", "L10", "stud", "BSPP")                 # GE10L x G1/4
asm.connect(fit.interface("stud"), man.interface("port_A1"))      # ORB / ISO 6149 studs are refused
tube = BentTube(10, 1.5, [(0, 0, 0), (0, 0, 120), (200, 0, 120)], system_pressure_bar=160, flow_lpm=8, line="pressure")
asm.connect(tube.interface("a"), fit.interface("a"))
print([i["message"] for i in asm.check() if i["code"].startswith("hydraulics")])
show(asm)
```

## Recipes

- **Port in your own block**: subclass `HydraulicPart` (from `cadbuildr.hydraulics._geom`) or use
  any of its parts, then `cut_port(part, "p1", pos, normal, "ISO6149", "M18x1.5")`. The anchor
  sits on the spot face; the interface is `HydraulicPort`. Sizes: `port_sizes("ORB")`.
- **Fittings**: `TubeFittingBody(system, size, shape, stud, stud_size)`; systems `24DEG`
  (`L6`..`L42`, `S6`..`S38`), `ORFS` (-4..-24), `JIC` (-4..-32). `TubeFitting(...)` adds the
  nut + cutting ring / sleeve (+ ORFS O-ring); `open_ends="a"` leaves the male end for a hose
  swivel. Default stud per size: `stud_for(system, size, port_type)` (ISO 8434-1 Table 1).
- **Tube**: `HydraulicTube(od, wall, length)` / `BentTube(od, wall, points, bend_radius)`.
  When the route is in your assembly frame, pass `a_x=` = the socket's x axis (see
  `demos.world_pose(asm, part, anchor, with_x=True)`) so `connect` keeps the route in place.
  `tube_rating(od, wall, grade)` is DIN 2413 Barlow.
- **Hose**: `HoseAssembly(hose, dash, system, size, points, bend_radius, system_pressure_bar,
  safety, flow_lpm, line)`; `points` run between the two hose ends inside the ferrules.
  `__checks__`: bend radius, rating, velocity.
- **Cylinder**: `ISO6020Cylinder(bore, rod, stroke, stroke_position, mounting)`; interfaces
  `rod_end`, `port_cap`, `port_head` (BSPP EE), `pin` (MP1/MP3) or `mount` (ME5/MS2).
  `forces` = push / pull; buckling via `rod_end="pivot" | "free" | "guided"`.
- **Valves**: `ManifoldBlock(size, stations, port_type)` exposes `seat_1..n`, `port_P`,
  `port_T`, `port_A<k>`, `port_B<k>`; `Subplate`; `cut_iso4401_seat` for your own block.
- **Power unit**: `BellHousing(motor_frame, sae)` joins `ElectricMotorEnvelope(frame)` (IEC B5)
  and `GearPumpEnvelope(sae, displacement_cc)` (SAE J744); `ReservoirTank` seats them.
  Full example: `HydraulicPowerUnit`.

## Checks (`__checks__`, collected by `check()` / `show_dag(...)["checks"]`)

`hydraulics.pressure_rating`, `hydraulics.velocity` (suction 1.2, return 3, pressure 5 m/s),
`hydraulics.bend_radius`, `hydraulics.buckling`, `hydraulics.cylinder_pressure` (160 bar
ISO 6020-2, 250 bar ISO 6022).

## Errors

`UnknownSize` (lists valid sizes), `PortMismatch`, `TubeSizeMismatch`, `RoutingError`,
`StrokeError`, `BucklingError`, `PressureRatingError`; `connect` raises
`IncompatibleInterfaces` for a wrong port type / thread / system / size.
