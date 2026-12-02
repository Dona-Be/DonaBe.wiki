# Organização do Trabalho

## Issues

Todo trabalho começa com uma **issue**, o cartão de tarefa do GitHub. Ao clicar em *New issue*, escolha um dos modelos. Issue em branco não é aceita.

| Modelo | Quando usar |
|---|---|
| Tarefa | Trabalho comum, como uma tela ou uma rota da API |
| Nova funcionalidade | Sugerir algo que ainda não existe |
| Bug | Algo não funciona como deveria |
| Interface | Problema visual ou de navegação |
| Performance | Lentidão ou travamento |
| Qualidade de Código | Código confuso ou fora das boas práticas |
| Documentação | Documentação faltando, errada ou desatualizada |

Uma tarefa tem três campos.

- **Descrição**
- **Critérios de aceite**, que dizem quando ela está pronta
- **Contexto adicional**, com links e dependências

## User stories e sub-issues

Uma user story é grande demais para uma pessoa só, então ela é dividida em **sub-issues**. Por exemplo, a user story de encontrar instituições perto do doador tem quatro sub-issues: as estratégias de busca, a pontuação de match, a API de busca e a tela.

User stories são do tipo **Feature** e sub-issues são do tipo **Task**. Quando uma user story depende de outra, isso fica marcado em *Relationships*, como *Blocked by*.

Cada issue também tem uma prioridade, no campo **Priority**, e um tamanho, no campo **Effort**.

## Milestones

Cada milestone junta as user stories de um assunto.

| Milestone | Assunto |
|---|---|
| Autenticação e Perfil | Login e escolha do papel |
| Cadastro de Instituições (Gestor) | Cadastro pelo CNPJ, com um tipo por natureza jurídica |
| Necessidades da Instituição (Gestor) | Publicar e gerenciar necessidades |
| Descoberta de Instituições (Doador) | Busca por proximidade, causa e nome, e o melhor match |
| Intenções de Doação (Doador : Gestor) | Interesses, entrega, notificações e contato pelo WhatsApp |

## Labels

**User Story** marca uma user story e **Demanda** marca tarefas e sugestões. As labels de tipo seguem os modelos de issue, e mais algumas dizem que parte do projeto a issue toca.

| Label | Uso |
|---|---|
| `Backend` | Trabalho no servidor |
| `Frontend` | Trabalho no site |
| `Banco de dados` | Models, migrations e consultas |
| `Integração externa` | Depende de uma API de fora, como a CNPJá |
| `Padrão de projeto` | Implementa um padrão exigido pela disciplina |
| `Crash` | Erro grave que derruba a aplicação |

As labels de status mostram em que pé está cada issue.

| Status | Significado |
|---|---|
| `status: Aguardando revisão` | Ninguém avaliou ainda |
| `status: Pendente` | Aprovada, esperando alguém começar |
| `status: Em progresso` | Alguém está fazendo |
| `status: Resolvido` | Pronta |
| `status: Duplicado` | Já existe outra igual |
| `status: Rejeitado` | Não vai ser feita |

Ao fechar uma issue, troque o status para `status: Resolvido`, `status: Duplicado` ou `status: Rejeitado`.

## Kanban

As issues ficam no projeto **Kanban** da organização Dona-Be, com cinco colunas.

| Coluna | Significado |
|---|---|
| Backlog | Ainda não começou |
| Todo | Entra na sprint atual |
| In progress | Alguém está fazendo |
| In review | Pronta, esperando a revisão do PR |
| Done | Concluída |

A issue vai para **Done** sozinha quando é fechada.
