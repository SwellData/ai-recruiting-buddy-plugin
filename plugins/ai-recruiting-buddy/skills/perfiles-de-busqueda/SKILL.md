---
name: perfiles-de-busqueda
description: Cómo crear, generar desde un aviso, editar y duplicar perfiles de búsqueda en AI Recruiting Buddy (qué se evalúa en los CVs de una búsqueda; antes se llamaban presets). Usala cuando el recruiter pida armar, revisar o cambiar un perfil de búsqueda, la grilla de puntaje, el stack requerido o las condiciones de preaprobado, por ejemplo "armá un perfil con esta grilla" o "sacale Docker a los requeridos del perfil de Backend".
---

# Perfiles de búsqueda

Un perfil de búsqueda define qué se evalúa en los CVs de una búsqueda: el puesto, el stack requerido y el deseado, los datos extra que se sacan de cada CV, cómo se puntúa del 1 al 10 y las condiciones para preaprobar. El umbral de puntaje no es del perfil: es de la búsqueda. Ninguna de estas herramientas gasta cupo de CVs.

Valen las reglas de la skill `ai-recruiting-buddy`. Si el recruiter dice "preset", es lo mismo: así se llamaba antes.

## Antes de crear uno: ¿ya existe?

`listar_perfiles` trae los del recruiter y los que trae la app, completos. Si alguno encaja con el puesto, proponéselo antes de armar uno nuevo. Generar desde un aviso tiene un tope diario, compartido con `crear_busqueda`.

## Elegir el camino

| El recruiter... | Camino |
|---|---|
| Tiene un aviso y quiere ver qué se va a evaluar antes de guardarlo | `generar_perfil` con el texto completo del aviso: devuelve un borrador sin guardarlo. Mostraselo, ajustalo con lo que diga y guardalo con `crear_perfil`. |
| Dictó qué evaluar (una grilla, condiciones concretas) | `crear_perfil` directo, con lo que dictó. |
| Quiere cambiar un perfil suyo | `editar_perfil` (ver abajo). |
| Quiere ajustar un perfil del sistema, o uno que ya usan búsquedas analizadas | `duplicar_perfil` y editá la copia. |

Para un aviso en PDF, leelo vos y mandá el texto.

## Armar el perfil

Antes de armar o cambiar uno, leé [campos.md](campos.md): dice qué hace cada campo en el análisis, y varios no hacen lo que su nombre sugiere. Lo que más se confunde:

- **Lo excluyente va solo en `preaprobado_conditions`.** Ni `tech_stack.required`, ni `exclusiones`, ni `rango_edad` sacan a nadie de los preaprobados.
- **Lo deseable va en `scoring_criteria`.** `tech_stack.preferred` no suma puntos en el análisis.
- **`scoring_criteria` nunca vacía.** Si el recruiter trae una grilla, copiala literal, completa y en el mismo orden.
- **Cada condición, comprobable leyendo un CV.** Una que pide algo que el CV no puede mostrar ("ganas de aprender") no la cumple nadie, y el perfil queda sin preaprobados: avisale al recruiter y proponé pasarla a `scoring_criteria`.
- **`extra_fields` con `required: false`**, salvo que todo CV traiga ese dato: si falta en un CV obligatorio, el análisis de ese CV falla y el cupo se gasta igual.
- Si el puesto tiene una ubicación que importa, escribí el lugar en `scoring_criteria` o en una condición: el análisis no tiene otro lugar de dónde sacarla.

Si la herramienta rechaza el perfil, el error dice qué campo corregir (por ejemplo `extra_fields.0.allowed_values`): corregilo y volvé a mandarlo, sin preguntarle al recruiter si el arreglo es obvio.

Cuando lo que dictó el recruiter choca con estas reglas (pidió algo excluyente en `tech_stack`, o una condición que no se puede comprobar), armalo para que haga lo que él quiere y contale el cambio en una línea.

## Mostrar el perfil

Antes de guardar, o al terminar, mostrale al recruiter: puesto, stack requerido y deseado, criterios de puntaje y condiciones de preaprobado. Pasale el `link` por si quiere revisarlo en la web.

## Editar

- `editar_perfil` reemplaza el perfil entero: leelo con `listar_perfiles`, cambiá solo lo que pidió el recruiter y mandalo completo.
- Solo se editan los propios (`es_propio: true`). Los del sistema se copian con `duplicar_perfil`.
- Si el perfil lo usan búsquedas con candidatos analizados, la herramienta no lo cambia y lo explica: los candidatos nuevos y los viejos quedarían medidos con criterios distintos. Contáselo y proponé duplicarlo. Usá `aunque_este_en_uso: true` solo si el recruiter lo confirma, y decile qué búsquedas quedan afectadas.
- Si alguna búsqueda que usa el perfil tiene CVs en proceso, avisale que esos se terminan de analizar con la versión anterior: los cambios valen para los CVs que se manden después.

## Después

Para usar el perfil en una búsqueda, seguí con la skill `busqueda-nueva` y su `perfil_id`.
