# Testes do Back-end

Os testes usam **pytest** e ficam em `server/tests`, divididos em três pastas.

| Pasta | O que tem |
|---|---|
| `journeys` | As jornadas, cada uma com uma funcionalidade inteira do ponto de vista de quem usa |
| `extras` | Casos que nenhuma rota consegue criar, como dois pedidos iguais ao mesmo tempo |
| `infra` | Migrations, configuração, cliente HTTP e o `/api/health` |

A pasta `support` guarda o que os testes dividem, como as pessoas prontas, os CNPJs e CEPs de exemplo e as APIs externas falsas.

## Como rodar

Os testes usam um PostgreSQL de verdade, com PostGIS. Suba o banco com `make db` antes e ative o `venv`.

```bash
cd server
pytest                                                # todos
pytest tests/journeys/test_j06_institution_search.py  # um arquivo
pytest -k cnpj                                        # testes com cnpj no nome
pytest --cov                                          # todos, medindo a cobertura
```

O `make test`, na raiz, roda os testes do back-end e do front-end. O CI mede a cobertura e falha se ela ficar abaixo de 90%.

## Como funcionam

- Os testes usam o banco de `TEST_DATABASE_URL`, separado do banco de desenvolvimento. Ele é criado sozinho na primeira vez e recebe todas as migrations. O nome dele precisa terminar em `_test`, porque os testes apagam as tabelas.
- As fixtures são objetos prontos que o pytest entrega ao teste pelo nome do parâmetro.
- Os testes nunca chamam as APIs externas nem o Google de verdade. A AwesomeAPI, a BrasilAPI, a CNPJá e o Google falsos ficam em `tests/support`.
- Os limites de tentativas zeram antes de cada jornada. Em `extras`, cada teste ganha um banco limpo e limites zerados.
- Qualquer aviso do Python vira erro, então um aviso novo faz o teste falhar.

## Jornadas

Cada arquivo de `journeys` segue uma funcionalidade do começo ao fim, na ordem de uso. Os arquivos são numerados, de `test_j01_google_login.py` a `test_j16_required_contacts.py`. Os testes de um arquivo dividem o mesmo banco, então cada teste continua de onde o anterior parou.

A fixture `world`, de `tests/support/world.py`, cria o banco do arquivo e as pessoas que chamam a API, como `world.donor("Maria")` e `world.manager("Ana")`. Ela também cadastra instituições e necessidades com `world.institution` e `world.need`. A fixture `story` guarda o que um teste deixa para os próximos, como o id de um interesse.

```python
def test_the_manager_contacts_the_donor(ana: Client, maria: Client, story: Story) -> None:
    response = ana.post(f"/api/intents/{story.maria_intent}/contact")
    assert [response.status_code, response.json()["status"]] == [200, "in_contact"]
    assert response.json()["contacted_at"] is not None
    assert said(maria) == ["intent_status_changed", CHANGED.format("Em contato")]
```

A jornada confere a resposta e também o que mudou para o outro lado, como a notificação que a Maria recebeu.

## Técnicas de testes

| Técnica | Exemplo |
|---|---|
| Classes de equivalência | Um caso para o CNPJ válido e um para cada tipo de CNPJ inválido |
| Valor limite | Senhas de 7, 8, 128 e 129 caracteres |
| Transição de estado | Cada passo da doação, e cada passo fora de ordem recusado |
| Causa e efeito | O veredito, que depende da situação, da natureza jurídica e da atividade do CNPJ |
| Baseada em erros | Um caso para um defeito que já aconteceu, como dois interesses iguais ao mesmo tempo |

Os testes também rodam em todo PR, como explicado em [Deploy e CI](Deploy-e-CI).
