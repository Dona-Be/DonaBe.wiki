# Desenvolvimento

## Tecnologias

| Parte | Tecnologias |
|---|---|
| Back-end | Python 3.12, FastAPI, SQLAlchemy, PostgreSQL com PostGIS, Alembic, pytest, Ruff |
| Front-end | React, TypeScript, Vite, Tailwind CSS, React Router, Vitest, ESLint, Prettier |
| Infraestrutura | Docker na máquina local, Vercel e Render em produção |

Mais detalhes em [Back-end](Back‐end) e [Front-end](Front‐end).

## Idioma

O código é escrito em inglês, inclusive os nomes de arquivos, classes, rotas, colunas e os comentários. Os textos que o usuário vê, as mensagens de commit e a documentação ficam em português.

## Branches

- `main` é a produção, a versão que os usuários acessam. Todo push nela gera um deploy, que publica o site.
- `dev` junta o trabalho do dia a dia.

Crie cada branch a partir da `dev`, com um prefixo.

- `feat/` para funcionalidades, como `feat/tela-de-busca`
- `fix/` para correções, como `fix/busca-19`
- `refactor/` para refatorações, como `refactor/suite-de-testes`
- `docs/` para documentação

## Commits

Cada commit deve ter uma única mudança. Comece a mensagem pelo tipo e escreva o resto com o verbo no infinitivo.

| Tipo | Quando usar |
|---|---|
| `feat` | Funcionalidade nova |
| `fix` | Correção |
| `test` | Testes |
| `refactor` | Mudança no código que não muda o que ele faz |
| `style` | Só formatação |
| `docs` | Documentação |
| `ci` | Workflows do GitHub Actions |
| `chore` | Configuração e manutenção |

Se a mudança for só de uma parte, diga qual depois do tipo, com `server` ou `web`.

```
feat(server): buscar a coordenada do CEP na AwesomeAPI, com a BrasilAPI de reserva
fix(web): mostrar o status atual da doação e não oferecer de novo o interesse ativo
test(server): cobrir o cancelamento até a entrega e a trava da intenção
refactor(server): remover o cálculo de rota pelo OSRM
```

## Comentários

Um comentário explica o **porquê**, não o quê. O código já diz o que faz.

```python
# Tokens carry the version they were issued with, so bumping it logs out every device.
self.session_version += 1
```

## Pull Requests

Um **Pull Request**, ou PR, pede para juntar a sua branch na `dev`.

1. Rode `make format`, `make lint` e `make test`. Se der erro, corrija antes de abrir o PR.
2. Abra o PR para a `dev`, nunca para a `main`.
3. Cite a issue na descrição.
4. Mantenha o PR pequeno, um por problema.

O GitHub roda o lint, os testes e o build em todo PR. O PR só entra com o **CI** verde e a aprovação de outra pessoa do time.

## Publicação

A `main` só recebe PRs vindos da `dev`. Quando a `dev` estiver pronta para ir ao ar, abra um PR da `dev` para a `main`. Esse PR também passa pelo SonarCloud, e o merge dispara o deploy, como explicado em [Deploy e CI](Deploy-e-CI).
