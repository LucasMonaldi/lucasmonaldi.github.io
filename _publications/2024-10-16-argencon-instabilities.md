---
title: "Desarrollo de inestabilidades en explosiones en recintos cerrados"
collection: publications
type: conference
permalink: /publication/conference/2024-10-16-argencon-instabilities
date: 2024-09-18
evento: "ARGENCON 2024"
venue: 'IEEE Biennial Congress of Argentina (ARGENCON)'
paperurl: 'https://ieeexplore.ieee.org/document/10735940'
---

El trabajo investiga la onda de choque generada por una liberación instantánea de energía en el centro de un dominio cerrado, y sus rebotes y reflexiones posteriores. Analiza en particular la **inestabilidad de Richtmyer-Meshkov (RMI)**, que aparece cuando las ondas de choque interactúan con una zona central de baja densidad y rompe la simetría del flujo.

**Puntos principales**

* **Simulación numérica:** se resolvieron las ecuaciones de Euler con el solver **rhoCentralFoam** de **OpenFOAM** y el esquema de Kurganov-Noelle-Petrova (KNP).
* **Ruptura de la simetría:** se caracterizó cómo y cuándo se pierde la simetría esférica inicial de la explosión por las inestabilidades del fluido durante las múltiples reflexiones.
* **Influencia del número de Mach:** se simularon choques con $M_s = 2$, $5$ y $10$ para comparar el inicio y el desarrollo de la inestabilidad con distintos niveles de energía.
* **Validación:** los resultados, incluidos el punto de ruptura de la simetría y las presiones reflejadas en las paredes, se validaron con bibliografía publicada.

![Contornos de velocidad y temperatura en tres instantes](/images/argencon2024_contour_plots.jpg)

*Figura: contornos de velocidad y temperatura en tres instantes adimensionales distintos ($M_s=2$).*

**Nota:** trabajo completo con referato, publicado en las actas del congreso.
