---
title: "Efecto de la viscosidad en la reflexión de ondas de choque cilíndricas sobre paredes rectas empleando OpenFOAM"
collection: publications
type: conference
permalink: /publication/conference/2023-11-06-mecom-efecto-viscosidad
date: 2023-11-06
evento: "MECOM 2023"
venue: 'XXXIX Congress on Numerical Methods and their Applications - Argentina'
paperurl: 'https://amcaonline.org.ar/ojs/index.php/mc/article/view/6565'
---

Muchos estudios de ondas expansivas usan aproximaciones no viscosas (Euler), pero en las aplicaciones reales hay efectos viscosos que pueden alterar la estructura del choque. Este trabajo compara modelos no viscosos y viscosos (Navier-Stokes) para determinar cómo influye la viscosidad en la evolución de reflexiones inestacionarias.

**Puntos principales**

* **Modelos no viscoso y viscoso:** se compararon las ecuaciones de Euler y las de Navier-Stokes para identificar diferencias en los picos de presión y en la posición de los choques.
* **Implementación en OpenFOAM:** se usó el solver **rhoCentralFoam**, con atención a la resolución necesaria para capturar las escalas viscosas ($y^+$) sin perder estabilidad con el esquema KNP.
* **Efecto sobre el punto triple:** los resultados numéricos muestran que la viscosidad ($\mu$) influye en la trayectoria y en el enrollamiento (*roll-up*) de la superficie de contacto detrás del punto triple.

**Nota:** trabajo completo con referato, publicado en las actas del congreso.
