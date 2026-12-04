# The Latke Equation 🕎

A tongue-in-cheek but mathematically real model of Chanuka latke production. It answers one question: **how fast do the potatoes need to be peeled, grated and fried so that, after everyone hovering by the stove has helped themselves, there are still enough latkes for dinner, all before Shabbat comes in?**

It treats the kitchen as a supply chain, with throughput, capacity constraints, a hard delivery deadline and production-floor shrinkage, and it costs the whole operation.

**Live calculator:** https://bigphils.github.io/latke-calculator/ 

---

## What it does

Enter your own kitchen's numbers and the calculator works out:

- **Seconds per potato** (peeled and grated) and **latkes per minute** off the pan
- **Total latkes to fry**, potatoes to buy (count and kg), pans needed and people needed for grating
- **Latkes eaten straight from the pan**, including the share eaten by people who don't live with you
- **Oil required**, with an optional Maccabean miracle coefficient
- **Ingredient cost**, cost per latke, the cost of shrinkage and the marginal cost of one more visitor in the kitchen
- A **feasibility verdict**, for example: "You need 5 pans going at once. That is a restaurant, not a kitchen."

### Charts

1. **Latke production up to Shabbat:** how many latkes have been fried by each point in the afternoon, split into kept for dinner, eaten from the pan and burnt, with the dinner target and the Shabbat cut-off marked.
2. **Where the shekels go:** cost split by what happened to each latke, and by ingredient.
3. **What each extra visitor costs:** total cost and shrinkage cost as the number of non-resident grazers goes from 0 to 10.

The full derivation is rendered on the page with MathJax.

---

## The model

### Shrinkage

Grazers take a share of every batch as it comes off the pan. That share grows as the smell spreads through the house, then levels off:

$$
\varphi(t) = 1 - \exp\!\Big[-\Gamma\big(1 - e^{-t/\tau_s}\big)\Big], \qquad \Gamma = \kappa\,(G_r + \sigma G_e)
$$

### Required frying rate

Set the latkes that reach the table equal to what dinner needs:

$$
N\lambda(1+s) = \int_0^{T} \dot P\,(1-\beta)\,\exp\!\Big[-\Gamma\big(1-e^{-t/\tau_s}\big)\Big]\,dt
$$

Substituting $u = e^{-t/\tau_s}$ gives a closed form in terms of the exponential integral:

$$
\dot P^{*} = \frac{N\lambda(1+s)}{(1-\beta)\,\tau_s\,e^{-\Gamma}\Big[\operatorname{Ei}(\Gamma) - \operatorname{Ei}\big(\Gamma e^{-T/\tau_s}\big)\Big]}
$$

where

$$
T = \big(t_{\text{Shabbat}} - t_0\big) - \Delta_{\text{chanukiah}} - \Delta_{\text{clean}} - \frac{c}{k\,\eta\,r},
\qquad
\operatorname{Ei}(x) = \gamma + \ln x + \sum_{n=1}^{\infty} \frac{x^n}{n \cdot n!}
$$

As $\Gamma \to 0$ (an empty kitchen), the denominator reduces to $(1-\beta)T$, as it should.

### Logistics

$$
\tau_{\text{potato}} = \frac{60\,k}{\dot P^{*}}\ \text{s},\qquad
H = \left\lceil \frac{\dot P^{*}}{k\,\eta\,r} \right\rceil,\qquad
n_{\text{pan}} = \left\lceil \frac{\dot P^{*}(2\tau_{\text{side}} + \tau_{\text{oil}})}{c} \right\rceil,\qquad
M = \left\lceil \frac{\dot P^{*} T}{k} \right\rceil
$$

$$
L_{\text{kitchen}} = \dot P^{*}(1-\beta)\,(T - \Psi),\qquad
\Psi = \tau_s e^{-\Gamma}\Big[\operatorname{Ei}(\Gamma) - \operatorname{Ei}\big(\Gamma e^{-T/\tau_s}\big)\Big],\qquad
V_{\text{oil}} = \frac{n_{\text{pan}} V_0 + v\,\dot P^{*} T}{\mu}
$$

### Costs

$$
c_\ell = \frac{p_{\text{pot}}\,w}{k} + \frac{p_{\text{oil}}\,v}{1000\,\mu},\qquad
C = p_{\text{pot}}\,w\,M + \frac{p_{\text{oil}}\,V_{\text{oil}}}{1000},\qquad
C_{\text{shrink}} = c_\ell\,L_{\text{kitchen}}
$$

Marginal cost of one more non-resident, ignoring whole-potato and whole-pan rounding:

$$
\frac{\partial C}{\partial G_e} = c_\ell\,T\,\kappa\,\sigma\,\frac{\dot P^{*}}{\Psi}\int_0^{T}\big(1 - e^{-t/\tau_s}\big)\,e^{-\Gamma\left(1 - e^{-t/\tau_s}\right)}\,dt
$$

The closed form was checked against direct numerical integration and matches to 9 significant figures.

---

## Variables and defaults

| Symbol | Meaning | Default |
|---|---|---|
| $N$ | Diners at the table | 16 |
| $\lambda$ | Latkes per diner | 4 |
| $s$ | Safety margin | 10% |
| $G_r$ | Residents hovering in the kitchen | 4 |
| $G_e$ | Non-residents hovering in the kitchen | 3 |
| $\sigma$ | Non-resident shamelessness coefficient | 1.6 |
| $\kappa$ | Snatch coefficient per grazer | 0.08 |
| $\tau_s$ | Time for the smell to fill the house | 15 min |
| $t_0$ | Start peeling | 13:30 |
| $t_{\text{Shabbat}}$ | Shabbat candle lighting | 16:15 (sample; check your local time) |
| $\Delta_{\text{chanukiah}}$ | Lighting the chanukiah before Shabbat | 10 min |
| $\Delta_{\text{clean}}$ | Clean-up and hot plate | 20 min |
| $k$ | Latkes per potato | 3 |
| $r$ | Potatoes peeled and grated per person per minute | 1.2 |
| $\eta$ | Food-processor multiplier | 1 (5 with a food processor) |
| $c$ | Latkes per pan | 6 |
| $\tau_{\text{side}}$ | Minutes per side | 3.5 |
| $\tau_{\text{oil}}$ | Oil recovery between batches | 1 min |
| $\beta$ | Burnt or "quality-tested" | 5% |
| $v$ | Oil absorbed per latke | 8 ml |
| $V_0$ | Starting oil per pan | 250 ml |
| $\mu$ | Maccabean miracle coefficient | 1 (8 if relying on a miracle) |
| $p_{\text{pot}}$ | Potato price | ₪6 / kg |
| $p_{\text{oil}}$ | Oil price | ₪12 / litre |
| $w$ | Weight per potato | 0.2 kg |
| $\gamma$ | Euler–Mascheroni constant | 0.5772… |

### Sample result

With the defaults: one potato every **~3 minutes**, **~1 latke a minute**, **2 pans**, **137 latkes** from **46 potatoes (9.2 kg)**, and **~60 eaten from the pan**. Total ingredient cost is **₪74.33**. Shrinkage adds **₪34 (46% of the bill)** compared with an empty kitchen, and each extra non-resident costs about **₪7.50**.

---

## Running it

It's a single self-contained `index.html` with no build step and no dependencies to install.

```bash
git clone <your-repo-url>
cd latke-equation
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or host it on **GitHub Pages**: Settings → Pages → deploy from the `main` branch root.

The page loads only two things from outside:

- **MathJax 3.2.2** (cdnjs) to render the equations
- **Google Fonts** (Rubik, Inter)

Everything else, including the exponential-integral implementation and the SVG charts, is plain JavaScript. Your inputs are saved in `localStorage` so the page remembers your kitchen.

---

## Implementation notes

- `Ei(x)` is computed from its power series, which converges quickly for the range of Γ this model produces.
- Production curves are evaluated analytically at 80 points across the frying window. No numerical integration is needed at runtime.
- The marginal-visitor chart re-runs the full model for each value of $G_e$, so it includes the step changes from buying whole potatoes and adding whole pans.
- Charts redraw on resize and adapt below 520px.
- The page supports light and dark themes.

---

## Disclaimer

This is a light-hearted model. The maths is real; the coefficients are guesses. No grazers were harmed in calibrating σ.

Chag Urim Sameach! 🕎
