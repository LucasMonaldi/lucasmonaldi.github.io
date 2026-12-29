---
title: "Influencia de limitadores TVD en la estructura de ondas producidas por la liberación de energía instantánea utilizando OpenFOAM"
collection: publications
type: conference
permalink: /publication/conference/2024-10-16-argencon-tvd-limiters
date: 2024-09-18
evento: "ARGENCON 2024"
venue: 'IEEE Biennial Congress of Argentina (ARGENCON)'
paperurl: 'https://ieeexplore.ieee.org/document/10735827'
---

Simular ondas expansivas exige equilibrar alta resolución y estabilidad numérica. Este trabajo evalúa cómo influyen distintos limitadores $TVD$ (*Total Variation Diminishing*), en particular **Minmod**, **van Leer** y **van Albada**, en la formación y propagación de ondas de choque después de una liberación súbita de energía.

**Puntos principales**

* **Esquemas numéricos:** se compararon la reconstrucción upwind estándar de primer orden y esquemas de segundo orden con distintos limitadores de flujo $TVD$.
* **Análisis de sensibilidad:** se estudió en detalle la relación entre la resolución de la malla y la condición $CFL$. Un resultado clave es que los limitadores necesitan un valor de $CFL$ todavía más bajo que los esquemas upwind para describir bien el campo de flujo.
* **Resolución de las ondas:** se muestra cómo cada limitador afecta la nitidez del frente de choque, la superficie de contacto y el abanico de expansión, y cuáles reducen mejor la difusión numérica sin introducir oscilaciones.
* **OpenFOAM:** todas las simulaciones se hicieron con el solver **rhoCentralFoam** y sirven de referencia para modelar flujos compresibles de alta velocidad.

**Trabajo disponible.** Si te interesa, escribime: [lucas.monaldi@unc.edu.ar](mailto:lucas.monaldi@unc.edu.ar)

**Nota:** trabajo completo con referato, publicado en las actas del congreso.
