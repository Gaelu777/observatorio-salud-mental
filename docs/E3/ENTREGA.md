# Ficha de entrega — E3 · Mapa multivariado y sello

| Campo | Valor |
|---|---|
| Tag | `e3` |
| Equipo | Gael Alexandro Cortez Sarmienta · Luis Alejandro Mendoza Peñaloza |
| Fecha de entrega | Lunes 30 de noviembre de 2026 |
| Relatoría | [`docs/relatoria-E3.md`](../relatoria-E3.md) |

> Actualizada el 2026-11-30. Lo que sigue pendiente se declara como tal, no se da por hecho.

Leyenda: ✔ hecho · ◐ parcial · ⏳ pendiente

---

## 1. Análisis Estadístico (unidad 5)

| Criterio | Puntos | Evidencia | Estado |
|---|---|---|---|
| Matriz multivariada (≥ 5 variables) y normalidad multivariada | 15 | 65 localidades × 8 variables, matrices de covarianzas y correlaciones, Mardia (asimetría y curtosis) y Q-Q de Mahalanobis: [`multivariado.md`](multivariado.md) §1–2, [`02_qq_mahalanobis.png`](multivariado/02_qq_mahalanobis.png) | ✔ |
| Componentes principales | 35 | PCA sobre correlaciones (estandarizado), sedimentación, varianza explicada, cargas y biplot. CP1 "Urbanización y acceso a psicólogos", CP2 "Vulnerabilidad del hogar": [`multivariado.md`](multivariado.md) §3–4, [`04_biplot.png`](multivariado/04_biplot.png) | ✔ |
| MANOVA | 25 | Wilks y Pillai para zona (2 grupos) y nivel de oferta (3 grupos), M de Box, permutación y por qué no es lo mismo que varios ANOVA: [`multivariado.md`](multivariado.md) §5 | ✔ |
| Mapa en el tablero | 15 | Pestaña del mapa en [`tablero/app.py`](../../tablero/app.py) con su interpretación para la cliente | ✔ Publicado en Streamlit Community Cloud: https://observatorio-salud-mental-vyrgymlplzflapp2qsupak.streamlit.app/ |

**Reproducir:** `python src/multivariado.py` (unos 25 s). La prueba `test_multivariado_reproducible` comprueba el resultado.

## 2. Calidad en SI (temas 4.3 a 4.7)

| Criterio | Puntos | Evidencia | Estado |
|---|---|---|---|
| Cierre de la auditoría | 30 | La auditoría cruzada de E2 no se asignó; se sustituyó con una auditoría interna ISO/IEC 25010 y 25012 ([`auditoria-interna.md`](auditoria-interna.md)) y la revisión entre pares ([`revision-pares.md`](revision-pares.md)). Cierre de los 7 hallazgos con severidad, acción, evidencia y estado: [`cierre-auditoria.md`](cierre-auditoria.md). **0 críticos abiertos** | ✔ (4 cerrados, 2 aceptados con riesgo declarado, 0 abiertos) |
| Modelos de proceso | 25 | Autoevaluación MoProSoft y CMMI con brechas concretas, y tabla comparativa de ISO 9001, MoProSoft, SPICE, CMMI y PSP/TSP: [`modelos-proceso.md`](modelos-proceso.md) | ✔ |
| Retrospectiva PSP | 25 | Defectos por tipo y fase, rendimiento de las revisiones (91.7 %), completitud del registro y acciones para E4: [`retrospectiva-psp.md`](retrospectiva-psp.md). La exactitud de las estimaciones no se puede medir porque no se registraron estimados | ◐ |
| Tendencias | 10 | Observabilidad de datos aplicada al observatorio: [`tendencias.md`](tendencias.md) | ✔ |
| Solicitud del Sello TDL | — | Sección 4 de esta ficha | ◐ No cumple disponibilidad |

## 3. Ingeniería de Datos (tema 4.2)

| Criterio | Puntos | Evidencia | Estado |
|---|---|---|---|
| Optimización medida | 50 | Antes y después en tiempo, memoria, errores y calidad: captura −59 % de tiempo, −49 % de memoria y −100 % de descargas innecesarias; limpieza −26 % (Welch p = 0.0004); corridas fallidas por el cambio del DENUE de 2 de 2 a 0 de 5; salida idéntica byte a byte: [`optimizacion.md`](optimizacion.md), [`optimizacion/mediciones.csv`](optimizacion/mediciones.csv) | ✔ |
| Dataset publicado | 40 | Capa Oro (`data/oro/`) con licencia CC BY 4.0 ([`data/oro/LICENCIA.md`](../../data/oro/LICENCIA.md)), datasheet completo ([`datasheet.md`](datasheet.md)) y diccionario de columnas | ✔ El repositorio es **público** en GitHub (verificado el 2026-11-30), así que cualquiera puede descargar `data/oro/` sin cuenta. El datasheet se actualizó el 30-nov (hallazgo A-04) |
| Relatoría de etapa | 10 | [`docs/relatoria-E3.md`](../relatoria-E3.md) | ✔ |

---

## 4. Solicitud del Sello TDL

| Criterio | Umbral | Valor medido | Evidencia | ¿Cumple? |
|---|---|---|---|---|
| Disponibilidad de la captura | ≥ 95 % en los últimos 14 días | 83.3 % (5 de 6 días, del 24 al 29-nov); MTTR 8 h 36 min | `data/bitacora/capturas.csv`, [`cierre-auditoria.md`](cierre-auditoria.md) | **No.** Está por debajo del 95 % y la ventana es de 6 días, no de 14 |
| Completitud de Oro (ISO/IEC 25012) | ≥ 95 % | 100 % | `data/oro/diccionario_oro.csv`, [`../E2/evaluacion-iso.md`](../E2/evaluacion-iso.md) | ✔ |
| Cobertura de pruebas | ≥ 60 % | ≥ 60 % (lo exige la CI en el commit del tag) | Job `pruebas` de `.github/workflows/ci.yml` (`--cov-fail-under=60`) | ✔ |
| Secretos expuestos | 0 | 0 | Job `secretos` (gitleaks) de la CI | ✔ |
| Hallazgos críticos de auditoría abiertos | 0 | 0 | [`cierre-auditoria.md`](cierre-auditoria.md) | ✔ |
| Reproducibilidad | Un tercero clona y obtiene lo mismo | Oro idéntico (tolerancia 1e-9) | `test_reproducibilidad`, [`../../COMO-EJECUTAR.md`](../../COMO-EJECUTAR.md) | ✔ |

## 5. Lista de revisión antes del tag (de `docs/plan-sqa.md` §5)

- [ ] La CI está en verde en el commit del tag.
- [x] No hay archivos de Bronce modificados a mano (`git diff main...entrega-e3 -- data/bronce` está vacío).
- [ ] Hay una entrada nueva en el PSP de cada integrante. Gael: D12 en defectos y sesiones del 24 al 30-nov (reconstruidas con las horas de los commits). Luis: revisión y auditoría del 26-nov.
- [x] Todas las rutas de esta ficha existen (verificado con un script el 2026-11-30).
- [x] No hay datos personales: solo agregados del INEGI y establecimientos sin nombre ni teléfono.
- [ ] No hay credenciales (lo confirma el job `secretos` de la CI).
- [ ] Revisó esta ficha el integrante que no la escribió: ________
