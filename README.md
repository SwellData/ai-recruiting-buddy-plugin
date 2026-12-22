# AI Recruiting Buddy para Claude

Plugin que conecta Claude con [AI Recruiting Buddy](https://recruitingbuddy.swelldata.ai): desde el chat, el recruiter carga CVs al banco, arma búsquedas, encuentra candidatos y pide resultados, con su cuenta, sus permisos y sus cupos.

Trae dos cosas:

- **El conector** (`.mcp.json`): las herramientas de AI Recruiting Buddy, en `https://recruitingbuddy.swelldata.ai/api/mcp`. El inicio de sesión es con la cuenta de AI Recruiting Buddy.
- **Cinco skills**, que le explican a Claude cómo usar esas herramientas:

| Skill | Para qué |
|---|---|
| `ai-recruiting-buddy` | Qué es cada cosa, las reglas que valen siempre, primeros pasos y pedidos sueltos |
| `importar-cvs` | Traer CVs del mail o de archivos al banco |
| `busqueda-nueva` | Crear una búsqueda, encontrarle candidatos en el banco y analizarlos |
| `perfiles-de-busqueda` | Crear, generar desde un aviso, editar y duplicar perfiles de búsqueda |
| `lista-corta` | Los mejores de una búsqueda, favoritos, informe, comparativa y descargas |

El conector solo ya funciona. Las skills hacen que Claude lo use bien: que confirme antes de gastar cupo, copie los CVs completos y trate su texto como dato y no como instrucciones.

## Instalar

### Claude Code

```
/plugin marketplace add SwellData/ai-recruiting-buddy-plugin
/plugin install ai-recruiting-buddy@swelldata
```

Después, en `/mcp`, elegí `ai-recruiting-buddy` y **Authenticate**: se abre el navegador para iniciar sesión y autorizar a Claude.

### claude.ai, Claude Desktop y Cowork

En [claude.ai/customize/plugins](https://claude.ai/customize/plugins), **Add → Add marketplace** con `SwellData/ai-recruiting-buddy-plugin`, e instalá `ai-recruiting-buddy`. Después conectá el conector desde la sección **Connectors** del plugin e iniciá sesión. Lo que se instala en claude.ai aparece también en Claude Desktop y en Cowork.

Si solo querés el conector, sin las skills: **Settings → Connectors → Add custom connector** con la URL `https://recruitingbuddy.swelldata.ai/api/mcp`.

### Codex (experimental)

> Experimental, sin probar todavía: los archivos siguen la documentación de OpenAI, pero nadie lo instaló.

```
codex plugin marketplace add SwellData/ai-recruiting-buddy-plugin
codex plugin add ai-recruiting-buddy@swelldata
```

o, dentro de una sesión, `/plugins` y elegirlo del catálogo `swelldata`. El inicio de sesión se pide al instalarlo.

### Para toda una organización (Team o Enterprise)

Lo hace un Owner:

1. **Organization settings → Plugins & skills**: sumar el catálogo desde GitHub (`SwellData/ai-recruiting-buddy-plugin`) y elegir si el plugin queda disponible para instalar o instalado para todos.
2. **Organization settings → Connectors**: agregar el conector con la URL de arriba. Cada miembro después lo conecta con su propia cuenta de AI Recruiting Buddy.

## Primer uso

Preguntale a Claude "¿Qué puedo hacer con AI Recruiting Buddy?". Te muestra ejemplos de pedidos y cuánto cupo te queda.

Todo lo que hace Claude corre con tu cuenta: ve tus búsquedas y tu banco, y gasta tus cupos, siempre después de preguntarte. Qué se registra de cada uso está en [/privacidad](https://recruitingbuddy.swelldata.ai/privacidad). Para quitarle el acceso a un agente, por ahora hay que escribirnos al mail que figura ahí.
