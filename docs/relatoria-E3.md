# Relatoría E3 · Observatorio de Salud Mental — Colima

**Equipo:** Gael Alexandro Cortez Sarmienta · Luis Alejandro Mendoza Peñaloza · **Periodo:** 24 al 30 de noviembre de 2026

## 1. Qué nos propusimos

- Optimizar el pipeline con mejoras **medidas** (antes y después) en tiempo, memoria y errores, sin cambiar los datos que produce.
- Publicar la capa Oro con licencia abierta y una ficha técnica (*Datasheet for Datasets*) que sirva a terceros.
- Construir una matriz multivariada (≥ 5 variables), reducirla con componentes principales y probar diferencias entre grupos con MANOVA.
- Cerrar la auditoría, evaluarnos con MoProSoft y CMMI, y hacer la retrospectiva PSP de E0 a E3.

## 2. Qué hicimos

| Fecha | Actividad | Responsable | Evidencia |
|---|---|---|---|
| 2026-11-24 | CI con ruff, pytest (cobertura ≥ 60 %), pip-audit y gitleaks; plan SQA y requerimientos | Gael | `e8fa98e`, `.github/workflows/ci.yml`, `docs/plan-sqa.md` |
| 2026-11-24 | Análisis multivariado de 65 localidades × 8 variables: Mardia, PCA y MANOVA con permutación | Gael | `5ede075`, `docs/E3/multivariado.md` |
| 2026-11-24 | Tablero Streamlit (pronóstico, oferta, mapa multivariado y calidad), diccionario de Oro y datasheet | Gael | `5ede075`, `tablero/app.py`, `docs/E3/datasheet.md` |
| 2026-11-24 | Optimización medida: huella HTTP en la captura y lectura de solo las columnas necesarias en Plata | Gael | `bd0ff0f`, `docs/E3/optimizacion.md` |
| 2026-11-24 | Autoevaluación MoProSoft y CMMI, y tabla comparativa de modelos | Gael | `docs/E3/modelos-proceso.md` |
| 2026-11-25/26 | El INEGI cambió los encabezados del DENUE; fallaron 2 corridas. Arreglo y nueva corrida exitosa | Gael | `914774e`, `data/bitacora/capturas.csv` |
| 2026-11-25/26 | Reconstrucción y registro de su PSP | Luis | `calidad/tiempo-luis-mendoza.csv`, `c3bd762` |
| 2026-11-26 | Revisión entre pares de E3 y del arreglo del DENUE | Luis | `a9ff01e`, `docs/E3/revision-pares.md` |
| 2026-11-26 | Auditoría interna ISO/IEC 25010 y 25012 (sustituye a la auditoría cruzada, que no se asignó) | Luis | `a9ff01e`, `docs/E3/auditoria-interna.md` |
| 2026-11-26 | Requirements propio del tablero para publicarlo en Streamlit Community Cloud | Gael | `5f149b8` |
| 2026-11-30 | Publicación del tablero en Streamlit Community Cloud | Gael | README (URL) |
| 2026-11-30 | Cierre de auditoría, retrospectiva PSP, prueba de regresión R3, datasheet actualizado, ficha de entrega | Gael | `docs/E3/cierre-auditoria.md`, `docs/E3/retrospectiva-psp.md` |

Horas por actividad: `calidad/tiempo-*.csv`. Las sesiones de Gael después del 23-nov se reconstruyeron con las horas de los commits: se conoce la hora de fin, pero no la de inicio ni la duración (ver la retrospectiva PSP, sección 1).

## 3. Qué decidimos y por qué

1. **La unidad del análisis multivariado son las 65 localidades de 500 habitantes o más, no los 10 municipios.** Con n = 10 y 8 variables, el MANOVA no tiene grados de libertad suficientes.
2. **PCA sobre la matriz de correlaciones.** La varianza de internet es más de 400 veces la de desocupación; sin estandarizar, el CP1 sería solo "internet".
3. **Pillai y una prueba de permutación para el MANOVA.** Mardia rechazó la normalidad multivariada y la M de Box rechazó la igualdad de covarianzas por zona, así que la conclusión no se apoya solo en la F clásica.
4. **En la captura no se descarga si la huella HTTP no cambió.** Se compara el tamaño y un ETag ya visto (o una fecha a ≤ 10 min). El ETag solo no bastaba, porque el INEGI tiene varios servidores con copias. *Ante la duda, se descarga.*
5. **La optimización solo cuenta si la salida es idéntica.** Se verificó con el SHA-256 de Plata antes y después.
6. **Licencia CC BY 4.0 para Oro.** Es compatible con los Términos de Libre Uso del INEGI, que piden citar la fuente.
7. **La auditoría cruzada se sustituyó con una auditoría interna.** No hubo equipo auditor asignado. Se prefirió declararlo y hacer una auditoría real con la otra persona del equipo como auditora, en vez de dejar el criterio vacío.

## 4. Qué salió mal y cómo lo corregimos

| Problema | Qué pasó | Corrección |
|---|---|---|
| **D12** (interfaz) | El 25-nov el INEGI cambió los encabezados del DENUE a mayúsculas y renombró `ageb` y `manzana`. Fallaron las corridas del 25 y 26-nov. Fue el único defecto que **llegó a producción**, y lo detectó la bitácora | `normalizar_columnas` acepta los dos formatos y, si falta una columna, falla con un mensaje claro. MTTR: 8 h 36 min. Desde entonces van 5 de 5 corridas exitosas |
| Error de medición | La primera medición de la limpieza incluía los 4 s que tarda importar pandas y escondía la mejora (7.7 contra 7.1 s, diferencia no significativa) | El cronómetro arranca después de las importaciones: 3.43 contra 2.54 s, p = 0.0004 |
| La huella con ETag no servía | 4 de 6 archivos se seguían descargando porque cada servidor del INEGI da su propio ETag | Regla de tamaño + ETag conocido o fecha a ≤ 10 min. Cada ETag nuevo se aprende solo después de confirmar el SHA-256 |
| La auditoría cruzada no ocurrió | No se asignó un equipo auditor | Auditoría interna con 4 hallazgos (3 mayores y 1 menor). Su cierre: 2 cerrados (incluye el tablero, publicado el 30-nov) y 2 aceptados |
| El PSP se dejó de llenar | Gael registró al momento solo el 23-nov (después se reconstruyó con git, sin duraciones); Luis tuvo que reconstruir de memoria y gastó 350 min en eso | Acción 1 de la retrospectiva: registrar al terminar cada sesión a partir del 30-nov |
| La bitácora no alcanza 14 días | La captura diaria empezó el 23-nov | Se reporta lo que hay (83.3 % en 6 días) y se declara que no cumple el umbral del Sello |

## 5. Qué aprendimos

### Ingeniería de Datos
- La mayor mejora no vino de procesar más rápido, sino de **no hacer trabajo innecesario**: evitar descargar 193 MB que no habían cambiado bajó la captura 59 %.
- Para saber si un archivo cambió hay que entender cómo lo sirve la fuente (varios servidores con ETag distinto), no solo cómo dice la teoría HTTP que debería funcionar.
- La bitácora de corridas convirtió una falla externa (el cambio del DENUE) en un dato medible: cuándo falló, cuánto tardó en recuperarse y cuántas corridas van bien desde entonces.

### Análisis Estadístico
- El PCA mostró que **acceso y necesidad son ejes casi independientes**: el CP1 (urbanización y acceso a psicólogos) y el CP2 (vulnerabilidad del hogar). El hueco de oferta está donde el CP2 es alto y el CP1 bajo: Madrid, Camotlán de Miraflores, Jala y la costa.
- El MANOVA y los ANOVA separados dan conclusiones distintas: por nivel de oferta, el MANOVA es significativo (Pillai p = 0.002) y ningún ANOVA aislado sobrevive a Bonferroni. La diferencia está en la *combinación* de variables.

### Calidad en los Sistemas de Información
- La revisión de otra persona encontró problemas que la autorrevisión no veía. No eran de código, sino de **completitud**: datos viejos, falta de evidencia de disponibilidad y el tablero sin publicar.
- Un registro PSP incompleto no se puede rescatar con análisis: sin estimados ni horas de E1 a E3, la retrospectiva solo puede describir los defectos.

## 6. Distribución del trabajo y evidencias

| Integrante | Actividades |
|---|---|
| Gael Alexandro Cortez Sarmienta | Desarrollo de la optimización, el análisis multivariado, el tablero, el datasheet y el arreglo del DENUE; acciones correctivas del cierre de auditoría; retrospectiva PSP y ficha de entrega. Commits `e8fa98e`, `5ede075`, `bd0ff0f`, `914774e`, `5f149b8` y los de esta entrega. |
| Luis Alejandro Mendoza Peñaloza | Revisor SQA y auditor interno: revisión entre pares de E3 y del arreglo del DENUE (12:00–12:59 del 26-nov) y auditoría interna ISO/IEC 25010 y 25012 (13:00–14:05 del 26-nov). Registro de su PSP. Commits `a9ff01e`, `c3bd762` y `27ab688`. |

- Optimización: `docs/E3/optimizacion/` (mediciones, resumen y gráfica).
- Multivariado: `docs/E3/multivariado/` (matrices, Q-Q, sedimentación, biplot y resultados del MANOVA).
- Calidad: `docs/E3/auditoria-interna.md`, `docs/E3/revision-pares.md`, `docs/E3/cierre-auditoria.md`, `docs/E3/retrospectiva-psp.md`, `docs/E3/modelos-proceso.md`.

## Uso de IA generativa

Se usó **Claude Code** (asistente de código de Anthropic) para:
- Escribir y depurar los scripts de `src/` y las pruebas.
- Calcular los indicadores de la bitácora y del PSP.
- Redactar los borradores de la documentación.

Cada resultado numérico sale de ejecutar los scripts del repositorio o de leer sus archivos de datos. Los integrantes revisaron el código y las conclusiones, y deben poder explicarlos en la defensa.
