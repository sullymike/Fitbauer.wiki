# Fitbauer

**Software para el ajuste y análisis de espectros Mössbauer** — cargar, doblar, simular y
ajustar espectros Mössbauer de ⁵⁷Fe. Versión estable actual: **v6.0.0**.

*Jorge Sánchez Marcos · Nieves Menéndez González — Departamento de Química Física, UAM*

🇬🇧 [English version](Home)

<img src="https://raw.githubusercontent.com/sullymike/Fitbauer/main/docs/img/captura-pantalla-principal.png" alt="Ventana principal de Fitbauer" width="820">

Fitbauer reproduce **NORMOS** y lee y escribe sus ficheros `.JOB`. La física se ha
contrastado sobre 411 espectros sintéticos y sobre 146 trabajos reales que NORMOS
ajustó bien (χ² reducido ≤ 2): partiendo de la solución de NORMOS, Fitbauer llega
al mismo χ² o a uno menor en todos ellos. Ver [NORMOS (.JOB)](ES-NORMOS-interoperabilidad) y los
[informes de validación](https://github.com/sullymike/Fitbauer/blob/main/validacion/informe).

## Por dónde empezar

| Quiero… | Ir a |
|---|---|
| Instalar el programa (paquetes para Windows, Linux y macOS) | [Instalación](ES-Instalacion) |
| Que me guíe en un primer ajuste | [Flujos de usuario › Ajuste guiado](ES-Flujos-de-usuario#1-ajuste-guiado-la-primera-vez) |
| Ver el flujo de trabajo típico | [Flujos de usuario](ES-Flujos-de-usuario) |
| Leer un espectro de cualquier equipo, guardar equipos y calibraciones por fecha | [Flujos de usuario › Abrir un espectro](ES-Flujos-de-usuario#2-abrir-un-espectro) |
| Saber si un ajuste es fiable | [Flujos de usuario › ¿Es fiable?](ES-Flujos-de-usuario#5-es-fiable-el-ajuste) |
| Entender el plegado y el folding point | [Plegado](ES-Plegado) |
| Comprobar la calibración de velocidad | [Calibración (33 T)](ES-Calibracion-33T) |
| Ajustar distribuciones `P(BHF)`, `P(ΔEQ)`, `P(IS)` o 2D | [Distribuciones](ES-Distribuciones) |
| Obtener barras de error realistas | [Verosimilitud perfilada](ES-Verosimilitud-perfilada) |
| Ajustar una serie de temperaturas | [Ajuste en serie](ES-Ajuste-en-serie) |
| Abrir un `.JOB` de NORMOS, un `.po` de WMOSS o un `.pxp` de WinNormos | [NORMOS (.JOB)](ES-NORMOS-interoperabilidad) |
| Ajustar sin interfaz gráfica | [Línea de comandos](ES-Linea-de-comandos) |
| Entender la organización del código | [Arquitectura](ES-Arquitectura) |

## Novedades de la v6.0.0

Instaladores para Windows, Linux y macOS con actualización automática, **modo guiado**,
**diagnóstico del ajuste** (✓ / ⚠ / ✗), modelos de partida elegidos por BIC, una ventana
de **ajuste en serie** nueva (también para distribuciones) y menús ordenados por los pasos
del trabajo. Lista completa en las [notas de la versión](https://github.com/sullymike/Fitbauer/blob/main/RELEASE_NOTES_v6.0.0_ES.md).

## Manual completo

El wiki es la referencia rápida. El tratamiento completo — física, matemáticas del ajuste,
corrección de espesor, distribuciones 2D, modelos de relajación — está en el manual:

- 📗 [Manual de usuario (PDF, español)](https://github.com/sullymike/Fitbauer/blob/main/docs/manual/main.pdf)
- 📘 [User manual (PDF, English)](https://github.com/sullymike/Fitbauer/blob/main/docs/manual_en/main.pdf)

## Descargas e historial

[Última versión](https://github.com/sullymike/Fitbauer/releases/latest) · [Historial de cambios](https://github.com/sullymike/Fitbauer/blob/main/CHANGELOG.md) ·
[Informar de un problema](https://github.com/sullymike/Fitbauer/issues)
