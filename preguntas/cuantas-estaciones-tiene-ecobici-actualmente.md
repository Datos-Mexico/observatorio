---
slug: cuantas-estaciones-tiene-ecobici-actualmente
id_canonico: 01M9VTPZ5GH6TN8WNH998VG541
pregunta: ¿Cuántas estaciones tiene ECOBICI actualmente?
version: 1
fecha_creacion: 2026-12-14
fecha_ultima_actualizacion: 2026-12-14

tipo_temporal: puente
sensibilidad: directa
estado: firmada
sla_dias_restantes: null

revisor: Observatorio Datos México
fecha_firma: "2026-12-14"

datasets:
  - nombre: ECOBICI, fuente pública en tiempo real (GBFS)
    version_captura: "2026-12-15T03:04:24Z"
    url_fuente: https://ecobici.cdmx.gob.mx/datos-abiertos/

metodo: Conteo de las cicloestaciones que describe la fuente pública en tiempo real de ECOBICI (GBFS) en la lectura del 14 de diciembre de 2026 a las 21:04, hora del centro de México. El observatorio lee esa fuente de forma continua y la sirve en su API; el conteo se cotejó ese mismo minuto contra el archivo oficial. Cada cicloestación se asigna a su alcaldía por sus coordenadas.
caveats:
  - El número cambia cuando ECOBICI instala o retira cicloestaciones. Esta respuesta vale para su lectura; el conteo vigente está en la API del observatorio.
  - Las cicloestaciones que prestan bicicletas cambian durante el día. ECOBICI informa que presta de 05:00 a 00:30, los 365 días del año.
  - El reparto por alcaldía es cálculo del observatorio con las coordenadas que publica la fuente; la fuente no publica la alcaldía de cada cicloestación.
  - La página de datos abiertos de ECOBICI ofrece esta fuente sin declarar una licencia. El observatorio la usa con crédito a la fuente.

tags_tema_principal: movilidad
tags_tema_secundario:
  - ecobici
  - bicicletas-publicas
  - tiempo-real
tags_geograficos:
  ambito: estatal
  entidades_especificas:
    - Ciudad de México
tags_temporales:
  - vigente

paper_ciclo: null
estado_metodologia: provisional

generado_por_routine: false
articulos_relacionados: []

marcas_temporales_puente:
  fecha_computo_respuesta: 2026-12-15T03:04:34Z
  fecha_version_dataset: 2026-12-15T03:04:24Z
  divergencia_detectada: false
---

<!-- BANNER: el sitio canónico inserta templates/banner-pre-firma.md según el estado declarado en el frontmatter -->

# ¿Cuántas estaciones tiene ECOBICI actualmente?

## Respuesta

ECOBICI, el sistema de bicicletas públicas de la Ciudad de México, tiene **677 cicloestaciones** en seis alcaldías, según la lectura de su fuente pública en tiempo real del 14 de diciembre de 2026 a las 21:04, hora del centro de México. En esa lectura, 664 prestaban bicicletas.

> **Marcas temporales de vigencia.** Cómputo de esta respuesta:
> 2026-12-15T03:04:34Z. Versión del dataset subyacente:
> 2026-12-15T03:04:24Z. El lector puede verificar la
> vigencia de la respuesta cotejando ambas marcas con la fuente
> oficial citada en la sección "Datos utilizados".

| Alcaldía | Cicloestaciones |
|---|---|
| Cuauhtémoc | 242 |
| Benito Juárez | 213 |
| Miguel Hidalgo | 140 |
| Coyoacán | 37 |
| Azcapotzalco | 28 |
| Álvaro Obregón | 17 |
| **Total** | **677** |

## Datos utilizados

- **ECOBICI, fuente pública en tiempo real (GBFS)** (lectura del 14 de diciembre de 2026 a las 21:04, hora del centro de México). Fuente oficial: [https://ecobici.cdmx.gob.mx/datos-abiertos/](https://ecobici.cdmx.gob.mx/datos-abiertos/).

El observatorio lee esa fuente de forma continua y entrega la última lectura en su API: [https://api.datosmexico.org/api/v1/ecobici/ahora](https://api.datosmexico.org/api/v1/ecobici/ahora). Ahí está el conteo vigente en cualquier momento.

## Metodología

El número de cicloestaciones es el conteo de las estaciones que describe la fuente en esa lectura. El observatorio lo cotejó el mismo minuto contra el archivo oficial de estaciones de ECOBICI, leído directamente: 677 estaciones en los dos, y 664 con renta activa en los dos.

Para el reparto por alcaldía, el observatorio asigna cada cicloestación a su alcaldía por las coordenadas que publica la fuente. Las seis alcaldías suman las 677.

## Caveats e incertidumbre

- El número cambia cuando ECOBICI instala o retira cicloestaciones. Esta respuesta vale para su lectura; el conteo vigente está en la API del observatorio.
- Las cicloestaciones que prestan bicicletas cambian durante el día. ECOBICI informa que presta de 05:00 a 00:30, los 365 días del año.
- El reparto por alcaldía es cálculo del observatorio con las coordenadas que publica la fuente; la fuente no publica la alcaldía de cada cicloestación.
- La página de datos abiertos de ECOBICI ofrece esta fuente sin declarar una licencia. El observatorio la usa con crédito a la fuente.

## Referencias

Este dato está declarado en el Protocolo DPM, que mide cada minuto con qué frecuencia y con cuánto retraso lo recibe el observatorio: [ficha del dato](https://api.datosmexico.org/dpm/v1/datos/datos-mexico/ecobici-estaciones).
