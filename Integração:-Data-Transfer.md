## O que é a modalidade Data Transfer?

O Data Transfer é a integração mais simples de fazer. De maneira geral, seu funcionamento é da seguinte forma:
- Através do seu sistema, o analista do sistema seleciona os serviços (_deliveries_) e os envia para o RoutEasy;
- O analista abre o RoutEasy em seu navegador, seleciona os serviços previamente enviados e roteiriza;
- O analista tem a possibilidade de, através da própria plataforma, enviar o objeto final da roteirização de volta para o sistema de origem com todas as _deliveries_ ordenadas e com as rotas montadas. Para isto, basta que o cliente forneça um endpoint para receber e ler o objeto final da roteirização.

## Delivery Group
Delivery group é o objeto com o qual vamos trabalhar aqui. Basicamente ele é um objeto que contém um array de _deliveries_ e o nome da roteirização para rápida identificação dentro do sistema. Então para iniciar com esta modalidade de integração, deve-se montar primeiro o delivery group em seu sistema.

**Exemplo com 10 _deliveries_:**

`[POST] https://company.routeasy.com.br/group`

**Request Body:**
```js
{
  "name": "Roteirização Teste",
  "site": "5f626db4118d923f52871876",
  "deliveries": [
    {
      "code": "ABC0000001",
      "name": "JOSE CARLOS LONGHIN - ME",
      "invoice_number": "728326",
      "order_number": "728326",
      "additional_info": "",
      "additional_info_1": "",
      "additional_info_2": "",
      "loads": [24, 0],
      "service_time": 15,
      "email": "",
      "phone": "11910203040",
      "address": {
        "route": "RUA RIO PRETO",
        "street_number": "186",
        "neighborhood": "CENTRO",
        "city": "NOVA ALIANCA",
        "state": "SP",
        "postal_code": "15210000",
        "country": "BRASIL"
      },
      "constraints": {
      	"priority": 1000,
      	"sequence": 20,
      	"skills": ["fragil"],
      	"prohibited_vehicles": [
      		"5cf5fe2a90d8f250edbea30e",
      		"5cf5fe2090d8f250edbea30c"
      	],
      	"window_daily": [{
	       "start_time": "1970-01-01 08:00 GMT-3",
	       "end_time": "1970-01-01 11:00 GMT-3"
		 },
		 {
	       "start_time": "1970-01-01 13:00 GMT-3",
	       "end_time": "1970-01-01 18:00 GMT-3"
		 }]
      }
    },
    {
      "code": "ABC0000002",
      "name": "MARIANA DE ARAUJO ROSABONI - ME",
      "invoice_number": "728327",
      "order_number": "728327",
      "additional_info": "",
      "additional_info_1": "",
      "additional_info_2": "",
      "loads": [4, 0],
      "service_time": 15,
      "email": "",
      "phone": "11910203040",
      "constraints": {
      	"priority": 500,
      	"sequence": 10,
      	"skills": ["fragil"],
      	"prohibited_vehicles": [
      		"5cf5fe2a90d8f250edbea30e",
      		"5cf5fe2090d8f250edbea30c"
      	],
      	"window_daily": [{
	       "start_time": "1970-01-01 08:00 GMT-3",
	       "end_time": "1970-01-01 11:00 GMT-3"
		 },
		 {
	       "start_time": "1970-01-01 13:00 GMT-3",
	       "end_time": "1970-01-01 18:00 GMT-3"
		 }]
      },
      "address": {
        "route": "RUA CASTRO ALVES",
        "street_number": "1314",
        "neighborhood": "CENTRO",
        "city": "BADY BASSIT",
        "state": "SP",
        "postal_code": "15115000",
        "country": "BRASIL"
      }
    },
    {
      "code": "ABC0000003",
      "name": "CASA DE MATERIAIS P/ CONSTRUCOES SANTA RITA LTDA -",
      "invoice_number": "728328",
      "order_number": "728328",
      "additional_info": "",
      "additional_info_1": "",
      "additional_info_2": "",
      "loads": [30, 0],
      "service_time": 15,
      "email": "",
      "phone": "11910203040",
      "constraints": {
      	"prohibited_vehicles": [
      		"5cf5fe2a90d8f250edbea30e"
      	],
      	"window_daily": [{
	       "start_time": "1970-01-01 08:00 GMT-3",
	       "end_time": "1970-01-01 11:00 GMT-3"
		 },
		 {
	       "start_time": "1970-01-01 13:00 GMT-3",
	       "end_time": "1970-01-01 18:00 GMT-3"
		 }]
      },
      "address": {
        "route": "AVENIDA MARGINAL ROD SP-355 =",
        "street_number": "1541",
        "neighborhood": "N BADY",
        "city": "BADY BASSIT",
        "state": "SP",
        "postal_code": "15115000",
        "country": "BRASIL"
      }
    },
    {
      "code": "ABC0000004",
      "name": "JOSE CARLOS DE LIMA TRANSPORTES - ME",
      "invoice_number": "728329",
      "order_number": "728329",
      "additional_info": "",
      "additional_info_1": "",
      "additional_info_2": "",
      "loads": [1, 0],
      "service_time": 15,
      "email": "",
      "phone": "11910203040",
      "constraints": {
      	"sequence": 15,
      	"skills": ["fragil"],
      	"prohibited_vehicles": [
      		"5cf5fe2a90d8f250edbea30e",
      		"5cf5fe2090d8f250edbea30c"
      	],
      	"window_daily": [{
	       "start_time": "1970-01-01 08:00 GMT-3",
	       "end_time": "1970-01-01 11:00 GMT-3"
		 },
		 {
	       "start_time": "1970-01-01 13:00 GMT-3",
	       "end_time": "1970-01-01 18:00 GMT-3"
		 }]
      },
      "address": {
        "route": "RUA BENTO SANTANA BRANCO ( ANEXO SALAO 1 )",
        "street_number": "220",
        "neighborhood": "JARDIM TROPICAL",
        "city": "BADY BASSIT",
        "state": "SP",
        "postal_code": "15086210",
        "country": "BRASIL"
      }
    },
    {
      "code": "ABC0000005",
      "name": "GRACIANI & PAULINO LTDA - ME",
      "invoice_number": "728332",
      "order_number": "728332",
      "additional_info": "",
      "additional_info_1": "",
      "additional_info_2": "",
      "loads": [14, 0],
      "service_time": 15,
      "email": "",
      "phone": "11910203040",
      "constraints": {
      	"priority": -100,
      	"skills": ["fragil"],
      	"prohibited_vehicles": [
      		"5cf5fe2a90d8f250edbea30e",
      		"5cf5fe2090d8f250edbea30c"
      	],
      	"window_daily": [{
	       "start_time": "1970-01-01 08:00 GMT-3",
	       "end_time": "1970-01-01 11:00 GMT-3"
		 },
		 {
	       "start_time": "1970-01-01 13:00 GMT-3",
	       "end_time": "1970-01-01 18:00 GMT-3"
		 }]
      },
      "address": {
        "route": "AVENIDA ELIEZER MAGALHAES",
        "street_number": "37-77",
        "neighborhood": "AEROPORTO",
        "city": "MIRASSOL",
        "state": "SP",
        "postal_code": "15130000",
        "country": "BRASIL"
      }
    },
    {
      "code": "ABC0000006",
      "name": "JOSE CARLOS DE LIMA TRANSPORTES - ME",
      "invoice_number": "728333",
      "order_number": "728333",
      "additional_info": "",
      "additional_info_1": "",
      "additional_info_2": "",
      "loads": [39, 0],
      "service_time": 15,
      "email": "",
      "phone": "11910203040",
      "constraints": {
      	"skills": ["fragil"],
      	"prohibited_vehicles": [
      		"5cf5fe2a90d8f250edbea30e",
      		"5cf5fe2090d8f250edbea30c"
      	],
      	"window_daily": [{
	       "start_time": "1970-01-01 08:00 GMT-3",
	       "end_time": "1970-01-01 11:00 GMT-3"
		 },
		 {
	       "start_time": "1970-01-01 13:00 GMT-3",
	       "end_time": "1970-01-01 18:00 GMT-3"
		 }]
      },
      "address": {
        "route": "RUA BENTO SANTANA BRANCO ( ANEXO SALAO 1 )",
        "street_number": "220",
        "neighborhood": "JARDIM TROPICAL",
        "city": "BADY BASSIT",
        "state": "SP",
        "postal_code": "15086210",
        "country": "BRASIL"
      }
    },
    {
      "code": "ABC0000007",
      "name": "CASA HIDALGO LTDA - ME",
      "invoice_number": "728335",
      "order_number": "728335",
      "additional_info": "",
      "additional_info_1": "",
      "additional_info_2": "",
      "loads": [79, 0],
      "service_time": 15,
      "email": "",
      "phone": "11910203040",
      "constraints": {
      	"priority": 5000,
      	"sequence": 100,
      	"skills": ["fragil"],
      	"prohibited_vehicles": [
      		"5cf5fe2a90d8f250edbea30e",
      		"5cf5fe2090d8f250edbea30c"
      	],
      	"window_daily": [{
	       "start_time": "1970-01-01 08:00 GMT-3",
	       "end_time": "1970-01-01 11:00 GMT-3"
		 },
		 {
	       "start_time": "1970-01-01 13:00 GMT-3",
	       "end_time": "1970-01-01 18:00 GMT-3"
		 }]
      },
      "address": {
        "route": "AVENIDA PEDRO DE TOLEDO",
        "street_number": "726",
        "neighborhood": "CENTRO",
        "city": "UCHOA",
        "state": "SP",
        "postal_code": "15890000",
        "country": "BRASIL"
      }
    },
    {
      "code": "ABC0000008",
      "name": "VIOLA MATERIAL AGRICOLA CONSTRUCAO E MOVEIS LTDA - ME",
      "invoice_number": "728336",
      "order_number": "728336",
      "additional_info": "",
      "additional_info_1": "",
      "additional_info_2": "",
      "loads": [6, 0],
      "service_time": 15,
      "email": "",
      "phone": "11910203040",
      "constraints": {
      	"skills": ["fragil"],
      	"prohibited_vehicles": [
      		"5cf5fe2a90d8f250edbea30e",
      		"5cf5fe2090d8f250edbea30c"
      	]
      },
      "address": {
        "route": "RUA CEL. JONAS G. GONZAGA",
        "street_number": "667",
        "neighborhood": "CENTRO",
        "city": "IBIRA",
        "state": "SP",
        "postal_code": "15860000",
        "country": "BRASIL"
      }
    },
    {
      "code": "ABC0000009",
      "name": "CURITIBA COMERCIO MATS CONSTR LTDA - ME",
      "invoice_number": "728352",
      "order_number": "728352",
      "additional_info": "",
      "additional_info_1": "",
      "additional_info_2": "",
      "loads": [27, 0],
      "service_time": 15,
      "email": "",
      "phone": "11910203040",
      "constraints": {
      	"skills": ["fragil"],
      	"prohibited_vehicles": [
      		"5cf5fe2a90d8f250edbea30e",
      		"5cf5fe2090d8f250edbea30c"
      	],
      	"window_daily": [{
	       "start_time": "1970-01-01 08:00 GMT-3",
	       "end_time": "1970-01-01 12:00 GMT-3"
		 },
		 {
	       "start_time": "1970-01-01 13:00 GMT-3",
	       "end_time": "1970-01-01 16:00 GMT-3"
		 }]
      },
      "address": {
        "route": "PRACA N. SENHORA APARECIDA",
        "street_number": "51",
        "neighborhood": "CENTRO",
        "city": "ITAJOBI",
        "state": "SP",
        "postal_code": "15840000",
        "country": "BRASIL"
      }
    },
    {
      "code": "ABC000010",
      "name": "CURITIBA COMERCIO MATS CONSTR LTDA - ME",
      "invoice_number": "728353",
      "order_number": "728353",
      "additional_info": "",
      "additional_info_1": "",
      "additional_info_2": "",
      "loads": [11, 0],
      "service_time": 15,
      "email": "",
      "phone": "11910203040",
      "constraints": {
      	"window_daily": [{
	       "start_time": "1970-01-01 08:00 GMT-3",
	       "end_time": "1970-01-01 13:00 GMT-3"
		 }]
      },
      "address": {
        "route": "PRACA N. SENHORA APARECIDA",
        "street_number": "51",
        "neighborhood": "CENTRO",
        "city": "ITAJOBI",
        "state": "SP",
        "postal_code": "15840000",
        "country": "BRASIL"
      }
    }
  ]
}
```

## **Schema das deliveries:**

| Campo                 | Tipo   | Descrição                | Obrigatório |
|-----------------------|--------|--------------------------|-------------|
| code                  | String | Código único por cliente | Sim         |
| name                  | String | Nome do cliente          | Sim         |
| site                  | String | ID da filial             | Não         |
| invoice_number        | String | Nota Fiscal              | Não         |
| order_number          | String | Número do Pedido         | Não         |
| additional_info       | String | Observações              | Não         |
| additional_info_1     | String | Observações #1           | Não         |
| additional_info_2     | String | Observações #2           | Não         |
| loads                 | Array  | Capacidades **¹**        | Não         |
| service_time          | Float  | Tempo de Serviço         | Não         |
| email                 | String | E-mail do Cliente        | Não         |
| phone                 | String | Telefone do Cliente      | Não         |
| constraints           | Object | Objeto de Restrições     | Não         |
| constraints.priority  | Number | Prioridade para o atendimento do cliente **²** | Não (Dafault: 0) |
| constraints.sequence  | Number | Prioridade na sequencia de atendimento do cliente **³** | Não (Dafault: 0) |
| constraints.skills    | String | Array de Strings contendo características| Não         |
| constraints.prohibited_vehicles| String | Array de IDs de veículos proibidos| Não         |
| constraints.window_daily| Object Array | Array de objetos de janela horária| Não         |
| constraints.window_daily.start_time| String | Data de início| Não         |
| constraints.window_daily.end_time| String | Data de término da janela| Não         |
| address               | Object | Objeto de Endereço       | Sim         |
| address.route         | String | Logradouro               | Sim         |
| address.street_number | String | Número                   | Sim         |
| address.neighborhood  | String | Bairro                   | Sim         |
| address.city          | String | Cidade                   | Sim         |
| address.state         | String | Estado                   | Sim         |
| address.postal_code   | String | CEP                      | Sim         |
| address.country       | String | País                     | Sim         |
| address.geocode       | Object | Objeto de Geolocalização | Sim         |
| address.geocode.lat   | Float  | Latitude                 | Sim         |
| address.geocode.lng   | Float  | Longitude                | Sim         |

_[1] O `loads` é um array de capacidades. O index[0] é o peso em quilo (kg) e o index[1] é o volume em metros cúbicos (m³). Os demais indexes são usados apenas em casos de multicapacidade._

_[2] A `priority` define o nível de importância para o atendimento de um cliente em relação aos demais. Caso as restrições operacionais impessam que o algoritmo atenda a totalidade dos clientes, os serviços que possuírem maior prioridade terão maiores chances de serem programados em rota do que clientes com baixa prioridade._

_[3] O `sequence` define o nível de importância de um cliente em ser atendido antes dos demais clientes em uma mesma rota. Clientes com maior prioridade no sequenciamento serão programados pelo algoritmo para serem atendidos sempre antes de realizar o atendimento de clientes com menor prioridade, mesmo que seja necessário elevar a distância total da rota para respeitar essa restrição. Clientes que possuem a mesma `sequence` na rota terão a sua sequência de atendimento definida em razão de outras restrições e da busca pela redução da quilometragem total da rota._


Sobre os campos de endereço, você pode mandar **ou** só o objeto `address.geocode` preenchido **ou** os demais campos. Quando já tem o _geolocation_, o sistema pula a etapa de busca das coordenadas, quando não tem ele pega os dados do endereço e busca na API do Google. Ou seja, nenhum aí é obrigatório de verdade. Mas eu coloquei tudo como "Sim" porque **tem que ser um ou outro**.

Bom, após enviar o grupo de deliveries, ele já se torna disponível na tela de criação de roteirização ao clicar em Integração de Sistemas dentro do menu de opções (3 pontinhos):

![](http://blog.routeasy.com.br/wp-content/uploads/2018/08/Screenshot-from-2018-08-29-17-05-08.png)
Ao clicar em Roteirizar, dá início ao processo de roteirização. Mas ao clicar em Editar, os pontos deste grupo de deliveries carregam no mapa, dando a oportunidade de fazer alterações importante antes de iniciar a roteirização **(é recomendado clicar em Editar para verificar suas deliveries antes de enviar para roteirização)**.
![](http://blog.routeasy.com.br/wp-content/uploads/2018/08/Screenshot-from-2018-08-29-17-05-29.png)
![](http://blog.routeasy.com.br/wp-content/uploads/2018/08/Screenshot-from-2018-08-29-17-09-27.png)

## Retorno do Webhook
Com a roteirização finalizada, basta clicar no botão *Finalizar* para enviar o objeto **_Version_** para o endpoint que vocês devem fornecer na página de configurações (Configurações > API e Integrações):
![](http://blog.routeasy.com.br/wp-content/uploads/2019/04/RoutEasy-1.png)

Segue um exemplo do objeto version: https://paste.ubuntu.com/p/zxxFv5FGzK/ (link expirado? contate william.kennedy@routeasy.com.br).

## Objeto Version?
O objeto _version_ é o objeto final da roteirização. Quando você roteiriza na plataforma da RoutEasy, automaticamente o sistema gera a versão 0. Na medida que o cliente vai **editando** as rotas geradas, o sistema vai gerando novas versões. Mas somente uma delas é a versão oficial, ou como chamamos internamente, a _starred version_. _Abaixo uma imagem de várias versions, com a starred version selecionada_:

![](http://blog.routeasy.com.br/wp-content/uploads/2019/04/Screenshot-from-2019-04-24-17-28-53.png)

[Nesta página](https://gist.github.com/williamknn/3d393f50cd7c337a150c0b8aaafbb89b) está disponível o *schema* do objeto version.