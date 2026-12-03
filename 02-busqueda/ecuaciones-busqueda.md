# Ecuaciones de búsqueda

La cadena tiene cuatro bloques: (1) herramienta de IAG, en el título; (2) contexto de desarrollo de software; (3) variable de resultado; (4) diseño empírico.

## Scopus

### Versión 1 (03/12/2026, 3071 registros, descartada)

```
TITLE-ABS-KEY ( ( "generative AI" OR "large language model*" OR llm OR "GitHub Copilot" OR chatgpt OR codex OR "AI programming assistant*" OR "AI pair programmer" ) AND ( "software development" OR "software engineering" OR programming OR "code generation" ) AND ( productivity OR security OR vulnerab* OR correctness OR usability OR "empirical study" OR experiment ) ) AND PUBYEAR > 2020 AND PUBYEAR < 2026 AND ( LIMIT-TO ( SUBJAREA , "COMP" ) ) AND ( LIMIT-TO ( LANGUAGE , "English" ) OR LIMIT-TO ( LANGUAGE , "Spanish" ) )
```

Motivo del descarte: demasiado amplia; recuperaba muchos estudios que solo usan un LLM como componente.

### Versión 2 (03/12/2026, 1134 registros, descartada)

```
TITLE ( "large language model*" OR llm* OR "GitHub Copilot" OR copilot OR chatgpt OR codex OR "generative AI" OR "AI assistant*" OR "AI pair programmer" OR "AI programming assistant*" ) AND TITLE-ABS-KEY ( "software development" OR "software engineering" OR programming OR "code generation" OR developer* ) AND TITLE-ABS-KEY ( productivity OR security OR vulnerab* OR correctness OR usability OR learning ) AND TITLE-ABS-KEY ( "empirical study" OR experiment* OR "controlled trial" OR "user study" OR survey OR benchmark* ) AND PUBYEAR > 2020 AND PUBYEAR < 2026 AND ( LIMIT-TO ( SUBJAREA , "COMP" ) ) AND ( LIMIT-TO ( LANGUAGE , "English" ) OR LIMIT-TO ( LANGUAGE , "Spanish" ) ) AND ( LIMIT-TO ( DOCTYPE , "ar" ) OR LIMIT-TO ( DOCTYPE , "cp" ) )
```

Motivo del descarte: «learning» recuperaba «machine learning» y «experiment*» recuperaba «experimental results».

### Versión 3 (03/12/2026, 532 registros, FINAL)

```
TITLE ( "large language model*" OR llm* OR "GitHub Copilot" OR copilot OR chatgpt OR codex OR "generative AI" OR "AI assistant*" OR "AI pair programmer" OR "AI programming assistant*" ) AND TITLE-ABS-KEY ( "software development" OR "software engineering" OR programming OR "code generation" OR developer* ) AND TITLE-ABS-KEY ( productivity OR security OR vulnerab* OR correctness OR usability OR novice* OR student* OR "programming education" ) AND TITLE-ABS-KEY ( "empirical study" OR "empirical evaluation" OR "controlled experiment" OR "field experiment" OR "randomized" OR "user study" OR survey OR benchmark* ) AND PUBYEAR > 2020 AND PUBYEAR < 2026 AND ( LIMIT-TO ( SUBJAREA , "COMP" ) ) AND ( LIMIT-TO ( LANGUAGE , "English" ) OR LIMIT-TO ( LANGUAGE , "Spanish" ) ) AND ( LIMIT-TO ( DOCTYPE , "ar" ) OR LIMIT-TO ( DOCTYPE , "cp" ) )
```

Verificación: recupera los cuatro estudios de control: Perry et al. (2023), Kabir et al. (2024), Liang et al. (2024) y Nguyen y Nadi (2022).

## IEEE Xplore (03/12/2026, 265 registros)

Command Search. Filtros: años 2021–2025, Conferences y Journals.

```
("Document Title":"large language model*" OR "Document Title":LLM* OR "Document Title":copilot OR "Document Title":chatgpt OR "Document Title":codex OR "Document Title":"generative AI" OR "Document Title":"AI assistant*") AND ("All Metadata":"software development" OR "All Metadata":"software engineering" OR "All Metadata":programming OR "All Metadata":"code generation" OR "All Metadata":developer*) AND ("All Metadata":productivity OR "All Metadata":security OR "All Metadata":correctness OR "All Metadata":usability OR "All Metadata":novice* OR "All Metadata":student*) AND ("All Metadata":"empirical study" OR "All Metadata":"controlled experiment" OR "All Metadata":"randomized" OR "All Metadata":"user study" OR "All Metadata":survey)
```

## ACM Digital Library (03/12/2026, 445 registros)

```
Title:("large language model*" OR LLM* OR copilot OR chatgpt OR codex OR "generative AI" OR "AI assistant*") AND Abstract:("software development" OR "software engineering" OR programming OR "code generation" OR developer*) AND Abstract:(productivity OR security OR correctness OR usability OR novice* OR student*) AND Abstract:("empirical study" OR "controlled experiment" OR randomized OR "user study" OR survey)
```

Filtro: 2021–2025, aplicado en la URL (`&AfterYear=2021&BeforeYear=2025`), porque el filtro de la interfaz es de pago.

## arXiv

Advanced Search, Subject: Computer Science, fechas 2021-01-01 a 2025-12-31 (submitted date).

### Versión 1 (03/12/2026, 1308 registros, descartada)
Tres bloques (herramienta en el título; desarrolladores/estudiantes/diseño en el resumen; contexto de software en el resumen). Descartada porque faltaba el bloque de resultados y arXiv busca por raíz de palabra («developers» recupera «developed»).

### Versión 2 (03/12/2026, 174 registros, FINAL)
- Title: `"large language model" OR LLM OR copilot OR chatgpt OR codex OR "generative AI"`
- AND Abstract: `"software development" OR "software engineering" OR programming OR "code generation"`
- AND Abstract: `productivity OR security OR correctness OR usability OR novice OR students`
- AND Abstract: `"empirical study" OR "controlled experiment" OR randomized OR "user study" OR survey`

Verificación: recupera Peng et al. (2023), «The Impact of AI on Developer Productivity: Evidence from GitHub Copilot».
