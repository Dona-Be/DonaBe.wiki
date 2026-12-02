# Back-end

A API do DonaBe, em Python com FastAPI, fica em `server/`. Ela recebe as requisições do site, aplica as regras de negócio e salva os dados no [banco](Banco-de-Dados).

## Camadas

O código em `server/src` é dividido por responsabilidade.

| Pasta | Responsabilidade |
|---|---|
| `api/routes` | Recebe as requisições e devolve as respostas |
| `api` | Login nas rotas, limites de tentativas, cookies e tradução dos erros |
| `services` | Regras de negócio |
| `repositories` | Leitura e escrita no banco |
| `connectors` | Chamadas às APIs externas |
| `models` | Tabelas do banco |
| `schemas` | Formatos de entrada e saída da API |
| `domain` | Regras que não dependem do banco, como a validação do CNPJ e o veredito |
| `auth` | Login com Google, tokens e senhas |
| `core` | Configuração e conexão com o banco |

A rota chama o service, que chama o repository. Cada service recebe as suas peças por `api/dependencies.py`, então os testes podem trocar uma peça por uma falsa.

Quando algo dá errado, o service lança um erro de `domain/exceptions.py`, já com a mensagem em português. O `api/error_handlers.py` escolhe o código HTTP certo para cada erro.

## Autenticação

Depois do login, o back-end guarda um **token JWT** num cookie chamado `access_token`. O token identifica o usuário e vale por 7 dias. As senhas são salvas apenas como hash Argon2, nunca como texto.

O token também leva a versão da sessão do usuário. O logout muda essa versão, então todos os tokens antigos param de valer, em todos os aparelhos.

Quem acabou de entrar e ainda não escolheu o papel ganha outro cookie, o `pending_signup`, que vale por 30 minutos. A conta só é criada no banco quando o papel é escolhido.

Para uma rota exigir login, use um destes parâmetros.

| Parâmetro | Quem passa |
|---|---|
| `CurrentUser` | Qualquer usuário logado |
| `CurrentDonor` | Só doadores |
| `CurrentManager` | Só gestores |
| `CurrentUserIfAny` | Todos, e fica `None` para quem não entrou |

```python
@router.get("/me", response_model=PublicUser, summary="Read the current user")
def read_current_user(user: CurrentUser) -> User:
    return user
```

## Limites de tentativas

O `api/rate_limits.py` limita o login com senha, a criação de contas e as consultas de CEP e CNPJ. Os limites contam por conta e por IP. Quem passa do limite recebe `Muitas tentativas. Tente novamente mais tarde.`

Os limites ficam na memória do processo. Por isso a API roda com um processo só, e os limites zeram quando ela reinicia.

## Connectors

Só os connectors chamam as APIs públicas, e só os services usam os connectors.

| Connector | Uso |
|---|---|
| `AwesomeApiAddressLookup` | Endereço e coordenadas de um CEP |
| `BrasilApiAddressLookup` | O mesmo, como reserva |
| `FallbackAddressLookup` | Pergunta à primeira e, se falhar, à reserva |
| `CnpjaCompanyLookup` | Dados de um CNPJ |

Se a API externa falhar ou passar de 5 segundos, o connector lança `ExternalServiceError`, e o usuário recebe um erro 503. Os connectors também conferem o formato de cada resposta, então uma resposta estranha vira erro, e não dado errado no banco.

## Padrões de projeto

Como o DonaBe é um projeto de Programação Orientada a Objetos, cada padrão resolve um problema real do produto.

| Padrão | Onde | O que resolve |
|---|---|---|
| Strategy | `services/search_strategies.py` | As três formas de busca |
| Decorator | `services/match_score.py` | Os pontos do melhor match, somados um bônus de cada vez |
| State | `services/intent_states.py` | Os passos da doação |
| Observer | `services/intent_events.py` | As notificações de cada passo |
| Factory | `services/institution_factory.py` | O tipo da instituição, pela natureza jurídica |
| Repository | `repositories` | O acesso ao banco, atrás de uma interface |

No **State**, cada status do interesse é uma classe que só aceita os passos que fazem sentido. Um passo fora de ordem lança `InvalidTransitionError`, e a API responde 409.

```mermaid
stateDiagram-v2
    [*] --> registered : doador registra
    registered --> in_contact : gestor
    in_contact --> delivery_scheduled : gestor agenda
    delivery_scheduled --> delivered : doador
    delivered --> received : gestor confirma
    registered --> cancelled
    in_contact --> cancelled
    delivery_scheduled --> cancelled
```

## Configuração

O `core/config.py` lê as configurações. Na sua máquina, elas vêm do `.env`. Em produção, vêm do painel do Render. O `ENVIRONMENT` diz se é `development` ou `production`, e a API não sobe sem ele.

A lista completa das rotas fica em `http://localhost:8000/api/docs`.

## Nova funcionalidade

1. Crie o model e importe em `models/__init__.py`.
2. Gere a [migration](Banco-de-Dados#migrations).
3. Escreva o repository e o service.
4. Crie os schemas de entrada e saída.
5. Crie a rota, receba o service por `api/dependencies.py` e registre a rota em `api/routes/__init__.py`.
6. Se houver um erro novo, crie-o em `domain/exceptions.py` e dê a ele um código HTTP em `api/error_handlers.py`.
