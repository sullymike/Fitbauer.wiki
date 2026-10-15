# Línea de comandos

Fitbauer ajusta sin necesidad de display: ambos CLIs usan los mismos motores que la
GUI (`core/`), así que los resultados son idénticos. Referencia completa con ejemplos
en el [manual de usuario](https://github.com/sullymike/Fitbauer/blob/main/docs/manual/main.pdf), anexo *Herramientas de línea de comandos*.

## Ajuste discreto — `mossbauer_fit_cli.py`

Parte de una plantilla de sesión guardada desde la GUI (**Archivo ▸ Guardar sesión…**)
y uno o más espectros. Con varios espectros ejecuta una serie con warm-start: cada
ajuste arranca en los valores convergidos del anterior.

```bash
python mossbauer_fit_cli.py --template plantilla.json \
    --spectrum medida.adt --out medida.fit.json

# Errores Monte Carlo e intervalos asimétricos por verosimilitud perfilada
python mossbauer_fit_cli.py --template plantilla.json --spectrum medida.adt \
    --out medida.fit.json --bootstrap 200 --profile-likelihood
```

<details><summary>Todas las opciones</summary>

```text
usage: mossbauer_fit_cli.py [-h] --template TEMPLATE
                            --spectrum SPECTRUM [SPECTRUM ...] --out OUT
                            [--vmax VMAX] [--bootstrap N]
                            [--profile-likelihood]
                            [--sextet-pattern {alpha_fe,normos}]
                            [--relax-convention {blume,normos}]
                            [--intensity-convention {depth,area}]
                            [--export-job FICHERO] [--src-frac F]
                            [--line-asym A] [--quiet]

Ajuste Mössbauer desde línea de comandos: una plantilla + espectros → ficheros de resultado.

Uso típico:

    python mossbauer_fit_cli.py         --template plantilla.json         --spectrum medida.adt         --out medida.fit.json

La plantilla es un fichero de sesión generado por la GUI (Archivo ▸ Guardar
sesión...). Aporta los parámetros iniciales del modelo (vars, fixed, tipos de
componente, perfil de línea, etc.). El centro de folding se detecta para cada
espectro automáticamente (la plantilla no impone el suyo).

Errores avanzados (opcionales, mismo motor que la GUI):

    --bootstrap N           errores por remuestreo Monte Carlo (N réplicas)
    --profile-likelihood    intervalos asimétricos 1σ/2σ por verosimilitud
                            perfilada (cruces Δχ²=1 y Δχ²=4)

Serie con warm-start: si se pasan varios espectros, cada ajuste parte de los
valores convergidos del anterior (``HeadlessSession.batch_fit_sequential``,
igual que el batch de la GUI) y ``--out`` recibe un único JSON con una fila
por fichero::

    python mossbauer_fit_cli.py --template T.json         --spectrum serie_010K.adt serie_050K.adt serie_100K.adt         --out serie.batch.json

El proceso es completamente headless: no necesita ningún display ni Tk. Se
apoya en ``core.session.HeadlessSession`` (la misma numérica que usa la GUI
a través de ``core.fit_engine``).

Salida (un espectro): el .json escrito contiene la misma estructura que una
sesión guardada desde la GUI (``session_payload``) más una sección
``batch_fit_result`` con los valores y errores del último ajuste, y, si se
pidieron, ``bootstrap`` y ``profile_likelihood``.

options:
  -h, --help            show this help message and exit
  --template TEMPLATE   Fichero .json de sesión que sirve como plantilla.
  --spectrum SPECTRUM [SPECTRUM ...]
                        Espectro(s) .ws5 o .adt a ajustar. Con varios, serie
                        con warm-start secuencial y un único JSON de salida.
  --out OUT             Fichero .json donde escribir el resultado.
  --vmax VMAX           Sobrescribe vmax (mm/s) — útil si la calibración
                        varía.
  --bootstrap N         Errores por remuestreo Monte Carlo con N réplicas
                        (solo con un espectro).
  --profile-likelihood  Intervalos asimétricos 1σ/2σ por verosimilitud
                        perfilada (solo con un espectro).
  --sextet-pattern {alpha_fe,normos}
                        Convenio de posiciones del sexteto: 'alpha_fe' (patrón
                        publicado de α-Fe, por defecto) o 'normos' (derivado
                        de los momentos nucleares, como NORMOS-SITE). Afecta
                        al sexteto discreto, al Hamiltoniano completo y al
                        kernel de distribución.
  --relax-convention {blume,normos}
                        Relajación de dos estados con poblaciones desiguales
                        (relax_polarization ≠ 0): 'blume' (modelo físico, con
                        balance detallado; por defecto) o 'normos' (lo que
                        calcula NORMOS-SITE con BSAT/BH0, para reproducir sus
                        ajustes). Solo difieren con polarización > 0.
  --intensity-convention {depth,area}
                        Razones int1/int2 entre líneas de una componente:
                        'depth' (profundidad, histórico) o 'area' (ÁREA, que
                        es lo que son físicamente las probabilidades 3:2:1 y
                        lo que significan D13/D23 en NORMOS). Solo difieren si
                        las anchuras relativas no son 1.
  --export-job FICHERO  Escribe el modelo ajustado como fichero .JOB de
                        NORMOS-SITE (para comparar en NORMOS o compartir la
                        configuración). No ejecuta NORMOS.
  --src-frac F          Fracción RESONANTE de la fuente (FSO de NORMOS-SITE),
                        solo con el modelo de absorbente 'transmission': la
                        transmisión satura en 1−F en vez de en 0. Por defecto
                        1 (toda la radiación es resonante).
  --line-asym A         Asimetría de línea por interferencia (AKS de NORMOS-
                        SITE): el perfil se multiplica por 1 − A·(v−v0)/Γ. Por
                        defecto 0 (línea simétrica).
  --quiet               No imprimir el resumen por stdout (solo código de
                        salida).
```
</details>

## Ajuste de distribuciones — `fit_bhf_distribution_cli.py`

Cubre los mismos modos que la GUI: `P(BHF)`, `P(ΔEQ)` y `P(IS)`, formas histograma /
gaussiana / VBF / binomial (con cotas de σ para las gaussianas), regularización Tikhonov /
TV / MaxEnt, kernel Voigt, correlaciones δ(x) y ΔEQ(x), y las tres parejas 2D (`--pair`)
como histograma o como gaussianas bivariantes.

```bash
python fit_bhf_distribution_cli.py muestra.ws5 --bmin 0 --bmax 50 --nbins 50 \
    --gamma 0.18 --alpha 0.01 --plot --scan-alpha

# P(ΔEQ) con dobletes; VBF con anchuras acotadas; máxima entropía
python fit_bhf_distribution_cli.py muestra.adt --variable quad --bmax 3
python fit_bhf_distribution_cli.py muestra.adt --shape vbf --vbf-components 2 \
    --vbf-sigma-min 0.5 --vbf-sigma-max 3
python fit_bhf_distribution_cli.py muestra.adt --reg-mode maxent

# Binomial al estilo NORMOS (5 % de soluto, 12 vecinos); 2D P(IS, ΔEQ)
python fit_bhf_distribution_cli.py muestra.adt --shape binomial \
    --binomial-conc 5 --binomial-start 33 --binomial-step -2.5
python fit_bhf_distribution_cli.py muestra.adt --dist-2d --pair delta-quad
```

<details><summary>Todas las opciones</summary>

```text
usage: fit_bhf_distribution_cli.py [-h] [--out-prefix OUT_PREFIX]
                                   [--center CENTER] [--vmax VMAX]
                                   [--norm-percentile NORM_PERCENTILE]
                                   [--variable {bhf,quad,delta}]
                                   [--fixed-bhf FIXED_BHF]
                                   [--shape {histograma,gaussiana,vbf,binomial,czjzek,czjzek-ext,lecaer}]
                                   [--czjzek-sigma CZJZEK_SIGMA]
                                   [--fix-czjzek-sigma]
                                   [--czjzek-delta0 CZJZEK_DELTA0]
                                   [--fix-czjzek-delta0]
                                   [--binomial-conc BINOMIAL_CONC]
                                   [--binomial-neighbors BINOMIAL_NEIGHBORS]
                                   [--binomial-start BINOMIAL_START]
                                   [--binomial-step BINOMIAL_STEP]
                                   [--fit-conc]
                                   [--vbf-components VBF_COMPONENTS]
                                   [--vbf-sigma-min VBF_SIGMA_MIN]
                                   [--vbf-sigma-max VBF_SIGMA_MAX]
                                   [--vbf-sigma-min-y VBF_SIGMA_MIN_Y]
                                   [--vbf-sigma-max-y VBF_SIGMA_MAX_Y]
                                   [--reg-mode {tikhonov,tv,maxent}]
                                   [--profile {Lorentziana,Voigt}]
                                   [--voigt-sigma VOIGT_SIGMA]
                                   [--delta-slope DELTA_SLOPE]
                                   [--quad-slope QUAD_SLOPE] [--d13 D13]
                                   [--d23 D23]
                                   [--kernel-treatment {1er_orden,hamiltoniano}]
                                   [--kernel-eta KERNEL_ETA]
                                   [--source-polarized]
                                   [--source-bhf SOURCE_BHF]
                                   [--source-theta SOURCE_THETA]
                                   [--absorber-theta ABSORBER_THETA]
                                   [--dist-2d]
                                   [--pair {bhf-quad,delta-quad,bhf-delta}]
                                   [--qmin QMIN] [--qmax QMAX]
                                   [--nbins-quad NBINS_QUAD]
                                   [--alpha-quad ALPHA_QUAD] [--delta DELTA]
                                   [--quad QUAD] [--gamma GAMMA] [--bmin BMIN]
                                   [--bmax BMAX] [--nbins NBINS]
                                   [--alpha ALPHA] [--no-fit-baseline]
                                   [--no-fit-slope] [--baseline BASELINE]
                                   [--slope SLOPE] [--sharp-bhf SHARP_BHF]
                                   [--sharp-delta SHARP_DELTA]
                                   [--sharp-quad SHARP_QUAD]
                                   [--sharp-gamma SHARP_GAMMA] [--scan-alpha]
                                   [--alpha-min ALPHA_MIN]
                                   [--alpha-max ALPHA_MAX]
                                   [--alpha-count ALPHA_COUNT] [--plot]
                                   [--edge-anchor B]
                                   [--intensity-convention {depth,area}]
                                   [--line-asym A]
                                   [--sextet-pattern {alpha_fe,normos}]
                                   input

Ajusta una distribución hiperfina P(BHF)/P(ΔEQ)/P(IS), 1D o 2D, a un espectro
doblado.

positional arguments:
  input                 Fichero .ws5/.adt (o CSV de velocidad)

options:
  -h, --help            show this help message and exit
  --out-prefix OUT_PREFIX
                        Prefijo de salida; por defecto <input>_bhf
  --center CENTER       Centro interno de doblado. Si se omite usa .RES o
                        búsqueda χ².
  --vmax VMAX           Velocidad máxima (mm/s). Si se omite usa .JOB/.PLT o
                        12.
  --norm-percentile NORM_PERCENTILE
                        Percentil para normalizar cuentas dobladas.
  --variable {bhf,quad,delta}
                        Variable de la distribución: bhf → P(BHF); quad →
                        P(ΔEQ) con BHF fijo; delta → P(δ), distribución de
                        desplazamiento isomérico (paridad con METHOD=8 de
                        NORMOS-DIST; con --fixed-bhf 0 y --quad 0 el kernel
                        son singletes, que es el caso de NORMOS, pero también
                        admite sexteto o doblete).
  --fixed-bhf FIXED_BHF
                        BHF fijo (T) del kernel con --variable quad/delta o
                        --pair delta-quad (0 = doblete).
  --shape {histograma,gaussiana,vbf,binomial,czjzek,czjzek-ext,lecaer}
                        Forma de la distribución (gaussiana = VBF con N=1 y
                        línea Lorentziana; czjzek/czjzek-ext = |ΔEQ| de un
                        gradiente de campo aleatorio, solo con --variable quad
                        y dobletes; lecaer = el mismo EFG en sextetes con
                        campo, DISTRI=4 + METHOD=7 de NORMOS: --variable quad
                        con --fixed-bhf > 0, malla en e²qQ/2 con signo).
  --czjzek-sigma CZJZEK_SIGMA
                        Czjzek: σ inicial (mm/s). Equivale a √(STG² + DTQ²) de
                        NORMOS-DIST.
  --fix-czjzek-sigma    Czjzek: no ajustar σ (requiere --czjzek-sigma).
  --czjzek-delta0 CZJZEK_DELTA0
                        Czjzek extendido: ΔEQ₀ inicial (mm/s).
  --fix-czjzek-delta0   Czjzek extendido: no ajustar ΔEQ₀ (requiere --czjzek-
                        delta0).
  --binomial-conc BINOMIAL_CONC
                        Binomial (NORMOS DISTRI=3): concentración de soluto en
                        % (CONC). Fija salvo --fit-conc.
  --binomial-neighbors BINOMIAL_NEIGHBORS
                        Binomial: nº de posiciones vecinas (NORMOS usa 12).
  --binomial-start BINOMIAL_START
                        Binomial: valor de la variable sin vecinos de soluto
                        (BHF/QUA/ISO de NORMOS). Por defecto --bmin.
  --binomial-step BINOMIAL_STEP
                        Binomial: cambio por vecino (DTB/DTQ/DTI de NORMOS).
                        Por defecto (bmax-bmin)/vecinos.
  --fit-conc            Binomial: ajustar también la concentración.
  --vbf-components VBF_COMPONENTS
                        Número de gaussianas del VBF (solo --shape vbf).
  --vbf-sigma-min VBF_SIGMA_MIN
                        Gaussiana/VBF: σ mínima común a todas las gaussianas,
                        en unidades de la variable (eje X en 2D). 0 =
                        automático (1e-3 en 1D, ¼ de paso de malla en 2D).
  --vbf-sigma-max VBF_SIGMA_MAX
                        Gaussiana/VBF: σ máxima común a todas las gaussianas
                        (eje X en 2D). 0 = automático (anchura del rango).
  --vbf-sigma-min-y VBF_SIGMA_MIN_Y
                        Gaussiana/VBF 2D: σ mínima del eje Y (mm/s). 0 =
                        automático.
  --vbf-sigma-max-y VBF_SIGMA_MAX_Y
                        Gaussiana/VBF 2D: σ máxima del eje Y (mm/s). 0 =
                        automático.
  --reg-mode {tikhonov,tv,maxent}
                        Regularizador del histograma Hesse-Rübartsch.
  --profile {Lorentziana,Voigt}
                        Perfil de línea del kernel.
  --voigt-sigma VOIGT_SIGMA
                        Anchura gaussiana instrumental (mm/s) con --profile
                        Voigt.
  --delta-slope DELTA_SLOPE
                        Correlación lineal δ(H): dδ/dH (mm/s por unidad de la
                        malla). 0 = clásico.
  --quad-slope QUAD_SLOPE
                        Correlación lineal ΔEQ(H): dΔEQ/dH. 0 = clásico.
  --d13 D13             Razón de áreas de las líneas (1,6)/(3,4) del kernel
                        sextete (convenio NORMOS D13; 3 = patrón estándar).
                        Solo --shape histograma.
  --d23 D23             Razón de áreas de las líneas (2,5)/(3,4) del kernel
                        sextete (convenio NORMOS D23; 2 = polvo, 0-4 =
                        textura). Solo --shape histograma.
  --kernel-treatment {1er_orden,hamiltoniano}
                        Física del kernel sextete: '1er_orden' clásico o
                        'hamiltoniano' (promedio de polvo del Hamiltoniano
                        completo; --quad pasa a ser el módulo del EFG
                        aleatorio, análogo exacto del EXACT/QUP de NORMOS-
                        DIST). Solo --shape histograma.
  --kernel-eta KERNEL_ETA
                        Asimetría η del EFG con --kernel-treatment
                        hamiltoniano.
  --source-polarized    Fuente POLARIZADA (paridad METHOD=4/POLAR de NORMOS-
                        DIST): kernel de peine 36 líneas por selección de
                        helicidad. Solo --shape histograma con --variable bhf.
  --source-bhf SOURCE_BHF
                        Campo hiperfino de la FUENTE (T) con --source-
                        polarized.
  --source-theta SOURCE_THETA
                        Ángulo fuente-haz (grados) con --source-polarized (0 =
                        paralelo, validado).
  --absorber-theta ABSORBER_THETA
                        Ángulo campo del absorbente-haz (grados) con --source-
                        polarized (0 = alineado).
  --dist-2d             Distribución bidimensional (pareja en --pair):
                        histograma regularizado, o con --shape gaussiana/vbf
                        gaussianas bivariantes (A, μ, σ, ρ).
  --pair {bhf-quad,delta-quad,bhf-delta}
                        Pareja de variables en modo 2D: bhf-quad → P(BHF, ΔEQ)
                        (por defecto), delta-quad → P(IS, ΔEQ), bhf-delta →
                        P(BHF, IS). La primera usa --bmin/--bmax/--nbins y la
                        segunda --qmin/--qmax/--nbins-quad.
  --qmin QMIN           Mínimo de la segunda variable en modo 2D (mm/s). Por
                        defecto −1 para ΔEQ con campo, 0 para ΔEQ sin campo,
                        −1 para IS.
  --qmax QMAX           Máximo de la segunda variable en modo 2D (mm/s). Por
                        defecto 1 para ΔEQ con campo, 3 sin campo, 2 para IS.
  --nbins-quad NBINS_QUAD
                        Bins de la segunda variable en modo 2D.
  --alpha-quad ALPHA_QUAD
                        Regularización en la dirección de la segunda variable
                        (2D); por defecto igual a --alpha.
  --delta DELTA         δ (desplazamiento isomérico) fijo. Por defecto intenta
                        .RES o 0.
  --quad QUAD           ΔEQ fijo. Por defecto intenta .RES/.JOB o 0.
  --gamma GAMMA         Γ FWHM fija. Por defecto intenta WID de .RES o 0.36.
  --bmin BMIN           Mínimo de la malla (T para bhf, mm/s para quad/delta).
                        Por defecto 0 T / 0 mm/s / −1 mm/s.
  --bmax BMAX           Máximo de la malla (T para bhf, mm/s para quad/delta).
                        Por defecto 50 T / 3 mm/s / 2 mm/s.
  --nbins NBINS         Número de bins de la malla
  --alpha ALPHA         Regularización α
  --no-fit-baseline     Fija la línea base
  --no-fit-slope        Fija la pendiente
  --baseline BASELINE   Línea base inicial/fija
  --slope SLOPE         Pendiente inicial/fija
  --sharp-bhf SHARP_BHF
                        Añade un sextete nítido no regularizado con este BHF.
                        Repetible, p.ej. --sharp-bhf 33
  --sharp-delta SHARP_DELTA
                        δ de los sextetes nítidos; por defecto usa --delta
  --sharp-quad SHARP_QUAD
                        ΔEQ de los sextetes nítidos; por defecto usa --quad
  --sharp-gamma SHARP_GAMMA
                        Γ de los sextetes nítidos; por defecto usa --gamma
  --scan-alpha          Además escanea α para una L-curve simple
  --alpha-min ALPHA_MIN
  --alpha-max ALPHA_MAX
  --alpha-count ALPHA_COUNT
  --plot                Guarda PNG con el espectro y la distribución
  --edge-anchor B       Anclaje de los extremos de la malla (BETA1/BETA2 de
                        NORMOS-DIST): fuerza P->0 en el primer y último bin. 0
                        = sin anclaje. Útil para que el histograma no apile
                        peso espurio en el borde.
  --intensity-convention {depth,area}
                        Razones de intensidad entre líneas del kernel: 'depth'
                        (profundidad, histórico) o 'area' (AREA, convenio
                        D13/D23 de NORMOS). Solo difieren si las anchuras
                        relativas no son 1.
  --line-asym A         Asimetría de línea por interferencia (AKS de NORMOS-
                        SITE): el perfil se multiplica por 1 - A*(v-v0)/Γ. 0 =
                        línea simétrica.
  --sextet-pattern {alpha_fe,normos}
                        Convenio de posiciones del sexteto del kernel:
                        'alpha_fe' (patrón publicado de α-Fe, por defecto) o
                        'normos' (derivado de los momentos nucleares, como
                        NORMOS-SITE).
```
</details>

Ver también: [Distribuciones](ES-Distribuciones) · [Ajuste en serie](ES-Ajuste-en-serie)
