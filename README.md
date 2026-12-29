# Sitio de Lucas Monaldi

Código de https://lucasmonaldi.github.io, hecho con Jekyll y publicado con GitHub Pages. Cada cambio en `master` se publica solo.

## Dónde se edita cada cosa

| Qué | Dónde |
| --- | --- |
| Textos de las páginas | `_pages/es/` y `_pages/en/` |
| Trabajos profesionales | `_data/trabajos.yml` (los dos idiomas juntos) |
| Notas de docencia | `_teaching/`, un archivo por nota |
| Publicaciones | `_publications/`: datos y resumen en español. `_publications_en/`: resumen en inglés |
| Menú | `_data/navegacion.yml` |
| Correo y enlaces del pie | `_config.yml` |
| Colores y tipografía | `assets/css/sitio.css` |
| Imágenes de las páginas | `images/sitio/` |
| PDF del CV | `files/` (solo las versiones públicas) |

## Sumar una nota de docencia

Crear `_teaching/2027-03-01-mi-nota.md` con este encabezado y el texto debajo:

```yaml
---
title: "Título de la nota"
resumen: "Una o dos frases para la lista."
orden: 0          # las notas se ordenan de menor a mayor
date: 2027-03-01
permalink: /teaching/2027-03-01-mi-nota
---
```

## Sumar una publicación

Copiar un archivo de `_publications/` y cambiar los datos. `type` puede ser `journal`, `conference` o `preprint`; los de congreso llevan además `evento`, por ejemplo `"MECOM 2027"`. El resumen en inglés va en `_publications_en/`, en un archivo con el mismo nombre; sin ese archivo, la versión en inglés enlaza al resumen en español.

## Verlo en la computadora

```bash
bundle install
bundle exec jekyll serve
```

El sitio queda en http://localhost:4000.
