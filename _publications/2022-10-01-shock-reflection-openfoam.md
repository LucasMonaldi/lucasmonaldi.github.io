---
title: "OpenFOAM<sup>TM</sup> Simulation of the Shock Wave Reflection in Unsteady Flow"
collection: publications
type: journal
permalink: /publication/journal/2022-10-01-shock-reflection-openfoam
excerpt: 'Validación del esquema KNP de OpenFOAM para predecir reflexiones regulares y de Mach en flujos inestacionarios.'
date: 2022-10-01
venue: 'Symmetry'
paperurl: 'https://www.mdpi.com/2073-8994/14/10/2048'
citation: 'Monaldi, L., Marcantoni, L. G., & Elaskar, S. (2022). OpenFOAM™ Simulation of the Shock Wave Reflection in Unsteady Flow. Symmetry, 14(10), 2048. https://doi.org/10.3390/sym14102048'
---

### La física de las reflexiones de ondas de choque

Una de las cosas más difíciles de simular en aerodinámica de alta velocidad es cómo se refleja una onda de choque al llegar a una superficie. Si el cálculo se desvía un poco, falla toda la distribución de presión. En este artículo pusimos a prueba el **esquema KNP**, incluido en el solver rhoCentralFoam.

**¿Qué hicimos?**

Simulamos una onda de choque que viaja por un canal y llega a una cuña. Eso genera patrones complejos: **reflexión regular (RR)** y **reflexión de Mach (MR)**. Comparamos los resultados numéricos con la teoría clásica de los tres choques para ver si el software podía capturar la física.

**Resultados principales**

* El solver predijo con precisión la transición entre tipos de reflexión, algo crítico para el diseño aeroespacial.
* Confirmamos que el método numérico mantiene la simetría física y resuelve el punto triple (donde se encuentran tres ondas de choque) sin oscilaciones artificiales.

**Por qué importa**

Este artículo valida las herramientas que uso en mi investigación doctoral sobre cargas por explosiones y su interacción con superficies sólidas.

![Imágenes schlieren numéricas de la reflexión de la onda de choque](/images/paper_symmetry_2.jpg)

*Figura: estructura de ondas en imágenes schlieren numéricas. Se observan el choque incidente, el reflejado, el tallo de Mach y la discontinuidad de contacto.*

![Esquema de una reflexión de Mach de transición](/images/paper_symmetry_1.png)

*Figura: caso de reflexión de Mach de transición pseudoestacionaria. Se muestran el punto de reflexión R, el punto triple T y el segundo punto triple T’. Adaptada de Ben-Dor (2007).*

**Trabajo disponible.** Si te interesa, escribime: [lucas.monaldi@unc.edu.ar](mailto:lucas.monaldi@unc.edu.ar)
