# Finite element analysis of a rear wing

**Try the tool:** https://valentin-auger-laboratoire.github.io/portfolio/outils/aileron/

## What the tool does
A web tool for the structural analysis of a car rear wing, in plain HTML / CSS / JavaScript (solver, drawings and diagrams written by hand, no library).

1. **Aerodynamic load**: the downforce F = ½·ρ·v²·S·Cl is computed from the speed, the area (span × chord) and the downforce coefficient, then distributed along the span (elliptic or uniform). Self-weight is added.
2. **Section**: **4-digit NACA** profile, solid or hollow (skin of given thickness). Area, centroid and second moment of area are obtained by numerical integration of the profile.
3. **Finite elements**: the wing is an Euler-Bernoulli beam split into about 160 two-node elements (deflection and rotation at each node), **simply supported** or **clamped** on two supports. The system K·u = F is assembled then solved by Gaussian elimination.
4. **Results**:
   - **support reactions** (and fixed-end moments);
   - **load, shear force, bending moment and deflection** diagrams, with synchronised hover;
   - **magnified deformed shape** coloured by stress, as in simulation software;
   - **maximum stress** σ = M·y / I and **safety factor** against the material's yield strength (aluminium, carbon, steel, printed PLA);
   - warnings: yielding, low margin, excessive deflection, overhangs that are too long.

## Validation
The tests compare the solver with the formulas of strength of materials, to within 10⁻⁶:

| Case | Deflection | Moment |
|---|---|---|
| Beam on two supports, uniform load | 5wL⁴ / 384EI | wL² / 8 |
| Beam clamped at both ends | wL⁴ / 384EI | wL² / 24 at mid-span, −wL² / 12 at the clamps |
| Two supports with overhang a | wl²(5l² − 24a²) / 384EI | −wa² / 2 at the support |

They also check the area of a NACA 0012 profile (0.685·t·c²), force equilibrium and failure detection.

## Files
| File | Purpose |
|---|---|
| `aileron.js` | Engine: NACA profile, section, finite element solver, post-processing (testable with Node) |
| `index.html` | User interface, French / English |
| `tests/test.js` | Validation tests |

```bash
node tests/test.js
```

## Limitations
1D beam model: no torsion, no skin buckling, no stress concentration at the mounts (local stress near the bolts is higher); Cl assumed constant; perfectly rigid supports; indicative material properties. It is not a 3D mesh as in SolidWorks Simulation, but the same method applied to a simplified model.
