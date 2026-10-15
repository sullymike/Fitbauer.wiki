# Fitbauer

**Software para el ajuste y análisis de espectros Mössbauer** — cargar, doblar, simular y
ajustar espectros Mössbauer de ⁵⁷Fe. Versión estable actual: **v5.2.3**.

*Jorge Sánchez Marcos · Nieves Menéndez González — Departamento de Química Física, UAM*

🇬🇧 [English version](Home)

<img src="https://raw.githubusercontent.com/sullymike/Fitbauer/main/docs/img/captura-pantalla-principal.png" alt="Ventana principal de Fitbauer" width="820">

Fitbauer reproduce **NORMOS** y lee y escribe sus ficheros `.JOB`. La física se ha
contrastado sobre 411 espectros sintéticos y sobre 216 trabajos reales que NORMOS
ajustó bien (χ² reducido ≤ 2): partiendo de la solución de NORMOS, Fitbauer llega
al mismo χ² o a uno menor en 211 de ellos. Ver [NORMOS (.JOB)](ES-NORMOS-interoperabilidad) y los
[informes de validación](https://github.com/sullymike/Fitbauer/blob/main/validacion/informe).

## Por dónde empezar

| Quiero… | Ir a |
|---|---|
| Instalar el programa | [Instalación](ES-Instalacion) |
| Ver el flujo de trabajo típico | [Flujos de usuario](ES-Flujos-de-usuario) |
| Entender el plegado y el folding point | [Plegado](ES-Plegado) |
| Comprobar la calibración de velocidad | [Calibración (33 T)](ES-Calibracion-33T) |
| Ajustar distribuciones `P(BHF)`, `P(ΔEQ)`, `P(IS)` o 2D | [Distribuciones](ES-Distribuciones) |
| Obtener barras de error realistas | [Verosimilitud perfilada](ES-Verosimilitud-perfilada) |
| Ajustar una serie de temperaturas | [Ajuste en serie](ES-Ajuste-en-serie) |
| Abrir un `.JOB` de NORMOS | [NORMOS (.JOB)](ES-NORMOS-interoperabilidad) |
| Ajustar sin interfaz gráfica | [Línea de comandos](ES-Linea-de-comandos) |
| Entender la organización del código | [Arquitectura](ES-Arquitectura) |

## Manual completo

El wiki es la referencia rápida. El tratamiento completo — física, matemáticas del ajuste,
corrección de espesor, distribuciones 2D, modelos de relajación — está en el manual:

- 📗 [Manual de usuario (PDF, español)](https://github.com/sullymike/Fitbauer/blob/main/docs/manual/main.pdf)
- 📘 [User manual (PDF, English)](https://github.com/sullymike/Fitbauer/blob/main/docs/manual_en/main.pdf)

## Descargas e historial

[Última versión](https://github.com/sullymike/Fitbauer/releases/latest) · [Historial de cambios](https://github.com/sullymike/Fitbauer/blob/main/CHANGELOG.md) ·
[Informar de un problema](https://github.com/sullymike/Fitbauer/issues)
