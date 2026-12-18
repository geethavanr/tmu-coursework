# Interconnect delay, gate delay and power

Once you know how much capacitance a wire has, the rest of the course follows from four ideas: RC delay, gate delay, power, and fanout.

## 1. Wire RC delay
- A wire has resistance R and capacitance C. Driving it through R charges C.
- Lumped wire (all of R, then all of C): 50% delay is about **0.69·RC**.
- Distributed wire (R and C spread along its length): 50% delay is closer to **0.38·RC**.
- **Elmore delay** for a tree of branches: for each resistor, multiply its R by all the capacitance downstream of it, then add up those products.

## 2. Gate delay
- A switching transistor acts roughly like a resistor R_eq, so delay ≈ **0.69 · R_eq · C_load**.
- C_load is the wire capacitance plus the input capacitance of the next gate.
- A wider transistor lowers R_eq (faster) but raises its own input capacitance (harder for the previous stage to drive). That tradeoff is what gate sizing is about.

## 3. Power
- **Dynamic power:** P = α·C·V²·f, with α the switching activity, C the switched capacitance, V the supply voltage and f the clock frequency. Each transition costs about ½CV² of energy.
- **Short-circuit power:** current that flows for a moment while the pull-up and pull-down networks are both on during a switch.
- **Leakage power:** current that flows even when nothing switches.
- Lowering V has the biggest effect, because it enters squared.

## 4. Fanout and sizing
- Fanout is the number of gates a gate drives. Delay grows with the ratio of load capacitance to input capacitance.
- Rule of thumb: an inverter driving four copies of itself (fanout of 4) is about the best-balanced stage.
