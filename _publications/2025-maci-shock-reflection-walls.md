---
title: "Análisis numérico de la reflexión de ondas de choque en paredes rectas"
collection: publications
type: conference
permalink: /publication/conference/2025-maci-shock-reflection-walls
date: 2025-05-12
evento: "MACI 2025"
venue: 'Congreso de Matemática Aplicada, Computacional e Industrial (MACI)'
paperurl: 'https://www.researchgate.net/publication/395098853_ANALISIS_NUMERICO_DE_LA_REFLEXION_DE_ONDAS_DE_CHOQUE_EN_PAREDES_RECTAS'
---

El trabajo evalúa la capacidad del solver **rhoCentralFoam** de **OpenFOAM** para calcular las presiones reflejadas que genera el impacto de ondas de choque sobre paredes sólidas. Está pensado para validar metodologías numéricas para el diseño de estructuras de protección contra explosiones y la evaluación de riesgo en industrias como la del petróleo y el gas.

**Puntos principales**

* **Validación experimental:** los resultados numéricos se compararon con datos experimentales de cargas explosivas hemisféricas y sensores de sobrepresión (Ridoux et al.), con una correlación alta.
* **Cómputo de alto desempeño (HPC):** se usaron mallas de aproximadamente **13 millones de elementos** para capturar con precisión el frente de choque y los picos de presión.
* **Configuración numérica:** se usó el esquema de Kurganov, Noelle y Petrova (KNP) con un número de $CFL$ de $0.5$ para asegurar estabilidad y precisión en las zonas de gradientes altos.
* **Aplicaciones prácticas:** la metodología sirve para calcular la carga estructural sobre barreras de protección y evaluar distancias de seguridad en explosiones industriales.

![Caso de estudio](/images/maci2025_caso_estudio.jpg)

*Figura: caso de estudio.*

**Nota:** trabajo completo con referato, publicado en las actas del congreso.
