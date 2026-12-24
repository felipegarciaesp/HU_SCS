# HU_SCS
Código para determinar el Hidrograma Unitario del Soil Conservation Service (SCS) y los Hidrogramas de Escorrentía Directa (HED) de las cuencas definidas por el usuario. Las pérdidas (abstracciones) se calculan con el método de la Curva Número (CN).

## Archivos y flujo de trabajo

| Archivo | Para qué sirve |
|---|---|
| `HU_SCS.R` | Código completo. Lee `Inputs\Inputs.xlsx`, calcula los hidrogramas y escribe los resultados en `Outputs\`. |
| `Inputs\Inputs.xlsx` | Única planilla de entrada (6 pestañas, ver "Planilla Inputs"). |
| `Storms\Storms.xlsx` | Apoyo para construir las distribuciones temporales de tormenta. **El código no la lee**; lo que se usa está en la pestaña `Tormentas` de `Inputs.xlsx`. |
| `images\` | Imágenes usadas en este documento. |
| `Outputs\` | Se crea sola al ejecutar el código. |

Orden de uso: **1)** completar `Inputs\Inputs.xlsx`; **2)** ajustar `setwd()` al inicio de `HU_SCS.R` (carpeta donde está el repositorio); **3)** ejecutar `HU_SCS.R`.

Requiere R y el paquete `openxlsx`.

```text
HU_SCS/
|- HU_SCS.R
|- Inputs/
|  `- Inputs.xlsx
|- Storms/
|  `- Storms.xlsx          <- solo referencia, no la lee el código
|- Outputs/                <- creada automáticamente
`- images/
```

## ⚠️ Importante: carpeta Outputs

- Al inicio de cada ejecución **se borra todo el contenido de `Outputs`** (si la carpeta no existe, se crea). Si se quieren conservar resultados anteriores, hay que copiarlos antes de ejecutar.
- Si un archivo de `Outputs` está abierto en Excel, Windows puede impedir su eliminación o sobrescritura: cerrarlo antes de ejecutar.

## ⚠️ Importante: las dos ramas (`main` y `resultados_1`)

El repositorio tiene dos ramas. **Los cálculos son idénticos**; lo único que cambia es **cómo se agrupan y presentan los resultados** (carpetas, gráficos y hojas de Excel).

> Nota: la segunda rama se llama `resultados_1` en el repositorio.

| | `main` | `resultados_1` |
|---|---|---|
| Carpetas de salida | `Outputs\<cuenca>\<tormenta>\` | `Outputs\<cuenca>\T<periodo>\` |
| Archivo por carpeta | `HED_resultados.xlsx` | `HED_resultados.xlsx` |
| Gráficos (`HED_01.png`, `HED_02.png`…) | Uno por **periodo de retorno**. Compara las **duraciones** (una curva por duración) para una tormenta fija. | Uno por **duración**. Compara las **tormentas** (una curva por tormenta) para un periodo de retorno fijo. |
| Hoja `Resumen` de `HED_resultados.xlsx` | Q máx y volumen por periodo de retorno y duración (para esa tormenta). | Q máx y volumen por duración y tormenta (para ese periodo de retorno). |
| Hoja `HED_series` | Series de tiempo de esa cuenca y tormenta (todos los periodos y duraciones). | Series de tiempo de esa cuenca y periodo (todas las duraciones y tormentas). |
| Resumen entre cuencas | No existe. | `Outputs\Resumen\Caudal_maximo.xlsx` y `Outputs\Resumen\Volumen.xlsx` (ver "Resumen entre cuencas"). |

Dicho de otra forma: en `main` se separa por **tormenta** y se comparan duraciones; en `resultados_1` se separa por **periodo de retorno** y se comparan tormentas, y además se agrega un resumen que compara todas las cuencas. Los pasos 0 a 8 de "Estructura del código" son iguales en ambas ramas; solo difiere el paso 9 (exportación).

## Planilla Inputs

`Inputs\Inputs.xlsx` tiene 6 pestañas. Los nombres de las pestañas no deben modificarse. El código lee `HUS`, `Pp Max`, `CD`, `Ratios` y `Tormentas`; la pestaña `Info Cuencas` no se lee directamente, pero alimenta con fórmulas a `HUS`.

**Regla general:** el nombre de cada cuenca debe ser **idéntico** en `Info Cuencas`, `HUS`, `Pp Max` y `CD` (mismo texto y mismo orden de filas/columnas). Las cuencas que se procesan son las columnas de `Pp Max`.

Resumen de qué debe ser numérico:

| Pestaña | Campo | ¿Debe ser numérico? |
|---|---|---|
| `Info Cuencas` | Nombre de cuenca | No (texto) |
| `Info Cuencas` | Todos los demás parámetros | **Sí** |
| `HUS` | Paso temporal adoptado | **Sí**, distinto de 0 |
| `Pp Max` | Periodo de retorno (columna `T`) | No: puede ser texto (ej. `2-CC`), pero único |
| `Pp Max` | Precipitaciones máximas | **Sí** |
| `CD` | Duración (columna `Horas`) | **Sí** (se usa como número de horas) |
| `CD` | Coeficientes de duración | **Sí** |
| `Ratios` | Las tres columnas | **Sí** |
| `Tormentas` | Tiempo y precipitación | **Sí** (formato Porcentaje de Excel) |
| `Tormentas` | Nombre de la tormenta | No (texto) |

### Pestaña `Info Cuencas`

Una fila por cuenca. Columnas:

| Columna | Parámetro | Unidad | Notas |
|---|---|---|---|
| A | Cuenca (ID o nombre) | texto | Debe coincidir con las demás pestañas. |
| B | Área | km² | Numérico. Se usa también en el caudal peak. |
| C | Curva Número (CN) | adimensional | Numérico, mayor que 0 y menor o igual a 100. |
| D | Elevación mínima | msnm | Numérico. |
| E | Elevación máxima | msnm | Numérico. |
| F | Rango de elevación | m | **Fórmula**: `=E-D`. |
| G | Elevación media | msnm | Numérico. |
| H | Pendiente media del cauce principal | m/m | **Fórmula**: `=F/(I*1000)`. |
| I | Largo del cauce principal | km | Numérico. |
| J | Largo cauce – centro de gravedad | km | Opcional: no se usa en ninguna fórmula. |
| K | Velocidad media del cauce principal | m/s | Numérico, solo para el método de velocidad media. |
| M a Q | Tiempos de concentración calculados (hr) | hr | **Fórmulas** (ver abajo). |
| R | **Tiempo de Concentración Adoptado** | **hr** | **Obligatorio** (ver abajo). |

Tiempos de concentración calculados automáticamente por la planilla (con `L` = largo del cauce en km, `H` = rango de elevación en m, `S` = pendiente en m/m, `A` = área en km², `Zmed`/`Zmin` = elevaciones en msnm, `V` = velocidad media en m/s). Son los métodos de la Tabla 3.702.501.A del *Manual de Carreteras, Volumen 3* (MOP):

| Columna | Método | Fórmula (Tc en hr) |
|---|---|---|
| M | California Culverts Practice | `Tc = 0.95 · (L³ / H)^0.385` |
| N | Giandotti | `Tc = (4·√A + 1.5·L) / (0.8·√(Zmed − Zmin))` |
| O | SCS | `Tc = [100 · (L·1000/0.3048)^0.8 · (1000/CN − 9)^0.7 / (1900 · √(S·100))] / 60` |
| P | Normas Españolas | `Tc = [18 · L^0.76 / S^0.19] / 60` |
| Q | Velocidad media | `Tc = L / (3.6 · V)` |

![Tabla 3.702.501.A](images/Tabla_tiempos_concentracion_MC_Vol3.png)

Cada fórmula devuelve vacío si falta algún dato o si hay valores no válidos (ceros o negativos; CN mayor que 100).

**Tiempo de Concentración Adoptado (columna R):** es obligatorio para cada cuenca; si falta alguno el código se detiene. Su valor queda a criterio del usuario (promedio de todos los métodos, de algunos, un método en particular u otro valor justificado). La planilla trae por defecto `=AVERAGE(M, P)` (promedio California Culverts y Normas Españolas), que puede reemplazarse. Condiciones:

- Debe ser **numérico**.
- Debe ser mayor o igual a 10 minutos (aproximadamente 0.167 hr).
- Debe ingresarse en **horas**.

### Pestaña `HUS`

Parámetros del hidrograma unitario del SCS. Todo se calcula con fórmulas a partir de `Info Cuencas`; **el único dato que ingresa el usuario es el paso temporal adoptado (columna E)**.

| Columna | Parámetro | Fórmula (Tc = Tiempo de Concentración Adoptado) |
|---|---|---|
| A | Cuenca | Copia de `Info Cuencas` |
| B | Área (km²) | Copia de `Info Cuencas` |
| C | CN | Copia de `Info Cuencas` |
| D | Δ D propuesto (hr) | `ΔD = 0.133 · Tc` |
| E | **Δ D adoptado (hr)** | **Lo ingresa el usuario** |
| F | Tiempo al peak, Tp (hr) | `Tp = 0.6 · Tc + ΔD/2` |
| G | Tiempo base, Tb (hr) | `Tb = 5 · Tp` |
| H | Caudal peak, qp (m³/s/mm) | `qp = 0.208 · A / Tp` |

Reglas para el paso temporal (`ΔD adoptado`, llamado `dt` en el código):

- Debe ser **numérico**, **distinto de 0** y estar **en horas**. Si algún `dt` queda vacío o en 0, el código se detiene.
- Debe ser menor o igual al valor propuesto.
- Se recomienda que, expresado en minutos, sea divisor de 60 (por ejemplo 0.05 hr = 3 min), de modo que la discretización llegue exactamente a una hora.
- Se usa tanto para el hidrograma unitario como para el hietograma y el HED.
- Se recomienda que **todas las duraciones de la pestaña `CD` sean múltiplos del paso temporal**; si no, la última precipitación incremental no alcanza a completar la duración de la tormenta.

### Pestaña `Pp Max`

Precipitación máxima en 24 horas de cada cuenca para cada periodo de retorno.

- Primera columna (`T`): periodo de retorno. Puede ser texto (por ejemplo `2-CC`), pero **cada periodo debe ser único** (sin duplicados).
- Una columna por cuenca, con el nombre de la cuenca en el encabezado. Los valores (mm) deben ser **numéricos**.
- El código itera sobre **todas** las filas y columnas ingresadas: conviene completar solo los periodos de retorno relevantes.
- La pestaña no puede estar vacía ni tener un periodo sin datos; en ese caso el código se detiene.

### Pestaña `CD`

Coeficientes de duración: relación entre la precipitación de una duración dada y la precipitación máxima en 24 horas.

- Primera columna (`Horas`): duración de la tormenta en horas. Debe ser **numérica** (se usa para calcular tiempos) y no repetirse.
- Una columna por cuenca, con el mismo nombre que en `Pp Max`. Los coeficientes deben ser **numéricos**.
- El código itera sobre todas las duraciones ingresadas. No puede estar vacía ni tener una duración sin coeficientes.

### Pestaña `Ratios`

Ordenadas adimensionales del hidrograma unitario adimensional del SCS (NRCS, *National Engineering Handbook*, cap. 16). Se lee sin usar la primera columna como nombre de fila y solo se usan las dos primeras columnas:

| Columna | Contenido | ¿Se usa? |
|---|---|---|
| A | `t/Tp` (razón de tiempos) | Sí |
| B | `q/qp` (razón de caudales) | Sí |
| C | `Qa/Q` (curva de masa) | No (se lee, pero no se utiliza) |

Todos los valores deben ser **numéricos**. Normalmente no se modifica.

### Pestaña `Tormentas`

Distribuciones temporales de tormenta (curvas de masa adimensionales). Cada tormenta ocupa **dos columnas** y las tormentas se separan por **una columna vacía**:

| Fila | Columna izquierda | Columna derecha |
|---|---|---|
| 1 | `Tormenta N°X` (debe contener la palabra "Tormenta") | **Nombre** de la tormenta (texto) |
| 2 | `tiempo (%)` | `Pp (%)` |
| 3 en adelante | Tiempo acumulado | Precipitación acumulada |

Condiciones (el código se detiene con un mensaje si no se cumplen):

- Los valores son **numéricos** y están en **formato Porcentaje de Excel**, es decir, como fracciones entre 0 y 1 (el código los multiplica por 100).
- El tiempo debe partir en **0%** y terminar en **100%**; lo mismo para la precipitación.
- Las filas con alguna de las dos celdas vacías se ignoran.
- Debe haber una columna vacía entre una tormenta y la siguiente.
- El nombre de la tormenta no puede estar vacío y se usa en las carpetas y gráficos de salida.
- Debe existir al menos una tormenta.

## Estructura del código

`HU_SCS.R` se ejecuta de arriba hacia abajo. Orden de los cálculos:

### 0. Preparación

Limpia el ambiente, fija el directorio de trabajo (`setwd()`) y define `Inputs` y `Outputs`. Si `Outputs` existe, borra su contenido.

### 1. Funciones

- `Pp_ef_ac()`: precipitación efectiva acumulada por el método CN (ver paso 6).
- `read_file_data()`: lee una pestaña. Si `use_rownames = TRUE`, la primera columna pasa a ser el nombre de las filas.
- `read_tormentas()`: lee y valida la pestaña `Tormentas`.
- `validate_input_matrix()`: se detiene si una pestaña está vacía o tiene filas sin datos.
- `safe_name()`: limpia nombres (cuencas, tormentas, periodos) para usarlos como carpetas en Windows.

### 2. Lectura de los Inputs

1. `Tormentas`: se leen todas las tormentas; tiempo y Pp pasan de fracción a porcentaje (`× 100`).
2. `Pp Max` y `CD`: se leen y validan.
3. `Ratios`: columnas renombradas `t/Tp`, `q/qp`, `Qa/Q`.
4. `HUS`: columnas renombradas `Area`, `CN`, `dt propuesto`, `dt`, `Tp`, `Tb`, `qp`. Se verifica que `dt` no esté vacío ni sea 0.

Las cuencas a procesar son los nombres de columna de `Pp Max`.

### 3. Precipitación de diseño

Para cada cuenca, cada periodo de retorno `T` y cada duración `d`:

```
Pp(T, d) = Pp_max_24h(T) · CD(d)        [mm]
```

Se calcula con un producto exterior (cada precipitación máxima por cada coeficiente de duración).

### 4. Hidrograma unitario SCS

Para cada cuenca:

1. **Coordenadas del hidrograma unitario.** Con las razones de `Ratios`:

   ```
   qp* = (qp / A) · 1000                 [L/(s·mm·km²)]
   tiempo = (t/Tp) · Tp                  [hr]
   q      = (q/qp) · qp*                 [L/(s·mm·km²)]
   ```

2. **Discretización a `dt`.** Número de pasos `n = entero(Tb / dt) + 1`; el tiempo va de 0 a `n·dt` cada `dt`. El caudal se interpola linealmente (`approx`, `rule = 2`: fuera del rango se usa el valor extremo) sobre las coordenadas del paso anterior.

3. **Normalización a 1 mm.** Se verifica que el hidrograma unitario represente 1 mm de escorrentía directa:

   ```
   D = Σq · dt · 3600 / 1.000.000        [mm por mm de lluvia efectiva]
   q_normalizado = q / D
   ```

### 5. Hietograma de tormenta

Para cada cuenca, tormenta, periodo y duración se convierte la curva de masa adimensional en una curva dimensional:

```
tiempo (hr)       = (tiempo% / 100) · duración
Pp acumulada (mm) = (Pp% / 100) · Pp(T, d)
Pp incremental    = diferencia entre valores acumulados consecutivos (el primero es 0)
```

Luego se **reinterpola al paso `dt`** de la cuenca: nuevo tiempo `0, dt, 2dt, … ≤ duración`; la Pp acumulada se interpola linealmente y la incremental se recalcula como diferencia.

### 6. Precipitación efectiva (método CN)

Se aplica a cada valor de Pp acumulada (`P`, en mm):

```
S  = 25400 / CN − 254          [mm]
Ia = 0.2 · S                   [mm]
Pe = (P − Ia)² / (P − Ia + S)  si P ≥ Ia
Pe = 0                         si P < Ia
```

También devuelve 0 si `CN ≤ 0`, `CN > 100` o `P < 0`. La Pp efectiva incremental es la diferencia entre valores acumulados consecutivos.

### 7. Hidrograma de Escorrentía Directa (HED)

Para cada combinación de cuenca, tormenta, periodo y duración se **convoluciona** la Pp efectiva incremental (`P`, mm) con el hidrograma unitario normalizado (`U`, L/(s·mm·km²)):

```
q_conv = convolución(P, U)             [L/(s·km²)]
Q      = q_conv · A / 1000             [m³/s]
```

El tiempo del HED es `0, dt, 2dt, …` con la misma cantidad de pasos que `Q`.

### 8. Resultados por HED

Para cada HED se calcula:

```
Q máx    = máximo de Q                 [m³/s]
Volumen  = Σ Q · dt · 3600             [m³]
```

### 9. Exportación (varía según la rama)

Se crean carpetas con `safe_name()` y se escribe, por cada carpeta de salida, `HED_resultados.xlsx` y los gráficos PNG (1400×900, `HED_01.png`, `HED_02.png`…, numerados correlativamente para evitar rutas largas en Windows).

Hoja `Resumen`: columnas `cuenca`, `tormenta`, `T_(years)`, `Storm_Duration_(hrs)`, `Qmax_(cms)`, `Volumen_(m3)`.

Hoja `HED_series`: columnas `cuenca`, `tormenta`, `T_(years)`, `Storm_Duration_(hrs)`, `Time_(hr)`, `Q_(cms)`, `Pp_total_inc_(mm)`, `Pp_total_cum_(mm)`, `Pp_eff_inc_(mm)`, `Pp_eff_cum_(mm)`. Como el HED es más largo que la tormenta, la precipitación incremental se completa con 0 y la acumulada con su último valor.

Gráficos: Q (m³/s) v/s tiempo (hr), con eje Y hasta 1.05 veces el máximo de todas las curvas del gráfico, para poder compararlas.

Lo que cambia entre ramas se describe en la sección siguiente.

## Salidas según la rama

### Rama `main`

```text
Outputs/
`- <cuenca>/
   `- <tormenta>/
      |- HED_resultados.xlsx
      `- HED_01.png, HED_02.png, ...
```

- Una carpeta por cuenca y tormenta.
- Un gráfico por periodo de retorno (`HED_01` = primer periodo de `Pp Max`, etc.) con las **duraciones** superpuestas (leyenda `Duración`, arriba a la izquierda).
- `Resumen`: una fila por periodo y duración.

### Rama `resultados_1`

```text
Outputs/
|- Resumen/
|  |- Caudal_maximo.xlsx
|  `- Volumen.xlsx
`- <cuenca>/
   `- T<periodo>/
      |- HED_resultados.xlsx
      `- HED_01.png, HED_02.png, ...
```

- Una carpeta por cuenca y periodo de retorno (por ejemplo `T100`).
- Un gráfico por duración (`HED_01` = primera duración de `CD`, etc.) con las **tormentas** superpuestas (leyenda `Tormenta`, arriba a la derecha).
- `Resumen`: una fila por duración y tormenta.

#### Resumen entre cuencas

Solo en `resultados_1`. `Caudal_maximo.xlsx` (Q máx, m³/s) y `Volumen.xlsx` (m³) tienen **una pestaña por periodo de retorno** (`T<periodo>`) con:

- Título combinado en la primera fila.
- Una fila por combinación de duración y tormenta (columnas `T_(years)`, `Storm_Duration_(hrs)`, `Storm`) y una columna por cuenca con el valor correspondiente (`Q máx` o `Σ Q · dt · 3600`).
- Al pie, para cada cuenca, el **máximo** de la columna, la **duración** y la **tormenta** donde ocurre.

## Supuestos de funcionamiento

- El código debe ejecutarse con `setwd()` apuntando a la carpeta del repositorio (`Inputs\Inputs.xlsx` debe existir).
- Se procesan **todas** las combinaciones cuenca × tormenta × periodo de retorno × duración ingresadas; una planilla grande implica muchos archivos y tiempos de ejecución mayores.
- La Pp máxima de `Pp Max` se interpreta como la de 24 horas; las demás duraciones resultan de multiplicarla por `CD`.
- Se aplica la misma CN (de `HUS`) a toda la tormenta; no hay condiciones de humedad antecedente ni CN variable.
- Si falta un dato obligatorio, el código se detiene con un mensaje indicando qué corregir.
