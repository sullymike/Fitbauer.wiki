# Fitbauer

**Software for Mössbauer spectrum fitting and analysis** — load, fold, simulate and fit
⁵⁷Fe Mössbauer spectra. Current stable version: **v5.2.3**.

*Jorge Sánchez Marcos · Nieves Menéndez González — Department of Physical Chemistry, UAM*

🇪🇸 [Versión en español](ES-Inicio)

<img src="https://raw.githubusercontent.com/sullymike/Fitbauer/main/docs/img/captura-pantalla-principal.png" alt="Fitbauer main window" width="820">

Fitbauer reproduces **NORMOS** and reads and writes its `.JOB` files. The physics
has been contrasted on 411 synthetic spectra and on 216 real jobs that NORMOS
fitted well (reduced χ² ≤ 2): starting from NORMOS's solution, Fitbauer reaches
the same or a lower χ² in 211 of them. See [NORMOS (.JOB)](NORMOS-interoperability) and the
[validation reports](https://github.com/sullymike/Fitbauer/blob/main/validacion/informe).

## Where to start

| I want to… | Go to |
|---|---|
| Install the program | [Installation](Installation) |
| See the typical workflow | [User flows](User-flows) |
| Understand folding and the folding point | [Folding](Folding) |
| Check the velocity calibration | [Calibration (33 T)](Calibration-33T) |
| Fit `P(BHF)`, `P(ΔEQ)`, `P(IS)` or 2D distributions | [Distribution fitting](Distribution-fitting) |
| Get realistic error bars | [Profile likelihood](Profile-likelihood) |
| Fit a whole temperature series | [Batch fitting](Batch-fitting) |
| Open a NORMOS `.JOB` | [NORMOS (.JOB)](NORMOS-interoperability) |
| Run fits without a GUI | [Command-line tools](Command-line-tools) |
| Understand the code layout | [Architecture](Architecture) |

## Full manual

The wiki is the quick reference. The complete treatment — physics, mathematics of the
fit, thickness correction, 2D distributions, relaxation models — lives in the manual:

- 📘 [User manual (PDF, English)](https://github.com/sullymike/Fitbauer/blob/main/docs/manual_en/main.pdf)
- 📗 [Manual de usuario (PDF, español)](https://github.com/sullymike/Fitbauer/blob/main/docs/manual/main.pdf)

## Downloads and history

[Latest release](https://github.com/sullymike/Fitbauer/releases/latest) · [Changelog](https://github.com/sullymike/Fitbauer/blob/main/CHANGELOG.md) ·
[Report an issue](https://github.com/sullymike/Fitbauer/issues)
