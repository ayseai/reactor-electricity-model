# Changelog

## 2026-12-29

**Fixed**

- Steam heating now includes CO₂ from burning fuel (0.202 kg CO₂/kWh, adjustable). Example: 0.027 → 0.180 kg CO₂e/kg. Earlier versions made steam look better than a heat pump.
- The heat pump now includes a 10 °C temperature difference on the ambient side (assumption). Example: 0.307 → 0.343 kWh/kg.
- Heat recovery now shortens heating and final cooling times. Example, viscous liquid with 80% recovery: 0.267 → 0.222 kWh/kg.
- All converted feed now releases reaction heat, not only the part that becomes product. By-products are assumed to release the same heat. Example, CSTR at 50% selectivity: 1.126 → 0.701 kWh/kg.

**Changed**

- The viscosity question in "Predict first" uses its own example vessel. The answer is still about 3 times.

**Added**

- Fuel column in the scenario table.

The default example is unchanged at 0.716 kWh/kg.
