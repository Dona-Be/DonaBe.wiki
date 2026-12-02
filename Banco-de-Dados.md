# Banco de Dados

Usamos PostgreSQL com a extensão **PostGIS**, que guarda pontos no mapa e calcula distâncias. Em produção, o banco fica no Render. Cada tabela é uma classe Python, chamada de **model**, em `server/src/models`.

## Tabelas

| Tabela | O que guarda |
|---|---|
| `users` | Contas de login, de doadores e de gestores |
| `institutions` | Instituições, cada uma com um gestor |
| `needs` | Necessidades de cada instituição |
| `donation_intents` | O interesse de um doador numa necessidade e os passos da entrega |
| `notifications` | Avisos de cada passo, para o doador ou para o gestor |

```mermaid
erDiagram
    users ||--o{ institutions : "gere"
    institutions ||--o{ needs : "publica"
    needs ||--o{ donation_intents : "recebe"
    users ||--o{ donation_intents : "registra"
    donation_intents ||--o{ notifications : "gera"
    users ||--o{ notifications : "recebe"
```

## Uma tabela, várias classes

Doadores e gestores ficam na mesma tabela `users`. A coluna `role` decide se a linha vira um `Donor` ou um `Manager`. As colunas só do doador, como o CEP, a localização e as causas preferidas, ficam vazias para o gestor.

Com as instituições é igual. A coluna `type` decide se a linha vira `Association`, `Foundation` ou `ReligiousOrganization`.

## Regras importantes

- Cada doador tem no máximo um interesse ativo por necessidade. Depois de cancelar, ele pode registrar outro.
- Só a necessidade aberta recebe interesses e pode ser editada.
- Cada CNPJ e cada e-mail aparecem uma vez só.
- O telefone é guardado só com os números, com DDD, e o CEP com os 8 números.
- A localização do doador e da instituição sai do CEP e é salva no cadastro. Ela muda quando o CEP muda.
- As listas de valores fixos, como os status e as causas, ficam como texto, e não como `enum` do PostgreSQL. Assim um valor novo não pede `ALTER TYPE`.
- As mudanças de status travam a linha no banco, então dois pedidos ao mesmo tempo não estragam o interesse.

## Migrations

Uma **migration** é um arquivo em `server/alembic/versions` que registra uma mudança na estrutura do banco. Assim o banco de todos fica igual.

Para atualizar o seu banco, rode `make migrate`. O `make up` e o deploy já fazem isso sozinhos.

Depois de mudar um model, crie a migration com estes passos.

1. Se o model for novo, importe em `server/src/models/__init__.py`.
2. Rode `make makemigration m="descrição da mudança"`, com o banco no ar.
3. Confira o arquivo gerado, rode `make format` e faça o commit junto com o model.

O teste `tests/infra/test_migration.py` falha se algum model ficar sem migration. Ele também desfaz todas as migrations e aplica de novo, então o `downgrade` de cada uma precisa funcionar.

Para abrir o banco no terminal, use `docker compose exec db psql -U donabe`.
