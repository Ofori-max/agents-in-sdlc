---
title: "Ejercicio 4: Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El agente en la nube trabaja de forma asincrónica y autónoma, pero conviene supervisar las tareas. La [página de agentes][agents-page] permite ver las tareas con solicitudes de incorporación de cambios abiertas, revisar las operaciones realizadas y orientar una sesión activa.

En esta lección:

- supervisarás tareas del agente en la nube;
- orientarás una sesión activa para solicitar una función adicional.

## Escenario

Después de asignar al agente el modo de alto contraste, el equipo desea añadir también un modo claro. Como el trabajo ya incluye estilos y controles, quieres orientar la sesión para incluir ambos modos.

## Revisar las tareas

1. Navega hasta la [página de agentes de Copilot][agents-page].
2. Revisa las tareas asignadas, que pueden incluir documentación, APIs de juegos y modo de alto contraste.
3. Selecciona una tarea activa y revisa los pasos realizados:
   - extracción del código;
   - preparación del entorno;
   - configuración de servidores MCP;
   - operaciones necesarias para completar la tarea.

> [!NOTE]
> Los pasos exactos dependen del estado y del enfoque de Copilot.

4. Usa el panel derecho de solicitudes de incorporación de cambios para supervisar los archivos modificados.

## Orientar al agente

1. Selecciona la sesión que corresponde al modo de alto contraste.

   ![Sesión de accesibilidad en mission control](../../../_images/ex6-accessibility-session.png)

2. Espera a que finalice la preparación y comience el trabajo.
3. En **Steer active session while Copilot is working**, envía:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. Pulsa <kbd>Enter</kbd>.
5. Observa cómo Copilot reconoce el mensaje e incorpora el nuevo requisito.

Copilot continuará con la tarea actualizada. No necesitas supervisarla constantemente; puedes volver para revisar el resultado.

## Resumen y próximos pasos

Has utilizado la página de agentes como centro de control para supervisar y orientar sesiones del agente.

A continuación, [iterarás sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
