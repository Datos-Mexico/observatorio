---
slug: cuanto-es-el-salario-minimo-en-mexico-en-2027
id_canonico: 01M9VZW80EM1CP1XVC6S3FXKXY
pregunta: ¿Cuánto es el salario mínimo en México en 2027?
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
  - nombre: STPS, Boletín conjunto 22/2026
    version_captura: "2026-12-07"
    url_fuente: https://www.gob.mx/stps/prensa/salario-minimo-aumenta-10-5-en-2027-y-alcanza-10-588-pesos-mensuales-avanza-la-recuperacion-del-poder-adquisitivo?idiom=es-MX
  - nombre: CONASAMI, «Incremento a los Salarios Mínimos para 2027»
    version_captura: "2026-12-07"
    url_fuente: https://www.gob.mx/conasami/articulos/incremento-a-los-salarios-minimos-para-2027?idiom=es

metodo: Lectura directa de los salarios mínimos de 2027 en los dos comunicados oficiales del 7 de diciembre de 2026, el Boletín conjunto 22/2026 de la STPS y la nota de la CONASAMI. El observatorio rehízo la aritmética del aumento y la equivalencia por mes, y coinciden al centavo. Además buscó la resolución en el índice del Diario Oficial de la Federación que guarda.
caveats:
  - 'Hay dos zonas: la Zona Libre de la Frontera Norte y el resto del país, donde rige el salario mínimo general. Los montos rigen desde el 1 de enero de 2027.'
  - 'Al 14 de diciembre de 2026 la resolución todavía no aparece en el índice del Diario Oficial de la Federación que guarda el observatorio. Las cifras salen de los comunicados oficiales de la STPS y de la CONASAMI del 7 de diciembre de 2026. Cuando el Diario Oficial publique la resolución, este artículo la citará.'
  - 'Los salarios se fijan por jornada diaria. La cifra por mes es una equivalencia que informó la STPS (el salario diario por 365 días entre 12 meses).'
  - 'Los salarios mínimos profesionales de 61 profesiones, oficios y trabajos especiales suben en el mismo porcentaje que el general de su área geográfica. Este artículo no los enumera.'
  - 'Los montos están en pesos corrientes de 2027. Para comparar con otros años hay que descontar la inflación.'

tags_tema_principal: mercado-laboral
tags_tema_secundario:
  - salario-minimo
  - conasami
  - zona-libre-frontera-norte
tags_geograficos:
  ambito: nacional
  entidades_especificas: []
tags_temporales:
  - "2027"

paper_ciclo: null
estado_metodologia: provisional

generado_por_routine: false
articulos_relacionados:
  - slug: cuanto-es-el-salario-minimo-en-mexico-en-2026
    mecanismo: curacion-humana
---

<!-- BANNER: el sitio canónico inserta templates/banner-pre-firma.md según el estado declarado en el frontmatter -->

# ¿Cuánto es el salario mínimo en México en 2027?

## Respuesta

Desde el 1 de enero de 2027 el salario mínimo general en México es de **$348.12 pesos diarios**. En la Zona Libre de la Frontera Norte es de **$462.91 pesos diarios**. Lo acordó por unanimidad el Consejo de Representantes de la Comisión Nacional de los Salarios Mínimos (CONASAMI) y se anunció el 7 de diciembre de 2026.

| Zona | 2026 | 2027 | Aumento | Equivalente por mes |
|---|---|---|---|---|
| Salario mínimo general | $315.04 | $348.12 | 10.5 % | $10,588.65 |
| Zona Libre de la Frontera Norte | $440.87 | $462.91 | 5 % | $14,080.18 |

Los montos de 2026 y de 2027 son por jornada diaria.

## Datos utilizados

- **Secretaría del Trabajo y Previsión Social, Boletín conjunto 22/2026** (7 de diciembre de 2026). Informa los montos de 2026, los de 2027 y su equivalencia por mes: [https://www.gob.mx/stps/prensa/salario-minimo-aumenta-10-5-en-2027-y-alcanza-10-588-pesos-mensuales-avanza-la-recuperacion-del-poder-adquisitivo?idiom=es-MX](https://www.gob.mx/stps/prensa/salario-minimo-aumenta-10-5-en-2027-y-alcanza-10-588-pesos-mensuales-avanza-la-recuperacion-del-poder-adquisitivo?idiom=es-MX).
- **CONASAMI, «Incremento a los Salarios Mínimos para 2027»** (7 de diciembre de 2026). Informa los montos y cómo se compone el aumento: [https://www.gob.mx/conasami/articulos/incremento-a-los-salarios-minimos-para-2027?idiom=es](https://www.gob.mx/conasami/articulos/incremento-a-los-salarios-minimos-para-2027?idiom=es).

Las dos fuentes se consultaron el 14 de diciembre de 2026. Ese mismo día el observatorio buscó la resolución en el índice del Diario Oficial de la Federación que guarda (las notas del 1 de noviembre al 14 de diciembre de 2026) y todavía no estaba: [búsqueda en la API del observatorio](https://api.datosmexico.org/api/v1/dof/notas?q=salarios%20m%C3%ADnimos&desde=2026-11-01).

## Metodología

Los montos de 2027 se leen directamente de los dos comunicados. El observatorio rehízo las cuentas y coinciden al centavo:

- **Salario mínimo general.** Sube 10.5 %: al salario de 2026 se le suma un Monto Independiente de Recuperación (MIR) de $11.83 y a esa suma se le aplica un aumento por fijación de 6.5 %. La cuenta es ($315.04 + $11.83) × 1.065 = $348.12.
- **Zona Libre de la Frontera Norte.** Sube 5 %. La cuenta es $440.87 × 1.05 = $462.91.
- **Equivalente por mes.** El salario diario por 365 días entre 12 meses: $348.12 × 365 ÷ 12 = $10,588.65 y $462.91 × 365 ÷ 12 = $14,080.18. Son las cifras que informó la STPS.

## Caveats e incertidumbre

- Hay dos zonas: la Zona Libre de la Frontera Norte y el resto del país, donde rige el salario mínimo general. Los montos rigen desde el 1 de enero de 2027.
- Al 14 de diciembre de 2026 la resolución todavía no aparece en el índice del Diario Oficial de la Federación que guarda el observatorio. Las cifras salen de los comunicados oficiales de la STPS y de la CONASAMI del 7 de diciembre de 2026. Cuando el Diario Oficial publique la resolución, este artículo la citará.
- Los salarios se fijan por jornada diaria. La cifra por mes es una equivalencia que informó la STPS (el salario diario por 365 días entre 12 meses).
- Los salarios mínimos profesionales de 61 profesiones, oficios y trabajos especiales suben en el mismo porcentaje que el general de su área geográfica. Este artículo no los enumera.
- Los montos están en pesos corrientes de 2027. Para comparar con otros años hay que descontar la inflación.

## Referencias

El salario mínimo de 2026 está en [¿Cuánto es el salario mínimo en México en 2026?](/preguntas/cuanto-es-el-salario-minimo-en-mexico-en-2026). Cuánto compra el salario mínimo frente a otros años está en la publicación del observatorio [El salario mínimo de 2026](https://datosmexico.org/publicaciones/salario-minimo-2026).
