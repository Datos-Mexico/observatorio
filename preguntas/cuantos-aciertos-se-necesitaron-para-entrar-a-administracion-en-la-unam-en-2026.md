---
slug: cuantos-aciertos-se-necesitaron-para-entrar-a-administracion-en-la-unam-en-2026
id_canonico: 01M9VZTVJ4X4W1MWPYVHTJYVX7
pregunta: ¿Cuántos aciertos se necesitaron para entrar a Administración en la UNAM en 2026?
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
  - nombre: DGAE-UNAM, resultados del Concurso de Selección, licenciatura 2026, Facultad de Contaduría y Administración
    version_captura: "2026"
    url_fuente: https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30100065.html
  - nombre: DGAE-UNAM, resultados del Concurso de Selección, licenciatura 2026, FES Cuautitlán
    version_captura: "2026"
    url_fuente: https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30101005.html
  - nombre: DGAE-UNAM, resultados del Concurso de Selección, licenciatura 2026, ENES Oaxaca
    version_captura: "2026"
    url_fuente: https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30111005.html
  - nombre: DGAE-UNAM, resultados del Concurso de Selección, licenciatura 2026, ENES Morelia
    version_captura: "2026"
    url_fuente: https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30107005.html

metodo: Lectura directa del encabezado de cada listado de resultados que publica la Dirección General de Administración Escolar (DGAE) de la UNAM para Administración en el Concurso de Selección de licenciatura 2026, sistema escolarizado. El encabezado declara la oferta, quienes presentaron el examen, los aciertos mínimos y las personas seleccionadas. El observatorio guarda una copia de cada listado con su huella.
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
  - administracion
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

# ¿Cuántos aciertos se necesitaron para entrar a Administración en la UNAM en 2026?

## Respuesta

En el Concurso de Selección de la UNAM de licenciatura 2026, sistema escolarizado, los aciertos mínimos para entrar a Administración fueron **108 de 120 en la Facultad de Contaduría y Administración**, 81 en FES Cuautitlán, 67 en ENES Oaxaca y 41 en ENES Morelia. Frente a 2025, el mínimo subió en dos planteles; de dos planteles no hay dato de 2025.

| Plantel | Aciertos mínimos 2025 | Aciertos mínimos 2026 | Oferta 2026 | Presentaron 2026 | Seleccionadas 2026 |
|---|---|---|---|---|---|
| Facultad de Contaduría y Administración | 90 | 108 | 390 | 6,105 | 448 |
| FES Cuautitlán | 60 | 81 | 240 | 919 | 264 |
| ENES Oaxaca | sin dato | 67 | 40 | 418 | 160 |
| ENES Morelia | sin dato | 41 | 45 | 32 | 27 |

El examen tiene 120 preguntas.

## Datos utilizados

- **DGAE-UNAM, resultados del Concurso de Selección, licenciatura 2026.** Un listado por carrera y plantel:
  - Facultad de Contaduría y Administración: [https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30100065.html](https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30100065.html)
  - FES Cuautitlán: [https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30101005.html](https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30101005.html)
  - ENES Oaxaca: [https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30111005.html](https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30111005.html)
  - ENES Morelia: [https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30107005.html](https://www.dgae.unam.mx/Licenciatura2026/resultados/3/30107005.html)

El observatorio publica estos datos, con la distribución completa de aciertos de cada año, en la ficha de cada carrera:

- [Administración · Facultad de Contaduría y Administración](https://datosmexico.org/unam/carreras/licenciatura-esc-30100065)
- [Administración · FES Cuautitlán](https://datosmexico.org/unam/carreras/licenciatura-esc-30101005)
- [Administración · ENES Oaxaca](https://datosmexico.org/unam/carreras/licenciatura-esc-30111005)
- [Administración · ENES Morelia](https://datosmexico.org/unam/carreras/licenciatura-esc-30107005)

## Metodología

Las cifras se leen del encabezado de cada listado de resultados de la DGAE. Ese encabezado declara, para una carrera y un plantel, la oferta, cuántas personas presentaron el examen, los aciertos mínimos y cuántas personas fueron seleccionadas. El observatorio no calcula ni estima ninguna de estas cifras.

De cada listado el observatorio guarda una copia de la página completa con su huella SHA-256 y la fecha de consulta. Los 6 listados usados aquí (4 planteles, 2025 y 2026) están completos.

## Caveats e incertidumbre

- El mínimo es del concurso de selección por examen. El pase reglamentado desde el bachillerato de la UNAM sigue otras reglas y no aparece en estos listados.
- El sitio de la DGAE no permite la consulta automática: los listados de 2026 llegaron al observatorio por depósito manual, página completa, y se consultaron el 28 de julio de 2026. Cada copia tiene su huella en la ficha de la carrera.
- Es el dato de 2026, no una predicción. El mínimo cambia cada año y solo se conoce cuando la DGAE publica los resultados.
- Las personas seleccionadas no siempre coinciden con la oferta. El artículo reporta las dos cifras como las publica la fuente y no interpreta la diferencia.
- Solo cubre el sistema escolarizado.

## Referencias

La cobertura de los datos, las vías por las que llegó cada listado y sus límites están en la [metodología del Concurso de Selección UNAM](https://datosmexico.org/unam/metodologia).
