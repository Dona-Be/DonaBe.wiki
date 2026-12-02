# Setup

## Estrutura

- `server/` é o **back-end**, uma API em Python com FastAPI e banco PostgreSQL. A API é o programa que recebe os pedidos do site e devolve os dados.
- `web/` é o **front-end**, o site em React com TypeScript.

Usamos o **Docker** para rodar o banco sem instalar nada na mão. Ele roda cada programa num ambiente isolado, chamado *container*. O banco é um PostgreSQL com o **PostGIS**, a extensão que calcula distâncias.

## Pré-requisitos

- Git
- Docker e Docker Compose
- GNU Make e um terminal Linux, que no Windows é o WSL2
- Python 3.12 e Node.js 22

Clone o repositório e mude para a branch `dev`, onde fica o trabalho do dia a dia.

```bash
git clone https://github.com/Dona-Be/DonaBe.git
cd DonaBe
git checkout dev
```

## 1. Criar o `.env`

O `.env` guarda as configurações e senhas locais. Copie o exemplo.

```bash
cp .env.example .env
```

Gere um valor para `SESSION_SECRET_KEY` e outro, diferente, para `JWT_SECRET_KEY` com este comando.

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

Nunca faça commit do `.env`.

## 2. Login com Google

Só é necessário para usar os botões do Google. O login por e-mail e senha funciona sem isso.

1. No [Google Cloud Console](https://console.cloud.google.com/apis/credentials), crie um projeto e configure a tela de consentimento. Escolha *External* e adicione o seu e-mail em *Test users*.
2. Crie um **OAuth 2.0 Client ID** do tipo **Web application**.
3. Em *Authorized JavaScript origins*, adicione `http://localhost:5173`.
4. Em *Authorized redirect URIs*, adicione `http://localhost:5173/api/auth/callback/google`.
5. Copie o Client ID e o Client Secret para `GOOGLE_CLIENT_ID` e `GOOGLE_CLIENT_SECRET` no `.env`.

## 3. Instalar as dependências

```bash
# Back-end
cd server
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
cd ..

# Front-end
cd web
npm ci
cd ..
```

O `venv` cria um ambiente só com as bibliotecas do projeto. Ative-o com `source server/.venv/bin/activate` em todo terminal novo.

## 4. Rodar o projeto

É o melhor modo para programar, porque cada arquivo salvo aparece na hora. Você vai precisar de dois terminais, os dois com o `venv` ativo.

```bash
# Terminal 1, banco e back-end
make db
make migrate
make dev-server

# Terminal 2, front-end
make dev-web
```

Abra `http://localhost:5173`. O site repassa as chamadas `/api` para o back-end, na porta 8000. A lista completa das rotas fica em `http://localhost:8000/api/docs`.

O `make db` sobe o banco no Docker, o `make migrate` atualiza o banco e o `make dev-server` liga o back-end. Nas próximas vezes, os três comandos do terminal 1 continuam iguais.

Se preferir não rodar o back-end fora do Docker, troque o terminal 1 por `make up`. Ele sobe o banco e o back-end em segundo plano e já aplica as migrations, mas cada mudança no back-end pede um novo `make up`.

## Comandos do Makefile

| Comando | O que faz |
|---|---|
| `make up` | Sobe o banco e o back-end no Docker, em segundo plano |
| `make db` | Sobe só o banco no Docker |
| `make down` | Derruba os containers |
| `make logs` | Acompanha os logs dos containers |
| `make migrate` | Atualiza o banco |
| `make makemigration m="msg"` | Cria uma migration |
| `make lint` | Confere o estilo e os tipos do código |
| `make format` | Arruma o estilo do código |
| `make test` | Roda todos os testes |
| `make dev-server` | Liga o back-end no modo de desenvolvimento |
| `make dev-web` | Liga o front-end no modo de desenvolvimento |

Antes de `make migrate`, `make lint`, `make test` e `make dev-server`, ative o ambiente com `source server/.venv/bin/activate`.

Se der algum erro, veja o [Troubleshooting](Troubleshooting).
