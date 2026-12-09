# SAM · Gemelo digital de un congelador de medicamentos

## Examen 3 · Estimación de la temperatura del medicamento

Esta rama usa el gemelo propio del Examen 2. El generador de E3 reutiliza
los balances, la cadena de calibración y las aperturas de `examen2.py`.
Emplea Python 3.14 y las dependencias fijadas en `requirements.txt`.

Ejecutar desde esta raíz. Para reproducir el ensayo de costo, establecer
`OPENBLAS_NUM_THREADS=1` antes de ejecutar la evaluación.

```text
python -m pip install -r requirements.txt
python -m e3.experimentos --fase comprobaciones
python -m e3.generar --fase desarrollo
python -m e3.experimentos --fase desarrollo
python -m e3.generar --fase prueba
python -m e3.experimentos --fase prueba
python -m e3.graficas
```

| Módulo o salida | Contenido |
| --- | --- |
| `e3/generar.py` | RK4 del gemelo a 1 s, termostato y adquisición calibrada cada 10 s. Genera nominal, puerta oculta, pérdida de mediciones (6 h a 6 h 10 min) y falla (4 a 6 h). |
| `e3/filtros.py` | Kalman lineal en forma de Joseph y PF bootstrap con 200 y 1.000 partículas. |
| `e3/config.json` | Parámetros fijados antes de la prueba, comunes a los filtros. |
| `salidas_e3/datos` | Mediciones y cambios de entradas disponibles en CSV independientes de la verdad. Los `nan` representan canales ausentes. |
| `salidas_e3/prueba` | Métricas, alarmas, costo, diagnósticos y trazas de la semilla 201 por escenario. |
| `e3/evidencia` | CSV de prueba, comprobaciones y resultados de desarrollo resumidos para auditoría. Los tiempos varían por equipo. |

Desarrollo con semillas 101–105 y prueba con 201–205. Se vuelven a
usar la planta, la puerta y la secuencia instrumental para los casos
de cada semilla. La puerta real solo se entrega al filtro en nominal
mediante el archivo de entradas. La verdad del producto y las etiquetas
de estabilidad se leen en la evaluación, una vez calculados los filtros.

La etapa inicial usó desviaciones de proceso por estado de
(0,030, 0,0025, 0,012) °C con puerta conocida y
(0,320, 0,0025, 0,012) °C con puerta oculta. El PF daba intervalos muy
estrechos. En desarrollo se incrementó la dispersión del producto,
se ordenó por temperatura del producto antes del remuestreo sistemático
y se comparó la robustez con varias dispersiones de aire. Con la
configuración final (0,070, 0,010, 0,018) y
(0,310, 0,010, 0,018) °C, se observó continuidad de actualización en
desarrollo. La prueba se realizó con esa configuración fija.

Para la sustentación, mostrar el generador y los tres CSV, la prueba de
mediciones ausentes, la evolución del tamaño efectivo y la tabla final.
Explicar los intervalos demasiado estrechos de los primeros ensayos,
la corrección aplicada y los límites que quedaron en la prueba. El
enunciado pide participación en cámara y voz real de cada integrante,
un máximo de diez minutos y un enlace institucional no listado.

## Antecedentes del Examen 2

Proyecto de Sistemas Avanzados de Medición. El modelo calcula la evolución
térmica del aire, las paredes y el medicamento con regulación del termostato,
fuga por el sello, aperturas de puerta y falla de refrigeración. La cadena de
medición simula RTD, NTC y lectura de pared, con calibración en baños virtuales,
validación independiente y propagación de incertidumbre mediante Monte Carlo.

La rama `examen-2` conserva la entrega reproducible de la primera parte.

## Reproducir la simulación y los resultados

Desde la raíz del repositorio, con **Python 3.14**:

```bash
python -m pip install -r requirements.txt
python examen2.py
```

El mismo archivo ejecuta todos los pasos en orden. Por defecto regenera las
salidas bajo `resultados/`. Usa una carpeta nueva para conservar los resultados
que ya tengas:

```bash
python examen2.py --salida resultados_reproducidos
```

| Salida | Contenido |
| --- | --- |
| `paso_01/` | Balances térmicos, ensayos con extracción constante y comprobación del paso de integración. |
| `paso_02/` | Series de temperatura, eventos de puerta y gráficas de la operación con termostato. |
| `final/` | Cadena ideal, validación de baños, propagación de incertidumbre, métricas y convergencia de Monte Carlo. |
| `final/mediciones_*.csv` y `final/verdad_*.csv` | Lecturas disponibles para los estimadores y temperaturas simuladas de referencia. Los índices 0–3 representan nominal, fuga doble, mejora de NTC y falla. |

La simulación integra a 1 s y registra mediciones cada 10 s. Las semillas
maestras son 101 para desarrollo y 201 para prueba. El experimento de
incertidumbre conserva sus lotes de 50 trayectorias y los sorteos base al
comparar escenarios. El bundle `SAM.bundle` de GitHub conserva el historial
local anterior a la consolidación.
