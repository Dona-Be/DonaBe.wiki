# Deploy e CI

## Onde o projeto roda

```mermaid
flowchart LR
    U[Usuário] --> V[Vercel, site]
    V -->|/api| R[Render, API]
    R --> DB[(Render, PostgreSQL com PostGIS)]
    R --> A[AwesomeAPI e BrasilAPI]
    R --> C[CNPJá]
    R --> G[Login com Google]
```

O site fica em [donabe.vercel.app](https://donabe.vercel.app). A Vercel serve o site e repassa as chamadas `/api` para a API no Render, em `donabe-api.onrender.com`, como definido em `web/vercel.json`. O mesmo arquivo define os cabeçalhos de segurança do site.

No plano grátis, o Render desliga a API depois de 15 minutos sem uso. Ela leva cerca de um minuto para voltar, então o primeiro acesso depois disso é lento.

## CI

O CI é a conferência automática que o GitHub faz no código. O arquivo `.github/workflows/ci.yml` roda em todo PR para a `dev` ou a `main` e em todo push na `dev`. Ele sobe um PostgreSQL com PostGIS só para os testes e faz estas etapas, em ordem.

1. Lint do back-end.
2. Testes do back-end com cobertura.
3. Lint do front-end.
4. Build do front-end, que gera a versão final do site e confere os tipos.
5. Testes do front-end com cobertura.
6. Análise do SonarCloud, só nos PRs para a `main` e nos pushes nela. O CI espera o *quality gate*, a nota mínima do SonarCloud, e falha se ela não passar.

Se o PR ficar com um X vermelho, abra *Details* para ver o erro.

## Deploy

Todo push na `main` dispara o `deploy.yml`. Ele também pode ser rodado na mão, pela aba *Actions*.

1. Roda o CI de novo, com o SonarCloud.
2. Avisa o Render para publicar o back-end daquele commit. A API aplica as migrations ao subir, pelo `server/start.sh`.
3. Ao mesmo tempo, gera o build do front-end.
4. Publica o front-end na Vercel.

Se o CI falhar, nada é publicado. Se faltar algum segredo, o deploy para e diz qual falta.

O Render e a Vercel não publicam nada sozinhos. Tudo passa pelo `deploy.yml`.

## Segredos

O deploy hook do Render e os dados da Vercel ficam nos Secrets do ambiente `producao` no GitHub. São o `RENDER_DEPLOY_HOOK_URL`, o `VERCEL_TOKEN`, o `VERCEL_ORG_ID` e o `VERCEL_PROJECT_ID`. O SonarCloud usa o `SONAR_TOKEN`.

As variáveis do back-end em produção ficam no painel do Render, listadas no `render.yaml`. O Render gera sozinho o `SESSION_SECRET_KEY` e o `JWT_SECRET_KEY`. O `GOOGLE_CLIENT_ID`, o `GOOGLE_CLIENT_SECRET` e o `FRONTEND_URL` são preenchidos à mão.
