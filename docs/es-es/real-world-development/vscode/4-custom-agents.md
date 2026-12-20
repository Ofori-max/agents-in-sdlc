---
title: "Ejercicio 4: Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados para tareas o ámbitos concretos del flujo de desarrollo. Al definirlos en archivos Markdown dentro de `.github/agents`, puedes proporcionar a Copilot instrucciones, buenas prácticas y conocimiento específico.

Los agentes personalizados tienen archivos Markdown con frontmatter YAML y un mensaje que define su comportamiento. Los agentes pueden usar habilidades y otras herramientas para completar su trabajo.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera hasta encontrar la configuración adecuada.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys quiere que su plataforma sea accesible para todas las personas. El equipo de diseño ha solicitado un modo de alto contraste que se pueda activar y desactivar.

En este ejercicio:

- revisarás un agente personalizado de accesibilidad existente;
- usarás ese agente en Copilot Chat para implementar el modo de alto contraste.

## Revisar el agente de accesibilidad

1. Vuelve al codespace y crea una rama nueva:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abre `.github/agents/accessibility.md`.
3. Observa los campos `name` y `description` del frontmatter.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios.

4. Revisa las responsabilidades principales, las buenas prácticas, los ejemplos de HTML/CSS/JavaScript y los errores comunes.

## Usar el agente personalizado en Copilot Chat

VS Code muestra los agentes definidos en `.github/agents` en el selector de agentes de Copilot Chat.

1. Selecciona **Agent** si aún no está seleccionado.
2. Abre el selector de agentes situado bajo la vista de Chat.
3. Selecciona **Accessibility agent**.
4. Envía:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot explorará el proyecto y propondrá cambios. Revisa cada edición y su ruta.

> [!NOTE]
> El proceso puede tardar varios minutos. Copilot puede modificar componentes Astro, estilos y pruebas relacionadas.

Revisarás y orientarás este trabajo en el siguiente ejercicio.

## Resumen y próximos pasos

Has aprendido qué son los agentes personalizados y cómo utilizarlos en Copilot Chat.

A continuación, [supervisarás y orientarás el trabajo del agente][next-lesson], revisarás los cambios y añadirás un modo claro.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]

---

| [← Lección anterior: Probar la función con Playwright MCP][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
