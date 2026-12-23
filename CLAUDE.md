# todoagent

## Publicar

- Sube siempre los cambios directamente a `main`, sin preguntar ni abrir PR: el usuario los prueba en GitHub Pages.
- Toda la web vive en un único `index.html`, sin librerías ni compilación.

## Versionado (obligatorio en cada push)

- La versión se ve arriba del todo de la página (`.app-version` en `index.html`), con formato `V1.0.1`.
- Súbela en cada push: `1.0.<n>` para arreglos, `1.<m>.0` para funciones nuevas.

## Reglas

- Solo Instinct crea y edita tareas, categorías y metacategorías. La web es de solo lectura.
- El repositorio es público: nunca guardes aquí contraseñas ni correos personales.
- El proyecto Supabase es compartido con otras apps: toca solo el esquema `todoagent`.
- Si cambia la API o las tablas, actualiza `INSTINCT.md`.
