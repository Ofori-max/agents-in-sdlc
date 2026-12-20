---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Poucas organizações não enfrentam dívida técnica: problemas de segurança sem solução, código legado que precisa de atualização ou solicitações de funcionalidades que permanecem no backlog por falta de tempo. O agente de nuvem do GitHub Copilot pode atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir o trabalho, ele cria um pull request de rascunho para revisão humana. Assim, você pode delegar tarefas demoradas, acelerar o desenvolvimento e se concentrar em questões mais abrangentes.

Neste exercício, você explorará como:

- personalizar o ambiente de geração de código.
- garantir que as operações sejam realizadas com segurança.
- criar issues com escopo claro.
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys quer resolver algumas dívidas técnicas. As pessoas contratadas para criar a primeira versão do site deixaram a documentação em um estado inadequado: ela praticamente não existe. Como primeiro passo, a equipe quer adicionar comentários TSDoc às funções exportadas do aplicativo.

Além disso, a equipe de design quer facilitar a descoberta de jogos. Ela quer mostrar jogos relacionados — outros títulos da mesma categoria — na página de detalhes de cada jogo, para que as pessoas continuem explorando o catálogo. Por enquanto, basta uma implementação que permita testar a experiência de usuário. Essa tarefa está bloqueada, mas há issues de prioridade mais alta.

Esses trabalhos podem ser facilmente adiados e são bons candidatos para o agente de nuvem. Ele trabalha de forma assíncrona enquanto você se dedica a outras tarefas. Depois, você pode revisar o resultado e confirmar se está correto.

## Conhecer o agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot][copilot-agents] executa tarefas em segundo plano de forma semelhante a uma pessoa desenvolvedora. Uma opção é [atribuir uma issue do GitHub ao Copilot][assign-issue]. Depois da atribuição, o Copilot cria um pull request de rascunho para acompanhar o progresso, prepara o ambiente e começa a trabalhar. Você pode examinar a sessão enquanto o trabalho está em andamento ou depois de concluído. Quando a solução estiver pronta para revisão, o agente marcará você no pull request.

## A importância de instruções com escopo claro

O GitHub Copilot não é mágico: você ainda precisa pensar no problema. Mesmo tarefas aparentemente simples podem ter detalhes complexos. Por isso, [defina com cuidado o escopo das tarefas para o agente de nuvem][cloud-agent-best-practices]. Trate-o como uma pessoa parceira de programação: trabalhe por etapas, aprenda, experimente e adapte o processo. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Nas lições anteriores, você conheceu as instruções personalizadas e como elas orientam o Copilot. Antes de atribuir trabalho ao agente de nuvem, leia os arquivos de instruções do repositório para reconhecer sua influência mais adiante.

Abra os arquivos a seguir na interface Web do GitHub ou em um Codespace:

- `.github/copilot-instructions.md`: examine a seção **Code standards**, especialmente as convenções de TypeScript e os comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observe o frontmatter `applyTo`, que aplica as instruções aos arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation` ao agente no próximo trecho, observe no pull request os comentários TSDoc, as convenções de TypeScript e os cabeçalhos de comentário. Essas orientações vêm dos arquivos de instruções. Voltaremos a esse assunto ao revisar os PRs.

## Preparar o ambiente de desenvolvimento do agente de nuvem

O desenvolvimento de código costuma exigir um ambiente específico e scripts de configuração. O mesmo vale para tarefas do Copilot, que trabalha de forma semelhante a uma pessoa engenheira de software.

O agente de nuvem usa o [GitHub Actions][github-actions] para preparar o ambiente. Você pode personalizá-lo com um [fluxo de configuração especial][setup-workflow] no arquivo `.github/workflows/copilot-setup-steps.yml`, executado antes do início do trabalho. Isso disponibiliza as ferramentas e dependências necessárias. O fluxo já está configurado neste laboratório e instala Node.js, dependências do projeto, navegadores para testes de ponta a ponta e o banco de dados SQLite migrado e preenchido para o aplicativo Astro:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração na guia "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Defina as permissões no nível mínimo necessário para *suas etapas*. O Copilot receberá um token próprio para as operações dele.
    permissions:
      # Para clonar o repositório como parte da configuração, por exemplo, para instalar dependências, você precisará da permissão `contents: read`. Se não clonar o repositório nas etapas de configuração, o Copilot fará isso automaticamente depois que elas forem concluídas.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuração do front-end/aplicativo - Node.js (o aplicativo inteiro agora usa Astro + Drizzle/libSQL)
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

      # Migra e preenche o banco de dados SQLite local para que compilações e testes tenham dados.
      - name: Set up the database
        run: npm run db:setup
```

O arquivo se parece com qualquer fluxo do GitHub, mas tem alguns pontos importantes:

- Ele contém um único trabalho chamado `copilot-setup-steps`, executado no GitHub Actions antes de o Copilot começar a trabalhar no pull request.
- O gatilho `workflow_dispatch` permite executar o fluxo manualmente na guia **Actions** do repositório. Isso é útil para testar a configuração sem esperar o Copilot iniciar o trabalho.

## Adicionar documentação

Muitos projetos têm documentação desatualizada ou inexistente. Essa dívida técnica reduz a produtividade e dificulta a manutenção do código e a integração de novas pessoas na equipe. O Copilot pode ajudar a criar documentação, por isso essa issue é adequada para o agente de nuvem. Ele trabalhará em segundo plano; você revisará o resultado em um exercício futuro.

1. Abra o repositório no github.com.
2. Selecione a guia **Issues** e, em seguida, **New issue**.
3. Selecione **Blank issue**.
4. Defina **Title** como `Code lacks documentation`.
5. Defina **Description** como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Selecione **Create** para criar a issue.
7. À direita, selecione **Assign to Copilot** e depois **Assign**.

   ![Atribuição de uma issue ao Copilot](../../../_images/shared-assign-copilot.png)

8. Abra a guia **Pull Requests** e selecione o novo PR, com um título semelhante a `[WIP]: Code lacks documentation`. Se ele ainda não aparecer, aguarde um pouco e atualize a página.
9. Depois de alguns minutos, o Copilot deverá criar uma lista de tarefas.

   ![Detalhes da atribuição da issue ao Copilot](../../../_images/ex4-assign-copilot-details.png)

> [!NOTE]
> A lista pode demorar alguns minutos para aparecer. O Copilot está preparando o ambiente, executando o fluxo descrito anteriormente, analisando o projeto e definindo uma abordagem.

10. Revise a lista de tarefas e o trabalho planejado. Na linha do tempo do PR, procure a atualização que indica que o Copilot começou a trabalhar na issue.
11. Selecione **View session** para acompanhar a sessão ao vivo.

   ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a página para ver o indicador atualizado.

A sessão mostra o Copilot explorando o código, analisando o estado do projeto, planejando e criando código. Isso pode levar alguns minutos. Enquanto o agente trabalha, você pode se concentrar em outras tarefas. Vamos aproveitar esse recurso e atribuir outra tarefa ao agente antes de desenvolvermos uma funcionalidade.

## Adicionar jogos relacionados à página de detalhes

Uma vantagem do agente de nuvem é dividir o trabalho: você pode cuidar de uma tarefa enquanto o agente trabalha em outra. Vamos atribuir ao Copilot a criação de uma seção de jogos relacionados para a equipe de design.

1. Volte ao repositório no github.com e abra **Issues** → **New issue** → **Blank issue**.
2. Defina **Title** como `Show related games on the game details page`.
3. Em **Description**, informe:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. Selecione **Create** e, no painel à direita, **Assign to Copilot** → **Assign**.

   ![Atribuição de uma issue ao Copilot](../../../_images/shared-assign-copilot.png)

Em breve, um emoji 👀 deverá aparecer no primeiro comentário da issue, indicando que o Copilot começou a trabalhar.

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O agente está trabalhando na segunda solicitação. Como o agente de nuvem funciona de forma semelhante a uma pessoa engenheira de software, não é necessário monitorá-lo continuamente; revise o trabalho quando ele terminar. Enquanto isso, vamos conhecer os agentes personalizados.

## Resumo e próximos passos

Neste exercício, você explorou o [agente de nuvem do GitHub Copilot][copilot-agents]. Você pode atribuir issues ao Copilot para execução assíncrona e usá-lo para resolver dívida técnica, criar funcionalidades ou migrar código entre frameworks.

Você explorou:

- como personalizar o ambiente de geração de código.
- como garantir que as operações sejam realizadas com segurança.
- a importância de definir issues com escopo claro.
- como atribuir issues ao Copilot.

Enquanto o agente de nuvem trabalha, você pode criar e usar agentes personalizados. O agente de nuvem também pode usar [servidores MCP][cloud-agent-mcp] e instruções personalizadas, exploradas nos módulos anteriores.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
