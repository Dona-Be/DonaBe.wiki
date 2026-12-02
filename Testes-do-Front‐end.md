# Testes do Front-end

Os testes usam **Vitest** e **Testing Library**. Eles ficam em `web/tests`, separados do código, com um arquivo por página em `tests/pages`. Uma página com muitos casos pode ter mais de um arquivo, como `Login.test.tsx` e `Login.email.test.tsx`.

| Pasta | O que tem |
|---|---|
| `tests/pages` | Os testes de cada página |
| `tests/components` | Os testes de componentes com regras próprias, como o `NotificationBell` |
| `tests/pure` | Funções sem tela, como as de formatação |
| `tests/support` | O `fakeApi`, o `renderApp` e as pessoas e instituições prontas |

## Como rodar

```bash
cd web
npm test                  # todos
npm test -- Login         # arquivos com Login no nome
npm run coverage          # todos, medindo a cobertura
```

O CI mede a cobertura e falha se os testes cobrirem menos de 90% das linhas.

## Como escrever

Teste como o usuário usa a tela. Procure o elemento pelo texto, interaja e confira o resultado. Confira também o que foi enviado para a API.

```tsx
it("a donor enters with e-mail and password", async () => {
  const answer = held();
  const { user, api } = renderApp("/login", asVisitor(), {
    [LOGIN]: answer,
    "GET /api/intents/me": { status: 200, body: [] },
    "GET /api/notifications/unread-count": { status: 200, body: { count: 0 } },
  });

  await user.type(await screen.findByLabelText("E-mail"), MARIA.email);
  await user.type(field("Senha"), "senha-de-teste");
  await user.click(button("Entrar"));
  expect(button("Entrar").hasAttribute("disabled")).toBe(true);
  await answer.release({ status: 200, body: MARIA });

  expect(await screen.findByRole("heading", { name: "Olá, Maria Silva" })).toBeTruthy();
  expect(api.sent(LOGIN)).toEqual([{ email: MARIA.email, password: "senha-de-teste" }]);
});
```

- O `fakeApi`, de `tests/support/fakeApi.ts`, faz o papel do back-end. Ele responde cada rota com o que o teste declarar. O `api.sent` mostra o que chegou numa rota.
- O `held()` segura uma resposta até o teste chamar `release`. Assim dá para conferir a tela enquanto o pedido está em andamento.
- O `renderApp` monta o site inteiro numa página. A sessão vem de pessoas prontas, como `asVisitor()` ou a doadora `MARIA`, de `tests/support/people.ts`.
- Um pedido sem resposta declarada faz o teste falhar, então nenhum erro de rede passa despercebido.
- Não teste detalhes internos, como o valor de um `useState`.
- Não teste estilo, como classes CSS e ícones. A aparência muda muito, então esses testes quebram à toa.

Os testes também rodam em todo PR, como explicado em [Deploy e CI](Deploy-e-CI).
