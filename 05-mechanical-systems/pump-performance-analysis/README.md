# MECH-001 · Why did flow fall?

Two changes can produce nearly the same flow reading. I used pump and system curves to find a second measurement that separates them.

**Independent simulation** · Pump → piping and valves → cooling coil → return to pump

| Speed | Resistance multiplier | Flow (L/s) | Head (m) | Estimated input (kW) |
|---|---|---|---|---|
| 100% | 1.0 | 10.00 | 20.00 | 2.80 |
| 80% | 1.0 | 8.00 | 12.80 | 1.44 |
| 100% | 1.8 | 8.08 | 23.48 | 2.66 |

## Reproduce the result

Start at the default settings. Reduce speed to 80%, then restore full speed before raising resistance to 1.8. Compare head at the intersection each time.

With speed fraction s, flow Q in L/s and resistance multiplier R, pump head is 30s² − 0.1Q². System head is 0.2RQ². Solving for equal head gives Q = √(30s² / (0.1 + 0.2R)). Input power in kW is 9.81QH / 700 for water at 70% overall efficiency.

At 80% speed, 9.81 × 8 × 12.8 / 700 gives 1.435 kW. Holding this point for 24 hours would use about 34.4 kWh. The lower flow may fail to meet the cooling load.

## What I would ask next

Did actual speed change? If speed held steady, I would compare pressure drop across components with earlier readings at similar flow. The model cannot locate a restriction. It assumes constant efficiency, zero net static lift and no bypass. Real assessment requires equipment curves, calibrated measurements and required minimum flow.

[Hydraulic Institute reference on combined curves](https://datatool.pumps.org/pump-fundamentals/combined.html)

[Run the exercise](https://xavierneal.dev/lab/#pump-curves) · [Model](https://github.com/xavier-neal/xavier-neal.github.io/blob/main/src/pump.mjs) · [Test cases](https://github.com/xavier-neal/xavier-neal.github.io/blob/main/test/pump.test.mjs)

Run `node --test test/pump.test.mjs` from the website repository to reproduce the automated checks.
