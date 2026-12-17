# Qué hace cada campo del preset

Cómo usa el análisis cada campo. Leelo antes de armar o cambiar un preset: varios campos no hacen lo que su nombre sugiere.

El puntaje (1 a 10) lo pone un modelo leyendo el CV y siguiendo `scoring_criteria`. Lo demás del preset agrega datos que se extraen de cada CV o condiciones que deciden el preaprobado.

## `name`

El nombre que ve el recruiter. No influye en el análisis.

## `category`

Cambia qué datos de estudios se extraen:

| Valor | Qué cambia |
|---|---|
| `industrial` | Primaria, secundaria, secundaria técnica, título secundario y terciario por separado, y otros oficios técnicos que tenga. |
| `kiosko` | Los mismos estudios por separado que `industrial`, sin otros oficios. |
| `it` | Un solo campo de nivel educativo, sin otros oficios. No agrega nada de tecnologías: eso sale de `tech_stack`. |
| Cualquier otro (`salud`, `logistica`, `general`...) | Un solo campo de nivel educativo, más otros oficios técnicos. |

Va en minúsculas y sin acentos (se normaliza solo). Usá `it`, `kiosko` o `industrial` solo cuando el puesto es de ese rubro; si no, el rubro real.

## `position`

- **`titulo`**: el puesto. Encabeza lo que lee el modelo ("Vas a analizar un CV para una posición de: …").
- **`experiencia_campo`**: el nombre de una columna sí/no que dice si el candidato tiene la experiencia central del puesto. En snake_case y ASCII (`experiencia_soldadura`, `experiencia_backend`). En la web se muestra como "Experiencia soldadura". No uses un nombre que ya existe (ver la lista de nombres reservados en `extra_fields`).
- **`descripcion_experiencia`**: qué cuenta como esa experiencia. El modelo lee "sí si el perfil muestra {esto}, dicho así o deducido de los puestos y tareas", así que escribila como lo que se tiene que ver: "al menos 2 años soldando en planta con MIG o TIG".
- **`exclusiones`**: qué hace que esa experiencia NO cuente ("solo soldadura artística"). **Solo pone en "no" la columna de experiencia**: no baja el puntaje ni saca a nadie de los preaprobados. Si algo tiene que descartar a un candidato, ponelo como condición de preaprobado en negativo ("que no …").
- **`rango_edad`**: exactamente `"min-max"` (`"25-45"`); cualquier otro formato ("25 a 45", "+18") se ignora sin aviso. Solo llena la columna "edad en rango": no filtra. Si la edad es excluyente, va como condición. `"18-65"` si el puesto no pide edad.
- **`conocimientos_relevantes`** e **`industrias_relevantes`**: contexto que lee el modelo. Solo pesan en el puntaje si `scoring_criteria` los nombra.

Hoy no hay forma de decirle al análisis dónde es el puesto: si la ubicación importa, escribí el lugar en `scoring_criteria` o en una condición ("que viva en Córdoba capital o alrededores").

## `tech_stack`

`{required: [...], preferred: [...]}` para puestos de software; `null` para los demás.

- **`required`**: agrega dos columnas: el stack que nombra el CV y el **porcentaje de las requeridas que domina** ("Match con el stack: 67%"). **No es excluyente**: no saca a nadie de los preaprobados ni baja el puntaje por sí solo.
  - Para que una tecnología sea excluyente: una condición ("al menos 3 años con Kotlin").
  - Para que pese en el puntaje: nombrala en `scoring_criteria`.
- **`preferred`**: el análisis no la usa. Solo la lee "buscar candidatos del banco". Si las deseables tienen que sumar puntos, van en `scoring_criteria`.
- No dejes `required` vacío con `tech_stack` no nulo: el porcentaje queda a ojo del modelo. Si no hay requeridas, `null`.

## `extra_fields`

Datos de más que se sacan de cada CV, uno por columna. Solo lo que no cubren los campos de base.

- **`name`**: snake_case, ASCII, único. Nombres reservados, que ya existen y no se pueden repetir: `nombre`, `mail`, `telefono`, `edad`, `localidad_residencia`, `lugar_residencia_proximo`, `edad_en_rango`, `años_experiencia`, `nivel_educativo_alcanzado`, `primaria_completa`, `secundaria_completa`, `secundaria_tecnica`, `titulo_secundario`, `terciario_completo`, `stack_tecnologico`, `match_tech_stack`, `score_general`, `observaciones`, `condiciones_preaprobado`, `idiomas`, `otros_oficios_tecnicos`, `intento_de_manipulacion`, `hay_foto_en_cv`, el `experiencia_campo` del preset.
- **`type`**: `string`, `integer`, `float`, `boolean`, `categorical` (con `allowed_values`), `list[string]`, `list[integer]`, `object` y `list[object]` (con `properties`: `{"nombre_del_dato": "string|integer|float|boolean"}`).
- **`required`**: casi siempre `false`. Con `true`, un CV que no trae el dato **falla el análisis entero** y el cupo se gasta igual.
- **`allowed_values`** (`categorical`): el modelo tiene que devolver uno exacto; pocos, claros y que cubran todos los casos (sumá "otro" o "no especifica" si hace falta).
- **`description`**: qué extraer y cómo; el modelo la lee. La web no la muestra en el formulario, pero se guarda.
- **`min` / `max`**: solo para `integer`.

## `scoring_criteria`

Cómo se puntúa del 1 al 10. El modelo la sigue tal cual.

- **Nunca vacía**: sin criterios, el análisis usa una grilla genérica pensada para electricistas.
- Si el recruiter trae una grilla, copiala literal, completa y en el mismo orden.
- Si no la trae, una grilla que sume de 1 a 10 con lo central primero. Que el total no pueda pasar de 10 ni bajar de 1, o que diga que se ajuste a ese rango: un puntaje fuera de rango hace fallar el análisis.
- Lo deseable (tecnologías preferidas, industria, ubicación) suma acá, con el lugar escrito si la ubicación cuenta.

## `preaprobado_conditions`

Lo excluyente. Un candidato queda preaprobado solo si además llega al umbral de la búsqueda y no tiene alertas (ver la skill `lista-corta`).

Cada condición se evalúa por separado contra el CV, con una cita del CV como prueba:

- **Una idea por condición**, comprobable leyendo el CV: "Título de Contador Público", "al menos 3 años en estudio contable".
- **Si el CV no alcanza para decidir:**
  - una condición que **pide** algo ("tener título", "hablar inglés") **no se cumple**;
  - una que **excluye** algo ("que no viva fuera de Argentina") **se cumple**, salvo que el CV muestre lo excluido.
- Por eso, una condición que pide algo que un CV no puede mostrar ("ganas de aprender", "buena actitud", "disponibilidad inmediata" si el CV no la menciona) deja al preset **sin preaprobados**. Lo que no se puede comprobar va en `scoring_criteria`, o no va.
- Las condiciones sobre la foto se evalúan solo si se supo si el CV trae foto: siempre en los subidos desde la web, y en los que cargó un agente solo si mandó `tiene_foto`. Sobre el diseño del CV, no.

## El umbral

No es del preset: es de la búsqueda (`crear_busqueda`, `umbral`, de 1 a 10, 7 si no se dice). No se cambia después desde el chat.

## Qué se congela

Cuando se mandan CVs a analizar, se congela lo que el análisis usa del preset para esa tanda: el puesto (`position`), `scoring_criteria`, las condiciones, las tecnologías requeridas, los campos extra y la categoría. Editar el preset no cambia los CVs que ya están en proceso ni los ya analizados: lo nuevo vale para los CVs que se manden después.
