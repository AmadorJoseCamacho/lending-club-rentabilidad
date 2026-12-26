# ¿Es rentable prestar dinero? Análisis de préstamos de Lending Club

> **Estado:** en construcción. Listos: bronze, análisis exploratorio y silver.
> Sigue: gold.

## El encargo

Lending Club es una plataforma de EE. UU. que conecta a personas que piden
préstamos con inversionistas que ponen el dinero.

**Pregunta central:** ¿es rentable prestar dinero? ¿Lo que se gana con los que
pagan compensa lo que se pierde con los que no?

**Preguntas de apoyo:**

1. ¿Qué porcentaje de los préstamos se paga por completo?
2. ¿Cuánto se gana con un préstamo que se paga y cuánto se pierde con uno
   que falla?
3. ¿Cuántos préstamos buenos se necesitan para cubrir uno malo?
4. ¿Qué notas de riesgo dejan ganancia y cuáles pérdida?
5. ¿Qué clientes son más rentables, según ingreso y motivo del préstamo?
6. ¿Los préstamos de qué años rindieron mejor y peor?
7. ¿Cuánta plata sigue en riesgo a la fecha de corte?
8. ¿Cómo cambia el porcentaje de aprobación por mes y por estado?

**Quién lo usaría:** los inversionistas y el área de riesgo.

## La fuente

- Origen: Kaggle, https://www.kaggle.com/datasets/wordsforthewise/lending-club
- Periodo: préstamos de junio de 2007 a diciembre de 2018 y solicitudes rechazadas
  de mayo de 2007 a diciembre de 2018. Los pagos llegan hasta marzo de 2019.
- Datos estáticos: no se actualizan.

| Archivo | Contenido | Columnas | Peso |
|---|---|---|---|
| accepted_2007_to_2018Q4.csv.gz | Préstamos aprobados | 151 | 393 MB |
| rejected_2007_to_2018Q4.csv.gz | Solicitudes rechazadas | 9 | 255 MB |

- Los dos archivos no comparten un ID, así que no se pueden unir fila a fila.
- Sí comparten fecha, estado y monto. La antigüedad laboral también está en ambos,
  pero en rechazados no es confiable.

## Decisiones de carga

- **Bronze:** `copy into`, que carga solo los archivos nuevos.
- **Silver, rechazados:** `insert overwrite`. La fuente no trae un ID, así que se
  reemplaza la tabla completa y no se generan duplicados.
- **Silver, aprobados:** `merge into` por `id_prestamo`. Actualiza los préstamos que
  ya existen y agrega los nuevos.

## Limitaciones

- No se puede saber si una persona rechazada fue aprobada después.
- La fecha de aprobados es la del préstamo y la de rechazados es la de la
  solicitud, así que el porcentaje de aprobación mensual es aproximado.

