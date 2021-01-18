
## Criando orders
Para enviar um conjunto de pedidos para serem roteirizados através do Maestro, você precisa enviar uma requisição `HTTP` do tipo `POST` para https://company.routeasy.com.br/orders/import passando dois parâmetros:
1. `api_key`
2. `member`

A `api_key` é a chave que você receberá da equipe RoutEasy;
O `member` é o ID de quem está enviando a requisição. O `member` ID está disponível para consulta na página de configurações (EMPRESA > Membros > Opções do Membro)

**Exemplo de requisição:** 
> https://company.routeasy.com.br/orders/import?member=5f203551df950f3d6fbb92b5&api_key=eyJ0eXAiOiJKV1asdFahbGciOiJIUzI1NiJ9.eyJfaWQiOiI1OTRiY2ZlMzNiMWJlZWQ5NT8Qaj455LkGIiLCJ0aW1lc3RhbXAiOjE1NDUwNzcwNDgxMTd9.UrerOIG-IWB2l5tN7tcsnNPHE0mWSKl8cfSKEw45jH

### Corpo da requisição
Segue um exemplo do corpo da requisição que deve ser enviado para o endpoint determinado acima:

```json
{
  "orders": [{
	  "location": {
	    "code": "1850",
	    "name": "Luke Skywalker",
	      "address": {
	        "route": "Rua Bacuri",
	        "street_number": "89",
	        "neighborhood": "Vila da Saúde",
	        "city": "São Paulo",
	        "state": "SP",
	        "country": "Brasil"
	      },
        "items": [{
			"product": {
				"code": "000800702",
				"description": "Óleo Lubrificante para Droids Rebeldes"
			}
		}],
	    "phone": "11955044801",
	    "email": "luke.skywalker@gmail.com"
	  },
	  "loads": {
	    "kg": "0.8",
	    "m3": "0",
	    "brl": "899.49",
	    "units": "1"
	  },
	  "schedule_date": [
	    {
	      "start_date": "2021-01-06T03:00:00.000Z"
	    }
	  ],
	  "site": "5f203551ae950f0f3fbb92b4",
      "invoice_number": "14552",
	  "order_number": "00423",
	  "shipment_number": "552"
	},
	{
	  "location": {
	    "code": "1410",
	    "name": "Leia Organa",
	      "address": {
	        "route": "Av. Rio Branco",
	        "street_number": "1186",
	        "neighborhood": "Centro",
	        "city": "São Paulo",
	        "state": "SP",
	        "postal_code": "",
	        "country": "Brasil"
	      },
        "items": [{
			"product": {
				"code": "000800703",
				"description": "Peruca Cosplay - Sailor Moon"
			}
		}],
	    "phone": "11922566801",
	    "email": "leia.organa@gmail.com"
	  },
	  "loads": {
	    "kg": "2",
	    "m3": "0.2",
	    "brl": "19.90",
	    "units": "1"
	  },
	  "schedule_date": [
	    {
	      "start_date": "2021-01-06T03:00:00.000Z"
	    }
	  ],
	  "site": "5f203551ae950f0f3fbb92b4",
      "invoice_number": "14553",
	  "order_number": "00424",
	  "shipment_number": "553"
	},
	{
	  "location": {
	    "code": "0990",
	    "name": "Jar Jar Binks",
	      "address": {
	        "route": "Rua Paulo de Avelar",
	        "street_number": "355",
	        "neighborhood": "Parada Inglesa",
	        "additional_info": "Casa 2",
	        "city": "São Paulo",
	        "state": "SP",
	        "postal_code": "",
	        "country": "Brasil"
	      },
        "items": [{
			"product": {
				"code": "000800704",
				"description": "AirBag para Aeronaves de Pequeno Porte"
			}
		}],
	    "phone": "11958404901",
	    "email": "jjbinks@gmail.com"
	  },
	  "loads": {
	    "kg": "32",
	    "m3": "0.4",
	    "brl": "1399.49",
	    "units": "1"
	  },
	  "schedule_date": [
	    {
	      "start_date": "2021-01-06T03:00:00.000Z"
	    }
	  ],
	  "site": "5f203551ae950f0f3fbb92b4",
      "invoice_number": "14554",
	  "order_number": "00422",
	  "shipment_number": "555"
	},
	{
	  "location": {
	    "code": "1133",
	    "name": "Palpatine",
	      "address": {
	        "route": "Rua Direita",
	        "street_number": "356",
	        "neighborhood": "Centro",
	        "city": "São Paulo",
	        "state": "SP",
	        "postal_code": "",
	        "country": "Brasil"
	      },
        "items": [{
			"product": {
				"code": "000800705",
				"description": "Touro Mecânico para Eventos"
			}
		}],
	    "phone": "11955055122",
	    "email": "palpatine@gmail.com"
	  },
	  "loads": {
	    "kg": "112",
	    "m3": "3.9",
	    "brl": "6.899.99",
	    "units": "1"
	  },
	  "schedule_date": [
	    {
	      "start_date": "2021-01-06T03:00:00.000Z"
	    }
	  ],
	  "site": "5f203551ae950f0f3fbb92b4",
      "invoice_number": "14556",
	  "order_number": "00421",
	  "shipment_number": "561"
	},
	{
	  "location": {
	    "code": "1743",
	    "name": "Anakin Skywalker",
	      "address": {
	        "route": "Rua Justo Azambuja",
	        "street_number": "79",
	        "neighborhood": "Cambuci",
	        "city": "São Paulo",
	        "state": "SP",
	        "postal_code": "",
	        "country": "Brasil"
	      },
        "items": [{
			"product": {
				"code": "000800706",
				"description": "Porta-Sabre para Jedis - Verde"
			}
		}, {
			"product": {
				"code": "000800706",
				"description": "Porta-Sabre para Jedis - Azul"
			}
		}],
	    "phone": "11936954801",
	    "email": "anakin.skywalker@gmail.com"
	  },
	  "loads": {
	    "kg": "7.3",
	    "m3": "2.8",
	    "brl": "1200",
	    "units": "2"
	  },
	  "schedule_date": [
	    {
	      "start_date": "2021-01-06T03:00:00.000Z"
	    }
	  ],
	  "site": "5f203551ae950f0f3fbb92b4",
      "invoice_number": "14991",
	  "order_number": "00425",
	  "shipment_number": "653"
	},
	{
	  "location": {
	    "code": "2442",
	    "name": "Jin Erso",
	      "address": {
	        "route": "Av. Paulista",
	        "street_number": "500",
	        "neighborhood": "Bela Vista",
	        "city": "São Paulo",
	        "state": "SP",
	        "postal_code": "",
	        "country": "Brasil"
	      },
        "items": [{
			"product": {
				"code": "000800707",
				"description": "Projetor de Mesa Céu Estrelado"
			}
		}],
	    "phone": "11955044801",
	    "email": "jin.erso@gmail.com"
	  },
	  "loads": {
	    "kg": "8",
	    "m3": "0.6",
	    "brl": "344.49",
	    "units": "1"
	  },
	  "schedule_date": [
	    {
	      "start_date": "2021-01-06T03:00:00.000Z"
	    }
	  ],
	  "site": "5f203551ae950f0f3fbb92b4",
      "invoice_number": "14552",
	  "order_number": "00426",
	  "shipment_number": "552"
	},
	{
	  "location": {
	    "code": "1497",
	    "name": "Lando Calrissian",
	      "address": {
	        "route": "Rua Jovita",
	        "street_number": "237",
	        "neighborhood": "Santana",
	        "city": "São Paulo",
	        "state": "SP",
	        "postal_code": "",
	        "country": "Brasil"
	      },
        "items": [{
			"product": {
				"code": "000800708",
				"description": "Kit de Cartas para Mágicos"
			}
		}],
	    "phone": "11955044801",
	    "email": "lando.calrissian@gmail.com"
	  },
	  "loads": {
	    "kg": "40.257",
	    "m3": "4",
	    "brl": "3899.49",
	    "units": "3"
	  },
	  "schedule_date": [
	    {
	      "start_date": "2021-01-06T03:00:00.000Z"
	    }
	  ],
	  "site": "5f203551ae950f0f3fbb92b4",
      "invoice_number": "14049",
	  "order_number": "00427",
	  "shipment_number": "133"
	}]
}
```

| **Campo**                             | **Tipo** | **Descrição**                                                 | **Obrigatório** |
|---------------------------------------|----------|---------------------------------------------------------------|-----------------|
| orders                                | Array    | Todas as informações dos pedidos devem vir dentro deste array | Sim             |
| orders.service_type                   | String   | Tipo de serviço (delivery/pickup)                             | Não             |
| orders.location                       | Object   | Dados referentes ao cliente                                   | Sim             |
| orders.location.code                  | String   | Código do cliente                                             | Sim             |
| orders.location.name                  | String   | Nome do cliente                                               | Sim             |
| orders.location.address               | Object   | Dados referentes a localização do cliente                     | Sim             |
| orders.location.address.route         | String   | Logradouro                                                    | Sim             |
| orders.location.address.street_number | String   | Número                                                        | Sim             |
| orders.location.address.neighborhood  | String   | Bairro                                                        | Sim             |
| orders.location.address.city          | String   | Cidade                                                        | Sim             |
| orders.location.address.state         | String   | Estado                                                        | Sim             |
| orders.location.address.country       | String   | País                                                          | Não             |
| orders.location.items                 | Array    | Itens de produtos                                             | Sim             |
| orders.location.items.product             | Object | Objeto com informações do produto                             | Não         |
| orders.location.items.product.code        | String | Código do Produto (SKU)                                       | Não         |
| orders.location.items.product.description | String | Descrição do Produto                                          | Não         |
| orders.location.phone                 | String   | Telefone do cliente                                           | Não             |
| orders.location.email                 | String   | E-mail do cliente                                             | Não             |
| orders.loads                          | Object   | Cargas                                                        | Sim             |
| orders.loads.kg                       | String   | Carga de peso*                                                | Sim             |
| orders.loads.m3                       | String   | Carga de volume*                                              | Sim             |
| orders.loads.brl                      | String   | Carga de valor*                                               | Sim             |
| orders.loads.units                    | String   | Carga de caixas*                                              | Sim             |
| orders.invoice_number                 | String   | Nota Fiscal                                                   | Não             |
| orders.order_number                   | String   | Número do Pedido                                              | Sim             |
| orders.shipment_number                | String   | Número da Remessa                                             | Não             |
| orders.site                           | String   | ID de Filial                                                  | Não**           |

**Obs.:**<br>
\* O nome das propriedades (`kg`, `m3`, `brl` e `units`) são customizáveis. Caso queira mandar `loads.peso` basta deixar configurado na plataforma antes de fazer o envio.<br>
\** O campo `site` só é obrigatório quando a `company` possui mais de uma filial cadastrada. Caso haja apenas uma, o envio será feito para a única filial existente.