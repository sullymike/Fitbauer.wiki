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

# Una serie: arranques encadenados, metadatos del nombre, una tabla
python mossbauer_fit_cli.py --template plantilla.json --spectrum T*.adt \
    --out serie.batch.json --chain previous --meta-regex '(?P<v>[0-9]+)K' \
    --table serie.tsv
```

Cada resultado lleva el diagnóstico del ajuste. Para muchos ajustes desde otro
programa, `--serve` mantiene un solo proceso: ver [El CLI como servidor](ES-Servidor-CLI).

<details><summary>Todas las opciones</summary>

```text
usage: mossbauer_fit_cli.py [-h] [--serve] [--template TEMPLATE]
                            [--spectrum SPECTRUM [SPECTRUM ...]] [--out OUT]
                            [--chain {previous,template}] [--stop-on-bad]
                            [--meta-regex REGEX] [--series SERIE.json]
                            [--table TABLA.tsv] [--vmax VMAX] [--bootstrap N]
                            [--profile-likelihood]
                            [--sextet-pattern {alpha_fe,legacy,normos}]
                            [--relax-convention {blume,normos}]
                            [--intensity-convention {depth,area}]
                            [--strategy {local,explore}] [--no-soft-bounds]
                            [--export-job FICHERO] [--src-frac F]
                            [--line-asym A]
                            [--fold {fold,single_sweep,two_branches}]
                            [--reverse-velocity] [--instrument NOMBRE]
                            [--instruments-dir DIR] [--quiet]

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

Equipo (opcional): con ``--instrument NOMBRE`` se usan las correcciones de
lectura, la forma de onda y el plegado del equipo guardado desde la GUI
(Archivo ▸ Importar… / Equipos y calibraciones…) y, para cada espectro, la
calibración del equipo vigente en su fecha de medida (incompatible con
``--vmax``). Con ``--instrument auto`` el equipo es el que reconoce el
(primer) espectro por su nombre o su cabecera. Sin ``--instrument`` todo
funciona como siempre::

    python mossbauer_fit_cli.py --template T.json --instrument "Lab B"         --spectrum enero.dat junio.dat --out serie.batch.json

El proceso es completamente headless: no necesita ningún display ni Tk. Se
apoya en ``core.session.HeadlessSession`` (la misma numérica que usa la GUI
a través de ``core.fit_engine``).

Salida (un espectro): el .json escrito contiene la misma estructura que una
sesión guardada desde la GUI (``session_payload``) más una sección
``batch_fit_result`` con los valores y errores del último ajuste, y, si se
pidieron, ``bootstrap`` y ``profile_likelihood``.

options:
  -h, --help            show this help message and exit
  --serve               Modo servidor: lee una petición JSON por línea de la
                        entrada estándar y escribe una respuesta JSON por
                        línea en la salida estándar (ver
                        docs/servidor_cli.md). Sin
                        --template/--spectrum/--out.
  --template TEMPLATE   Fichero .json de sesión que sirve como plantilla.
  --spectrum SPECTRUM [SPECTRUM ...]
                        Espectro(s) a ajustar: cuentas por canal (.ws5, .adt,
                        texto) o un fichero con su propio eje de velocidad
                        (velocidad–cuentas, p. ej. .fld de Moessfit; se usa
                        tal cual, sin doblar ni Vmax). Con varios, serie con
                        warm-start secuencial y un único JSON de salida.
  --out OUT             Fichero .json donde escribir el resultado.
  --chain {previous,template}
                        Serie: cada ajuste parte del anterior aceptado
                        (previous, por defecto) o todos de la plantilla
                        (template).
  --stop-on-bad         Serie: parar en el primer ajuste que falle o salga ✗;
                        los siguientes quedan pendientes.
  --meta-regex REGEX    Serie: metadato (temperatura, campo…) sacado del
                        nombre, p. ej. '(?P<v>\d+(?:\.\d+)?)\s*K'.
  --series SERIE.json   Serie: además, la serie para reabrirla en la GUI
                        (Herramientas → Ajuste en serie → Abrir serie...).
  --table TABLA.tsv     Serie: además, la tabla de resultados (TSV) con
                        diagnóstico y áreas relativas.
  --vmax VMAX           Sobrescribe vmax (mm/s) — útil si la calibración
                        varía.
  --bootstrap N         Errores por remuestreo Monte Carlo con N réplicas
                        (solo con un espectro).
  --profile-likelihood  Intervalos asimétricos 1σ/2σ por verosimilitud
                        perfilada (solo con un espectro).
  --sextet-pattern {alpha_fe,legacy,normos}
                        Patrón de posiciones del sexteto: 'normos' (derivado
                        de los momentos nucleares, como NORMOS-SITE; por
                        defecto) o 'legacy' (el histórico de Fitbauer hasta la
                        v5.2.4; 'alpha_fe' es su alias). Afecta al sexteto
                        discreto, al Hamiltoniano completo y al kernel de
                        distribución. Una Vmax calibrada antes de la v5.2.5 se
                        usa con 'legacy' o, con el patrón por defecto,
                        multiplicada por 0.999623.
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
                        las anchuras relativas no son 1. Sin la bandera, la de
                        la plantilla (un .JOB de NORMOS trae 'area'; una
                        plantilla sin dato, 'depth').
  --strategy {local,explore}
                        'local': un único punto de partida, los valores de la
                        plantilla, sin arranques desplazados al azar ni pasada
                        global automática (como la estrategia Local de la
                        GUI); si un parámetro acaba en su cota blanda
                        (profundidad 0.30), se reajusta desde esa solución con
                        la cota dura y se anota en bound_releases, no como
                        otro arranque. 'explore': multiarranque. Sin la
                        bandera manda la plantilla (fit_strategy) y, si no lo
                        dice, 'explore'.
  --no-soft-bounds      Sin cotas blandas: el ajuste usa desde el principio
                        las cotas duras (profundidad hasta 1, en vez de
                        trabajar en 0–0.30 y soltarla si se queda pegada).
                        Igual que "soft_bounds": false en la plantilla.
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
  --fold {fold,single_sweep,two_branches}
                        Plegado de las cuentas por canal (drive triangular):
                        'fold' (doblar; por defecto), 'single_sweep' (ya
                        doblado o un solo barrido: v lineal de −Vmax a +Vmax)
                        o 'two_branches' (espectro crudo sin doblar, cada
                        canal en su velocidad). Sobrescribe el de la
                        plantilla.
  --reverse-velocity    Invierte el sentido del eje de velocidad (equipos que
                        barren de + a −).
  --instrument NOMBRE   Equipo guardado (opcional): sus correcciones de
                        lectura, forma de onda y plegado, y para cada espectro
                        la calibración vigente en su fecha de medida. 'auto':
                        el equipo que reconoce el (primer) espectro por su
                        nombre o su cabecera. Incompatible con --vmax.
  --instruments-dir DIR
                        Carpeta de la biblioteca de equipos (por defecto la de
                        la GUI, ~/.config/mossbauer_fe33_gui/instruments).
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

# Un solo barrido sin doblar (o un CSV de velocidad y cuentas, tal cual);
# refinar δ, Γ y la razón D23; sitio nítido con su Γ fija
python fit_bhf_distribution_cli.py barrido.adt --fold single_sweep
python fit_bhf_distribution_cli.py muestra.adt --shape gaussiana --free delta,gamma,d23
python fit_bhf_distribution_cli.py muestra.adt --sharp-bhf 33 \
    --free sharp_delta,sharp_bhf
```

`--alpha auto` (por defecto) barre α y lo elige con la misma regla que la L-curve de
la GUI; el resumen dice qué regla decidió.

<details><summary>Todas las opciones</summary>

```text
usage: fit_bhf_distribution_cli.py [-h] [--out-prefix OUT_PREFIX]
                                   [--center CENTER] [--vmax VMAX]
                                   [--norm-percentile NORM_PERCENTILE]
                                   [--fold {fold,single_sweep,two_branches}]
                                   [--reverse-velocity] [--channel-sub N]
                                   [--unweighted]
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
                                   [--sharp-gamma SHARP_GAMMA] [--free FREE]
                                   [--scan-alpha] [--alpha-min ALPHA_MIN]
                                   [--alpha-max ALPHA_MAX]
                                   [--alpha-count ALPHA_COUNT] [--plot]
                                   [--edge-anchor B]
                                   [--intensity-convention {depth,area}]
                                   [--line-asym A]
                                   [--sextet-pattern {alpha_fe,legacy,normos}]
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
  --fold {fold,single_sweep,two_branches}
                        Plegado de las cuentas por canal (drive triangular),
                        como en el ajuste normal: 'fold' (doblar; por
                        defecto), 'single_sweep' (un solo barrido o ya
                        doblado: v lineal de −Vmax a +Vmax, sin doblar ni
                        recortar) o 'two_branches' (crudo sin doblar, cada
                        canal en su velocidad). Un fichero con eje de
                        velocidad propio (p. ej. CSV velocidad, cuentas) se
                        usa tal cual.
  --reverse-velocity    Invierte el sentido del eje de velocidad (equipos que
                        barren de + a −).
  --channel-sub N       Integra el kernel sobre la anchura del canal con N
                        nodos de Gauss-Legendre (1 = centro del canal, por
                        defecto). Es la «Integración por canal» de la GUI; con
                        Γ fija y canal no ≪ Γ, evaluar en el centro ensancha
                        P.
  --unweighted          Ajustar sin pesos (como antes): por defecto se pondera
                        con la σ Poisson de las cuentas dobladas, igual que la
                        interfaz.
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
                        --shape histograma, gaussiana o vbf.
  --d23 D23             Razón de áreas de las líneas (2,5)/(3,4) del kernel
                        sextete (convenio NORMOS D23; 2 = polvo, 0-4 =
                        textura). --shape histograma, gaussiana o vbf (1D).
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
                        (2D); por defecto igual a --alpha (también en el
                        barrido de --alpha auto/--scan-alpha; dado a mano,
                        queda fijo).
  --delta DELTA         δ (desplazamiento isomérico) fijo. Por defecto intenta
                        .RES o 0.
  --quad QUAD           ΔEQ fijo. Por defecto intenta .RES/.JOB o 0.
  --gamma GAMMA         Γ FWHM fija. Por defecto intenta WID de .RES o 0.36.
  --bmin BMIN           Mínimo de la malla (T para bhf, mm/s para quad/delta).
                        Por defecto 0 T / 0 mm/s / −1 mm/s.
  --bmax BMAX           Máximo de la malla (T para bhf, mm/s para quad/delta).
                        Por defecto 50 T / 3 mm/s / 2 mm/s.
  --nbins NBINS         Número de bins de la malla
  --alpha ALPHA         Regularización α del histograma, o «auto» (por
                        defecto): barre α y toma la esquina de la curva L
                        salvo que el criterio de discrepancia la descarte
                        (choose_alpha, lo mismo que la GUI); también en 2D.
                        Hasta la v6.0.0 el valor por defecto era 0.01, casi
                        sin regularizar.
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
  --free FREE           Parámetros a refinar alrededor del ajuste de P,
                        separados por comas: delta, quad, gamma, delta_slope,
                        quad_slope, d23 (razón 2-5/3-4, histograma, gaussiana
                        o vbf 1D), sharp (δ, ΔEQ, BHF y Γ de cada nítido), uno
                        a uno sharp_delta, sharp_quad, sharp_bhf, sharp_gamma
                        (p. ej. --free sharp_delta,sharp_bhf deja Γ del nítido
                        fija, como los demás programas) y sharp_int2 (su razón
                        2-5/3-4, en el resumen como d23). Es el mismo refinado
                        global que la GUI (refine_distribution_globals); el
                        valor dado es el de arranque.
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
  --sextet-pattern {alpha_fe,legacy,normos}
                        Patrón de posiciones del sexteto del kernel: 'normos'
                        (derivado de los momentos nucleares, como NORMOS-SITE;
                        por defecto) o 'legacy' (el histórico de Fitbauer
                        hasta la v5.2.4; 'alpha_fe' es su alias). Una Vmax
                        calibrada antes de la v5.2.5 se usa con 'legacy' o
                        multiplicada por 0.999623.
```
</details>

Ver también: [Distribuciones](ES-Distribuciones) · [Ajuste en serie](ES-Ajuste-en-serie)
