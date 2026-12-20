---
title: "Ejercicio 3: Probar la función con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Ya has creado la función de filtrado con el modo agente. Antes de abrir una solicitud de incorporación de cambios, confirma que funciona en el navegador. Conectarás el **servidor MCP de Playwright** y permitirás que Copilot controle un navegador real para probarla.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP);
- añadirás el servidor MCP de Playwright a tu espacio de trabajo;
- pedirás a Copilot que pruebe el filtrado en un navegador;
- publicarás la rama y abrirás una solicitud de incorporación de cambios.

## ¿Qué es Model Context Protocol (MCP)?

El modo agente es mucho más potente cuando puede acceder a recursos externos. MCP permite a Copilot comunicarse con herramientas y servicios mediante un estándar común.

![Diagrama del modo agente y su interacción con el contexto, el modelo de lenguaje y las herramientas](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite a los agentes de IA comunicarse con herramientas y servicios externos. MCP proporciona información actualizada mediante recursos y permite realizar acciones mediante herramientas.

Los servidores MCP representan conjuntos diferentes de herramientas y recursos:

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: gestiona repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright](https://github.com/microsoft/playwright-mcp)**: automatiza navegadores mediante Playwright.

GitHub ofrece un [registro MCP](https://github.com/mcp).

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa su código fuente, verifica la editorial y considera sus implicaciones de seguridad.

## Revisar la configuración MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en el espacio de trabajo.

1. Abre `.vscode/mcp.json`.
2. Debe aparecer ya configurado el servidor `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

Este servidor permite a Copilot consultar el backlog de incidencias.

## Añadir el servidor MCP de Playwright

Ahora añade un segundo servidor. Añade la entrada `playwright` junto a `github`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Guarda el archivo. Playwright es un servidor local que VS Code inicia mediante `npx`.

> [!NOTE]
> El proyecto ya utiliza Playwright. Si falta el navegador, pide a Copilot que ejecute `npx playwright install chromium`.

## Iniciar y confiar en el servidor

1. En `.vscode/mcp.json`, selecciona **Start** sobre la entrada `playwright`.
2. Si VS Code pide confirmación, revisa la configuración y decide si confiar en el servidor.

## Probar el filtrado

Con el servidor conectado y la aplicación ejecutándose, envía a Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot utilizará el navegador, seguirá los pasos y informará de los resultados.

> [!NOTE]
> La aplicación debe estar disponible en `http://localhost:4321`.

## Publicar la rama y crear una solicitud de incorporación de cambios

1. Abre **Source Control** y revisa los cambios.
2. Selecciona **+** para preparar los cambios.
3. Genera un mensaje de commit con el botón **Sparkle**.
4. Selecciona **Publish** para publicar la rama.

Pide a Copilot que cree la PR:

```plaintext
Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
```

Revisa el enlace generado, pero no combines la PR todavía.

## Resumen y próximos pasos

En este ejercicio:

- aprendiste qué es MCP y cómo amplía las herramientas de Copilot;
- añadiste Playwright MCP;
- probaste el filtrado en un navegador;
- publicaste la rama y abriste una PR.

A continuación, [crea un agente personalizado][next-lesson] para agilizar tareas como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
