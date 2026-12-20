---
title: "Ejercicio 2: Agente en la nube de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Las organizaciones suelen acumular deuda técnica: problemas de seguridad sin resolver, código heredado que necesita actualizaciones o solicitudes que llevan mucho tiempo en el backlog. El agente en la nube de GitHub Copilot puede realizar tareas de forma autónoma y generar una solicitud de incorporación de cambios en borrador lista para que una persona la revise.

Explorarás:

- cómo personalizar el entorno de generación de código;
- cómo mantener las operaciones seguras;
- la importancia de definir incidencias con alcance claro;
- cómo asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere corregir deuda técnica. Los contratos anteriores dejaron la documentación incompleta y el equipo desea añadir comentarios TSDoc a las funciones exportadas.

El equipo de diseño también quiere mostrar juegos relacionados en la página de detalles, para que las personas puedan descubrir otros títulos de la misma categoría. La implementación puede ser sencilla mientras se realiza la prueba de aceptación.

Ambas tareas son adecuadas para asignarlas al agente en la nube: Copilot podrá trabajar de forma asincrónica mientras tú te ocupas de otras tareas.

## Presentación del agente en la nube

[El agente en la nube de Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede trabajar en segundo plano como lo haría una persona desarrolladora. Puede realizarse [asignando una incidencia a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Al asignarla, Copilot crea una solicitud de incorporación de cambios en borrador y prepara el entorno.

## Definir instrucciones claras

[Delimita bien las tareas para el agente en la nube][cloud-agent-best-practices]. Incluso una operación sencilla puede tener complejidad. Trabaja por etapas y adapta el enfoque según el resultado.

## Instrucciones personalizadas

Antes de asignar trabajo, revisa los archivos de instrucciones del repositorio:

- `.github/copilot-instructions.md`, especialmente **Code standards**;
- `.github/instructions/unit-tests.instructions.md`, especialmente `applyTo: **/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation`, observa cómo aparecen comentarios TSDoc, convenciones de TypeScript y encabezados de archivo en la PR.

## Preparar el entorno de desarrollo

El agente en la nube utiliza GitHub Actions. El archivo `.github/workflows/copilot-setup-steps.yml` instala Node.js, dependencias, navegadores de Playwright y prepara la base de datos SQLite:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

El flujo contiene un único trabajo llamado `copilot-setup-steps`, ejecutado antes de que el agente comience.

## Añadir documentación

1. Abre el repositorio en GitHub.
2. Selecciona **Issues** y después **New issue**.
3. Crea una incidencia en blanco titulada `Code lacks documentation`.
4. Usa esta descripción:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. Selecciona **Assign to Copilot** y asigna la incidencia.

Cuando la PR aparezca, revisa su lista de tareas y su sesión.

## Añadir una sección de juegos relacionados

Crea otra incidencia titulada `Show related games on the game details page` con estos requisitos:

```markdown
We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

- Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
- Show a "Related games" section on the game details page that uses the helper
- Handle the case where a game has no related games
- There should be unit tests created for the new helper
- Before creating the PR, ensure all tests pass
```

Asigna la incidencia a Copilot y continúa con los agentes personalizados mientras Copilot trabaja en segundo plano.

## Resumen y próximos pasos

En este ejercicio has aprendido a asignar incidencias al agente en la nube y a definir tareas claras.

A continuación, [crearás y usarás agentes personalizados][next-lesson].

## Recursos

- [Acerca del agente en la nube de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del entorno de configuración][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
