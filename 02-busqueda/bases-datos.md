# Bases de datos consultadas

| Base | Acceso | Fecha de consulta | Registros | Archivo exportado |
|---|---|---|---|---|
| Scopus | Institucional (UPT) | 03/12/2026 | 532 | `registros-originales/scopus-v3-2026-12-03.csv` |
| IEEE Xplore | Libre, con cuenta personal para exportar | 03/12/2026 | 265 | `registros-originales/ieee-xplore-2026-12-03.csv` |
| ACM Digital Library | Libre (Basic Edition) | 03/12/2026 | 445 | `registros-originales/acm-dl-2026-12-03.csv` y `registros-originales/acm-paginas-html/` |
| arXiv (Computer Science) | Libre | 03/12/2026 | 174 | `registros-originales/arxiv-v2-2026-12-03.csv` |

## Justificación

- **Scopus**: principal base multidisciplinaria con acceso institucional en la universidad.
- **IEEE Xplore y ACM Digital Library**: concentran los congresos y revistas de ingeniería de software (ICSE, FSE, CHI, TSE, TOSEM).
- **arXiv**: varios estudios clave del tema se publicaron primero o solo como preprint.
- **Web of Science**: no se consultó. Estudios indexados solo en esa base pudieron quedar fuera (declarado en la sección 2.3 del artículo).

## Eliminación de duplicados

Los duplicados se identificaron por DOI y, si faltaba el DOI, por título normalizado (sin mayúsculas, espacios ni signos).

| Comparación | Duplicados |
|---|---|
| IEEE Xplore vs. Scopus | 114 (`../03-seleccion/duplicados/duplicados-ieee-scopus.csv`) |
| ACM Digital Library vs. Scopus e IEEE Xplore | 81 (`../03-seleccion/duplicados/duplicados-acm-scopus-ieee.csv`) |
| arXiv vs. las otras tres bases | 66 (`../03-seleccion/duplicados/duplicados-arxiv-otras-bases.csv`) |
| **Total** | **261** |

**Registros identificados: 1416. Registros para cribado: 1155.**

## Nota sobre ACM Digital Library

El acceso gratuito (Basic Edition) no permite usar el filtro de fecha ni exportar citas. El filtro 2021–2025 se aplicó con los parámetros `AfterYear=2021&BeforeYear=2025` en la URL de la consulta, y las 9 páginas de resultados (50 por página) se guardaron como HTML y se convirtieron a CSV. Los resúmenes de ACM vienen truncados (~250 caracteres).
