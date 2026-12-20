---
title: "Lição 1 - Instalar o aplicativo GitHub Copilot"
description: "Instale o aplicativo GitHub Copilot, conecte o repositório criado a partir do modelo, conheça o espaço de trabalho e experimente um chat rápido."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

O **[aplicativo GitHub Copilot][about-copilot-app]** é um aplicativo para desktop voltado ao desenvolvimento com agentes. Criado com base no GitHub Copilot CLI, ele se integra nativamente ao GitHub, para que seus repositórios, branches e pipelines de CI funcionem imediatamente. O aplicativo foi projetado para fluxos de trabalho em que você orienta vários agentes em paralelo, cada um no próprio espaço de trabalho isolado, e automatiza tarefas repetitivas. Com o Node.js instalado e sua cópia do projeto pronta, agora você instalará o aplicativo e conectará o repositório.

Nesta lição, você vai:

- instalar o aplicativo GitHub Copilot e entrar na sua conta.
- adicionar o projeto ao aplicativo por meio do repositório do GitHub.
- conhecer o espaço de trabalho e o backlog criado pelo modelo.
- experimentar um chat rápido para saber mais sobre o próprio aplicativo.

## Cenário

Sua equipe está adotando agentes de IA para trabalhar em um backlog crescente. O aplicativo Copilot oferece um único lugar para orientar esse trabalho: selecionar issues, executar agentes, revisar alterações e fazer merge de pull requests. Nesta lição, você instalará e conectará o aplicativo e aprenderá a iniciar uma conversa sobre o projeto.

> [!NOTE]
> É necessário ter um plano elegível do Copilot: Copilot Free, Copilot Student ou um plano pago (Pro, Pro+, Business ou Enterprise). Se você usa o Copilot Business ou o Copilot Enterprise, o administrador precisa manter habilitada a política **GitHub Copilot app**.

## Instalar e configurar o aplicativo GitHub Copilot

Há versões do aplicativo para Windows, macOS e Linux. Vamos instalar o aplicativo, autenticar sua conta e adicionar o repositório Tailspin Toys.

1. Em um navegador, abra a [página inicial do aplicativo GitHub Copilot][download-app].
2. Baixe o aplicativo para sua plataforma e instale-o seguindo as instruções da página.
3. Abra o aplicativo.
4. Selecione **Sign in to GitHub** e siga as instruções para entrar com uma conta do GitHub.com ou GHE.com. Se você usa o GitHub Enterprise Cloud com residência de dados, escolha **GitHub Enterprise Cloud** e informe seu nome de host `*.ghe.com` quando solicitado.

   Se você usa o GitHub Enterprise Server, primeiro conclua a integração com sua conta na nuvem. Em seguida, abra **Settings**, selecione **Accounts**, selecione **Add account** e escolha **GitHub Enterprise Server**. Siga as instruções no navegador para autorizar o aplicativo, conforme o [guia de entrada no Enterprise Server][ghes-sign-in].

5. Se o processo inicial oferecer a seleção de repositórios, escolha o repositório Tailspin Toys criado a partir do modelo. Você também pode pular essa etapa e adicionar o projeto depois.
6. Quando solicitado, escolha um tema e conclua a configuração.
7. Procure o repositório na seção **Sessions** da barra lateral. Se ele já estiver listado, não é necessário adicioná-lo novamente.
8. Se o repositório ainda não estiver conectado, selecione **+** ao lado de **Sessions** para criar uma sessão e, depois, **Add GitHub repository**. Informe o proprietário e o nome do repositório anotados na lição de pré-requisitos.
9. Confirme se o repositório aparece na barra lateral. No layout usado aqui, pastas de repositório, como `tailspin-toys`, ficam agrupadas em **Sessions**, com as sessões individuais abaixo de cada repositório.

## Conhecer o espaço de trabalho

Com o projeto conectado, conheça as áreas da barra lateral:

- **New**: inicie uma nova sessão de chat com o Copilot.
- **Pull requests**: navegue e filtre pull requests, confira o status de CI e revise PRs sem sair do aplicativo.
- **Issues**: navegue e filtre issues e inicie uma sessão a partir de uma issue.
- **Automations**: tarefas de agente salvas que são executadas em uma agenda ou sob demanda. Elas ajudam a gerenciar listas de tarefas, manutenção regular do projeto e atividades repetitivas. O resumo do workshop apresenta esse recurso como próximo passo, não como outro exercício.
- **Customize**: adicione recursos ao aplicativo, como servidores MCP, plugins e skills. Você usará esta área para configurar o MCP do Playwright.
- **Chats**: conversas rápidas para perguntas e brainstorming que não precisam de branch ou espaço de trabalho próprios. Esta seção aparece depois que você inicia o primeiro chat. Se ainda não estiver visível, selecione **+** ao lado de **Sessions** para iniciar o primeiro chat.
- **Sessions**: agrupa as pastas dos repositórios e as sessões de agente. Selecione um repositório, como `tailspin-toys`, para abrir a exibição do repositório, ou selecione uma sessão abaixo dele para retomar a conversa. Cada sessão tem seu próprio espaço de trabalho isolado, permitindo executar várias ao mesmo tempo sem conflito. Você iniciará sua primeira sessão ao adicionar avaliações por estrelas.

Ao longo do workshop, você conhecerá melhor o espaço de trabalho.

> [!TIP]
> Na dúvida, pergunte ao Copilot. Se não souber como fazer algo ou se algo é possível, peça orientação ao Copilot.

### Localizar o backlog criado pelo modelo

Vamos explorar o backlog criado quando você usou o modelo do projeto.

1. Em **Sessions**, selecione a pasta do repositório Tailspin Toys, não uma sessão individual. Depois, selecione **Issues** na navegação superior do repositório.
2. Localize estas issues pelo título, sem presumir seus números:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecione uma issue para ler os detalhes. Cada issue também pode iniciar uma sessão de agente. Você começará pela issue de filtragem depois de fazer uma primeira alteração rápida.

> [!NOTE]
> As listas de **Issues** e **Pull requests** são filtradas automaticamente para mostrar apenas itens dos repositórios adicionados ao aplicativo Copilot. Para ver itens de outros repositórios, adicione-os ao aplicativo.

## Experimentar um chat rápido

Uma ótima maneira de conhecer o aplicativo é perguntar sobre o próprio aplicativo. Os **chats rápidos** permitem fazer perguntas ou brainstorming sem criar uma branch ou worktree, sendo ideais para perguntas breves que não exigem uma sessão.

1. Selecione **+** ao lado de **Chats** na barra lateral para abrir um novo chat. Se **Chats** ainda não estiver visível, selecione **+** ao lado de **Sessions** para iniciar o primeiro chat; **Chats** aparecerá depois disso.
2. Pergunte como as sessões do aplicativo funcionam:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Leia a resposta na exibição da conversa. Você verá que cada sessão é executada em um git worktree isolado — isso permite executar vários agentes em paralelo sem conflito entre alterações. Você pode continuar a conversa ou iniciar outro chat a qualquer momento.

## Resumo e próximos passos

Parabéns! Você instalou o aplicativo GitHub Copilot, conectou o projeto e explorou o espaço de trabalho. Você aprendeu a:

- instalar o aplicativo e entrar no GitHub.
- adicionar um projeto por meio do repositório do GitHub.
- conhecer o espaço de trabalho e localizar o backlog criado em **Issues**.
- usar um chat rápido para fazer uma pergunta breve e descartável.

Em seguida, você [iniciará sua primeira sessão de agente][next-lesson] e exibirá uma avaliação por estrelas nos cartões de jogos.

## Recursos

- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Introdução ao aplicativo GitHub Copilot][getting-started]
- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
