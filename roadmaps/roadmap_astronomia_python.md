# Roadmap: De redetectar lo conocido a descubrir cosas reales

**Objetivo principal:** Pasar de mirar imágenes a hacer ciencia real — análisis de catálogos masivos, series temporales y cruce de datasets para descubrir objetos no catalogados.

**Entorno:** Google Colab (Python, sin instalación local).

**Habilidad cuello de botella:** No es la astronomía. Es `pandas`, estadística básica, ADQL (SQL astronómico) y, sobre todo, **saber cuándo no confiar en tu propio resultado**.

---

## Fase 0 — Redetectar un exoplaneta conocido ✅ COMPLETADA

**En qué consiste:** Descargar la curva de luz de TESS para Pi Mensae, limpiarla, plegarla por su período orbital y ver el tránsito de Pi Men c.

**Logrado:** Detecté la caída de brillo en fase 0 (profundidad ~300 ppm) usando `lightkurve` y un periodograma BLS.

**Habilidades adquiridas:** descargar series temporales, limpiar ruido (`flatten`, `remove_outliers`), plegar señal (phase folding), medir período con Box Least Squares.

---

## Fase 1 — Cerrar el ciclo físico ⬅️ SIGUIENTE

**En qué consiste:** Convertir la detección en medidas físicas completas y validarlas contra la verdad conocida.

- Calcular tamaño del planeta: `R_planeta ≈ R_estrella × √(profundidad)`
- Calcular período, duración del tránsito.
- Comparar mis números contra el **NASA Exoplanet Archive**.

**Entregable:** Una "ficha técnica" del planeta calculada por mí, contrastada con el catálogo oficial.

**Por qué importa:** Aprender a *validar* resultados contra la verdad conocida. Es la habilidad que separa un hallazgo real de un artefacto. No saltar esta fase.

---

## Fase 2 — Búsqueda a ciegas

**En qué consiste:** Tomar una estrella TESS *sin* planeta confirmado y correr el pipeline. Aquí el BLS ya no garantiza respuesta correcta.

- Distinguir señal real de falsos positivos: binarias eclipsantes, ruido sistemático, manchas estelares.

**Entregable:** Un pipeline que, dado un TIC ID, clasifica: "candidato / nada / artefacto" con justificación.

**Por qué importa:** Esto ya es literalmente lo que hacen los cazadores de planetas. Es donde más gente abandona, porque el falso positivo es tentador.

---

## Fase 3 — Catálogos masivos con Gaia + ADQL

**En qué consiste:** Saltar de una estrella a millones. Aprender ADQL (SQL astronómico) para consultar el catálogo Gaia (~2 mil millones de estrellas) sin descargar terabytes.

- Seleccionar una región del cielo, filtrar por movimiento propio y distancia.
- Encontrar un cúmulo estelar con clustering (DBSCAN).
- Construir un diagrama color-magnitud.

**Entregable:** Un cúmulo estelar identificado por mí a partir de datos crudos.

**Por qué importa:** El diagrama color-magnitud es la herramienta central de la astrofísica estelar. Aquí empieza el descubrimiento accesible para una persona sola.

---

## Fase 4 — Cross-matching (cruce de catálogos)

**En qué consiste:** Cruzar Gaia (óptico) con 2MASS / WISE (infrarrojo) para encontrar objetos con colores anómalos.

- Buscar: enanas marrones, estrellas con exceso infrarrojo (discos de polvo), cuásares ocultos.

**Entregable:** Una lista de objetos raros filtrados por mí.

**Por qué importa:** Aquí es donde se encuentran cosas genuinamente no catalogadas. Gente sin doctorado ha publicado hallazgos cruzando catálogos.

---

## Fase 5 — Anomalías a escala (Machine Learning)

**En qué consiste:** Aplicar ML sobre los catálogos que ya domino — detección de outliers y clasificación.

**Entregable:** Un detector de anomalías que escanea miles de objetos y señala los raros para revisión manual.

**Por qué importa:** Potencia todo lo anterior, no lo reemplaza. Opcional pero amplifica el alcance.

---

## Dónde está cada cosa (la verdad sin rodeos)

| Fases | Qué son realmente |
|-------|-------------------|
| 1–2 | Método científico aplicado. Difícil, pero todo conocido. |
| 3–4 | Descubrimiento real accesible para una persona sola. |
| 5 | Opcional. Amplifica, no reemplaza. |

---

## Herramientas clave

- `lightkurve` — series temporales de TESS/Kepler
- `astropy` — FITS, coordenadas, unidades (núcleo de todo)
- `astroquery` — descargar de archivos (MAST, Gaia, etc.)
- `pandas` + `numpy` — manejo de datos tabulares (la habilidad central)
- ADQL — consultar catálogos remotos
- `scikit-learn` — clustering (DBSCAN) y ML (Fases 3–5)

## Catálogos / archivos

- **MAST** — Hubble, JWST, TESS, Kepler
- **Gaia (ESA)** — ~2 mil millones de estrellas
- **2MASS / WISE** — infrarrojo
- **NASA Exoplanet Archive** — verdad de referencia para validar
