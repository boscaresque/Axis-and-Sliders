# Axis & Sliders

A small, dependency-free widget that pairs an X/Y axis plot with two sliders.


- Drag the point on the plot, move either slider, or type a value: all three stay in sync.
- Dashed guides and axis markers show exactly where the point sits.
- Keyboard accessible (native range and number inputs), with a live readout for screen readers.
- A Reset button returns to the starting values.

## Usage

Open `index.html` in a browser, or embed it in your own page:

```html
<link rel="stylesheet" href="axis-sliders.css">
<div id="widget"></div>
<script src="axis-sliders.js"></script>
<script>
  const w = new AxisSliders(document.getElementById('widget'), {
    title: 'Adjust your values',
    xLabel: 'X', yLabel: 'Y',
    min: 0, max: 100, step: 1, ticks: 5,
    x: 40, y: 65,
    onChange: ({ x, y }) => console.log(x, y),
  });
  // w.value  -> { x, y }
  // w.set({ x: 10 })
</script>
```

## Font

Century Gothic is a system font (bundled with Windows and Microsoft Office), not a web font.
The stack falls back to AppleGothic, URW Gothic, then the default sans-serif where it isn't installed.
Colours are CSS custom properties (`--as-*`) in `axis-sliders.css` if you want to adjust the palette.

## Black–Scholes Workbench

`black-scholes.html` is a standalone European option pricer built on the same axis-and-sliders idea, with no dependencies beyond Google Fonts.

- Sliders for spot, strike, expiry, volatility, risk-free rate and dividend yield, with a call/put toggle.
- Closed-form price, d₁/d₂, intrinsic and time value, and a put-call parity residual as a sanity check.
- Live Greeks: delta, gamma, vega (per vol point), theta (per calendar day) and rho (per 1% rate).
- A canvas chart of value or any Greek across spot, at the current expiry and at half the time remaining, with the payoff at expiry and a hover readout.
- A Monte Carlo cross-check: 200,000 antithetic GBM paths with a seeded PRNG, reporting the standard error, a 95% confidence interval and the z-score against the closed form.

The normal CDF uses the Abramowitz & Stegun 7.1.26 approximation for erf (|error| < 1.5e-7). For S = K = 100, T = 1, r = 5%, σ = 20%, q = 0 the call prices at 10.4506, matching the textbook value.

Open `black-scholes.html` in a browser to use it.
