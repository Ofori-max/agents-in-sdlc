---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este laboratorio has pedido a Copilot que añada documentación, cree una función de juegos relacionados e implemente mejoras de accesibilidad. Ahora revisarás los cambios y, si hace falta, aportarás comentarios.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian con la IA generativa: siempre debes revisar el código generado y seguir el proceso habitual antes de incorporar cambios.

## Seguridad

El agente en la nube realiza tareas asincrónicas. Por seguridad:

- Copilot tiene acceso de lectura al repositorio y escritura solo en la rama que utiliza.
- El agente se ejecuta dentro de GitHub Actions, en un entorno efímero.
- Los flujos de GitHub Actions requieren aprobación humana.
- El acceso a recursos externos está limitado de forma predeterminada.

## Revisar la documentación generada

1. Abre el repositorio en GitHub y selecciona **Pull Requests**.
2. Abre la PR titulada de forma similar a **Add missing documentation**.
3. Si aparece la etiqueta **[WIP]**, espera a que Copilot termine.
4. Selecciona **Files changed** y revisa los comentarios TSDoc, las convenciones de TypeScript y los encabezados de archivo.

> [!NOTE]
> Es normal ver una advertencia de firewall. Copilot tiene acceso limitado a recursos externos. Puedes revisar o personalizar el firewall si es necesario.

5. En **Conversation**, aprueba los flujos de trabajo con **Approve and run workflows** si están pendientes.
6. Comprueba que las validaciones del proyecto finalicen correctamente.

## Solicitar cambios

Puedes indicar cambios a Copilot mediante comentarios en la conversación o comentarios en líneas concretas. Etiquétalo como a cualquier miembro del equipo:

- Añade encabezados de archivo a cada archivo.
- Añade comentarios TSDoc a archivos de TypeScript y Astro.
- Crea un README que describa la estructura de la aplicación.

Después de enviar comentarios, selecciona **View Session** para observar el trabajo y vuelve a **Files changed** para revisar los nuevos commits.

## Revisar la función de juegos relacionados

1. Abre la PR relacionada con **Show related games on the game details page**.
2. Revisa los archivos modificados y confirma que se añadió el ayudante de datos, la sección de juegos relacionados y las pruebas.
3. Si quieres probar una rama manualmente, ejecútala en el codespace:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot puede realizar nuevas iteraciones si solicitas ajustes mediante comentarios en la PR.

## Revisar las funciones de accesibilidad

1. Abre la PR titulada de forma similar a **Add high contrast mode to website**.
2. Revisa:
   - los controles para cambiar de modo;
   - el uso de local storage;
   - los cambios de CSS;
   - los atributos ARIA y la navegación con teclado;
   - el código que gestiona el cambio de modo.
3. Aprueba los flujos de trabajo pendientes y verifica que las comprobaciones sean correctas.

Prueba las funciones en el navegador y confirma que el modo elegido persiste al recargar la página.

## Ejercicio opcional: seguir delegando

Asigna otras tareas a Copilot:

- crear un formulario de interés de patrocinadores;
- implementar paginación en la lista de juegos;
- añadir validación y gestión de errores a las funciones de acceso a datos.

## Resumen

Has completado el taller del agente en la nube. Has:

- **inspeccionado archivos de instrucciones** y observado su efecto;
- **asignado incidencias** a Copilot;
- **creado y usado un agente personalizado**;
- **supervisado y orientado una sesión**;
- **revisado e iterado sobre solicitudes de incorporación de cambios**.

## Próximos pasos

Los demás talleres complementan lo aprendido aquí:

- **[Taller de VS Code](../../vscode/):** modo agente y MCP directamente en el IDE.
- **[Taller de CLI](../../cli/):** dos cambios revisados desde el terminal con Plan, Autopilot y un agente de QA.

En tu propio repositorio, prueba a asignar una tarea de refactorización, aumentar la cobertura de pruebas o crear otro agente personalizado.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del entorno de configuración][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestionar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
