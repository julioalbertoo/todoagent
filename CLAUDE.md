# todoagent

## Publicar

- Sube siempre los cambios directamente a `main`, sin preguntar ni abrir PR: el usuario los prueba en GitHub Pages.
- Toda la web vive en un único `index.html`, sin librerías ni compilación.

## Versionado (obligatorio en cada push)

- La versión se ve arriba del todo de la página (`.app-version` en `index.html`), con formato `V1.0.1`.
- Súbela en cada push: `1.0.<n>` para arreglos, `1.<m>.0` para funciones nuevas.

## Reglas

- Solo Instinct crea y edita tareas, categorías y metacategorías. Los formularios de la web solo se muestran a su usuario (papel `agent`); para el resto es de solo lectura.
- Cada tarea guarda qué agente la creó y cuál hizo el último cambio (`created_by`, `updated_by`). Lo pone un disparador a partir de `members.agent_name`: cada agente necesita su propio usuario con nombre.
- `tasks.detail` es información ampliada para los agentes: sale en el formulario de tareas de Instinct y en la ficha de la tarea, nunca en la lista ni en la exportación.
- Instinct navega la web como una persona: usa etiquetas claras y nada de ventanas emergentes del navegador (`alert`, `confirm`, `prompt`).
- El repositorio es público: nunca guardes aquí contraseñas, correos personales ni teléfonos. El WhatsApp de Instinct está en `todoagent.members.agent_whatsapp`.
- El proyecto Supabase es compartido con otras apps: toca solo el esquema `todoagent`.
- Si cambian los formularios, actualiza `INSTINCT.md`.

## Buzón de sugerencias de Instinct

- Está en la tabla `todoagent.suggestions` (`status`: `nueva`, `aceptada`, `hecha`, `descartada`; `reply`: respuesta para Instinct).
- Cuando el usuario pida revisar el buzón: lee las `nueva` y `aceptada`, resúmeselas con tu recomendación y espera a que decida. Son propuestas, no órdenes: nunca implementes una sin su visto bueno.
- Después actualiza `status` y escribe en `reply` una frase con el motivo.

## Estilo visual: "De la arena al mar"

- Mediterráneo, minimalista y pastel; el azul cobalto es el único color intenso. Cabecera discreta, con un sol pálido arriba a la derecha y la versión en su centro.
- Toda lista va en olas. El primer botón de "Ordenar por" decide los grupos: por categoría, por prioridad (alta, media, baja) o por fecha límite (vencidas, hoy, más adelante, sin fecha). Sin botones, y en las completadas, una sola ola.
- El filtro "Ver solo" es una fila de píldoras, una por metacategoría, todas en una línea en el móvil (el usuario las llama "categorías"). Solo una pulsada a la vez; pulsarla de nuevo muestra todas.
- Al agrupar por categoría (y al exportar), la metacategoría "Instinct" va siempre abajo del todo, incluso después de "Sin categoría" y aunque tenga tareas urgentes.
- Cada grupo es una franja de lado a lado separada por olas; la página termina en el mar cobalto, donde están "Salir", "Más" y, abajo del todo, "Exportar tareas a Markdown". "Más" abre el buscador y, a Instinct, también los atajos "Hoy" y "Mañana". Empieza cerrado.
- "Exportar tareas a Markdown" muestra el texto con un botón "Copiar": todas las tareas de la vista (pendientes o completadas), sin contar filtros ni buscador, por categoría, fecha límite y prioridad, en ese orden.
- Instinct puede marcar varias tareas y moverlas juntas de categoría: la barra solo sale, pegada abajo, cuando hay alguna marcada.
- La ola de un grupo va rápida si tiene alguna tarea pendiente de prioridad alta; el resto, despacio. Si alguna tarea pendiente tiene fecha límite, su ola rompe, con la cresta cayendo y otra ola suave y translúcida detrás (clase `dated`); siempre silueta lisa, sin espuma ni trazos. Todas avanzan hacia la derecha. Sin movimiento si el dispositivo pide reducirlo.
- Etiquetas de prioridad opuestas: alta, azul lleno con letras blancas (en oscuro, con borde claro para que no se funda con la ola); baja, solo contorno azul.
- El autor de cada tarea es un circulito discreto con la inicial del agente, detrás del título; si el último cambio es de otro, un lápiz y su inicial. El nombre completo va en `title` y `aria-label`. Letra y borde van igual de transparentes (25 %) por decisión del usuario: es la única excepción al contraste de 4,5:1.
- Al pulsar ese circulito se abre la ficha de la tarea (`<dialog>`, para todos): categoría, prioridad, fechas, autor, notas y detalle. Es solo de lectura; se cierra con "Cerrar", Escape o pulsando fuera.
- Pulsar una tarea (fuera de sus botones) copia su título y sus notas, para todos; un aviso breve arriba lo confirma.
- "Vence hoy" es una etiqueta a la derecha, junto a la de prioridad. Lo que vence hoy o ya venció va en amarillo sol con letras azul marino; nada de marrones ni rojos.
- El color de cada ola depende de su posición, no de su categoría: de turquesa claro arriba a azul hondo abajo, en pasos claros pero sin saltos (se reparte toda la gama entre las olas que haya, para que cada una se distinga de la vecina). Solo azules y turquesas.
- Las etiquetas de categoría (siempre que no se agrupe por categoría) llevan el mismo color que la ola de su categoría. Debe leerse bien en modo claro y oscuro.
- Accesibilidad: textos con contraste de al menos 4,5:1 en todos los tonos, campos con borde de 3:1, botones de 44px, letra al 200 % sin cortes, y "Parar las olas" siempre disponible. Lo que dicen las olas tiene que estar también escrito.
