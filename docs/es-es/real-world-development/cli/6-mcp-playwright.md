---
title: "Lección 6: Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar la función de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como ya hemos señalado, escribir código no es lo único que hay que hacer. Hay que trabajar con datos, servicios externos y automatizaciones adicionales disponibles para Copilot. Aquí entran en juego los servidores MCP, que permiten a Copilot ir más allá de las funciones integradas en la CLI y acceder a herramientas y servicios adicionales.

En esta lección:

- comprenderás qué es Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI;
- añadirás el servidor MCP de Playwright si aún no está disponible;
- pedirás al agente que controle un navegador y explore la función de filtrado.

## Escenario

Aunque las pruebas unitarias y de extremo a extremo son importantes, validar una interfaz exige interactuar con ella. Debes permitir que Copilot utilice el sitio web como lo haría una persona para automatizar aún más los cambios y tener más confianza en que las actualizaciones funcionan como se espera.

## ¿Qué es Model Context Protocol (MCP)?

[Model Context Protocol (MCP)][mcp-blog-post] permite a los agentes de IA comunicarse con herramientas y servicios externos. Gracias a MCP, los agentes pueden comunicarse en tiempo real y ejecutar acciones en tu nombre.

Estas herramientas y recursos se acceden mediante un servidor MCP, que actúa como puente entre el agente y los servicios externos. Cada servidor representa un conjunto diferente de herramientas y recursos.

Algunos servidores MCP populares son:

- **[Servidor MCP de GitHub][github-mcp]**: proporciona acceso a API para gestionar repositorios, incidencias y solicitudes de incorporación de cambios de GitHub.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: proporciona capacidades de automatización del navegador mediante Playwright.

Hay muchos otros servidores MCP disponibles. GitHub ofrece un [registro MCP][mcp-registry] para mejorar su descubrimiento y las contribuciones al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de usarlos, revisa el código fuente, verifica la editorial y considera sus implicaciones de seguridad.

## Añadir el servidor MCP de Playwright

Si el servidor MCP de Playwright aún no está disponible, añádelo para que Copilot pueda interactuar con el sitio web como lo haría una persona.

> [!NOTE]
> Si Playwright MCP ya está configurado en Copilot CLI, omite estos pasos y continúa con la siguiente sección.

1. Vuelve a tu Codespace.
2. Abre el diálogo para añadir un servidor MCP introduciendo el siguiente comando en Copilot CLI:

   ```plaintext
   /mcp add
   ```

3. En Nombre, escribe `playwright` y pulsa <kbd>Tab</kbd>.
4. Confirma el tipo de servidor **STDIO** pulsando <kbd>Enter</kbd> y después <kbd>Tab</kbd>.
5. Pega lo siguiente en el diálogo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pulsa <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para guardar el servidor MCP.
7. Pulsa <kbd>Esc</kbd> para salir del diálogo MCP.

## Pide a Copilot que explore la función mediante Playwright

Ya has confirmado manualmente que la funcionalidad se comporta como se espera. Ahora usaremos el servidor MCP de Playwright disponible en Copilot para hacer lo mismo.

1. Usa la siguiente solicitud para indicar a Copilot que utilice Playwright MCP y valide la funcionalidad:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> No necesitas pedir explícitamente a Copilot que use el servidor MCP: normalmente descubrirá que puede hacerlo por sí solo. Pero como ya sabes qué herramienta debe usar, ayudarle a orientarse no está de más. Obtendrás resultados más consistentes y ahorrarás algunos tokens.

2. Observa cómo Copilot enumera los pasos que realiza en el navegador para confirmar el funcionamiento.
3. Lee el informe y confirma que todo se comporta como se espera.

Copilot iniciará el servidor, utilizará Playwright para interactuar con el sitio web, detendrá el servidor y te ofrecerá un informe.

## Resumen y próximos pasos

¡Has utilizado el servidor MCP de Playwright para explorar tu función en un navegador real desde Copilot CLI! En resumen:

- comprendiste qué es Model Context Protocol (MCP) y cómo lo utiliza Copilot CLI;
- añadiste el servidor MCP de Playwright si no estaba disponible;
- pediste al agente que controlara un navegador y explorara la función de filtrado.

A continuación, [crearás un agente personalizado de control de calidad][next-lesson] que reunirá la habilidad y las herramientas del navegador en una función especializada.

## Recursos

- [Qué es MCP y por qué está en boca de todos][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
