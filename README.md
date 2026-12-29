# Investigaciones de Valtuma 2026: transparencia, registro y señales de alerta en préstamos en México

Datos abiertos, metodología e informes de tres investigaciones publicadas por el equipo editorial de Valtuma en [valtuma.mx](https://valtuma.mx/investigaciones/). Cada investigación es una auditoría descriptiva de información pública, con corte de investigación del **24 de diciembre de 2026** y fecha de publicación del **27 de diciembre de 2026**. Versión pública de los datos 1.0; matriz de divulgación v10.

Este repositorio es un espejo de los datos publicados. La versión canónica de cada investigación es la página correspondiente en valtuma.mx.

## Investigaciones

| Código | Investigación | Muestra (base por marca) | Página |
|---|---|---|---|
| MX-1 | Transparencia y CAT de préstamos personales en México: auditoría 2026 | 29 marcas candidatas (subconjunto de producto: 11) | https://valtuma.mx/investigaciones/transparencia-cat-prestamos-2026/ |
| MX-2 | SOFOM E.N.R. y préstamos digitales: registro y divulgación en México | 22 marcas candidatas no identificadas como bancos (subconjunto SOFOM E.N.R.: 5) | https://valtuma.mx/investigaciones/sofom-enr-fintech-prestamos-registro-costo-2026/ |
| MX-3 | Señales de alerta en préstamos digitales: auditoría de información pública | 29 marcas candidatas | https://valtuma.mx/investigaciones/senales-alerta-prestamos-en-linea-2026/ |

Las muestras parten del catálogo mexicano de Valtuma dentro del alcance de préstamos personales y créditos de corto plazo. No son muestras probabilísticas de las instituciones financieras mexicanas, y las marcas no son necesariamente personas morales distintas. Los resultados describen únicamente la muestra y no constituyen una determinación de legalidad, una estimación de fraude ni un ranking.

## MX-1. Transparencia y CAT de préstamos personales

Carpeta: [`transparencia-cat-prestamos-2026/`](transparencia-cat-prestamos-2026/)

La auditoría revisó páginas de producto, documentos, tarifas, contratos, simuladores y consultas de registros de 29 marcas candidatas.

Hallazgos principales publicados:

- 4 de 29 marcas (13.79%) cumplieron íntegramente el criterio de monto total a pagar o calendario de pagos; cinco tuvieron información parcial y 20 quedaron sin resolver.
- 25 de 29 marcas (86.21%) cumplieron el criterio completo de aviso de privacidad; cuatro tuvieron información parcial.
- La diferencia entre ambos resultados es de 72.41 puntos porcentuales.
- 9 de 29 marcas (31.03%) cumplieron el criterio completo del CAT, su base respecto al IVA y la fecha; 11 tuvieron evidencia parcial y nueve quedaron sin resolver.
- 14 de 29 marcas (48.28%) cumplieron el criterio de tasa de interés y su base.
- En 899 observaciones aplicables: 409 completas, 331 parciales y 159 sin resolver.
- Se conciliaron dos escenarios del simulador de BanCoppel con sus calendarios de pagos: $10,000 MXN a 12 meses, total $15,424.06, diferencia $5,424.06 (54.24%); y $30,000 MXN a 24 meses, total $65,144.31, diferencia $35,144.31 (117.15%). Son ejemplos ilustrativos, no CAT ni ofertas garantizadas. No se encontró una cohorte de CAT suficientemente comparable para publicar un promedio o ranking.

## MX-2. SOFOM E.N.R., registro y divulgación

Carpeta: [`sofom-enr-fintech-prestamos-registro-costo-2026/`](sofom-enr-fintech-prestamos-registro-costo-2026/)

La investigación partió de 29 marcas candidatas; se separaron siete candidatos identificados como bancos y quedaron 22 candidatos no bancarios o de tipo de entidad aún no establecido.

Hallazgos principales publicados:

- Cinco coincidencias registrales por marca o razón social en 22 marcas (22.73%); dos registros con vínculo pendiente con el operador, cuatro coincidencias históricas o no vinculadas y 11 sin coincidencia en las consultas realizadas.
- 19 de 22 marcas (86.36%) cumplieron el criterio completo de identidad y contacto; 20 de 22 (90.91%) el de aviso de privacidad.
- 3 de 22 marcas (13.64%) cumplieron el criterio completo de contrato público; 17 aportaron información parcial y dos quedaron sin resolver.
- 2 de 22 marcas (9.09%) cumplieron el criterio completo del CAT, su base respecto al IVA y la fecha; 11 aportaron evidencia parcial y nueve quedaron sin resolver.
- En el subconjunto de cinco marcas identificadas como SOFOM E.N.R., todas presentaron evidencia parcial del CAT bajo el protocolo; las cinco cumplieron el criterio de canal de quejas y tres el de contrato público.

Que una marca no tenga una coincidencia directa en las consultas no significa que sea una entidad sin registro. «E.N.R.» no es sinónimo de «ilegal» ni de «sin registro».

## MX-3. Señales de alerta en préstamos digitales

Carpeta: [`senales-alerta-prestamos-en-linea-2026/`](senales-alerta-prestamos-en-linea-2026/)

La investigación separa las advertencias oficiales de CONDUSEF y la SSPC sobre fraudes conocidos como montadeudas de una auditoría descriptiva de información pública de 29 marcas candidatas.

Hallazgos principales publicados:

- 26 de 29 marcas (89.66%) cumplieron íntegramente el criterio de identidad y contacto; 25 de 29 (86.21%) el de aviso de privacidad.
- 18 de 29 marcas (62.07%) cumplieron el criterio completo de canal de quejas y 9 de 29 (31.03%) el de contrato público.
- En las consultas registrales: 12 coincidencias por marca o razón social, dos vínculos pendientes con un operador, cuatro coincidencias históricas o no vinculadas y 11 resultados sin coincidencia.
- Los campos sobre anticipos para liberar un préstamo, permisos de aplicaciones, crédito sin buró y aprobación garantizada quedaron como «No verificado» para las 29 marcas. No se estiman porcentajes de riesgo.

Los resultados no permiten identificar qué plataformas son fraudulentas ni estimar qué proporción del mercado presenta prácticas delictivas.

## Resumen de la metodología

- **Unidad de observación.** Cada fila vincula una marca del catálogo con un producto candidato. Varias marcas pueden compartir operador.
- **Evidencia.** Páginas de producto, documentos, tarifas, contratos, avisos de privacidad, simuladores y consultas registrales (SIPRES y RECA de CONDUSEF). No se enviaron solicitudes de crédito ni se introdujeron datos personales.
- **Codificación.** Cada observación aplicable se codifica como D (completa), P (parcial), U (sin resolver), M (ausencia documentada) o X (no aplica, excluida del denominador). «Sin resolver» no implica ausencia.
- **Proporciones.** Proporción completa = D / (D + P + U + M) × 100. Sin imputación, índice final ni ranking.
- **Reproducción.** Cada carpeta incluye `reproduction/` con la matriz de criterios, los resultados agregados, el registro de fuentes, tablas complementarias y un programa en Python 3 (`reproduce.py`, solo biblioteca estándar) que recalcula los recuentos publicados.

Los criterios completos, las reglas de codificación y la definición de campos están en el archivo `metodologia-y-diccionario-de-datos.txt` de cada investigación.

## Contenido del repositorio

```
README.md
LICENSE                                          Texto legal de CC BY 4.0
zenodo_metadata.json                             Metadatos para el depósito en Zenodo
transparencia-cat-prestamos-2026/
  data.csv                                       Base por marca, 29 filas
  report.pdf                                     Informe de investigación (4 páginas)
  metodologia-y-diccionario-de-datos.txt
  media-kit/PRESS.txt
  charts/                                        Gráficos originales (PNG y SVG)
  reproduction/                                  Matriz, métricas, escenarios, fuentes, reproduce.py
sofom-enr-fintech-prestamos-registro-costo-2026/
  data.csv                                       Base por marca, 22 filas
  metodologia-y-diccionario-de-datos.txt
  media-kit/PRESS.txt
  charts/
  reproduction/                                  Incluye resultados registrales y de RECA
senales-alerta-prestamos-en-linea-2026/
  data.csv                                       Base por marca, 29 filas
  metodologia-y-diccionario-de-datos.txt
  media-kit/PRESS.txt
  charts/
  reproduction/                                  Incluye resultados de consultas registrales
```

MX-2 y MX-3 no publicaron un informe en PDF, por lo que esas carpetas no contienen `report.pdf`.

### Columnas principales de data.csv

- `snapshot_date`: fecha de corte (2026-12-24).
- `candidate_id`, `brand`, `product`: identificador, marca y producto seleccionado.
- `listed_on_valtuma`: indica si la marca aparece en el catálogo de Valtuma.
- `registry_match_status`, `registry_source_ids`, `product_source_ids`: resultado de la consulta registral e identificadores que enlazan con `reproduction/sources.csv`.
- `product_cohort`: asignación de cohorte, por ejemplo `selected_secondary_cohort` o `scope_hold`.
- Columnas con sufijo `_status`: código de divulgación (D, P, U, M o X) de un criterio.
- `license`: CC BY 4.0.

## Licencia y atribución

Los datos de investigación y los gráficos originales de Valtuma se publican bajo la licencia [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es). Véase [`LICENSE`](LICENSE). Los documentos de terceros conservan sus propios derechos.

Citas sugeridas:

- Equipo editorial de Valtuma (2026). *Transparencia y CAT de préstamos personales en México: auditoría 2026*. Investigaciones de Valtuma. https://valtuma.mx/investigaciones/transparencia-cat-prestamos-2026/
- Equipo editorial de Valtuma (2026). *SOFOM E.N.R. y préstamos digitales: registro y divulgación en México*. Investigaciones de Valtuma. https://valtuma.mx/investigaciones/sofom-enr-fintech-prestamos-registro-costo-2026/
- Equipo editorial de Valtuma (2026). *Señales de alerta en préstamos digitales: auditoría de información pública*. Investigaciones de Valtuma. https://valtuma.mx/investigaciones/senales-alerta-prestamos-en-linea-2026/

Al reutilizar los datos, atribuye la autoría a Valtuma, enlaza el estudio y la licencia e indica los cambios.

## Declaración editorial

Valtuma es una plataforma comercial de comparación de préstamos, y las auditorías parten de su propio catálogo. Las investigaciones fueron preparadas por su equipo editorial, sin declarar revisión externa independiente, y no constituyen asesoría financiera o jurídica individual. Valtuma puede obtener ingresos por publicidad y recibir comisiones de algunos proveedores a través de enlaces de afiliación.

## Contacto

Prensa y correcciones: info@valtuma.mx
