# Troubleshooting

Se você resolver um problema que não está aqui, adicione a solução nesta página.

## `pytest`, `ruff` ou `alembic`: command not found

O `venv` não está ativo neste terminal. Rode `source server/.venv/bin/activate`. Se a pasta `server/.venv` não existir, crie-a como no [Setup](Setup#3-instalar-as-dependências).

## `address already in use` ao subir o Postgres

Já existe um PostgreSQL usando a porta 5432. Troque `POSTGRES_PORT` no `.env`, por exemplo para 5433, e a porta em `DATABASE_URL` e `TEST_DATABASE_URL`.

## `address already in use` no `make dev-server`

A API do Docker já usa a porta 8000. Pare ela com `docker compose stop api` e use só o `make db`.

## `permission denied` ao falar com o Docker

O seu usuário não está no grupo `docker`. Rode `sudo usermod -aG docker "$USER"` e entre de novo na sessão.

## O back-end não sobe por causa das chaves

`SESSION_SECRET_KEY` e `JWT_SECRET_KEY` precisam ter pelo menos 32 caracteres. Gere novas como no [Setup](Setup#1-criar-o-env).

## `redirect_uri_mismatch` no login com Google

A Redirect URI no Google Cloud Console deve ser exatamente `http://localhost:5173/api/auth/callback/google`. Abra o site por `localhost`, e não por `127.0.0.1`. O `FRONTEND_URL` do `.env` deve ser `http://localhost:5173`, sem barra no fim.

Se o Vite subir em outra porta, como 5174, feche o programa que ocupa a 5173.

## `Error 403: access_denied` no login com Google

Enquanto o app estiver em teste no Google Cloud, só os e-mails em *Test users* conseguem entrar. Adicione o seu e o dos colegas.

## Migration vazia

O model novo precisa estar importado em `server/src/models/__init__.py`, e o banco precisa estar atualizado com `make migrate` antes do `make makemigration`.

## `test_migration_matches_the_models` falhou

Algum model mudou sem migration. Rode `make makemigration m="descrição"`.

## `TEST_DATABASE_URL is not set`

Os testes do back-end usam um banco separado. Defina no `.env` o `TEST_DATABASE_URL`, como no `.env.example`, e suba o banco com `make db`. O nome do banco precisa terminar em `_test`.

## O site demora para abrir

No plano grátis, o Render desliga a API depois de 15 minutos sem uso. O primeiro acesso depois disso leva cerca de um minuto. Espere e recarregue a página.

## `Muitas tentativas. Tente novamente mais tarde.`

Algum limite de tentativas foi atingido, como o de 5 senhas erradas em 15 minutos ou o de 20 consultas de CNPJ por hora. Espere. Na sua máquina, reiniciar o back-end zera os limites.

## `Um serviço externo não respondeu`

A AwesomeAPI, a BrasilAPI ou a CNPJá falharam ou demoraram mais de 5 segundos. Tente de novo em alguns minutos.

## `O CEP ... não tem uma localização conhecida`

Nem a AwesomeAPI nem a BrasilAPI têm as coordenadas desse CEP. Use um CEP próximo, como o de uma rua vizinha.

## `Não é possível cadastrar instituições com a natureza jurídica ...`

Só entram associações privadas, fundações privadas e organizações religiosas. Veja [Sobre o DonaBe](Sobre-o-DonaBe#cadastro-da-instituição).

## O Swagger não abre pelo site em produção

A política de segurança do site, em `web/vercel.json`, bloqueia os scripts do Swagger. Abra direto na API, em `https://donabe-api.onrender.com/api/docs`.
