# Fitbauer

**Software for Mössbauer spectrum fitting and analysis** — load, fold, simulate and fit
⁵⁷Fe Mössbauer spectra. Current stable version: **v6.0.0**.

*Jorge Sánchez Marcos · Nieves Menéndez González — Department of Physical Chemistry, UAM*

🇪🇸 [Versión en español](ES-Inicio)

<img src="https://raw.githubusercontent.com/sullymike/Fitbauer/main/docs/img/captura-pantalla-principal.png" alt="Fitbauer main window" width="820">

Fitbauer reproduces **NORMOS** and reads and writes its `.JOB` files. The physics
has been contrasted on 411 synthetic spectra and on 146 real jobs that NORMOS
fitted well (reduced χ² ≤ 2): starting from NORMOS's solution, Fitbauer reaches
the same or a lower χ² in all of them. See [NORMOS (.JOB)](NORMOS-interoperability) and the
[validation reports](https://github.com/sullymike/Fitbauer/blob/main/validacion/informe).

## Where to start

| I want to… | Go to |
|---|---|
| Install the program (Windows, Linux, macOS packages) | [Installation](Installation) |
| Be walked through a first fit | [User flows › Guided fit](User-flows#1-guided-fit-first-time) |
| See the typical workflow | [User flows](User-flows) |
| Read a spectrum from any instrument, keep instruments and dated calibrations | [User flows › Open a spectrum](User-flows#2-open-a-spectrum) |
| Know whether a fit can be trusted | [User flows › Is the fit reliable?](User-flows#5-is-the-fit-reliable) |
| Understand folding and the folding point | [Folding](Folding) |
| Check the velocity calibration | [Calibration (33 T)](Calibration-33T) |
| Fit `P(BHF)`, `P(ΔEQ)`, `P(IS)` or 2D distributions | [Distribution fitting](Distribution-fitting) |
| Get realistic error bars | [Profile likelihood](Profile-likelihood) |
| Fit a whole temperature series | [Batch fitting](Batch-fitting) |
| Open a NORMOS `.JOB`, a WMOSS `.po` or a WinNormos `.pxp` | [NORMOS (.JOB)](NORMOS-interoperability) |
| Run fits without a GUI | [Command-line tools](Command-line-tools) |
| Understand the code layout | [Architecture](Architecture) |

## What's new in v6.0.0

Installers for Windows, Linux and macOS with automatic updates, a **guided mode**,
**fit diagnostics** (✓ / ⚠ / ✗), starting models chosen by BIC, a redesigned
**batch fitting** window (also for distributions) and menus organised by the steps of
the work. Full list in the [release notes](https://github.com/sullymike/Fitbauer/releases/tag/v6.0.0).

## Full manual

The wiki is the quick reference. The complete treatment — physics, mathematics of the
fit, thickness correction, 2D distributions, relaxation models — lives in the manual:

- 📘 [User manual (PDF, English)](https://github.com/sullymike/Fitbauer/blob/main/docs/manual_en/main.pdf)
- 📗 [Manual de usuario (PDF, español)](https://github.com/sullymike/Fitbauer/blob/main/docs/manual/main.pdf)

## Downloads and history

[Latest release](https://github.com/sullymike/Fitbauer/releases/latest) · [Changelog](https://github.com/sullymike/Fitbauer/blob/main/CHANGELOG.md) ·
[Report an issue](https://github.com/sullymike/Fitbauer/issues)
