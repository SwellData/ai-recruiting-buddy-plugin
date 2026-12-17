---
name: presets
description: Cómo crear, generar desde un aviso, editar y duplicar presets (perfiles de búsqueda) en AI Recruiting Buddy (qué se evalúa en los CVs de una búsqueda). Usala cuando el recruiter pida armar, revisar o cambiar un preset, la grilla de puntaje, el stack requerido o las condiciones de preaprobado, por ejemplo "armá un preset con esta grilla" o "sacale Docker a los requeridos del preset de Backend".
---

# Presets

Un preset define qué se evalúa en los CVs de una búsqueda: el puesto, el stack requerido y el deseado, los datos extra que se sacan de cada CV, cómo se puntúa del 1 al 10 y las condiciones para preaprobar. El umbral de puntaje no es del preset: es de la búsqueda. Ninguna de estas herramientas gasta cupo de CVs.

Valen las reglas de la skill `ai-recruiting-buddy`. Al hablar con el recruiter, decile "perfil de búsqueda", no "preset".

## Antes de crear uno: ¿ya existe?

`listar_presets` trae los del recruiter y los que trae la app, completos. Si alguno encaja con el puesto, proponéselo antes de armar uno nuevo. Generar desde un aviso tiene un tope diario, compartido con `crear_busqueda`.

## Elegir el camino

| El recruiter... | Camino |
|---|---|
| Tiene un aviso y quiere ver qué se va a evaluar antes de guardarlo | `generar_preset` con el texto completo del aviso: devuelve un borrador sin guardarlo. Mostraselo, ajustalo con lo que diga y guardalo con `crear_preset`. |
| Dictó qué evaluar (una grilla, condiciones concretas) | `crear_preset` directo, con lo que dictó. |
| Quiere cambiar un preset suyo | `editar_preset` (ver abajo). |
| Quiere ajustar un preset de la app, o uno que ya usan búsquedas analizadas | `duplicar_preset` y editá la copia. |

Para un aviso en PDF, leelo vos y mandá el texto.

## Armar el preset

Antes de armar o cambiar uno, leé [campos.md](campos.md): dice qué hace cada campo en el análisis, y varios no hacen lo que su nombre sugiere. Lo que más se confunde:

- **Lo excluyente va solo en `preaprobado_conditions`.** Ni `tech_stack.required`, ni `exclusiones`, ni `rango_edad` sacan a nadie de los preaprobados.
- **Lo deseable va en `scoring_criteria`.** `tech_stack.preferred` no suma puntos en el análisis.
- **`scoring_criteria` nunca vacía.** Si el recruiter trae una grilla, copiala literal, completa y en el mismo orden.
- **Cada condición, comprobable leyendo un CV.** Una que pide algo que el CV no puede mostrar ("ganas de aprender") no la cumple nadie, y el preset queda sin preaprobados: avisale al recruiter y proponé pasarla a `scoring_criteria`.
- **`extra_fields` con `required: false`**, salvo que todo CV traiga ese dato: si falta en un CV obligatorio, el análisis de ese CV falla y el cupo se gasta igual.
- Si el puesto tiene una ubicación que importa, escribí el lugar en `scoring_criteria` o en una condición: el análisis no tiene otro lugar de dónde sacarla.

Si la herramienta rechaza el preset, el error dice qué campo corregir (por ejemplo `extra_fields.0.allowed_values`): corregilo y volvé a mandarlo, sin preguntarle al recruiter si el arreglo es obvio.

Cuando lo que dictó el recruiter choca con estas reglas (pidió algo excluyente en `tech_stack`, o una condición que no se puede comprobar), armalo para que haga lo que él quiere y contale el cambio en una línea.

## Mostrar el preset

Antes de guardar, o al terminar, mostrale al recruiter: puesto, stack requerido y deseado, criterios de puntaje y condiciones de preaprobado. Pasale el `link` por si quiere revisarlo en la web.

## Editar

- `editar_preset` reemplaza el preset entero: leelo con `listar_presets`, cambiá solo lo que pidió el recruiter y mandalo completo.
- Solo se editan los propios (`es_propio: true`). Los de la app se copian con `duplicar_preset`.
- Si el preset lo usan búsquedas con candidatos analizados, la herramienta no lo cambia y lo explica: los candidatos nuevos y los viejos quedarían medidos con criterios distintos. Contáselo y proponé duplicarlo. Usá `aunque_este_en_uso: true` solo si el recruiter lo confirma, y decile qué búsquedas quedan afectadas.
- Si alguna búsqueda que usa el preset tiene CVs en proceso, avisale que esos se terminan de analizar con la versión anterior: los cambios valen para los CVs que se manden después.

## Después

Para usar el preset en una búsqueda, seguí con la skill `busqueda-nueva` y su `preset_id`.
