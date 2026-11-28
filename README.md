# cadbuildr-hydraulics

## Summary

Hydraulic fluid power for CADbuildr: SAE J1926 / ISO 6149 / ISO 1179 / NPTF ports, ISO 8434-1
24° cone, ORFS and JIC tube fittings, EN 10305-4 tube and EN 853 / SAE J517 hose assemblies,
ISO 6020-2 / ISO 6022 cylinders, ISO 4401 (CETOP) manifolds and valve keep-outs, power-unit
pieces, with pressure, flow-velocity, bend-radius and buckling checks.

## Contents

`import cadbuildr.hydraulics` (library id `hydraulics`). Dimensions come from the standards and
public datasheets cited in `tables.py`; what a standard does not give is listed as `Estimated`.
Every part that mates carries a typed interface, so a circuit is assembled with `connect`.

- **Ports** (`ports.py`): `cut_port` machines SAE J1926-1 ORB (spot face *F*, O-ring
  counterbore *D x E* at 12/15°), ISO 6149-1 (d2, d5 x L1 at Z), ISO 1179-1 BSPP (d3 recess,
  type N / W spot face) and NPTF (1:16 taper bore) ports into any part, with a cosmetic thread
  and a `HydraulicPort` (port type, thread, pressure rating). `PortBlock`, `ORing` (AS568 -9xx /
  -0xx, ISO 6149 rings).
- **Tube fittings** (`fittings.py`): `TubeFittingBody` (straight, stud/GE, elbow, tee, bulkhead)
  with real 24° cone + tube stop (ISO 8434-1 L/S), ORFS seal face + O-ring groove (SAE J1453 /
  ISO 8434-3) or 37° flare nose (SAE J514); `TubeNut`, `CuttingRing`, `ORFSSleeve`, `JICSleeve`,
  `BulkheadLockNut`; `TubeFitting` (made up by `connect`). Stud ends only fit the matching port.
- **Tube and hose** (`lines.py`): `HydraulicTube`, `BentTube` (one bent tube along a polyline,
  bends tangent to the legs), rated by the Barlow formula (DIN 2413); `Hose`, `HoseStem`,
  `HoseFitting`, `HoseAssembly` for 1SN / 2SN (EN 853), 2SC (EN 857), 100R1AT / R2AT / R12
  (SAE J517) with bend-radius, pressure and velocity checks.
- **Cylinders** (`cylinders.py`): `ISO6020Cylinder` (bores 25–200, rods per ISO 6020-2, MP1 /
  MP3 / ME5 / MS2, BSPP EE ports, tie rods and nuts, rod on a slider joint) and
  `ISO6022CylinderEnvelope`; force (push / pull) and buckling (Euler / Tetmajer) checks.
- **Valves and manifolds** (`valves.py`): `cut_iso4401_seat` (sizes 03 / 05 / 07 / 08: ports, tapped
  bolts, pins), `Subplate`, `ManifoldBlock` (multi-station, cross-drilled galleries),
  `SolenoidValveEnvelope`.
- **Power unit** (`power.py`): `ReservoirTank`, `GearPumpEnvelope` (SAE J744 A / B two-bolt
  flange), `ElectricMotorEnvelope` (IEC B5 FF165 / FF215 / FF265), `BellHousing`,
  `CouplingEnvelope`, `SuctionStrainerEnvelope`, `ReturnFilterEnvelope`.
- **Calculators** (`calc.py`): `tube_rating`, `flow_velocity`, `cylinder_force`,
  `buckling_check`, `pressure_issue`, `velocity_issue`.
- **Demo**: `HydraulicPowerUnit`, a 40 l power unit with a CETOP 03 manifold driving an ISO
  6020-2 cylinder through 24° cone tube and a 2SN hose.

```python
from cadbuildr.foundation import Assembly, show
from cadbuildr.hydraulics import ISO6020Cylinder, TubeFitting, BentTube

asm = Assembly()
cyl = ISO6020Cylinder(bore=50, rod=28, stroke=200, mounting="MP1", pressure_bar=160)
asm.ground(cyl)
fit = TubeFitting("24DEG", "L12", "stud", "BSPP", "1/2")          # GE12L x G1/2 into the EE port
asm.connect(fit.interface("stud"), cyl.interface("port_cap"))
tube = BentTube(12, 1.5, [(0, 0, 0), (0, 0, 200), (250, 0, 200)])
asm.connect(tube.interface("a"), fit.interface("a"))
print(cyl.forces["push_n"], [i["message"] for i in asm.check() if i["severity"] == "error"])
show(asm)
```

```bash
python -m cadbuildr.foundation.library manifest cadbuildr.hydraulics
echo '{"item": "hydraulics:ManifoldBlock", "inputs": {"size": "03", "stations": 3}}' | python -m cadbuildr.foundation.library eval
```

Agent recipes: [`SKILL.md`](SKILL.md) (mirror: `threepointo/skills/libraries/cadbuildr_hydraulics.md`).
Content plan: `docs/specs/plan_library-content_00003/packages/hydraulics.md`.

### Simplifications

- Threads are cosmetic (major / minor diameters right, no helix); the hydraulic threads are
  UN / BSPP / NPTF forms the kernel thread op does not cover.
- 24° cutting rings have no internal cutting edges; the DKO O-ring on hose stems is not modelled;
  the JIC flare is merged into its sleeve; hose fittings are stem + ferrule in one solid.
- Hoses follow lines and arcs (no sag / free-form spline); routes are polylines.
- Cylinder gland seals, cushions and piston seals are not modelled; head / cap lengths, tie-rod
  pitch TG and MS2 lugs are catalogue estimates.
- Gallery and port cross-drillings overlap, so manifold / subplate / cylinder end volumes are
  approximate; ISO 4401 size 08 pilot / pin positions come from vendor drawings.

## Tags

cad, python, library, hydraulics, fluid-power, iso-8434, iso-6149, sae-j1926, iso-6020, iso-4401, cetop

## Status

yellow

## Guidelines

- Every dimension comes from a cited table in `tables.py`; gaps are listed as `Estimated`.
- Place parts with `ground` / `connect` through interfaces; the rod moves only by its slider.
- Keep-outs that are not modelled mechanisms are named `...Envelope`.
- Threads are cosmetic with correct major / minor diameters, recorded in `part.threads`.
- Fail loudly with named errors (`UnknownSize`, `PortMismatch`, `RoutingError`, `StrokeError`, ...).
- No vendor CAD files or drawings; dimensions only, cited.

## Dependencies

PyPI: `cadbuildr-foundation` (configurables, interfaces, joints, checks) and `cadbuildr-stdlib`
(BSP / NPT thread tables, AS568 O-rings and face-seal glands).

### Upstream

- (none)

### Downstream

- (none)
