Para o melhor entendimento dos temas abordados nesta wiki, segue o glossário de todas as palavras e termos diferentes que usamos na RoutEasy.

## Glossário
- **delivery**: delivery é a entrega propriamente dita. Na RoutEasy utilizamos termos genéricos pois o sistema não é apenas para empresas que fazem entregas. Temos clientes que usam para entregas, coletas, visitas comerciais, agendamento de manutenção em maquinários, etc. Por isso utilizamos o termo **serviço** e dentro do sistema (na API) utilizamos o nome **delivery**.
- **depot**: depot é a origem da sua roteirização, não necessariamente precisa ser um depósito, ou um centro de distribuição, mas este é o nome com que trabalhamos dentro da API para referenciar o ponto de saída das rotas.
- **constraints**: são as restrições operacionais. Elas estão presentes nos objetos de depots, vehicles, deliveries e routings. 
- **routing**: este é o objeto principal da roteirização. Sem ele é impossível iniciar uma roteirização via API.
- **version**: toda roteirização gera um version e cada edição de rota cria uma nova versão. Para maiores detalhes: [Integração: Data Transfer - Objeto Version](https://github.com/RoutEasy/routeasy-node-project/wiki/Integra%C3%A7%C3%A3o:-Data-Transfer#objeto-version).
- **full api**: Full API é uma das 3 modalidades de integração que temos hoje na RoutEasy. Esta é a única 100% via API, onde o cliente não acessa a plataforma da RoutEasy em nenhum momento, pois todos os procedimentos da roteirização acontecem via requisições HTTP e tudo é manipulado dentro do sistema do cliente. 
- **data transfer**: esta modalidade de integração consiste em um processo misto, onde o cliente envia as deliveries do seu sistema para a API da RoutEasy e continua o processo de roteirização dentro da plataforma. Ao final, é possível enviar o resultado final da roteirização para o sistema de origem. Para maiores informações, consulte: [Como fazer uma integração Data Transfer](https://github.com/RoutEasy/routeasy-node-project/wiki/Integra%C3%A7%C3%A3o:-Data-Transfer).
- **iframe**: por último, esta modalidade de integração é quase um data transfer, a diferença é que ao invés do operador do sistema abrir a plataforma da RoutEasy para continuar o processo da roteirização, ele abre um iframe do RoutEasy dentro do sistema da própria empresa para realizar os procedimentos necessários para conclusão da roteirização e obtenção dos dados finais.

## FAQ
### Como faço para obter uma API Key?: 
>Para possuir uma API Key para poder realizar requisições na API da RoutEasy, é necessário ter uma conta **Enterprise** no sistema. Se você já tem uma conta Enterprise, basta solicitar a API Key via e-mail para william.kennedy@routeasy.com.br ou via Skype: **william.knn**.
### O que é o RoutEasy Node Project?: 
>É um projetinho em Node.js que serve para exemplificar como montar os objetos e realizar requisições entre um sistema isolado e a API da RoutEasy. Em breve iremos lançar exemplos em outras linguagens.
### É possível fazer a parte da gestão de entregas via API?: 
>No módulo de gestão de entregas é possível apenas receber as ações do motorista (_saiu para entrega, fez checkin no cliente, registrou uma ocorrência na entrega, etc_) em campo para atualizar em tempo real no sistema do cliente. 
### É possível calcular pedágio via API?: 
>Não.
### O que é o token de resposta do delivery group?
> Quando você envia um delivery group para o RoutEasy, você recebe na resposta uma propriedade chamada `token` que contém um código. É altamente recomendado que o cliente armazene o token recebido para fazer o _match_ entre o grupo de _deliveries_ que foi enviado e a resposta que será recebida ao final, no recebimento de sua _version_. Ao receber a _version_, você irá receber junto o mesmo token da resposta recebida do envio do Delivery Group.
