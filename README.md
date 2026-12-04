

# 🕎 The Latke Throughput Equation

A tongue-in-cheek operations model for Chanukah: how fast does someone need to peel, grate and fry potatoes to serve 16 dinner guests by candle lighting on Friday, when a steady stream of family and visitors eats latkes straight from the pan?

**Live demo:** https://bigphils.github.io/latke-calculator/

## What it models

- **Shrinkage (theft):** snacking rate per person, with visitors applying a "shamelessness" multiplier. Theft grows as the aroma of frying spreads.
- **Production target:** dinner portions, a burn/waste allowance, and everything stolen along the way.
- **Peeling and grating load:** per-potato times, helper efficiency, and fatigue over the shift.
- **Frying capacity:** pan size, batch time, and the number of pans needed.
- **The Friday deadline:** available time is the gap between now and candle lighting, minus a cleanup buffer.
- **Costs in shekels:** potatoes, oil, cost per latke served, and the cost of theft, split between household and visitors.

## The formula

S = ε · [K_r + K_n(1+σ)] · [T − τ(1 − e^(−T/τ))]
L = N·p·(1+w) + S
T = t_candle − t_now − β
U = P·(τ_peel + τ_grate) / (60·W·T_p·Φ̄)
C = P·m·k + (L/c)·u·o
C_theft = C · S/L

## Usage

Open `index.html` in any browser. It is a single self-contained file with no build step and no dependencies. Change any variable and the results and charts update live.

## Notes

All default values are rough guesses. Adjust them to your own kitchen.

## License

MIT

Chag Urim Sameach! 🔥