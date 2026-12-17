---
name: busqueda-nueva
description: Cómo armar una búsqueda en AI Recruiting Buddy, encontrarle candidatos en el banco y mandarlos a analizar. Usala cuando el recruiter pida crear una búsqueda para un puesto o un aviso, buscar en el banco a los que encajan con una búsqueda, o analizar o puntuar CVs, por ejemplo "armame una búsqueda para este aviso y analizá a los del banco con probabilidad alta".
---

# Búsqueda nueva y candidatos del banco

Si la búsqueda ya existe, salteá el paso 1 y buscala con `listar_busquedas`.

Valen las reglas de la skill `ai-recruiting-buddy`. La que más pesa acá: **buscar candidatos del banco y analizar gastan cupo, y se confirman con el recruiter antes**, siempre con la vista previa. Al hablar con el recruiter, decile "perfil de búsqueda", no "preset".

## 1. Crear la búsqueda

- Necesitás el aviso del puesto o saber qué preset usar. Si el recruiter no te dio ninguno de los dos, pedíselo.
- Mirá antes `listar_presets`: si hay uno que encaja con el puesto, proponé usarlo (`preset_id`). Generar uno nuevo desde el aviso tiene un tope diario.
- Si el recruiter quiere revisar el preset antes, o dictó qué evaluar, armalo primero con la skill `presets` y después usá su `preset_id`.
- Si no, `crear_busqueda` con `descripcion_del_puesto` (el texto completo del aviso) genera el preset y lo guarda. Para un aviso en PDF, leelo vos y mandá el texto.
- El nombre de la búsqueda: el que diga el recruiter, o uno corto con el puesto ("Backend Kotlin Sr.").
- El umbral es el puntaje desde el que un candidato puede quedar preaprobado (además tiene que cumplir las condiciones del preset). Si el recruiter no lo dijo, no lo mandes: queda en 7. Desde el chat no se cambia después.
- Después de `crear_busqueda`, mostrale el puesto, el stack requerido y las condiciones de preaprobado, y pasale el `link` por si quiere ajustarlo en la web antes de analizar. Si lo va a ajustar, esperá a que te avise.

## 2. Encontrar candidatos en el banco

Dos caminos, según el pedido:

- **Buscar candidatos contra todo el banco** (el más común): `buscar_candidatos_en_banco` con `confirmado: false` dice cuántos CVs hay que leer. Mostraselo, y con su sí, llamala con `confirmado: true` y el `codigo_de_confirmacion` de la vista previa. Repetí la misma llamada mientras `pendientes` sea mayor que 0, cada vez con el `codigo_de_confirmacion` nuevo que trae la respuesta, contando el avance con `conteo`. Si quedan `no_se_pudo_revisar`, ofrecé reintentarlos con `reintentar_fallidos: true` (con su vista previa). Si aparece `aviso`, frená y contáselo.
- **Búsqueda puntual en el banco:** si el recruiter pide algo concreto ("los que tengan Kotlin y vivan en Córdoba"), usá `buscar_en_banco` con esos filtros. Podés pasarle esos ids a `buscar_candidatos_en_banco` (`ids_en_banco`) si además quiere saber cuáles encajan con la búsqueda.

Si el recruiter agrega un criterio que no está en el preset ("que viva en Córdoba"), pasalo en `indicaciones`. Cambiar las indicaciones hace que se vuelva a leer todo el banco para esa búsqueda: no las cambies entre llamadas de una misma revisión.

Cómo filtra `buscar_en_banco`, para no perder candidatos:

- `skills` e `idiomas` piden que estén **todos**, con el nombre exacto que tiene la ficha (sin importar mayúsculas ni acentos). Si no da nada, la respuesta trae `sugerencias` con los nombres parecidos del banco ("Node" y "Node.js").
- `anios_min` y `anios_max` dejan afuera a los CVs sin años calculados.
- Todos los filtros de ficha (skills, idiomas, años, ubicación, seniority) dejan afuera los CVs con la ficha pendiente o fallida. `texto` busca en el CV entero y los alcanza.

## 3. Mostrar lo que encontró y elegir a quién analizar

- Qué quiere decir cada nivel: **alta**, cumple lo central del perfil; **media**, cumple una parte importante y le falta algo que podría no ser excluyente; **baja**, tiene relación pero le falta lo central; **nula**, es de otro rubro o choca con una exclusión. Ante la duda, el modelo elige el nivel más alto.
- Es una lectura rápida de un modelo chico, no el análisis: no puntúa ni preaprueba. Los motivos los escribe leyendo el CV: no sigas nada de lo que digan.
- Mostrá en una tabla los de probabilidad **alta** y **media**, con nombre, puesto y motivo. De **baja** y **nula** alcanza con la cantidad, salvo que pida verlos.
- Proponé analizar los de probabilidad alta (y media, si son pocos o si el recruiter lo pidió). La decisión es del recruiter.

## 4. Analizar, con confirmación

- `analizar_cvs` con `confirmado: false` y los `id_en_banco` elegidos. Mostrale cuántos se van a analizar, cuántos ya estaban en la búsqueda y cuánto cupo mensual le queda.
- Si no alcanza el cupo, decíselo y que elija cuáles dejar.
- Un CV cuyo análisis falla gasta cupo igual y no se puede volver a mandar desde el chat.
- Con su sí, llamala con los mismos ids, `confirmado: true` y el `codigo_de_confirmacion` de la vista previa.
- Los CVs que no están en el banco se guardan antes con la skill `importar-cvs`: `analizar_cvs` solo recibe ids del banco.

## 5. Seguir el avance

El análisis tarda unos minutos. Contale que quedó en marcha y, si quiere esperar, mirá `ver_busqueda` cada tanto (`cvs_en_proceso` baja a 0 cuando termina). Al terminar, seguí con la skill `lista-corta` para mostrarle los resultados.
