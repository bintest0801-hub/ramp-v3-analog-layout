\# RAMP\_V3 – Analog Layout (gpdk090, 90 nm)



Full-custom layout of \*\*RAMP\_V3\*\*, a ramp-based timing pulse generator, in a 90 nm CMOS process using Cadence Virtuoso, with Assura DRC and LVS.



University course project — \*Analog IC Layout Engineering\*, Hanoi University of Industry (HaUI). Team of 3.

**Project brief:** the instructor provided the transistor-level schematic of the whole circuit (device sizes included). The team's task was to draw the layout from it, with DRC clean and LVS match, and to keep the area as small as possible. **My role:** TODO

\## Layout



!\[RAMP\_V3 layout](images/01\_layout\_full.png)



Additional views: \[view 1](images/02\_layout\_view\_1.png) · \[view 2](images/03\_layout\_view\_2.png) · \[view 3](images/04\_layout\_view\_3.png)



\## Verification



| Check | Result |

|---|---|

| DRC (Assura) | No DRC errors found — \[screenshot](images/05\_drc\_clean.png) |

| LVS (Assura) | Schematic and layout match; 0 net, device, pin and parameter mismatches — \[screenshot](images/06\_lvs\_match.png) |

| Layout size | 75.21 × 14.75 µm (about 1109 µm²) |



\## What the Circuit Does



A constant current charges capacitor \*\*C0\*\* to generate a linear \*\*RAMP\*\* voltage. Comparator \*\*CP6\*\* detects when RAMP reaches the reference level \*\*VIP\*\*; an SR latch then holds the state and switches the circuit from charging to discharging. Outputs: `CLK1`, `CLK2`, `CLK2B`, `TOFFMIN`.



Ramp relations used in the analysis:



\- Slope: `I = C · dV/dt`, so `dV/dt = I / C`

\- Ramp time: `t\_ramp = C · ΔV / I`



\## Blocks



| Block | Function |

|---|---|

| Charge / discharge + C0 | Current mirrors (15:1 and 12:1) and the capacitor C0 that generate the ramp |

| CP6 | Complementary-input (PMOS/NMOS) rail-to-rail comparator |

| SR\_2V | NAND-based SR latch |

| XOR\_2V | CMOS XOR gate |

| NOT\_2V | CMOS inverter |



About 42 transistors (about 61 counting the `m` multiplier) and two MIM capacitors (108.55 fF in total), using 2 V devices.



\## Layout Approach



\- Multi-finger current-mirror devices (`m = 15`, `m = 6`) for matching

\- Short routing on the sensitive RAMP node to limit parasitic capacitance

\- Analog section kept separate from the switching logic

\- Multi-layer routing on Metal1–Metal4; MIM capacitors for C0



\## Tools and Technology



| | |

|---|---|

| Process | gpdk090 (90 nm), Metal1–Metal4 |

| Design | Cadence Virtuoso (Schematic, Layout, ADE) |

| Verification | Assura (DRC, LVS) |



\## Scope



Done: transistor-level analysis of each block, layout, DRC and LVS.

Not done yet: circuit simulation (in preparation), comparison of alternative layout floorplans, post-layout simulation.



## Notes

The schematic is course material provided by the instructor, so it is not published here. The gpdk090 PDK and other licensed files are not included either.

