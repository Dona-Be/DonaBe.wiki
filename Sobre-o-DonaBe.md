# Sobre o DonaBe

O site está no ar em [donabe.vercel.app](https://donabe.vercel.app).

## A ideia

Quem quer ajudar nem sempre sabe quais instituições existem perto de casa, nem do que cada uma precisa agora. Do outro lado, a instituição recebe doações que não pediu e fica sem o que falta.

O DonaBe junta num só lugar as instituições, as **necessidades** de cada uma e o caminho da doação até a entrega. O doador encontra uma instituição perto dele, diz que quer ajudar numa necessidade e combina a entrega com quem cuida dela.

## Perfis

- **Doador** informa o CEP e as causas de que gosta. Ele busca instituições, registra interesse numa necessidade e acompanha a entrega.
- **Gestor de instituição** cadastra instituições pelo CNPJ, publica as necessidades e cuida dos interesses que recebe. Um gestor pode ter mais de uma instituição.

Todo mundo cria uma conta comum, com Google ou com e-mail e senha, e depois escolhe o papel. A escolha não muda depois. O telefone é obrigatório nos dois papéis, porque o contato é pelo WhatsApp.

Não há visitante. Todas as páginas pedem login.

## Cadastro da instituição

O gestor digita só o CNPJ. O back-end busca na CNPJá o nome, o endereço, a natureza jurídica e a atividade principal, e o gestor completa o resto, como a descrição, as causas e as redes sociais.

Só entram três naturezas jurídicas: associação privada, fundação privada e organização religiosa. CNPJ inativo é recusado. O CNPJ novo, com letras, também é aceito.

Cada instituição recebe um **veredito**, que diz o quanto o CNPJ parece de uma instituição de caridade.

| Veredito | Quando |
|---|---|
| `likely_charity` | Sem fins lucrativos e com atividade de saúde, assistência social ou defesa de direitos |
| `nonprofit` | Sem fins lucrativos, com outra atividade |
| `inactive` | CNPJ não está ativo |
| `unlikely` | Não é sem fins lucrativos |

Os dois primeiros ganham o selo de **CNPJ verificado**. Os dois últimos ficam escondidos de todos, menos do próprio gestor.

## Jornada da doação

1. O gestor publica uma necessidade, com título, descrição e, se quiser, a quantidade.
2. O doador registra interesse nela, com uma mensagem opcional. O interesse fica **Registrado**.
3. O gestor marca que está **Em contato** com o doador.
4. O gestor marca a **Entrega agendada**, com data e hora.
5. O doador marca como **Entregue**.
6. O gestor confirma que a doação foi **Recebida**.

Até a entrega, qualquer um dos dois pode cancelar. Cada passo avisa o outro lado pelo sino de notificações.

A necessidade tem o seu próprio status. O gestor marca quando ela foi **Atendida** ou **Encerrada**, e aí ela para de receber interesses.

## Busca e contato

O doador escolhe entre três formas de busca.

- **Mais próximas** mostra primeiro as instituições mais perto.
- **Melhor match** dá pontos por distância, pelas causas preferidas do doador e pelo CNPJ verificado, e mostra os motivos de cada ponto.
- **Por causa ou nome** filtra pelas causas e pelo nome da instituição.

O raio vai até 20 km, e o padrão é 10 km. A distância é em linha reta, a partir do CEP do perfil, e por isso é aproximada.

As conversas vão pelo WhatsApp. O botão de contato abre a conversa com uma mensagem pronta. O doador fala com a instituição, e o gestor fala com o doador. Um chat dentro do site ficou fora do escopo.

## Nomes no código

| No dia a dia | No código |
|---|---|
| Doador | `Donor` |
| Gestor | `Manager` |
| Instituição | `Institution`, com `Association`, `Foundation` e `ReligiousOrganization` |
| Necessidade | `Need` |
| Interesse ou intenção de doação | `DonationIntent` |
| Notificação | `Notification` |
| Veredito do CNPJ | `Verdict` |
| Causa | `Cause` |

## O projeto

O DonaBe nasceu como projeto da disciplina de Programação Orientada a Objetos. Por isso o back-end usa vários **padrões de projeto**, explicados em [Back-end](Back‐end#padrões-de-projeto).

Este projeto foi desenvolvido pela equipe abaixo:

- Matheus Silveira ([@MatheusSilver](https://github.com/MatheusSilver))
- Henricky Monteiro
- [@Fernanetals](https://github.com/Fernanetals)
- [@GabiCasini](https://github.com/GabiCasini)
- [@MagoDaZueira](https://github.com/MagoDaZueira)
- [@johntruck](https://github.com/johntruck)
