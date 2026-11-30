# Retrospectiva PSP — E0 a E3

**Fecha:** 2026-11-30 · **Datos:** `calidad/tiempo-*.csv` y `calidad/defectos-*.csv` en el commit de esta entrega.
Todo número de este documento sale de esos archivos. Cuando un dato no está registrado, se dice que no está; no se estima por fuera del registro.

## 1. Qué tan completo está el registro

Antes de interpretar algo hay que reconocer qué tan completo es lo que se registró. Ese es el primer hallazgo de la retrospectiva.

| Integrante | Filas de tiempo | Con duración medida | Periodo cubierto | Lo que hay en git pero no en el PSP |
|---|---|---|---|---|
| Gael | 21 | 12 (80 min, todas del 23-nov) | Del 23 al 30-nov | Nada sin fila, pero las 9 filas del 24 al 30-nov se reconstruyeron con las horas de los commits: tienen hora de fin y no tienen duración |
| Luis | 10 | 5 con hora de inicio y fin (479 min de reloj); ninguna con tiempo neto | Del 12 al 26-nov, con huecos | — |

- **Gael** registró bien el primer día (hora de inicio y fin, sacadas de los commits; ver D8) y **dejó de registrar** después. El 30-nov se agregó una fila por sesión de trabajo del 24 al 30-nov, con la hora del commit como fin. Se sabe **cuándo** se trabajó, pero no **cuánto**.
- **Luis** reconstruyó de memoria lo anterior al 25-nov y lo marcó como estimado o no recordado, que es lo correcto. Desde el 25-nov sí anotó horas reales, pero no las interrupciones, así que no hay `delta_min`.
- **Consecuencia:** no se pueden calcular la productividad (LOC/h), la densidad de defectos por hora ni comparar el esfuerzo entre etapas. Hacerlo con este registro daría números falsos.

## 2. Exactitud de las estimaciones

**No se puede medir.** El formato del registro de tiempo no tiene columna de tiempo estimado, y nadie anotó un estimado antes de empezar una tarea. Es la brecha B2 que ya marcaba [`modelos-proceso.md`](modelos-proceso.md).

La única referencia de plan contra real está en la relatoría de E2: la confirmación del experimento predijo 0.45 s y midió 0.54 s (+20 %). Pero eso es una estimación del *producto*, no del *esfuerzo*.

## 3. Defectos

Solo Gael registró defectos: **12** (D1 a D12). Luis no registró defectos propios. Las 7 observaciones que hizo como revisor (R1 a R3 y A-01 a A-04) son defectos del producto de Gael encontrados en revisión, y están en [`cierre-auditoria.md`](cierre-auditoria.md).

### Por tipo

| Tipo | n | Defectos |
|---|---|---|
| 50-Interfaz | 2 | D1 (URL obsoleta del INEGI), D12 (encabezados del DENUE) |
| 70-Datos | 2 | D2 (tabuladores en 2018–2019), D11 (pyarrow quita ceros) |
| 60-Verificación | 2 | D3, D9 |
| 80-Función | 2 | D5, D10 |
| 10-Documentación | 2 | D6, D8 |
| 40-Asignación | 1 | D4 |
| 20-Sintaxis | 1 | D7 |

**Patrón:** 4 de 12 defectos (interfaz y datos) vienen de **suposiciones sobre las fuentes del INEGI**: una URL, un formato, un tipo de dato o un encabezado. Son los que más cuestan (ver abajo) y los que las pruebas unitarias no detectan, porque las pruebas usan los mismos supuestos.

### Por fase de inyección y de remoción

| Fase de inyección | n | Tiempo de corrección registrado | Promedio |
|---|---|---|---|
| Diseño | 3 | 25 min (2 de 3; el de D12 no se midió) | **12.5 min** |
| Código | 8 | 34 min | **4.3 min** |
| Documentación | 1 | 3 min | 3 min |

| Fase de remoción | n | % |
|---|---|---|
| Pruebas | 8 | 67 % |
| Revisión | 3 | 25 % |
| **Producción** (lo detectó la bitácora del pipeline) | 1 | 8 % |

- Corregir un defecto de diseño costó **unas 3 veces más** que uno de código, y el único que llegó a producción (D12) fue de diseño. Coincide con lo que predice el PSP: entre más tarde se detecta un defecto, más cuesta.
- "Producción" no está en la lista de fases de `calidad/README.md`. Se agregó para D12 porque el defecto **escapó** de todas las fases, y registrarlo como "Pruebas" escondería justo eso.

### Rendimiento (yield) de las revisiones

| Indicador | Valor | Meta | |
|---|---|---|---|
| OC3: defectos removidos en Revisión o Pruebas | 11 de 12 = **91.7 %** | ≥ 80 % | ✔ |
| Yield del proceso (removidos antes de llegar a producción) | **91.7 %** | — | |
| Defectos removidos solo por revisión | 3 de 12 = 25 % | — | |
| Hallazgos de la revisión entre pares y la auditoría de E3 | 7 (0 críticos, 5 mayores, 2 menores) | — | |
| Defectos encontrados por el revisor en el código del arreglo `914774e` | 0 | — | |

- Hasta E2, la revisión era **autorrevisión** del mismo desarrollador y encontró 3 defectos.
- La revisión de otra persona en E3 encontró 7 problemas que la autorrevisión no vio. Ninguno es de código: todos son de **completitud de la entrega y de los datos** (actualidad, disponibilidad, publicación y una fecha desfasada).
- La revisión entre pares atrapa otro tipo de problema que las pruebas: las pruebas verifican que el código haga lo que se pensó, y la revisión verifica que lo que se pensó sea suficiente.

## 4. Distribución del tiempo registrado

| Fase | Gael (min netos, 23-nov) | Luis (min de reloj, 25 y 26-nov) |
|---|---|---|
| Planeación | 35 | — (unos 270 min estimados de memoria el 12-nov; no se suman) |
| Diseño | 10 | sin duración registrada |
| Código | 18 | sin duración registrada |
| Pruebas | 5 | — |
| Revisión | 6 | 124 (revisión entre pares, 59; auditoría interna, 65) |
| Documentación | 6 | 355 (reconstrucción del PSP, 350; relatorías, 5) |

- Las dos columnas no son comparables (netos contra reloj, días distintos) y no se suman.
- **Lo que sí muestran:** Luis gastó **350 minutos en reconstruir un registro** que, llenado al momento, habría tomado unos cuantos minutos por sesión. Es el costo más claro de no registrar a tiempo.
- Gael tiene muy poco tiempo de código (18 min) porque el código se escribió con un asistente de IA (está en los comentarios de su registro). El tiempo humano se fue a planear, revisar y probar, pero después del 23-nov no se registró.

## 5. Consistencia con git

La regla de `CLAUDE.md` dice que la fase debe coincidir con la evidencia de git.

- **Luis, fila del 2026-11-23, fase `Codigo` ("Realización del código del proyecto"):** git no tiene commits de Luis antes del 2026-11-26 (`a9ff01e`, 14:06), y la relatoría de E2 dice que no se le atribuyen archivos ni commits concretos. Si ese día se discutió o se diseñó lo que otro programó, la fase correcta es Diseño. **Le toca a Luis revisarlo y corregirlo en su propio archivo;** esta retrospectiva no lo modifica.
- **Luis, revisión y auditoría del 26-nov:** coinciden con git. La auditoría terminó a las 14:05 y el commit `a9ff01e` es de las 14:06.
- **Gael, 23-nov:** coincide con git (D8 corrigió las horas con las de los commits).

## 6. Acciones para E4 (del 1 al 4 de diciembre)

| # | Acción | Indicador para verificarla |
|---|---|---|
| 1 | Registrar **cada sesión al terminarla**, con hora real e interrupciones. Gael retoma desde el 30-nov | Hay filas del 1 al 4-dic en ambos `tiempo-*.csv`, con `delta_min` |
| 2 | Agregar la columna `estimado_min` y llenarla **antes** de empezar | Error de estimación medible en la retrospectiva final |
| 3 | Por cada fuente nueva o cambio de formato, escribir una prueba con un **ejemplo real del formato** (como R3) antes de programar el extractor | Los defectos de interfaz y de datos se detectan en Pruebas, no en Producción |
| 4 | Mantener la revisión de otra persona antes de cada tag | Archivo de revisión por entrega con la lista §5 marcada |

## Limitaciones de esta retrospectiva

- Con 12 defectos de un solo integrante, los porcentajes son descriptivos y no permiten inferir nada.
- La duración del trabajo de E1 a E3 no está registrada (solo las horas de fin), así que la retrospectiva no puede decir cuánto costó cada etapa.
