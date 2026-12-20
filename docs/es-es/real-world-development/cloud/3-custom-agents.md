---
title: "Ejercicio 3: Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes especializados para áreas concretas del flujo de desarrollo. Se definen mediante archivos Markdown en `.github/agents` y pueden incluir instrucciones, patrones de código y conocimiento del dominio.

Cada agente tiene frontmatter YAML con `name` y `description`, seguido de un mensaje que define su comportamiento.

### Agentes personalizados frente a habilidades

Los agentes personalizados coordinan trabajo y habilidades. Las habilidades son herramientas reutilizables con pasos concretos. En este laboratorio, un agente de accesibilidad revisará y actualizará el sitio siguiendo las directrices de accesibilidad.

> [!NOTE]
> No existe una única forma correcta de crear un agente. Prueba e itera hasta encontrar la configuración adecuada.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

En este ejercicio:

- aprenderás cómo se define un agente personalizado;
- asignarás una tarea a un agente personalizado.

## Escenario

Tailspin Toys quiere mejorar la accesibilidad de su plataforma. La opinión de algunas personas indica que el tema oscuro resulta difícil de leer por falta de contraste. El equipo de diseño solicita un modo de alto contraste que se pueda activar y desactivar.

## Revisar el agente de accesibilidad

El proyecto ya incluye un agente personalizado de accesibilidad.

1. Abre `.github/agents/accessibility.md`.
2. Observa los campos `name` y `description` del frontmatter.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios.

3. Revisa las responsabilidades principales, las buenas prácticas, los ejemplos de HTML/CSS/JavaScript y los errores comunes.

## Crear y asignar una incidencia

1. Abre el repositorio y selecciona **Issues**.
2. Selecciona **New issue** y después **Blank issue**.
3. Pon como título `Add high contrast mode to website`.
4. En la descripción escribe:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Selecciona **Create**.
6. Selecciona **Assign to Copilot** y elige **Accessibility agent**.
7. Selecciona **Assign**.

Copilot comenzará a trabajar en segundo plano.

## Resumen y próximos pasos

Has creado una incidencia y asignado un agente personalizado especializado en accesibilidad.

A continuación, [supervisarás y orientarás la sesión del agente][next-lesson].

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparar el uso de agentes personalizados en una organización][org-custom-agents]
- [Preparar el uso de agentes personalizados en una empresa][enterprise-custom-agents]

---

| [← Lección anterior: Agente en la nube de GitHub Copilot][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
