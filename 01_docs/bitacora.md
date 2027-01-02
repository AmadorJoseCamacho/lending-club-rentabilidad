# Bitácora

## 2026-12-24

- Bronze guarda todo como texto para conservar el dato original. Los tipos se
  asignan en silver.
- La carga usa `copy into`, que toma solo los archivos nuevos. Correrla dos
  veces no duplica datos.
- Aprobados y rechazados no se cruzan fila a fila: no existe un ID de persona.
- La rentabilidad se mide solo con préstamos terminados.
- Aprobados trae 33 filas que no son préstamos, sino textos con totales. Se
  excluyen en silver.

## 2026-12-25

**Préstamos aprobados**
- Pasan a silver 42 de las 151 columnas. El resto está casi vacío, no tiene datos
  antes de 2015, repite información o se relaciona poco con las pérdidas.
- De los préstamos terminados se pagó el 80%. Uno perdido cuesta $7.459 y uno
  pagado deja $2.327: la ganancia total es de 2,58 por cada 100 dólares prestados.
- 4.537 préstamos figuran al día, pero ya devolvieron todo el capital. Se clasifican
  como pagados.

**Solicitudes rechazadas**
- Pasan a silver 4 de las 9 columnas.
- `employment_length` se descarta aunque está casi completa: `< 1 year` salta de 29%
  a 83,5% entre 2009 y 2011, lo que apunta a un cambio en el registro.
- Una fila se cargó con las columnas corridas por unas comillas en el texto. Se
  corrigió en la carga con la opción `escape`.

**Modelo**
- Aprobados y rechazados serán dos tablas de hechos, porque una fila significa algo
  distinto en cada una. Comparten las dimensiones de fecha y estado.

## 2026-12-26

- Silver queda cargada y validada: 2.260.668 préstamos aprobados y 27.648.741
  solicitudes rechazadas.
- Aprobados se carga con `merge` por `id_prestamo`. Repetir la carga no duplica
  filas ni cambia los totales.
- Rechazados se carga con `insert overwrite`, porque la fuente no trae un ID.
- Los montos usan `decimal` y no `double`, para que los totales sean exactos.
- Los préstamos terminados dejan una ganancia de 512,8 millones de dólares. El
  análisis exploratorio daba 500,8 porque los 4.537 préstamos que ya devolvieron el
  capital todavía contaban como vigentes.

## 2026-12-28

- Se corrige la regla de `resultado`: todo préstamo sin capital pendiente cuenta como
  pagado, salvo los dados por perdidos. Antes solo se aplicaba a los que figuraban al
  día y dejaba fuera 168 préstamos en gracia o atrasados.
- La ganancia de los préstamos terminados pasa de 512,8 a 513,4 millones de dólares.
- Gold tiene seis dimensiones. Los campos con pocos valores se agrupan por tema.
- La antigüedad laboral se guarda como número, para promediar, y como texto, para
  mostrar.
- `dim_ubicacion` agrega nombre, región y población, que no vienen en la fuente.
- Las solicitudes sin estado apuntan a una fila `Sin dato`, para no perderlas al unir
  las tablas.

## 2026-12-29

- Gold queda completa: `fact_prestamos` con 2.260.668 filas y `fact_rechazos` con
  27.648.741. Las dos cuadran con silver.
- `fact_prestamos` incluye también métricas del cliente que las preguntas no usan, como
  la cantidad de hipotecas, para permitir otros análisis.
- `fact_rechazos` se carga con `merge` comparando cuatro columnas. Se descartó cargar
  desde la última fecha, porque dejaba fuera las solicitudes que llegaran atrasadas.
- El clustering se eligió por la columna que más se filtra, la fecha.
- La capa semántica queda con cuatro vistas. Sus totales cuadran con gold.
- `v_rentabilidad` se resume por mes y no por año, para poder revisar si hay
  estacionalidad.
- Los años recientes parecen dar pérdida porque muchos de sus préstamos siguen vigentes.
  La vista cuenta también los otorgados, para mostrar qué parte de cada mes ya terminó.
- `v_aprobacion` resume cada tabla de hechos por separado y después las apila. Unirlas
  con un `join` multiplicaría las filas.
- A la fecha de corte faltan por devolver 9.510 millones de dólares. El 4% ya tiene
  algún atraso.
- El job ejecuta bronze, silver, gold y las validaciones. La primera corrida terminó bien
  en 2 minutos y 27 segundos, sin duplicar filas.
- Las validaciones usan `assert_true`, que hace fallar el job si los datos no cuadran.

## 2026-12-30

- La rentabilidad pasa a medirse solo con préstamos que ya cumplieron su plazo. Con todos
  los terminados daba 2,6%; con la comparación justa es 9,0%.
- Se agrega el índice de precios de EE. UU. para saber si la ganancia supera la inflación.
  Descontada, queda en 5,8%.
- Cada préstamo se compara con la inflación de su propio periodo, desde la entrega hasta el
  último pago.

## 2027-01-01

- El tablero se publica con GitHub Pages: es gratis y no necesita servidor.
- Los grupos se comparan por ganancia real y siempre junto a la cantidad de préstamos,
  porque un grupo chico puede mostrar un porcentaje alto.
- Se descartó simular una garantía: la fuente no trae datos para respaldarla.
- Se quita la pregunta de cuántos préstamos buenos cubren uno malo. La ganancia total ya
  responde si alcanza.
