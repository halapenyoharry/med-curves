# MedCurvez

Interactive plasma-concentration curves for a stack of medications, with an
explicit model of GLP-1-driven gastric delay. Single static HTML file, no
build, no backend, no dependencies.

The headline mechanic: GLP-1 receptor agonists slow gastric emptying, which
stretches the absorption rate constant (ka) of any oral drug taken alongside
them. Peaks blur and drop. AUC is preserved. The chart shows both curves at
once — solid line with delay, dotted line without — so you can see the shape
change at a glance.

## What's modeled

- **One-compartment oral PK** with absorption rate ka and elimination rate ke,
  computed from half-lives. C(t) = (F·D·ka)/(Vd·(ka-ke)) · (e^(-ke·t) - e^(-ka·t)).
- **Gastric delay** as a time-varying ka multiplier driven by a GLP-1 RA's own
  plasma curve. Stretch peaks at ~6× near dose, relaxes to ~1.2× at trough,
  cycles weekly.
- **Bimodal ER absorption** for extended-release stimulants — two bead
  populations with a delay between peaks.
- **Acid-window interactions** when betaine HCl is in the stack: a few minutes
  of pH ~0.6 that degrades acid-sensitive drugs (acidSens / acidLoss) and
  boosts acid-benefiting ones (acidBen / acidBoost).
- **Steady-state plateaus** for long-half-life drugs (ssFloor) — once you're
  in steady state, daily GI variation barely moves the curve.

## Quick start

The page uses `fetch()` to load `meds.json`, so it needs to be served, not
opened via `file://`.

```
git clone https://github.com/halapenyoharry/med-curves.git
cd med-curves
python3 -m http.server 8765
```

Then open <http://localhost:8765>. If you open `index.html` directly via
`file://`, it falls back to a minimal 2-drug demo and warns in the console.

## Customize for your own stack

Edit [`meds.json`](meds.json). Each entry has:

| field           | meaning                                                  |
|-----------------|----------------------------------------------------------|
| `id`            | short stable key (used for interaction lookups)          |
| `name`          | display name                                             |
| `color`         | hex color for the curve                                  |
| `on`            | default toggle state                                     |
| `time`          | dose time, `HH:MM`                                       |
| `freq`          | `"daily"` or `"weekly"`                                  |
| `route`         | `"oral"` (gastric-modulated) or `"sc"` (not)             |
| `halfLifeAbsH`  | absorption t½ in hours — converted to ka at load         |
| `halfLifeElimH` | elimination t½ in hours — converted to ke at load        |
| `info`          | freeform text shown when the row is expanded             |

Optional flags:

- `bimodal: true` + `halfLifeAbs1H` / `halfLifeElim1H` / `halfLifeAbs2H` /
  `halfLifeElim2H` / `delay2` (hours between peaks) / `ratio: [first, second]`
  — for ER drugs with two-bead absorption.
- `acidSens: true` + `acidLoss: 0..1` — fraction degraded inside the acid window.
- `acidBen: true` + `acidBoost: 0..1` — fractional boost inside the acid window.
- `ssFloor: 0..1` — steady-state plateau (long-half-life drugs).
- `accum: number` — weekly accumulation factor (SC drugs).
- `isBet: true` — this drug is the betaine, creates the acid window.

A drug whose `id` is `"glp1"` is treated as the GLP-1 gastric-delay source.

## Important caveats

This is a **toy model for thinking about shapes of curves**, not a clinical
tool. The PK parameters are population averages with wide individual variance.
The gastric-delay curve is a stylized fit to published GLP-1 emptying data,
not your data. Use it to build intuition about how absorption windows
interact — not to make dosing decisions.

## License

MIT. See [LICENSE](LICENSE).
