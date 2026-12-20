---
title: "Lição 2 - Adicionar avaliações por estrelas: uma melhoria rápida"
description: "Inicie sua primeira sessão de agente no aplicativo GitHub Copilot, altere os cartões de jogos e faça merge do seu primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Agora que você conheceu o espaço de trabalho e usou um chat rápido, é hora de iniciar uma **sessão de agente** e fazer sua primeira alteração no projeto. A mudança será pequena: os dados dos jogos já têm avaliações por estrelas, mas os cartões da página inicial ainda não as mostram. Você pedirá ao agente que as exiba, revisará a alteração e fará o merge no seu primeiro pull request.

Nesta lição, você vai:

- iniciar uma sessão de agente e conhecer sua estrutura.
- pedir ao agente que faça uma pequena alteração específica no projeto.
- revisar a alteração na exibição de diff do espaço de trabalho.
- executar o aplicativo localmente e confirmar a mudança no navegador.
- abrir e fazer merge do primeiro pull request.

## Cenário

Cada jogo da Tailspin Toys pode ter uma avaliação por estrelas, que já aparece na página de detalhes. Porém, os cartões de jogos na página inicial mostram apenas o título, a categoria, a editora e a descrição. Como exercício inicial, você pedirá ao agente que mostre a avaliação existente em cada cartão — uma alteração pequena e independente, ideal para sua primeira sessão.

## Estrutura de uma sessão

Uma **sessão** é uma conversa com um agente, executada em seu próprio espaço de trabalho isolado. Cada sessão tem um **git worktree e uma branch dedicados**, o que permite executar várias sessões ao mesmo tempo — uma para adicionar uma funcionalidade e outra para corrigir um bug — sem que as alterações entrem em conflito. As sessões aparecem na barra lateral, agrupadas por repositório. Selecione uma delas para abri-la.

Em uma sessão, você verá três elementos: a **conversa** com o agente, a **atividade de ferramentas** enquanto ele explora e edita arquivos e a lista de **arquivos alterados** com os respectivos diffs.

## Iniciar uma sessão e solicitar a alteração

Vamos iniciar uma nova sessão para explorar o projeto e implementar a funcionalidade. Durante a [configuração do aplicativo][prior-lesson], você adicionou o projeto por meio do repositório do GitHub. Agora, criaremos uma sessão para esse repositório.

1. Abra ou volte ao aplicativo GitHub Copilot.
2. Selecione **+** na parte superior da barra lateral para iniciar uma sessão.
3. Selecione `tailspin-toys` como repositório.
4. Abaixo da caixa de prompt, escolha **new working tree** e o modo **Interactive**. Use este prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

5. Pressione <kbd>Enter</kbd> para enviar o prompt.

O aplicativo Copilot começa criando um worktree novo, uma cópia isolada do projeto. Depois, explora o projeto, localiza os arquivos que precisam ser atualizados e cria o código necessário. Você acabou de adicionar uma funcionalidade com o aplicativo Copilot.

## Revisar o diff

Todas as alterações geradas por IA devem ser revisadas antes do merge, mesmo as pequenas. Vamos examinar as alterações diretamente no aplicativo Copilot.

1. No canto superior direito, selecione **Toggle review panel**. No painel que abrir, selecione **Changes** para ver os arquivos alterados e seus diffs.

   ![Barra de ferramentas superior do aplicativo GitHub Copilot com uma seta apontando para o botão Toggle review panel, à direita de Create PR](../../../_images/app-2-review-panel.png)

2. Você deverá ver código adicionado a `GameCard.astro`, o arquivo principal que exibe os detalhes de um jogo. Ele deve ser semelhante ao exemplo: um bloco pequeno que mostra a avaliação quando ela existe e exibe `No rating yet` quando `starRating` é `null`.

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Como todas as ferramentas de IA generativa, o Copilot é probabilístico, não determinístico. O código exato pode variar, mas deve ser relativamente semelhante.

## Verificar as alterações

Revise os resultados das verificações automatizadas do agente antes de abrir o navegador. Confirme que os testes cobrem um `starRating` numérico e a alternativa `null`. Uma verificação ignorada ou um pré-requisito ausente não conta como aprovação; revise qualquer solicitação de instalação antes de aprová-la.

Não basta ler o código e presumir que funciona. Vamos pedir ao Copilot que abra o site em um canvas de navegador.

> [!TIP]
> Um canvas é um widget interativo disponível dentro do aplicativo Copilot. Você explorará canvases personalizados e criará um mais adiante; por enquanto, usaremos o canvas de navegador integrado.

1. Peça ao Copilot que inicie o aplicativo e abra a página no canvas:

   ```plaintext
   Start the app and open it in the browser canvas.
   ```

2. Aguarde o início do aplicativo e a abertura de uma janela do navegador dentro do Copilot.
3. Confirme que os cartões avaliados mostram a nota em uma escala de cinco.
4. Quando terminar, peça ao Copilot que interrompa o servidor de desenvolvimento e feche o canvas:

   ```plaintext
   Stop the dev server and close the browser canvas.
   ```

## Abrir e fazer merge do primeiro pull request

Você criou a funcionalidade. Agora, abra um pull request (PR) para integrar o novo código à base existente.

1. Selecione **Create PR** no canto superior direito.
2. Se solicitado, selecione **Sign in with your browser** e siga as instruções para autenticar.
3. Se o Copilot explicar que a política do repositório exige uma issue correspondente antes da criação do PR, confirme que ele deve seguir esse processo.
4. Aguarde o Copilot criar o PR.
5. Selecione o indicador **PR** acima do chat para abrir o pull request no painel de revisão. Revise-o conforme necessário.
6. Quando estiver tudo pronto, selecione **Ready to merge**.
7. Na nova janela, selecione **Merge pull request** para fazer o merge.

## Resumo e próximos passos

Parabéns! Você entregou sua primeira alteração usando o aplicativo GitHub Copilot. Nesta lição, você:

- iniciou uma sessão de agente e conheceu sua estrutura.
- orientou o agente a fazer uma alteração pequena e específica nos cartões de jogos.
- revisou a alteração na exibição de diff do espaço de trabalho.
- executou o aplicativo localmente e confirmou a avaliação no navegador.
- abriu o PR 1, revisou as verificações e fez o merge explicitamente.

Em seguida, você [começará pela issue de filtragem e usará os modos Plan e Autopilot][next-lesson] para criar uma funcionalidade maior.

## Recursos

- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#instalar-e-configurar-o-aplicativo-github-copilot
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
