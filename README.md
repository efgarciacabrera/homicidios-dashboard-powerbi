# Homicidios dolosos y pandemia — Dashboard en Power BI

Análisis exploratorio en Power BI sobre el desarrollo de los homicidios dolosos en el Área Metropolitana de Buenos Aires (AMBA) entre 2017 y 2021, con foco en su relación con las medidas de aislamiento (ASPO) y distanciamiento (DISPO) adoptadas durante la pandemia de COVID-19.

## Hipótesis

El proyecto explora si el encierro producto de las medidas sanitarias tuvo alguna influencia sobre el desarrollo y las características de los homicidios dolosos durante los períodos de Aislamiento Social Preventivo y Obligatorio (ASPO) y su posterior relajamiento en el Distanciamiento Social Preventivo y Obligatorio (DISPO). También se examinan las diferencias por género, tipo de lugar y relación entre víctima e inculpado.

## Contenido

- `dashboard_homicidios_aspo.pbix`: dashboard interactivo (5 páginas: Inicio, Desarrollo de homicidios, Mapa de homicidios, Tipificación, Población).
- `informe_metodologico.pdf`: documento con la presentación del proyecto, el alcance analítico, el modelo de datos (diagrama entidad-relación) y el análisis de resultados.

## Fuente de datos

Los datos no se incluyen en este repositorio. Provienen del **Sistema de Alerta Temprana (SAT)**, producido por la Dirección Nacional de Estadística Criminal, Secretaría de Seguridad y Política Criminal del Ministerio de Seguridad de la Nación:

- [Estadísticas criminales de la República Argentina](https://www.argentina.gob.ar/seguridad/estadisticascriminales)

## Herramientas utilizadas

Microsoft Excel (limpieza y normalización), Draw.io (diagrama entidad-relación), Power BI Desktop (dashboard).

## Cómo abrirlo

Se necesita Power BI Desktop. Al abrir el archivo, es posible que Power BI muestre un aviso de que no encuentra la ruta original del Excel de origen (quedó referenciada en la PC donde se armó el dashboard) — esto no afecta la visualización, ya que los datos quedaron guardados dentro del archivo. El aviso solo importa si se intenta actualizar los datos desde el botón de refresco.

## Sobre esta versión

Este proyecto fue la primera aproximación a esta pregunta de investigación, realizada en el curso de Data Analysis de Coderhouse. Un tratamiento más riguroso de la misma hipótesis —con procesamiento de los datos en Python, modelos de regresión y un marco explícito de correlación vs. causalidad— se desarrolló después en el curso de Data Science I: [homicidios-pandemia-argentina](https://github.com/efgarcicabrera/homicidios-pandemia-argentina) (próximamente).
