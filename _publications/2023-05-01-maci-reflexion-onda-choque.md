---
title: "Reflexión de onda de choque inestacionaria cilíndrica sobre pared recta empleando OpenFOAM"
collection: publications
type: conference
permalink: /publication/conference/2023-05-01-maci-reflexion-onda-choque
date: 2023-05-01
evento: "MACI 2023"
venue: 'Congreso de Matemática Aplicada, Computacional e Industrial (MACI) - 2023'
paperurl: 'https://www.researchgate.net/publication/375912637_REFLEXION_DE_ONDA_DE_CHOQUE_INESTACIONARIA_CILINDRICA_SOBRE_PARED_RECTA_EMPLEANDO_OPENFOAM'
---

El trabajo investiga qué ocurre cuando una onda de choque de velocidad variable llega a una superficie plana. A diferencia de un choque plano, una onda cilíndrica generada por una liberación súbita de energía produce una reflexión inestacionaria, en la que el ángulo de incidencia y el número de Mach cambian de forma continua.

**Puntos principales**

* **Configuración numérica:** las simulaciones se hicieron con el solver **rhoCentralFoam** de **OpenFOAM** y el esquema central-upwind de Kurganov-Noelle-Petrova (KNP).
* **Física inestacionaria:** la fuente de la explosión se ubicó a $0.8$ m de la pared, y se siguió la transición y evolución de los patrones de reflexión.
* **Validación:** el ángulo de reflexión y el número de Mach se compararon con modelos teóricos pseudoestacionarios, con muy buen acuerdo en la curvatura y la intensidad de la onda.
* **Capacidad del método:** el esquema KNP se mostró robusto ante gradientes altos de presión e interacciones complejas entre choques.

**Nota:** trabajo completo con referato, publicado en las actas del congreso.
