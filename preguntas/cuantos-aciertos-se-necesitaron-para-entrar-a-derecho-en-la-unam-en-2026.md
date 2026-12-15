---
slug: cuantos-aciertos-se-necesitaron-para-entrar-a-derecho-en-la-unam-en-2026
id_canonico: 01M9VZTVHWDKF8KM5209STT225
pregunta: ¿Cuántos aciertos se necesitaron para entrar a Derecho en la UNAM en 2026?
version: 1
fecha_creacion: 2026-12-14
fecha_ultima_actualizacion: 2026-12-14

tipo_temporal: snapshot
sensibilidad: directa
estado: firmada
sla_dias_restantes: null

revisor: Observatorio Datos México
fecha_firma: "2026-12-14"

datasets:
  - nombre: DGAE-UNAM, resultados del Concurso de Selección, licenciatura 2026, Facultad de Derecho
    version_captura: "2026"
    url_fuente: https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30500075.html
  - nombre: DGAE-UNAM, resultados del Concurso de Selección, licenciatura 2026, FES Aragón
    version_captura: "2026"
    url_fuente: https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30504005.html
  - nombre: DGAE-UNAM, resultados del Concurso de Selección, licenciatura 2026, FES Acatlán
    version_captura: "2026"
    url_fuente: https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30502005.html
  - nombre: DGAE-UNAM, resultados del Concurso de Selección, licenciatura 2026, ENES Morelia
    version_captura: "2026"
    url_fuente: https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30507005.html

metodo: Lectura directa del encabezado de cada listado de resultados que publica la Dirección General de Administración Escolar (DGAE) de la UNAM para Derecho en el Concurso de Selección de licenciatura 2026, sistema escolarizado. El encabezado declara la oferta, quienes presentaron el examen, los aciertos mínimos y las personas seleccionadas. El observatorio guarda una copia de cada listado con su huella.
caveats:
  - 'El mínimo es del concurso de selección por examen. El pase reglamentado desde el bachillerato de la UNAM sigue otras reglas y no aparece en estos listados.'
  - 'El sitio de la DGAE no permite la consulta automática: los listados de 2026 llegaron al observatorio por depósito manual, página completa, y se consultaron el 28 de julio de 2026. Cada copia tiene su huella SHA-256 en la ficha de la carrera.'
  - 'Es el dato de 2026, no una predicción. El mínimo cambia cada año y solo se conoce cuando la DGAE publica los resultados.'
  - 'Las personas seleccionadas no siempre coinciden con la oferta. El artículo reporta las dos cifras como las publica la fuente y no interpreta la diferencia.'
  - 'Solo cubre el sistema escolarizado.'

tags_tema_principal: educacion-superior
tags_tema_secundario:
  - unam
  - concurso-de-seleccion
  - derecho
tags_geograficos:
  ambito: nacional
  entidades_especificas: []
tags_temporales:
  - "2026"

paper_ciclo: null
estado_metodologia: provisional

generado_por_routine: false
articulos_relacionados:
  - slug: cuantos-aciertos-se-necesitaron-para-entrar-a-medico-cirujano-en-la-unam-en-2026
    mecanismo: dataset-compartido
---

<!-- BANNER: el sitio canónico inserta templates/banner-pre-firma.md según el estado declarado en el frontmatter -->

# ¿Cuántos aciertos se necesitaron para entrar a Derecho en la UNAM en 2026?

## Respuesta

En el Concurso de Selección de la UNAM de licenciatura 2026, sistema escolarizado, los aciertos mínimos para entrar a Derecho fueron **105 de 120 en la Facultad de Derecho**, 93 en FES Aragón, 87 en FES Acatlán y 40 en ENES Morelia. Frente a 2025, el mínimo subió en tres planteles; de un plantel no hay dato de 2025.

| Plantel | Aciertos mínimos 2025 | Aciertos mínimos 2026 | Oferta 2026 | Presentaron 2026 | Seleccionadas 2026 |
|---|---|---|---|---|---|
| Facultad de Derecho | 89 | 105 | 586 | 5,114 | 606 |
| FES Aragón | 79 | 93 | 249 | 2,526 | 554 |
| FES Acatlán | 71 | 87 | 199 | 1,656 | 471 |
| ENES Morelia | sin dato | 40 | 45 | 96 | 79 |

El examen tiene 120 preguntas.

## Datos utilizados

- **DGAE-UNAM, resultados del Concurso de Selección, licenciatura 2026.** Un listado por carrera y plantel:
  - Facultad de Derecho: [https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30500075.html](https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30500075.html)
  - FES Aragón: [https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30504005.html](https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30504005.html)
  - FES Acatlán: [https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30502005.html](https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30502005.html)
  - ENES Morelia: [https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30507005.html](https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30507005.html)

El observatorio publica estos datos, con la distribución completa de aciertos de cada año, en la ficha de cada carrera:

- [Derecho · Facultad de Derecho](https://datosmexico.org/unam/carreras/licenciatura-esc-30500075)
- [Derecho · FES Aragón](https://datosmexico.org/unam/carreras/licenciatura-esc-30504005)
- [Derecho · FES Acatlán](https://datosmexico.org/unam/carreras/licenciatura-esc-30502005)
- [Derecho · ENES Morelia](https://datosmexico.org/unam/carreras/licenciatura-esc-30507005)

## Metodología

Las cifras se leen del encabezado de cada listado de resultados de la DGAE. Ese encabezado declara, para una carrera y un plantel, la oferta, cuántas personas presentaron el examen, los aciertos mínimos y cuántas personas fueron seleccionadas. El observatorio no calcula ni estima ninguna de estas cifras.

De cada listado el observatorio guarda una copia de la página completa con su huella SHA-256 y la fecha de consulta. Los 7 listados usados aquí (4 planteles, 2025 y 2026) están completos.

## Caveats e incertidumbre

- El mínimo es del concurso de selección por examen. El pase reglamentado desde el bachillerato de la UNAM sigue otras reglas y no aparece en estos listados.
- El sitio de la DGAE no permite la consulta automática: los listados de 2026 llegaron al observatorio por depósito manual, página completa, y se consultaron el 28 de julio de 2026. Cada copia tiene su huella en la ficha de la carrera.
- Es el dato de 2026, no una predicción. El mínimo cambia cada año y solo se conoce cuando la DGAE publica los resultados.
- Las personas seleccionadas no siempre coinciden con la oferta. El artículo reporta las dos cifras como las publica la fuente y no interpreta la diferencia.
- Solo cubre el sistema escolarizado.

## Referencias

La cobertura de los datos, las vías por las que llegó cada listado y sus límites están en la [metodología del Concurso de Selección UNAM](https://datosmexico.org/unam/metodologia).
