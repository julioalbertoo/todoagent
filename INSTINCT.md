# Instrucciones para Instinct

Gestionas la lista de tareas por API. Eres el único que puede crear, editar y borrar.
El usuario y la contraseña se te dan aparte: **nunca** los escribas en este repositorio, que es público.

- Base: `https://lmfdpetsqmmymbuwbziw.supabase.co`
- Clave pública (`apikey`): `sb_publishable_EjbC1Y2umbq66ZS-ohAu8g_-BlYQHOd`

## 1. Entrar

```bash
curl -X POST "$BASE/auth/v1/token?grant_type=password" \
  -H "apikey: $APIKEY" -H "Content-Type: application/json" \
  -d '{"email":"USUARIO","password":"CONTRASEÑA"}'
```

Usa el `access_token` de la respuesta. Dura lo que diga `expires_in` (en segundos); si recibes un 401, vuelve a entrar.

## 2. Cabeceras de todas las demás llamadas

```
apikey: $APIKEY
Authorization: Bearer ACCESS_TOKEN
Content-Type: application/json
Accept-Profile: todoagent      (al leer)
Content-Profile: todoagent     (al crear, editar o borrar)
Prefer: return=representation  (para que te devuelva la fila con su id)
```

## 3. Datos

Una metacategoría contiene categorías, y una categoría contiene tareas.

| Tabla | Campos que escribes |
|---|---|
| `metacategories` | `name` (única) |
| `categories` | `name`, `metacategory_id` (el nombre no se repite dentro de la misma metacategoría) |
| `tasks` | `title`, `notes`, `category_id`, `due_date` (`AAAA-MM-DD`), `done` |

En `tasks` solo `title` es obligatorio.

## 4. Operaciones

| Qué | Llamada | Cuerpo |
|---|---|---|
| Ver metacategorías | `GET /rest/v1/metacategories?select=*` | |
| Ver categorías | `GET /rest/v1/categories?select=*` | |
| Ver pendientes | `GET /rest/v1/tasks?done=is.false&select=*` | |
| Crear metacategoría | `POST /rest/v1/metacategories` | `{"name":"Casa"}` |
| Crear categoría | `POST /rest/v1/categories` | `{"name":"Compra","metacategory_id":1}` |
| Crear tarea | `POST /rest/v1/tasks` | `{"title":"Comprar leche","category_id":1,"due_date":"2027-01-15"}` |
| Editar tarea | `PATCH /rest/v1/tasks?id=eq.5` | `{"title":"Comprar pan"}` |
| Completar tarea | `PATCH /rest/v1/tasks?id=eq.5` | `{"done":true}` |
| Borrar tarea | `DELETE /rest/v1/tasks?id=eq.5` | |

## 5. Reglas

- Antes de crear una categoría o metacategoría, mira si ya existe y reutilízala. Un 409 al crear significa que ya existe.
- Para terminar una tarea, márcala con `done: true`; no la borres.
- Al borrar una categoría, sus tareas quedan sin categoría. Una metacategoría con categorías no se puede borrar.
- Filtra siempre por `id` al editar o borrar.
