---
title: "Ejercicio 1: Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es clave al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta o Copilot debe conocer información de fondo, ese contexto debe estar disponible. Las [archivos de instrucciones][instruction-files] permiten proporcionar orientación sobre la generación de código.

En este ejercicio:

- explorarás cómo las instrucciones del repositorio y las instrucciones con ámbito por ruta proporcionan contexto a Copilot;
- crearás el primer bloque de datos para el filtrado con las instrucciones actuales;
- añadirás un nuevo estándar de repositorio a `.github/copilot-instructions.md`;
- repetirás la misma solicitud y comprobarás cómo el código adopta el nuevo estándar;
- confirmarás la actualización de las instrucciones y el bloque de filtrado en `main`.

> [!CAUTION]
> El código generado puede diferir de algún estándar configurado. Copilot no es determinista. El objetivo es observar la tendencia después de actualizar las instrucciones, no obtener una salida idéntica carácter por carácter.

## Archivos de instrucciones

### Escenario

Como cualquier buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos de desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener un aspecto moderno.
- El código debe incluir comentarios TSDoc.
- Cada archivo debe comenzar con un bloque de comentarios que describa su finalidad.

Mediante los archivos de instrucciones garantizarás que Copilot disponga de la información adecuada para seguir estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot. Puedes especificar convenciones de programación, bibliotecas y estilos de comentarios. Puedes crear instrucciones para todo el repositorio o para tipos de archivos concretos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, enviado a Copilot en cada solicitud del repositorio. Debe contener información global del proyecto.
- `.github/instructions/*.instructions.md`, creado para tareas o tipos de archivo concretos mediante el campo `applyTo`.

> [!NOTE]
> Cuando trabajas en el IDE, las instrucciones solo se usan para generar código en Copilot Chat, no para autocompletar ni para las siguientes sugerencias de edición.
>
> Copilot Chat, Copilot CLI y Copilot cloud agent utilizan los archivos de nivel de repositorio y los archivos `*.instructions.md` al generar código.

### Buenas prácticas

- Mantén `copilot-instructions.md` centrado en orientación global.
- Usa `*.instructions.md` para especificar instrucciones de lenguajes, componentes, pruebas o datos.
- Usa lenguaje natural claro y proporciona ejemplos de lo que debe y no debe hacerse.

> [!TIP]
> Todos los proyectos con GitHub Copilot deben disponer de una colección sólida de archivos de instrucciones. En este proyecto encontrarás archivos para actualizar la interfaz, trabajar con Astro y otros ámbitos.
>
> Busca plantillas o puntos de partida en [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones

El repositorio incluye un archivo principal `copilot-instructions.md` y varios archivos `*.instructions.md`.

1. Abre `.github/copilot-instructions.md`.
2. Observa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre la carpeta `.github/instructions` y revisa las instrucciones para Astro, Drizzle y pruebas.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
5. Abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otras instrucciones y archivos del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** describe los estándares de programación, pero aún no exige documentación en el código. A continuación añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Crear una rama

1. Vuelve al codespace.
2. Abre una nueva terminal.
3. Crea y activa una rama:

   ```bash
   git checkout -b custom-instructions
   ```

## Usa Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia.

1. Cierra las pestañas de ejercicios anteriores.
2. Abre `src/lib/publishers.ts`.
3. Selecciona **Agent** en la lista de agentes.

   ![Captura del selector de modo del Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explorará el proyecto y aplicará cambios, normalmente en la función auxiliar y sus pruebas.
6. Observa que la función propuesta usa el cliente de base de datos como primer argumento.
7. Observa que no incluye comentarios TSDoc ni un encabezado de archivo.

> [!CAUTION]
> Copilot puede añadir comentarios incluso sin indicarlo. Si ocurre, el objetivo sigue siendo comprobar la mejora de consistencia después de actualizar las instrucciones.

## Añadir un nuevo estándar de repositorio

1. Abre de nuevo `.github/copilot-instructions.md`.
2. Localiza **Code formatting requirements**, cerca de la línea 27.
3. Añade directamente debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

## Repite la solicitud

1. Inicia un nuevo chat en Copilot.
2. Vuelve a abrir `src/lib/publishers.ts`.
3. Envía la misma solicitud que antes.
4. Observa que el archivo comienza con un bloque de comentarios y que la función incluye un comentario TSDoc.

## Confirmar y publicar los cambios

1. Comprueba el estado:

   ```bash
   git status
   ```

2. Añade los archivos y crea el commit:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Publica la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crear y combinar una solicitud de incorporación de cambios

Pide a Copilot que encuentre la incidencia relacionada con las instrucciones, cree la PR y la combine:

```plaintext
Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
```

Después, pide que combine la PR y vuelva a `main`:

```plaintext
Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
```

## Resumen y próximos pasos

Has visto cómo Copilot recoge contexto de los archivos de instrucciones y has usado Copilot Chat para generar código, añadir un estándar, volver a ejecutar la solicitud y confirmar los cambios.

A continuación, aplicarás estas instrucciones en el [modo agente][next-lesson] para añadir una función al proyecto.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para mejorar las instrucciones personalizadas][copilot-instructions-five-tips]
- [Instrucciones personales de GitHub Copilot][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
