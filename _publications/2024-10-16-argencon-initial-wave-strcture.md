---
title: "Estructura inicial de ondas en un blast tube"
collection: publications
type: conference
permalink: /publication/conference/2024-10-16-argencon-initial-wave-strcture
date: 2024-09-18
evento: "ARGENCON 2024"
venue: 'IEEE Biennial Congress of Argentina (ARGENCON)'
paperurl: 'https://ieeexplore.ieee.org/document/10735984'
---

El trabajo investiga la estructura de ondas que sigue a una liberación casi instantánea de energía y que termina formando una onda expansiva. Se centra en la evolución unidimensional ($1D$) del frente de choque, la superficie de contacto y el abanico de expansión en un *blast tube*.

**Puntos principales**

* **Implementación numérica:** las simulaciones se hicieron con el solver **rhoCentralFoam** de **OpenFOAM** y el esquema de Kurganov-Noelle-Petrova (KNP).
* **Análisis de estabilidad:** se estudió en detalle la sensibilidad a la malla y a la condición de Courant-Friedrichs-Lewy ($CFL$). Un resultado clave es que hacen falta valores de $CFL$ muy bajos para evitar oscilaciones numéricas espurias en las primeras etapas de la liberación de energía.
* **Evolución termodinámica:** se siguieron en el tiempo los perfiles de presión, velocidad, temperatura y densidad, que muestran cómo la «burbuja» de energía se transforma en una onda de choque desarrollada.
* **Comparación de esquemas:** se evaluaron el esquema upwind de primer orden y limitadores de mayor orden. La estabilidad es prioritaria, y el esquema KNP resuelve bien los gradientes abruptos.

**Trabajo disponible.** Si te interesa, escribime: [lucas.monaldi@unc.edu.ar](mailto:lucas.monaldi@unc.edu.ar)

**Nota:** trabajo completo con referato, publicado en las actas del congreso.
