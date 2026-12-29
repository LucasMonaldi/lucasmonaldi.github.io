---
title: "Consideraciones sobre la variación de la entalpía en la dinámica de los gases estacionaria e inestacionaria"
collection: publications
type: conference
permalink: /publication/conference/2022-07-09-argencon-consideraciones-entalpia
date: 2022-11-07
evento: "ARGENCON 2022"
venue: 'IEEE Biennial Congress of Argentina (ARGENCON), 2022'
paperurl: 'https://ieeexplore.ieee.org/document/9940028/'
---

El trabajo estudia la evolución de la entalpía de estancamiento ($h_0$) en flujos isentrópicos de gases. Es sabido que $h_0$ se mantiene constante en flujos estacionarios; acá se deducen y verifican expresiones para su variación en flujos inestacionarios, es decir, que dependen del tiempo.

**Puntos principales**

* **Deducción teórica:** se desarrollaron expresiones matemáticas que describen cómo varía la entalpía de estancamiento cuando el campo de flujo cambia en el tiempo.
* **Verificación numérica:** se resolvieron las ecuaciones de Euler con **OpenFOAM** para validar los resultados teóricos.
* **Resultado principal:** las simulaciones confirman que, en flujos inestacionarios, el cambio local de la presión en el tiempo ($\partial p / \partial t$) es la causa principal de la variación de la entalpía de estancamiento.
* **Precisión del solver:** el esquema KNP de OpenFOAM pudo seguir las propiedades termodinámicas en casos complejos y dependientes del tiempo.

**Nota:** trabajo completo con referato, publicado en las actas del congreso.

**Trabajo disponible.** Si te interesa, escribime: [lucas.monaldi@unc.edu.ar](mailto:lucas.monaldi@unc.edu.ar)
