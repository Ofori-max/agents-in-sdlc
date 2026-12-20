---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Ao longo deste laboratório, você usou o GitHub Copilot em várias tarefas para melhorar a experiência e adicionar funcionalidades. Você pediu ao Copilot que documentasse o código, criasse uma seção de jogos relacionados para a equipe de design explorar e implementasse recursos de acessibilidade, incluindo controles para os modos de alto contraste e claro. Agora, vamos revisar as alterações e, se necessário, pedir melhorias ao Copilot.

### Cenário

Como já destacamos, os fundamentos do design de software e do DevOps não mudam com a IA generativa. É sempre importante revisar o código gerado e seguir o processo normal de DevOps. Vamos revisar as sugestões do GitHub Copilot para a documentação, os jogos relacionados e os recursos de acessibilidade antes de envolver o restante da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão, há restrições de segurança:

- O Copilot tem acesso de leitura ao repositório e acesso de gravação **somente** à branch usada para o código.
- O agente de nuvem executa no GitHub Actions, em um ambiente separado e temporário.
- Uma pessoa precisa aprovar a execução de fluxos do GitHub Actions.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo servidores MCP.

## Revisar a documentação gerada

Vamos começar pelo primeiro pull request (PR) criado pelo agente de nuvem: a documentação do código. Use a interface normal de PR do GitHub.com.

> [!NOTE]
> O PR pode mostrar um aviso de que o firewall bloqueou o GitHub Copilot. Isso é **esperado**: por padrão, o Copilot tem acesso limitado a recursos externos, incluindo servidores MCP. Se quiser, você pode [personalizar ou desabilitar o firewall do agente de nuvem][agent-firewall].

1. Abra seu repositório no github.com e selecione **Pull Requests**.
2. Abra o PR com um título semelhante a **Add missing documentation**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o PR terá a marca **[WIP]**. Aguarde a conclusão, que pode levar alguns minutos.

3. Quando o PR estiver pronto, selecione **Files changed** e revise as alterações.

   ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

4. Examine o código atualizado, incluindo os comentários TSDoc e outras documentações. As alterações exatas variam. Procure os comentários TSDoc, as convenções de TypeScript e os cabeçalhos de comentário definidos nos arquivos de instruções personalizados que você leu no Exercício 2.
5. Depois da revisão, volte à guia **Conversation** e role a página.
6. Se houver fluxos aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

7. Aguarde a execução dos fluxos na seção de verificações do PR. As verificações do aplicativo Astro devem ser aprovadas; isso pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Você também pode mencionar o Copilot em comentários do PR ou comentários em linha no código. Ele lê esses comentários e inicia outra sessão para atendê-los. Como os resultados são não determinísticos, não há um prompt único obrigatório. Você pode pedir, por exemplo:

- cabeçalhos de comentário no início de cada arquivo de código, descrevendo sua finalidade.
- comentários TSDoc em arquivos TypeScript e Astro.
- um README que descreva a estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e mencione **@copilot**. Use uma das sugestões acima ou outra melhoria desejada.
2. Selecione **View Session** para acompanhar a nova sessão do Copilot.
3. Use **Back to pull request** para voltar ao PR.

   ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Quando o Copilot concluir as alterações, um novo commit aparecerá no PR.
5. Selecione **Files changed** e revise as alterações.

Continue iterando até ficar satisfeito. Depois, marque o PR como pronto para revisão e faça o merge.

![Marcar o PR como pronto para revisão](../../../_images/ex7-ready-for-review.png)

## Revisar a funcionalidade de jogos relacionados

Agora, vamos revisar o PR criado pelo Copilot para mostrar jogos relacionados na página de detalhes.

1. Abra seu repositório no GitHub.com e selecione **Pull Requests**.
2. Abra o PR com um título semelhante a **Show related games on the game details page**.
3. Selecione **Files changed** e revise o código gerado.
4. Depois da revisão, volte à guia **Conversation**. Se houver fluxos aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

5. Aguarde as verificações do aplicativo Astro serem concluídas.
6. **Opcional:** teste manualmente a funcionalidade no Codespace. No terminal, substitua `<branch-name>` pelo nome da branch criada pelo Copilot, por exemplo, `copilot/fix-8`:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

O Copilot criou a funcionalidade de jogos relacionados. Você pode pedir alterações pelo comentário na guia **Conversation**; o Copilot iniciará outra sessão. Por exemplo, solicite um número diferente de jogos relacionados ou cabeçalhos de comentário e comentários TSDoc. Lembre-se de que essa issue foi atribuída antes de atualizar as instruções personalizadas.

## Revisar os recursos de acessibilidade

Por fim, vamos revisar os recursos de acessibilidade criados com o agente personalizado. Esse PR deve incluir o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado no painel de agentes do Exercício 4.

1. Abra o repositório no GitHub.com e selecione **Pull Requests**.
2. Abra o PR com um título semelhante a **Add high contrast mode to website**. Se ainda estiver marcado como **[WIP]**, aguarde a conclusão do trabalho.
3. Selecione **Files changed** e revise a implementação, com atenção a:
   - componentes de interface para alternar os modos.
   - uso do armazenamento local para manter as preferências.
   - alterações de CSS e estilos para os modos de alto contraste e claro.
   - atributos de acessibilidade, como rótulos ARIA e navegação por teclado.
   - código JavaScript/TypeScript que controla a alternância.
4. Volte à guia **Conversation** e selecione **Approve and run workflows**, se houver fluxos aguardando aprovação.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

5. Aguarde as verificações do aplicativo Astro serem concluídas.
6. **Opcional:** teste os recursos no Codespace. No terminal, obtenha a branch com `git fetch origin` e `git checkout <branch-name>`. Inicie o aplicativo e teste os controles de alto contraste e modo claro no navegador; confirme que funcionam e continuam selecionados após atualizar a página.

O agente personalizado de acessibilidade ajudou a orientar a implementação segundo boas práticas. Se encontrar problemas ou oportunidades de melhoria, mencione **@copilot** em um comentário e solicite alterações, como nos outros PRs.

## Exercício opcional: continue delegando

O agente de nuvem funciona melhor quando você pode delegar itens reais do backlog e se dedicar a outras tarefas. Crie mais issues no repositório e atribua-as ao Copilot. Algumas ideias:

- criar um formulário de interesse de apoiadores na página de detalhes do jogo.
- implementar paginação na lista de jogos.
- adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o percurso do agente de nuvem. Ao longo das lições, você:

- **Inspecionou os arquivos de instruções personalizados do repositório** e observou sua influência no trabalho do agente.
- **Atribuiu issues ao agente de nuvem do Copilot** e acompanhou a preparação do ambiente, o planejamento e a execução assíncrona.
- **Criou e usou um agente personalizado** para implementar controles de alto contraste e modo claro.
- **Usou a página de agentes do Copilot como painel de controle** para monitorar e orientar a sessão de acessibilidade.
- **Revisou e refinou os pull requests do agente de nuvem**, mencionando `@copilot` para solicitar alterações e aprovando os fluxos.

## Revisão e próximos passos

Você concluiu o percurso do agente de nuvem. Se quiser continuar explorando, os outros percursos complementam o que você praticou:

- 🖥️ **[Percurso do VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração com MCP diretamente no IDE.
- 💻 **[Percurso da CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com Plan e Autopilot, skills, um agente de QA, MCP do Playwright, Agent Merge e a integração opcional `/delegate` com o agente de nuvem.

No seu próprio repositório, experimente:

- atribuir ao agente de nuvem uma issue de refatoração ou cobertura de testes.
- criar um agente personalizado para outro domínio.
- configurar `copilot-setup-steps.yml` para outra stack.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre os agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
