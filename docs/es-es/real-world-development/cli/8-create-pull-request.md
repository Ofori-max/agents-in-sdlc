---
title: "Lección 8: Crear y combinar la PR de la función"
description: "Revisa el filtrado, las instrucciones, la habilidad, el perfil de QA y las pruebas; después, crea una PR y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Ha llegado el momento de revisarlos juntos y abrir una solicitud de incorporación de cambios. Combinaste tú mismo la PR de las valoraciones; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la función, las instrucciones, la habilidad y el agente de QA en varias PR. Para simplificar el taller, todo el flujo de filtrado y calidad se mantiene en una conversación y una rama, y todo ese trabajo se incorpora a esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de combinación;
- inspeccionarás el cambio completo y las pruebas de verificación;
- crearás la PR de filtrado;
- activarás Agent Merge solo después de la revisión y confirmarás la combinación.

## Escenario

A lo largo del flujo de filtrado has utilizado Copilot para planificar, implementar y verificar una función. Tailspin Toys quiere automatizar el trabajo restante de la PR sin dejar que la autorización de combinación salga del control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para integrar una solicitud de incorporación de cambios. Cuando lo activas, Copilot resuelve los bloqueos —corrige comprobaciones fallidas de integración continua (CI), responde a comentarios de revisión y vuelve a aplicar cambios si hace falta— y después habilita la combinación automática si el repositorio lo permite.

Hasta ahora, tú has seleccionado **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de activarlo.

## Usa Agent Merge para gestionar la PR

Con todo el código creado, revisémoslo, creemos la PR y permitamos que Agent Merge gestione el resto.

1. Vuelve a tu Codespace.
2. Abre el diálogo del agente escribiendo `/agent`.
3. Selecciona **Default** en la lista y pulsa <kbd>Enter</kbd>.
4. Crea una nueva PR con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo sea correcto, realizará la combinación.
7. Comprueba que aparece un mensaje de Copilot similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita aprobaciones obligatorias, protección de rama, colas de combinación, configuración del repositorio ni permisos insuficientes. Si está bloqueado, lee el motivo indicado y completa manualmente la combinación revisada si tu repositorio lo permite.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo: generación de código, pruebas y validación, y ahora el proceso de solicitud de incorporación de cambios. En concreto:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de combinación;
- inspeccionaste el cambio completo y las pruebas de verificación;
- creaste la PR de filtrado;
- activaste Agent Merge solo después de la revisión y confirmaste la combinación.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para gestionar contexto, modelos, sesiones compartidas y delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
