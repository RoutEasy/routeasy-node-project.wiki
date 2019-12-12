![RoutEasy Pretty Logo](https://app.routeasy.com.br/lib/landing/img/routeasy-horizontal_180.png)

# Bem-vindo ao Wiki do RoutEasy em português

Este é um guia que disponibilizamos para nossos clientes poderem desenvolver suas rotas consumindo a API do [RoutEasy](https://app.routeasy.com.br). Aqui você entenderá como é feito todo o processo de roteirização. Recomendamos que, para entender as terminologias utilizadas neste wiki, o desenvolvedor leia o [glossário](https://github.com/RoutEasy/routeasy-node-project/wiki/Gloss%C3%A1rio-e-FAQ).

Antes de iniciar o desenvolvimento de uma solução integrada com a RoutEasy, deve-se saber que há DUAS modalidades de integração. A integração total via API (full api) ou a que chamamos de Data Transfer, onde os serviços são selecionados na sua plataforma, enviados para a RoutEasy via requisição HTTP e o restante do processo é concluído dentro da plataforma. O detalhamento numerado a seguir é válido apenas para integrações Full API, para entender o fluxo e processo da integração Data Transfer, por favor acesse [esta página](https://github.com/RoutEasy/routeasy-node-project/wiki/Integra%C3%A7%C3%A3o:-Data-Transfer).

**Para que a integração funcione, os passos devem ser seguidos à risca**.

### Índice
* [1. Autenticação](https://github.com/RoutEasy/routeasy-node-project/wiki/1.-Autentica%C3%A7%C3%A3o)
* [2. Listagem de veículos](https://github.com/RoutEasy/routeasy-node-project/wiki/2.-Listagem-de-ve%C3%ADculos)
* [3. Listagem origens](https://github.com/RoutEasy/routeasy-node-project/wiki/3.-Listagem-de-origens)
* [4. Geocodificando endereços](https://github.com/RoutEasy/routeasy-node-project/wiki/4.-Geocodificando-endereços)
* Roteirizando
    * [5. O objeto routing](https://github.com/RoutEasy/routeasy-node-project/wiki/5.-O-objeto-routing)
    * [6. Finalizando a roteirização](https://github.com/RoutEasy/routeasy-node-project/wiki/6.-Finalizando-a-roteiriza%C3%A7%C3%A3o)
* [Glossário e FAQ](https://github.com/RoutEasy/routeasy-node-project/wiki/Gloss%C3%A1rio-e-FAQ)
* [Integração: Data Transfer](https://github.com/RoutEasy/routeasy-node-project/wiki/Integra%C3%A7%C3%A3o:-Data-Transfer)