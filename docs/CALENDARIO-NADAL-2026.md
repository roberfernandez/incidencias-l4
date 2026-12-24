# Calendario de Navidad 2026 — Incidències L4

Fecha de revisión: 2026-12-24. Estado: ajuste provisional aplicado en Supabase y verificado por ambas RPC el 24/12/2026; pendiente de validación del libro corporativo y del usuario.

La aplicación consulta `l4_calendario` y `l4_movimientos` mediante `l4_planificacion_dia` y `l4_ultimos_pasaje_dia`. El 23/12 seguía asignado a `L4_925079_feiner`, aunque el cierre observado por el usuario coincide con el cuadro `L4_925079_feiner_no_lectiu` existente. El PDF de referencia conservado en la biblioteca es `L4_Feiner No Lectiu.pdf` (004AH925, versión 0). La Generalitat publica vacaciones escolares del 22/12/2026 al 07/01/2027, inclusive; esto no acredita por sí solo el libro corporativo. Fuente: https://web.gencat.cat/ca/ciutadania/educacio-formacio/calendari-escolar-catalunya .

## Ajuste previsto

Solo filas existentes del 22, 23, 24, 28, 29 y 30 de diciembre de 2026, con asignación previa `L4_925079_feiner`: sustituir horario por `L4_925079_feiner_no_lectiu` y su archivo y tipo correspondientes; mantener provisionalidad (`PROVISIONAL_NAVIDAD`, `DESCONOCIDO_NAVIDAD`). El día 24 conserva su tipo especial `Feiner fins 23H` y ajuste -60 min. El 23 tiene evidencia de cierre; las otras fechas son inferencias provisionales, no validación operativa. No cambiar festivos, fines de semana, vísperas especiales, movimientos, funciones, autenticación ni frontend. No añadir fechas de 2027 sin calendario completo.

## Reversión

Las filas 22 y 23 originalmente tenían tipo_calendario y tipo_horario `Feiner`, libro `925079`, horario `L4_925079_feiner`, archivo `L4_Feiner.pdf`, estado `OK`, regla `Vuelta al periodo lectivo: libro base 925079, versión normal; Feiner validado por cierre 401/411.`. Las otras cuatro filas tenían el mismo horario y archivo base, libro `DESCONOCIDO_NAVIDAD`, estado `PROVISIONAL_NAVIDAD`, tipo_horario `Feiner`; el 24 tenía tipo_calendario `Feiner fins 23H` y regla `Libro real de Navidad 2026 aún desconocido. Base provisional: 925079 Feiner normal. Cierre a las 23:00: adelantar 60 minutos el bloque final de retiradas que reduce de 9 a 0 trenes en línea. Últimos trenes de pasaje provisionales: 401/411.`; los días 28–30 tenían tipo_calendario `Feiner`, regla `Libro real de Navidad 2026 aún desconocido. Base provisional: 925079 Feiner normal. Últimos trenes de pasaje provisionales: 401/411.`. No modificar los demás campos.

Próximos pasos: comprobar la respuesta de las dos RPC y contrastar el libro definitivo, completar el calendario de 2027. No considerar validado por el usuario hasta confirmación expresa.

## Resultado comprobado tras aplicar

Se actualizaron exactamente seis filas. Las dos RPC devolvieron el cuadro previsto en las seis fechas; la del 24/12 conservó el ajuste de -60 min. El 21 y los días especiales 25–27 y 31 siguen con las asignaciones anteriores. No se recompiló ni publicó el frontend. El calendario consultado termina el 31/12/2026; completar 2027 cuando se disponga de los datos. El resultado de la comprobación técnica no constituye validación en servicio.
