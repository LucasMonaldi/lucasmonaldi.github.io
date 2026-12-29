---
title: "Trayectoria del punto triple de una reflexión de onda de choque inestacionaria sobre pared recta"
collection: publications
type: journal
idioma: es
permalink: /publication/journal/2024-05-30-trayectoria-punto-triple
excerpt: 'Estudio numérico de la evolución del punto triple en reflexiones de Mach inestacionarias, validado con datos experimentales y teóricos.'
date: 2024-05-30
venue: 'Revista Facultad de Ciencias Básicas'
# slidesurl: 'https://academicpages.github.io/files/slides1.pdf'
paperurl: 'https://revistas.umng.edu.co/index.php/rfcb/article/view/7052'
# bibtexurl: 'https://academicpages.github.io/files/bibtex1.bib'
citation: 'Monaldi, L., Matallana, G., Gutiérrez Marcantoni, L. F., & Elaskar, S. (2024). Trayectoria del punto triple de una reflexión de onda de choque inestacionaria sobre pared recta. Revista Facultad De Ciencias Básicas, 18(2), 63–70. https://doi.org/10.18359/rfcb.7052'
---

El trabajo se centra en el **punto triple**: el lugar donde se encuentran tres ondas de choque durante una explosión. Entender su trayectoria es clave porque define el límite de las zonas de presión más destructivas cerca del suelo.

**¿Qué hicimos?**

Simulamos una liberación súbita de energía que genera una onda de choque cilíndrica. A medida que la onda avanza sobre una pared recta, el punto donde se encuentra con la superficie se eleva y forma lo que se conoce como tallo de Mach. Seguimos esa trayectoria con **OpenFOAM<sup>TM</sup>** y la comparamos con modelos matemáticos pseudoestacionarios clásicos y con datos experimentales.

**Resultados principales**

* **Precisión del solver:** el esquema KNP capturó con precisión la evolución del proceso inestacionario, sobre todo en las primeras etapas de la reflexión.
* **Diferencias con la teoría:** a medida que la onda avanza ($x > 3.5$ m), los resultados numéricos empiezan a apartarse de las teorías simplificadas. Por eso conviene usar CFD en evaluaciones de seguridad reales, donde las fórmulas simples pueden no alcanzar.

**Por qué importa**

Predecir la altura del punto triple permite determinar hasta qué altura una estructura recibe la zona de máxima presión de una explosión. Este artículo es parte de mi serie de validaciones sobre la física de las ondas de choque.

![Trayectoria del punto triple](/images/paper_trayectoria.jpg)

*Figura: trayectoria del punto triple en imágenes schlieren. También se observan las ondas de choque incidente y reflejada, el tallo de Mach y la discontinuidad de contacto.*
