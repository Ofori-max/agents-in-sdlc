---
title: "Ejercicio 5: Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Al activar el modo agente, Copilot puede explorar el código, proponer cambios, editar archivos y ejecutar comandos de forma autónoma. Copilot Chat muestra las llamadas a herramientas y los cambios a medida que ocurren. Puedes aceptar o rechazar cambios y orientar la conversación con mensajes adicionales.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad;
- revisarás y aceptarás las modificaciones propuestas;
- orientarás el agente para añadir un modo claro junto con el de alto contraste.

## Escenario

El agente está implementando el modo de alto contraste. El equipo de diseño desea además un modo claro para quienes prefieran una interfaz menos oscura. Utilizarás la conversación existente para ampliar el trabajo.

## Supervisar el progreso

1. Vuelve a Copilot Chat.
2. Observa las lecturas de archivos, modificaciones y comandos que realiza el agente.
3. Cuando se propose un cambio:
   - selecciona **Keep** para aceptarlo;
   - selecciona **Undo** para revertirlo y pedir otro intento.
4. Usa el indicador **Files changed** para ver el conjunto completo de archivos modificados.

> [!NOTE]
> Si una herramienta solicita permiso para ejecutar un comando, el agente mostrará una petición **Allow**. Autoriza únicamente los comandos que consideres seguros.

5. Espera a que el agente termine de implementar el modo de alto contraste y revisa su resumen.

## Orientar al agente para añadir el modo claro

Como la conversación continúa, el agente conserva el contexto de los componentes, estilos y persistencia ya realizados.

1. Envía:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. El agente retomará el trabajo y propondrá los cambios necesarios.
3. Revisa cada modificación y selecciona **Keep** o **Undo**.
4. Si el agente toma una dirección no deseada, deténlo con **Stop** y envía una aclaración.

> [!TIP]
> Orientar una sesión activa suele ser más rápido que empezar de nuevo.

## Revisar el conjunto de cambios

1. Abre **Source Control**.
2. Revisa la lista completa de archivos modificados.
3. Abre algunos archivos y confirma que se mantienen atributos ARIA, navegación con teclado, HTML semántico y persistencia mediante local storage.
4. Cuando estés satisfecho, prepara y confirma los cambios desde Source Control.

## Resumen y próximos pasos

Has supervisado y orientado una sesión activa del modo agente, aceptando o rechazando cambios y enviando solicitudes adicionales.

En esta lección has:

- supervisado el trabajo del agente;
- aceptado y rechazado modificaciones;
- orientado la sesión con mensajes adicionales.

A continuación, [publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios][next-lesson].

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
