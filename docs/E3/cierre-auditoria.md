# Cierre de auditoría — E3

**Fecha de cierre:** 2026-11-30 · **Responsable de las acciones:** Gael Alexandro Cortez Sarmienta · **Auditor:** Luis Alejandro Mendoza Peñaloza

## Origen de los hallazgos

- **Auditoría cruzada de E2: no se realizó.** No se asignó un equipo auditor ni se recibió reporte, y tampoco auditamos a otro equipo. No hay hallazgos externos que cerrar; no se inventan.
- **Sustituto acordado (26-nov):** una auditoría interna con ISO/IEC 25010 y 25012, hecha por el integrante que no desarrolló el pipeline: [`auditoria-interna.md`](auditoria-interna.md) (hallazgos A-01 a A-04).
- También se cierran las observaciones de la revisión entre pares de E3: [`revision-pares.md`](revision-pares.md) (R1 a R3).
- La severidad sigue la regla de [`docs/plan-sqa.md`](../plan-sqa.md) §6.

**Estados:** **Cerrado**: la acción está hecha y verificada con evidencia. **Aceptado**: el equipo no puede corregir la causa, así que el riesgo se declara y se vigila. **Abierto**: falta la acción.

## Resumen

| Severidad | Recibidos | Cerrados | Aceptados | Abiertos |
|---|---|---|---|---|
| Crítico | 0 | 0 | 0 | 0 |
| Mayor | 5 | 2 | 2 | 1 |
| Menor | 2 | 2 | 0 | 0 |
| **Total** | **7** | **4** | **2** | **1** |

**Hallazgos críticos abiertos: 0** (criterio del Sello TDL).

## Detalle

| ID | Hallazgo | Severidad | Acción correctiva | Evidencia | Estado |
|---|---|---|---|---|---|
| A-01 | La serie de defunciones termina en dic-2023: unos 35 meses de desfase contra la meta de ≤ 12 meses | Mayor | 1) Se verificó la fuente: el 2026-11-30, una petición de 1 byte a la ruta de 2024 y 2025 devuelve `200 text/html` (una página) en vez del ZIP; la de 2023 devuelve `206 application/x-zip-compressed`. **El INEGI todavía no publica 2024 en datos abiertos.** 2) El extractor ya recorre de 2018 al año en curso en cada corrida completa, así que el año nuevo entra solo cuando se publique. 3) El límite temporal se declaró en el datasheet | `src/extraer_defunciones.py` (`range(ANIO_INICIAL, date.today().year + 1)`), [`datasheet.md`](datasheet.md) §6, commit de este cierre | **Aceptado**: la causa está en la fuente, no en el pipeline |
| A-02 | La bitácora no tiene 14 días para acreditar disponibilidad ≥ 95 % ni calcular MTBF y MTTR | Mayor | La captura diaria sigue registrando cada corrida. Con los datos que hay (24 al 29-nov) se calculan la disponibilidad, el MTTR y el MTBF, y se declara que la ventana no alcanza los 14 días (ver la tabla de abajo) | `data/bitacora/capturas.csv`, [`ENTREGA.md`](ENTREGA.md) §4 | **Aceptado**: solo el tiempo lo resuelve; la ventana de 14 días se completa el 7-dic |
| A-03 | El tablero no está publicado: la cliente tiene que ejecutar el proyecto para verlo | Mayor | Se preparó la publicación en Streamlit Community Cloud: `tablero/requirements.txt` propio (commit `5f149b8`). Falta desplegarlo con la cuenta de GitHub del equipo y poner la URL en el README | `tablero/requirements.txt` | **Abierto** |
| A-04 | El datasheet decía que el DENUE era del 23-nov, pero Oro tiene la captura del 26-nov | Menor | Se actualizaron la versión y la fecha del datasheet, y se agregó la regla de que manda la columna `fecha_ingesta_max` | [`datasheet.md`](datasheet.md) §2 y §7, commit de este cierre | **Cerrado** |
| R1 | Faltaban entregables y la lista de revisión de E3 | Mayor | Se crearon `cierre-auditoria.md`, `retrospectiva-psp.md` y `docs/relatoria-E3.md`, y se actualizó la ficha. La lista §5 se marca en [`ENTREGA.md`](ENTREGA.md) antes del tag | Commit de este cierre | **Cerrado** |
| R2 | La rama `calidad-e3` estaba atrasada respecto de `main` | Mayor | Su commit se trajo a la rama `entrega-e3`, creada desde el `main` del 30-nov (incluye el arreglo del DENUE y las corridas del 27 al 29-nov) | `git log entrega-e3` | **Cerrado** |
| R3 | No había prueba de que los encabezados históricos del DENUE se conserven | Menor | Prueba de regresión `test_denue_conserva_encabezados_historicos` | `tests/test_pipeline.py`, job `pruebas` de la CI | **Cerrado** |

## Disponibilidad de la captura con la bitácora actual (A-02)

Datos: `data/bitacora/capturas.csv`, del 2026-11-24 al 2026-11-29.

| Métrica | Valor | Cómo se calculó |
|---|---|---|
| Corridas programadas (diarias) | 6, con 5 exitosas | Filas con `evento = schedule` |
| **Disponibilidad diaria** | **83.3 %** (5 de 6 días) | Días con corrida programada exitosa ÷ días observados. **No alcanza la meta de 95 %**, y la ventana es de 6 días, no de 14 |
| Corridas totales (incluye las manuales) | 8, con 6 exitosas (75 %) | Todas las filas |
| Episodios de falla | 1 (25 y 26-nov: el INEGI cambió los encabezados del DENUE) | Corridas fallidas consecutivas cuentan como un episodio |
| **MTTR** | **8 h 36 min** | De la primera falla (25-nov 22:03 UTC) a la primera corrida exitosa después del arreglo (26-nov 06:39 UTC) |
| MTBF | No se puede estimar con confianza | Con 1 sola falla en 5 días el valor (unos 5 días) no tiene sentido estadístico; se reportará con la ventana de 14 días |

Desde el arreglo (`914774e`) van **5 de 5 corridas exitosas** (26 al 29-nov).

## Lo que queda abierto

| ID | Qué falta | Quién | Cuándo |
|---|---|---|---|
| A-03 | Desplegar el tablero en Streamlit Community Cloud y poner la URL en el README y en `ENTREGA.md` | Gael | Antes del Demo Day (2-dic) |
| A-02 | Recalcular la disponibilidad con 14 días de bitácora | Gael | 7-dic, para el reporte final |
