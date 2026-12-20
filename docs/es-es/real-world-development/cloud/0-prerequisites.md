---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de comenzar los ejercicios del agente en la nube, prepara el entorno. Crearás tu propia copia del repositorio Tailspin Toys y iniciarás un [codespace][codespaces] para editar archivos de instrucciones y revisar el trabajo producido por el agente.

## Configurar el repositorio del laboratorio

Para crear una copia del repositorio, utiliza la [plantilla][template-repository]. La nueva instancia contendrá todos los archivos necesarios.

1. En una ventana nueva del navegador, abre la [plantilla de Tailspin Toys][tailspin-template].
2. Selecciona **Use this template** y después **Create a new repository**.

   ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si haces el taller con ayuda de personas responsables de GitHub o Microsoft, sigue sus instrucciones. De lo contrario, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

   ![Configuración del repositorio creado desde la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio creado (**organization-or-user-name/repository-name**).

## Crear un codespace

[GitHub Codespaces][codespaces] permite escribir, ejecutar y depurar código en el navegador.

1. Navega hasta el repositorio creado.
2. Selecciona el botón verde **Code**.
3. Selecciona **Codespaces** y pulsa **+** para crear un codespace.

   ![Crear un codespace](../../../_images/ex0-create-codespace.png)

La creación tarda varios minutos. Mientras tanto, puedes explorar otras funciones de GitHub Copilot.

> [!CAUTION]
> Volverás al codespace en un ejercicio futuro. Déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller puede ejecutarse en un codespace o en un [contenedor de desarrollo][dev-containers]. Ambos incluyen los requisitos previos necesarios. También puedes clonar el repositorio localmente, abrirlo en VS Code y seleccionar **Reopen in Container**.

## Resumen

Has creado una copia del repositorio del laboratorio y has iniciado el proceso de creación del codespace.

## Próximo paso

Continúa con el [Ejercicio 1: instrucciones personalizadas][next-lesson] para añadir la orientación que seguirá el agente.

## Recursos

- [Descripción general de GitHub Codespaces][codespaces]
- [Crear un repositorio desde una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[next-lesson]: ../1-custom-instructions/
