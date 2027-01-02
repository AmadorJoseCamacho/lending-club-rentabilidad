# ¿Es rentable prestar dinero? Análisis de préstamos de Lending Club

**[Ver el tablero](https://amadorjosecamacho.github.io/lending-club-rentabilidad/)**

**Respuesta corta:** sí. De cada 100 dólares prestados quedaron 9 de ganancia, y 5,8
después de descontar la inflación.

## El encargo

Lending Club es una plataforma de EE. UU. que conecta a personas que piden
préstamos con inversionistas que ponen el dinero.

**Pregunta central:** ¿es rentable prestar dinero? ¿Lo que se gana con los que
pagan compensa lo que se pierde con los que no?

**Preguntas de apoyo:**

1. ¿Qué porcentaje de los préstamos se paga por completo?
2. ¿Cuánto se gana con un préstamo que se paga y cuánto se pierde con uno
   que falla?
3. ¿Qué notas de riesgo dejan ganancia y cuáles pérdida?
4. ¿Qué clientes son más rentables, según ingreso y motivo del préstamo?
5. ¿Los préstamos de qué años rindieron mejor y peor?
6. ¿Cuánta plata sigue en riesgo a la fecha de corte?
7. ¿Cómo cambia el porcentaje de aprobación por mes y por estado?

**Quién lo usaría:** los inversionistas y el área de riesgo.

## Resultados

Salen de 780.645 préstamos que cumplieron su plazo y terminaron. La ganancia es sobre el
monto prestado, y la real descuenta la inflación.

1. **El 84,8% se pagó por completo.** El 15,2% restante, no.
2. **Un préstamo pagado dejó 2.296 dólares en promedio; uno no pagado costó 4.984.**
   Aun así alcanza, porque son muchos más los que se pagan.
3. **A 36 meses, la nota B es la que más ganó: 5,3% real. La G perdió: −3,2%.** A 60
   meses todas las notas ganaron, entre 8,6% y 15,9% real.
4. **A mayor ingreso del cliente, mayor ganancia:** de 3,7% real en el rango más bajo a
   6,7% en el más alto. 8 de cada 10 piden para pagar otras deudas, y dejan cerca de 6%.
5. **El mejor año fue 2013, con 11,3% real, y el peor 2007, con −5,4%.**
6. **Quedaban 9.510 millones de dólares por cobrar** en marzo de 2019. El 3,8% de esos
   préstamos tenía algún atraso.
7. **Se aprobó el 7,6% de las solicitudes.** Por estado va de 4,4% en Misisipi a 9,9% en
   Minnesota.

**Qué haría:** prestar repartido en muchos préstamos, evitar la nota G a 36 meses,
considerar los 60 meses e investigar por qué se recuperan solo 10,7 de cada 100 dólares
no devueltos.

## La fuente

- Préstamos y rechazos: Kaggle, https://www.kaggle.com/datasets/wordsforthewise/lending-club
- Índice de precios: FRED, https://fred.stlouisfed.org/series/CPIAUCNS
- Periodo: préstamos de junio de 2007 a diciembre de 2018 y solicitudes rechazadas
  de mayo de 2007 a diciembre de 2018. Los pagos llegan hasta marzo de 2019.
- Datos estáticos: no se actualizan.

| Archivo | Contenido | Columnas | Peso |
|---|---|---|---|
| accepted_2007_to_2018Q4.csv.gz | Préstamos aprobados | 151 | 393 MB |
| rejected_2007_to_2018Q4.csv.gz | Solicitudes rechazadas | 9 | 255 MB |
| CPIAUCNS.csv | Índice de precios mensual de EE. UU., de 2007 a 2019 | 2 | 3 KB |

- Aprobados y rechazados no comparten un ID, así que no se pueden unir fila a fila.
- Sí comparten fecha, estado y monto. La antigüedad laboral también está en ambos,
  pero en rechazados no es confiable.

## Decisiones de carga

- **Bronze:** `copy into`, que carga solo los archivos nuevos.
- **Silver, rechazados:** `insert overwrite`. La fuente es estática y se carga completa,
  así que se reemplaza la tabla y no se generan duplicados.
- **Silver, aprobados:** `merge into` por `id_prestamo`. Actualiza los préstamos que
  ya existen y agrega los nuevos.
- **Gold, dimensiones:** `merge into`, para que cada fila conserve su clave entre
  cargas. `dim_fecha` usa `insert overwrite`, porque su clave se calcula de la fecha.
- **Gold, `fact_prestamos`:** `merge into` por `id_prestamo`. Un préstamo cambia con el
  tiempo, así que se actualiza si ya existe.
- **Gold, `fact_rechazos`:** `merge into` por fecha, ubicación, monto y dti, porque la
  fuente no trae un ID. Solo agrega lo que falta, aunque llegue atrasado.
- **Índice de precios:** `copy into` en bronze e `insert overwrite` en silver y gold,
  porque son 156 filas y se recalculan completas.
- **Liquid clustering por fecha** en `fact_prestamos` y `fact_rechazos`. Con menos de
  100 MB cada una casi no cambia la velocidad: queda preparado para cuando crezcan.
- **Semántica:** vistas, que no guardan datos y siempre muestran lo último de gold. Los
  resúmenes se calculan en unos 3 segundos, así que no hizo falta materializarlos.

## Modelo de datos

Tres tablas de hechos. Las dos primeras comparten fecha y ubicación, y la tercera usa
solo la fecha:

- `fact_prestamos`: una fila por préstamo aprobado.
- `fact_rechazos`: una fila por solicitud rechazada.
- `fact_ipc`: una fila por mes, con el índice de precios.

| Dimensión | Contenido | Por qué |
|---|---|---|
| `dim_fecha` | Año, trimestre y mes | La comparten las tres tablas de hechos |
| `dim_ubicacion` | Estado, región y población | La comparten préstamos y rechazos |
| `dim_riesgo` | Nota y subnota | La subnota es el detalle de la nota |
| `dim_producto` | Plazo, motivo y tipo de solicitud | Describen el préstamo que se pidió |
| `dim_perfil_cliente` | Antigüedad laboral, vivienda y verificación de ingreso | Describen a quien lo pidió |
| `dim_situacion` | Estado del préstamo, resultado y acuerdo | Describen cómo va o cómo terminó |

- **Campos agrupados por tema.** Una dimensión por cada campo obligaría a hacer más
  joins sin agregar información.
- **Montos, tasas e ingresos van en las tablas de hechos**, porque se suman o se
  promedian.
- **Un préstamo sin capital pendiente cuenta como pagado**, aunque la fuente lo
  muestre al día o atrasado. Los dados por perdidos siguen como perdidos.
- **La población es la del Censo 2010 de EE. UU.** Permite comparar préstamos por
  habitante, porque los estados más poblados suelen tener más préstamos.

## Capa semántica

| Vista | Una fila por | Responde |
|---|---|---|
| `v_prestamos` | Préstamo | Es la base de las dos siguientes y permite ver el detalle |
| `v_rentabilidad` | Mes, plazo, nota, motivo y rango de ingreso | Preguntas 1 a 5 |
| `v_cartera_vigente` | Mes, nota y situación de pago | Pregunta 6 |
| `v_aprobacion` | Mes y estado | Pregunta 7 |

- **Las vistas entregan cantidades y sumas, no porcentajes.** Los porcentajes se calculan
  al final, para que sean correctos con cualquier filtro.
- **La rentabilidad se mide con préstamos de plazo cumplido.** Son 785.915, y el 99,3%
  ya terminó. Los más recientes dan una idea falsa: solo han terminado los que fallaron
  pronto o se pagaron antes de tiempo.
- **La ganancia real descuenta la inflación** entre el mes de entrega y el del último
  pago. Es una medida exigente, porque supone que todo el dinero vuelve al final, cuando
  vuelve un poco cada mes.

## Job

`bronze → silver → gold → validaciones`

- Cada tarea parte solo si la anterior terminó bien. Todo demora unos 2 minutos y medio.
- **La última tarea comprueba los datos:** préstamos sin repetir, totales iguales entre
  silver y gold, filas con todas sus dimensiones y préstamos con su inflación. Si algo
  no cuadra, el job falla.
- **No tiene horario**, porque la fuente es estática. Se ejecuta a mano.

## Tablero

Hecho en HTML con Claude. Las preguntas y la historia que cuenta son mías.

Se publica con GitHub Pages desde `docs/index.html`. Lleva los datos ya resumidos dentro
del archivo, porque la fuente no cambia.

## Limitaciones

- No se puede saber si una persona rechazada fue aprobada después.
- La fecha de aprobados es la del préstamo y la de rechazados es la de la
  solicitud, así que el porcentaje de aprobación mensual es aproximado.
- La antigüedad laboral llega hasta "10 años o más", así que su promedio es menor que
  el real.
- La población es de un solo año, 2010, aunque los préstamos van de 2007 a 2018.
- La ganancia no descuenta los gastos de operar la plataforma, que la fuente no informa.
- La rentabilidad de los préstamos que aún no cumplen su plazo no se conoce todavía.