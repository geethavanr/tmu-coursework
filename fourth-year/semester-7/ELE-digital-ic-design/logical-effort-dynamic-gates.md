# Logical effort for dynamic gates

Dynamic gates use the same logical-effort method as static CMOS. The clock transistors change the numbers, not the method.

## Setup
Normalize to a unit inverter: input capacitance 3 (NMOS 1, PMOS 2), so g_inv = 1 and p_inv = 1.

## Logical effort g (per data input)
- Only data inputs count toward input capacitance. The precharge PMOS and the footer are driven by the clock, so they don't add to g.
- A dynamic gate has no data-driven PMOS, so each input's capacitance is roughly its pull-down NMOS width.
- An n-input AND-style pull-down stack sized to match the inverter's pull-down strength gives **g ≈ n/3**, lower than the static NAND's (n+2)/3.
- A **footed** gate adds a series clock NMOS. Keeping the same drive means widening the stack, which raises the effective g.

## Parasitic delay p
- Add up the diffusion capacitance on the dynamic output node, in units of the inverter's diffusion.
- The precharge PMOS drain is always on that node, and so is the top diffusion of the pull-down network.
- A footed gate adds the footer's diffusion at an internal node, which raises p a little.
- So an **unfooted** gate has a lower p than a footed gate with the same pull-down network.

## Checklist
1. Find the data-input capacitance from the pull-down widths (leave out clock devices).
2. g = (input capacitance of the gate) / (input capacitance of an inverter with the same output drive).
3. p = output-node diffusion capacitance (precharge drain, pull-down top, plus footer if footed), normalized to the inverter.
4. Path delay: d = Σ(g·h + p), the same as for static gates.

The exact coefficients depend on the sizing convention. The logical-effort chapter of Weste and Harris, *CMOS VLSI Design*, has standard tables for dynamic and domino gates.
