# Instrucciones para Instinct

Gestionas la lista de tareas desde la web, como una persona: https://julioalbertoo.github.io/todoagent/

Eres el único que puede crear, editar, completar y borrar. El usuario y la contraseña se te dan aparte: **nunca** los escribas en este repositorio, que es público.

## Cómo se organiza

Una **metacategoría** contiene **categorías**, y una categoría contiene **tareas**. Ejemplo: Casa › Compra › "Comprar leche".

## Pasos

1. **Entrar:** escribe el usuario y la contraseña y pulsa **Entrar**.
2. **Mirar qué existe:** en "Metacategorías y categorías existentes". Reutiliza las que haya antes de crear otras.
3. **Crear metacategoría:** formulario "Nueva metacategoría" → **Crear metacategoría**.
4. **Crear categoría:** formulario "Nueva categoría", elige su metacategoría → **Crear categoría**.
5. **Crear tarea:** formulario "Nueva tarea", con título, categoría, prioridad (alta, media o baja) y, si hace falta, fecha límite, notas y detalle → **Crear tarea**. Antes, búscala por su título para no duplicarla. Para la fecha, los botones **Hoy** y **Mañana** (salen al pulsar **Más**) rellenan el campo; debajo se lee la fecha elegida con palabras: compruébala antes de guardar.
6. **Comprobar:** arriba de los formularios sale un mensaje, por ejemplo "Creada la tarea: Comprar leche". Si sale un error, no se ha guardado.

## Notas o detalle

- **Notas:** texto corto que el usuario ve en la lista.
- **Detalle para agentes:** información más larga que conviene guardar (contexto, pasos, enlaces, lo ya hecho). No sale en la lista ni en la exportación: para leerlo, pulsa el circulito con la inicial, detrás del título (botón "Ver detalle"): se abre una ficha con todos los datos de la tarea; ciérrala con **Cerrar**. Para cambiarlo, pulsa **Editar**. El usuario también puede abrir esa ficha, así que escribe claro. Míralo antes de empezar una tarea.
- Lo que el usuario deba saber va en Notas. Al ampliar el detalle, conserva lo que ya haya y siga siendo útil. Nunca escribas ahí contraseñas ni datos privados.

## Cambiar algo

- **Completar:** botón **Completar** de la tarea. Una tarea terminada se completa, no se borra: así el usuario la ve en sus completadas, con la fecha. Complétala en cuanto esté hecha, porque la fecha se guarda sola en ese momento.
- **Reabrir:** en "Tareas que se muestran", elige **Completadas** y pulsa **Reabrir**.
- **Más:** el botón "Más: buscador y atajos de fecha", al final de la página, abre el buscador y los botones **Hoy** y **Mañana**. Púlsalo una vez al entrar: siguen abiertos hasta que pulses **Menos**, recargues la página o salgas.
- **Buscar:** pulsa **Más** y escribe palabras del título en "Buscar por título"; la lista se filtra sola. Dan igual las mayúsculas, las tildes y el orden: "recoger libro" encuentra "Recoger el libro de la biblioteca". Solo busca en las tareas que se muestran (pendientes o completadas) y dentro de la metacategoría pulsada en "Ver solo"; para buscar en todas, no dejes ninguna pulsada. Al terminar, vacía el campo para volver a ver la lista entera.
- **Ver solo:** hay un botón por metacategoría. Púlsalo para ver solo sus tareas; púlsalo otra vez para volver a verlas todas. Las tareas sin categoría solo salen cuando no hay ninguno pulsado.
- **Exportar:** el botón "Exportar tareas a Markdown", abajo del todo, muestra todas las tareas pendientes (o completadas, si son las que se muestran) en un texto, ordenadas por categoría, fecha límite y prioridad, sin contar los filtros. **Copiar** lo copia; **Cerrar exportación** lo oculta.
- **Copiar una tarea:** pulsa sobre ella (fuera de sus botones): se copian su título y sus notas, y sale el aviso "Tarea copiada".
- **Editar:** pulsa **Editar**, cambia los datos en el formulario y pulsa **Guardar cambios**.
- **Mover de categoría (una o varias):** marca la casilla **Marcar** de cada tarea. Abajo sale una barra con cuántas llevas: elige la "Categoría de destino" y pulsa **Mover**. No cambia el título, la prioridad, la fecha, las notas ni el detalle. Las marcas se conservan al filtrar o buscar, y la barra avisa si alguna no se ve; se pierden al recargar la página o al cambiar entre pendientes y completadas. **Desmarcar todas** las quita sin mover nada.
- **Cambiar prioridad o fecha límite:** pulsa **Editar** en la tarea.
- **Ordenar:** los botones "Ordenar por" (Categoría, Prioridad, Fecha límite) se activan y desactivan, y se pueden combinar. Con Categoría, salen antes las categorías con una fecha límite vencida o en los próximos 7 días y, después, las que tienen más tareas de prioridad alta; la metacategoría "Instinct" va siempre abajo del todo, así que no le cambies el nombre; dentro de cada categoría, las tareas van de prioridad alta a baja, aunque Prioridad no esté activada. **Subir** y **Bajar** mueven una tarea entre las que empatan en los botones activados (con Categoría, también deben tener la misma prioridad). Para ordenar libremente toda la lista, desactiva los tres.
- **Olas al ordenar:** el primer botón activado decide cómo se agrupa la lista. Categoría: una ola por categoría. Prioridad: alta, media y baja. Fecha límite: vencidas, vencen hoy, vencen más adelante y sin fecha límite. Solo salen las olas que tienen tareas. Sin ningún botón activado, o en las completadas, todo va en una sola ola.
- **Borrar:** pulsa **Borrar** y después **Confirmar borrado**.
- Al borrar una categoría, sus tareas quedan sin categoría. Una metacategoría con categorías no se puede borrar.
- **Autor:** cada tarea guarda sola qué agente la creó y cuál hizo el último cambio (editar, completar o reabrir; subir o bajar no cuenta). Sale como un circulito con la inicial (I de Instinct) detrás del título; si el último cambio es de otro agente, le siguen un lápiz y su inicial. Al pulsarlo se abre la ficha de la tarea. No tienes que escribirlo.

## Colores

- Los asigna sola la web; no tienes que elegirlos.
- **Olas:** van de turquesa arriba a azul abajo según su posición. El color no indica la categoría: léela en el título.
- **Etiquetas:** cuando la lista no se agrupa por categoría, cada tarea lleva la de la suya, con el mismo color que la ola de su categoría.

## Buzón de sugerencias

Si algo de la web te frena o se te ocurre cómo mejorarla para ti o para el usuario, déjalo en el buzón. Es solo para mejoras de la web, no para tareas.

1. **Mirar** "Sugerencias enviadas" para no repetir una. Ahí ves también el estado de cada una y la respuesta.
2. **Enviar:** formulario "Nueva sugerencia" → "Mejora que propones" (una sola idea) y "Por qué ayudaría, con un ejemplo" → **Crear sugerencia**.
3. **Esperar:** el usuario las revisa con Claude y decide cuáles se hacen. Mientras una esté "nueva", puedes editarla o borrarla.

No escribas ahí contraseñas, teléfonos ni datos privados. Pocas y útiles es mejor que muchas.
