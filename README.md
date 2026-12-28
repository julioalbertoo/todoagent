# todoagent

Lista de tareas que **escribe un agente (Instinct)** y **tú solo consultas**. Es como un tablón: Instinct cuelga las notas y tú las miras.

- **`index.html`**: la web completa, en un solo archivo. Muestra las tareas pendientes, con un botón por metacategoría para filtrarlas. Si entra Instinct, muestra además los formularios para gestionarlas.
- **`INSTINCT.md`**: instrucciones para el agente, que usa la web como una persona.

## Base de datos

Usa el esquema `todoagent` del proyecto Supabase de Muscledex.

- `metacategories` → `categories` → `tasks`
- `members`: quién puede entrar y con qué papel: `agent` (lee y escribe) o `viewer` (solo lee). Cada agente entra con su propio usuario y tiene su nombre en `agent_name`.
- `tasks.detail`: detalle ampliado para los agentes. No sale en la lista: se lee en la ficha que se abre al pulsar el circulito del agente.
- `tasks.created_by` y `tasks.updated_by`: qué agente creó la tarea y cuál hizo el último cambio. Los rellena la base de datos, no la web.

Los permisos los aplica la base de datos (RLS), no la web. Las contraseñas las guarda cifradas Supabase Auth; no van en este repositorio.

## Publicar

En GitHub: **Settings → Pages → Deploy from a branch → `main` / root**.
