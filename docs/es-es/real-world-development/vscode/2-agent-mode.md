---
title: "Ejercicio 2: Añadir nueva funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Incluso las actualizaciones más sencillas suelen afectar a varios archivos y requerir pruebas. Como desarrollador, debes localizar los archivos, realizar cambios, ejecutar pruebas y corregir cualquier problema. El modo agente de Copilot automatiza gran parte de ese flujo.

El modo agente explora el proyecto, aplica las actualizaciones necesarias, ejecuta tareas como las pruebas y corrige los errores encontrados. En este ejercicio:

- aprenderás cómo el modo agente localiza archivos relevantes y realiza cambios coordinados;
- implementarás una nueva función en la interfaz y la capa de datos;
- revisarás los cambios y las pruebas antes de combinarlos.

> [!NOTE]
> El modo agente y el agente en la nube ofrecen experiencias diferentes. El modo agente trabaja en el IDE con ciclos rápidos de interacción; el agente en la nube trabaja de forma asincrónica mediante incidencias y solicitudes de incorporación de cambios.

## Escenario

Como el catálogo de juegos crece, los usuarios necesitan filtrar por categoría y editorial. Ya existe una función auxiliar de editoriales; ahora completarás el resto de la capa de datos, la interfaz y las pruebas con el modo agente.

## Ejecutar el sitio de Tailspin Toys

Antes de cambiar nada, ejecuta el sitio para explorar su funcionamiento actual. Es una plataforma de financiación colectiva de juegos de mesa con tema de desarrollo. Se trata de una única aplicación Astro que genera HTML estático y consulta una base SQLite local mediante Drizzle ORM.

1. Vuelve al codespace y asegúrate de estar en `main`.
2. Abre una terminal y crea una rama:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicia el sitio:

   ```bash
   npm run dev
   ```

4. Abre la dirección que muestra el servidor Astro, normalmente `http://localhost:4321`.

> [!NOTE]
> En Codespaces, seleccionar el enlace de `localhost` abre automáticamente un túnel privado a tu codespace.

Las funciones principales del sitio son:

- **Home Page:** muestra juegos con título, imagen y descripción.
- **Game Details Page:** muestra información sobre un juego, incluida su editorial y categoría.

## Explorar el backlog con Copilot

> [!TIP]
> Abre Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia.

1. Selecciona **Agent** en la lista de agentes.

   ![Captura del selector de modo del Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** como modelo.

> [!CAUTION]
> Las recomendaciones pueden variar entre modelos y ejecuciones, ya que los modelos de lenguaje no son deterministas.

3. Pide a Copilot que muestre el backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** y revisa los elementos encontrados.

## Revisar los archivos de instrucciones

Antes de generar el código, revisa el archivo de instrucciones de la interfaz.

1. Abre `.github/instructions/ui.instructions.md`.
2. Observa la arquitectura, los principios de componentes, accesibilidad y pruebas, y los enlaces a instrucciones adicionales.

> [!TIP]
> Los archivos de instrucciones pueden enlazar a otros archivos y a archivos del proyecto mediante rutas relativas.

## Implementar el filtrado

El filtrado requiere al menos tres cambios:

- completar la lógica de filtrado en `src/lib/`;
- añadir o actualizar las pruebas;
- actualizar la página de juegos con controles de filtrado.

1. Selecciona **Add Context**, **Instructions** y **ui**.

   ![Ejemplo de selección del archivo de instrucciones de interfaz](../../../_images/ex3-select-instructions-file.png)

2. Comprueba que esté seleccionado **Agent** y **Claude Sonnet 4.5**.
3. Envía la siguiente solicitud:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Observa cómo Copilot localiza los archivos de datos, interfaz y pruebas, modifica el código y ejecuta las pruebas.

> [!NOTE]
> La ejecución puede tardar varios minutos. Copilot puede solicitar confirmaciones, mostrar cambios con **Keep** y **Undo**, y ejecutar pruebas varias veces hasta completar la tarea.

5. Revisa el código generado y, cuando todo funcione, selecciona **Keep**.

## Resumen y próximos pasos

En este ejercicio has aprendido a utilizar el modo agente para implementar una función en varias partes del proyecto.

A continuación, [probarás la función con el servidor MCP de Playwright][next-lesson] y abrirás una solicitud de incorporación de cambios.

### Exploración opcional: paginación

Usa Copilot para añadir paginación al catálogo. Decide si el usuario puede elegir el tamaño de página o si debe ser fijo, y proporciona a Copilot la orientación necesaria.

## Recursos

- [Modos Ask, Edit y Agent de Copilot: qué hacen y cuándo usarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
