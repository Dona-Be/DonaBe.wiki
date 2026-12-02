# Front-end

O site do DonaBe, em React com TypeScript, Vite e Tailwind CSS, fica em `web/`.

## Pastas

| Pasta | O que tem |
|---|---|
| `src/pages` | As páginas, como `Login` e `InstitutionSearch` |
| `src/components` | Componentes reaproveitáveis, como o `NotificationBell`, e os da busca em `search/` |
| `src/hooks` | Hooks que buscam e guardam os dados das telas, como o `useIntents` |
| `src/api` | O cliente da API, em `client.ts`, e um arquivo para cada parte da API |
| `src/auth` | O controle de quem está logado |
| `src/App.tsx` | As rotas do site |
| `src/routes.ts` | Os caminhos de cada página, como `/buscar` |
| `tests` | Os testes, separados do código |

Todas as páginas pedem login, menos `/login` e `/cadastro`. Algumas só abrem para um papel.

## Chamando o back-end

Use sempre as funções `get`, `post` e `patch` de `src/api/client.ts`. Elas adicionam o `/api`, enviam o cookie de login e lançam `FriendlyError` se a resposta der erro, já com a mensagem para o usuário.

Cada parte da API tem o seu arquivo em `src/api`, com funções que usam o cliente. As páginas e os hooks chamam essas funções.

```ts
export function login(credentials: Credentials): Promise<Profile> {
  return post<Profile>("/auth/login", credentials);
}
```

Para um botão que chama a API, use o hook `useAction`. Ele guarda se o pedido está em andamento e a mensagem de erro.

## Login

O hook `useAuth` diz quem está logado e qual é o papel dele. O `role` é `donor`, `manager` ou `null`, enquanto a pessoa ainda não escolheu.

```tsx
const { user, role, loading, setUser } = useAuth();
```

Para exigir login numa página, coloque a rota dela dentro do `ProtectedRoute` no `App.tsx`. Quem não estiver logado vai para `/login`. Quem entrou e ainda não tem papel vê a escolha de papel.

Se a página for de um papel só, coloque a rota dentro de `<ProtectedRoute only="donor" />` ou `<ProtectedRoute only="manager" />`. O link no menu fica no `components/Layout.tsx`, também separado por papel.

## Estilo

Usamos classes do Tailwind direto no componente. O único arquivo CSS é o `src/index.css`.

Para botões, use os componentes de `components/Button.tsx`, como o `PrimaryButton`. Eles já têm o estilo do projeto. Os campos de texto vêm do `TextField`, e o de senha do `PasswordField`.

```tsx
<PrimaryButton>Entrar</PrimaryButton>
```

Os nomes das causas e dos status ficam em arquivos próprios, como `src/causes.ts` e `pages/intentLabels.ts`. Use esses nomes, em vez de escrever o texto de novo.

## Nova página

1. Crie o componente em `src/pages`.
2. Adicione o caminho em `routes.ts` e a rota no `App.tsx`, dentro do `ProtectedRoute` certo.
3. Se a página tiver link no menu, adicione-o no `Layout.tsx`.
4. Escreva o teste em `tests/pages`, como em [Testes do Front-end](Testes-do-Front‐end).
