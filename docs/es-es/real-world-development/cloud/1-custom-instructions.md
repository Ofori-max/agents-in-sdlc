---
title: "Ejercicio 1: Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente en la nube de Copilot →][next-lesson]

El contexto es clave al trabajar con IA generativa. Cuando una tarea debe realizarse de una forma concreta o Copilot necesita información de fondo, ese contexto debe estar disponible. Los [archivos de instrucciones][instruction-files] permiten indicar no solo qué quieres hacer, sino cómo hacerlo.

En este ejercicio:

- explorarás cómo llegan a Copilot las instrucciones del repositorio y las instrucciones con ámbito por ruta;
- añadirás un nuevo estándar global a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los talleres de VS Code y CLI, aquí no compararás resultados inmediatos antes y después. El agente en la nube trabaja de forma asincrónica en incidencias de GitHub, así que comprobarás el efecto al revisar las solicitudes de incorporación de cambios que genere.

## Archivos de instrucciones

### Escenario

Tailspin Toys tiene las siguientes prácticas de desarrollo:

- La capa de datos necesita siempre pruebas unitarias.
- La interfaz debe usar el modo oscuro y tener un aspecto moderno.
- El código debe incluir comentarios TSDoc.
- Cada archivo debe comenzar con un bloque de comentarios que describa su finalidad.

### Instrucciones personalizadas

Las instrucciones permiten proporcionar a Copilot contexto y preferencias sobre el estilo y los requisitos del proyecto. Hay dos tipos:

- `.github/copilot-instructions.md`: instrucciones globales para casi todas las solicitudes del repositorio.
- `.github/instructions/*.instructions.md`: instrucciones específicas por lenguaje, archivo o tarea.

> [!NOTE]
> Copilot Chat, Copilot CLI y el agente en la nube utilizan los archivos de repositorio y los archivos `*.instructions.md` con `applyTo`.
>
> Copilot también admite otros estándares, como `AGENTS.md` y `CLAUDE.md`.

## Explorar los archivos de este proyecto

1. Abre `.github/copilot-instructions.md`.
2. Revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
4. Abre `.github/instructions/drizzle.instructions.md` y revisa los enlaces a otras instrucciones y archivos del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** aún no exige documentación dentro del código. A continuación añadirás reglas para comentarios TSDoc y encabezados de archivo.

## Añadir un nuevo estándar

1. Crea una rama:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abre `.github/copilot-instructions.md`.
3. Localiza la sección **Code formatting requirements**.
4. Añade directamente debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Guarda el archivo.

## Confirmar, publicar y combinar

El agente en la nube lee las instrucciones de la rama a la que apunta la incidencia. Para que las instrucciones estén disponibles en `main`, combina los cambios:

1. Prepara y confirma:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Publica:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios hacia `main` y combínala.

> [!TIP]
> Puedes confirmar directamente en `main`, pero la rama permite seguir un flujo típico de proyecto.

## Resumen y próximos pasos

Has explorado cómo Copilot recibe contexto de los archivos de instrucciones y has añadido un estándar global.

A continuación, [asignarás tu primera incidencia al agente en la nube][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
