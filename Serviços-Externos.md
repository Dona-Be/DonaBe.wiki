# Serviços Externos

Em concordância com o solicitado no enunciado original da tarefa que deu origem a este projeto, fazemos uso de diversos serviços já prontos, em especial, de APIs públicas e gratuitas para a implementação deste projeto como listado a seguir.

## Login com Google

Os botões do Google usam credenciais OAuth do [Google Cloud Console](https://console.cloud.google.com/apis/credentials). Cada pessoa cria as suas, como explicado no [Setup](Setup#2-login-com-google).

## APIs públicas

O back-end usa três APIs gratuitas, sem chave, por meio dos [connectors](Back‐end#connectors).

| Serviço | Uso |
|---|---|
| [AwesomeAPI CEP](https://docs.awesomeapi.com.br/api-cep) | Endereço e coordenadas de um CEP |
| [BrasilAPI](https://brasilapi.com.br) | Reserva da AwesomeAPI para o CEP |
| [CNPJá](https://cnpja.com) | Dados do CNPJ da instituição |

A AwesomeAPI é a primeira opção para o CEP. Se ela falhar, não achar o CEP ou devolver um CEP sem coordenadas, o back-end pergunta à BrasilAPI.

As coordenadas ficam salvas no cadastro do doador e da instituição, e a distância é calculada em linha reta. Para muitos CEPs, a API devolve o centro do bairro ou da cidade, então a distância é aproximada.

A CNPJá gratuita aceita poucas consultas por minuto, e o limite vale para o servidor inteiro. Por isso cada conta pode consultar no máximo 20 CNPJs e 20 CEPs por hora. Quando uma API responde que o limite acabou, o usuário vê `O limite de consultas a um serviço externo foi atingido`.

## APIs que ficaram de fora

A [OSRM](https://project-osrm.org) calculava a distância de carro entre o doador e a instituição. Ela era lenta demais para uma busca com muitos resultados e saiu do projeto. A distância passou a ser em linha reta, calculada pelo próprio banco com o PostGIS.

## Produção

| Serviço | Uso |
|---|---|
| [Vercel](https://vercel.com) | Hospeda o front-end |
| [Render](https://render.com) | Hospeda o back-end e o banco de dados |
| [SonarCloud](https://sonarcloud.io) | Mede a qualidade do código nos PRs para a `main` |

O deploy é automático, então no dia a dia não é preciso entrar nesses serviços. Veja [Deploy e CI](Deploy-e-CI).
