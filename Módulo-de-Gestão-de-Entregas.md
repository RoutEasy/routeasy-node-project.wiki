O Módulo de Gestão de Entregas da RoutEasy é essencial para manter a operação logística 100% sob controle. E com a integração entre sistemas, fica ainda mais fluido o acompanhamento do trajeto das rotas planejadas, permitindo que o cliente possa saber os status de cada entrega a partir de seu próprio sistema.

O trabalho com eventos que o APP da RoutEasy faz, basicamente funciona da seguinte maneira: o motorista vai dar baixa em cada serviço a partir do momento da execução, e quando ele disparar o evento de Iniciar Rota (por exemplo), a requisição vai para os servidores da RoutEasy que o processam, armazenam no banco de dados e logo após faz as verificações de integrações. Quando ele encontra alguma associado à conta, ele monta os objetos que podem ser vistos logo abaixo e o enviam para um endpoint específico. Este endpoint é o cliente quem fornece.

Para cadastrar um endpoint para receber os eventos do APP, acesse o menu de *Configurações* na aba *API e Integrações* e cadastre seu endereço na seção Endpoint para a envio de eventos (baixas realizadas pelos motoristas), com o tipo RoutEasy.

> _PS: este exemplo foi montado em ambiente de desenvolvimento, portanto além dos ids não serem reais, os lugares onde estão http://localhost:3000 serão substituídos por https://app.routeasy.com.br em ambiente de produção e https://qa-app.routeasy.com.br em ambiente de QA._

## Versão da API
**Dentro da plataforma (acessível em Configurações > API e Integrações) está disponível para o cliente selecionar tanto a v1 quanto a v2 da API de integração. A documentação aqui descrita é referente à v2. A v1 será descontinuada em breve.**

## Eventos de Rota
Os eventos de rota (job) são os eventos relacionados a todo o trajeto do motorista. Os eventos de rota são identificáveis através do campo: `{current.entity.type: "job"}`. No momento em que o operador aceita uma rota, por exemplo, é gerado um evento de rota. Dentro da rota, podemos ter diversos eventos, citados abaixo:

| **Status**| **Descrição**                    |
|-----------|----------------------------------|
| created   | Rota criada                      |
| assigned  | Rota atribuída ao operador       |
| sent      | Rota enviada ao operador         |
| accepted  | Rota aceita pelo operador        |
| refused   | Rota negada pelo operador        |
| on_route  | Operador no trajeto              |
| on_break  | Operador pausou                  |
| completed | Operador finalizou               |


Os objetos para os eventos do tipo `job` são:

### 1. Criação de rota
Um objeto com o status `on_hold` é enviado quando o analista cria uma rota.

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
  "current": {
    "_id": "5eab03a8c9732214e9b4bca9",
    "entity": {
      "id": "5eab03a8c9732214e9b4bca8",
      "status": "on_hold",
      "type": "job"
    },
    "eventType": "action",
    "action": "create",
    "values": {},
    "created": "2020-04-30T16:58:16.150Z",
    "date": "2020-04-30T16:58:16.150Z",
    "__v": 0,
    "job": {
      "id": "5eab03a8c9732214e9b4bca8",
      "due_date": "2020-04-30T16:58:16.129Z",
      "routing": "5eab0397c9732214e9b4bc8e",
      "route": {
        "id": "5eab039ac9732214e9b4bc9b",
        "name": "Rota 1"
      },
      "operator": {
        "displayName": "Josué da Silva",
        "documentNumber": "12345667899",
        "license_plate": "ABC-1234",
        "phone": [
          "119999-0909"
        ]
      }
    }
  },
  "previous": null
}
```
</details>

### 2. Vínculo da rota a um operador
Um objeto com o status `assigned` é enviado quando o analista atribui uma rota a um operador.

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
  "current": {
    "_id": "5eab03a8c9732214e9b4bcaa",
    "entity": {
      "id": "5eab03a8c9732214e9b4bca8",
      "status": "assigned",
      "type": "job"
    },
    "eventType": "action",
    "action": "assign",
    "values": {},
    "created": "2020-04-30T16:58:16.168Z",
    "date": "2020-04-30T16:58:16.168Z",
    "__v": 0,
    "job": {
      "id": "5eab03a8c9732214e9b4bca8",
      "due_date": "2020-04-30T16:58:16.129Z",
      "routing": "5eab0397c9732214e9b4bc8e",
      "route": {
        "id": "5eab039ac9732214e9b4bc9b",
        "name": "Rota 1"
      },
      "operator": {
        "displayName": "Josué da Silva",
        "documentNumber": "12345667899",
        "license_plate": "ABC-1234",
        "phone": [
          "119999-0909"
        ]
      }
    }
  },
  "previous": null
}
```
</details>

### 3. Envio de uma rota a um operador
Um objeto com o status `sent` é enviado quando o analista envia a rota ao operador. Neste momento o operador já tem a rota em seu APP, mas ainda é necessário aceitar ou recusar.

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
  "current": {
    "_id": "5eab085cc9732214e9b4bd69",
    "entity": {
      "status": "sent",
      "id": "5eab0839c9732214e9b4bd5f",
      "type": "job"
    },
    "eventType": "action",
    "date": "2020-04-30T17:18:20.539Z",
    "action": "send",
    "values": {},
    "created": "2020-04-30T17:18:20.544Z",
    "__v": 0,
    "job": {
      "id": "5eab0839c9732214e9b4bd5f",
      "due_date": "2020-04-30T17:17:45.737Z",
      "routing": "5eab0397c9732214e9b4bc8e",
      "route": {
        "id": "5eab0821c9732214e9b4bd46",
        "name": "Rota 2"
      },
      "operator": {
        "displayName": "Josué da Silva",
        "documentNumber": "12345667899",
        "license_plate": "ABC-1234",
        "phone": [
          "119999-0909"
        ]
      }
    }
  },
  "previous": null
}
```
</details>

### 4. Rota aceita pelo operador
Um objeto com o status `accepted` é enviado quando o operador aceita a rota a ele atribuída.

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
  "current": {
    "_id": "5eab08d4c9732214e9b4bd87",
    "entity": {
      "status": "accepted",
      "id": "5eab0839c9732214e9b4bd5f",
      "type": "job"
    },
    "eventType": "action",
    "date": "2020-04-30T17:20:20.639Z",
    "action": "accept",
    "values": {},
    "created": "2020-04-30T17:20:20.640Z",
    "__v": 0,
    "job": {
      "id": "5eab0839c9732214e9b4bd5f",
      "due_date": "2020-04-30T17:17:45.737Z",
      "routing": "5eab0397c9732214e9b4bc8e",
      "route": {
        "id": "5eab0821c9732214e9b4bd46",
        "name": "Rota 2"
      },
      "operator": {
        "displayName": "Josué da Silva",
        "documentNumber": "12345667899",
        "license_plate": "ABC-1234",
        "phone": [
          "119999-0909"
        ]
      }
    }
  },
  "previous": null
}
```
</details>

### 5. Início de rota
Um objeto com o status `on_route` é enviado quando o operador inicia a rota a ele atribuída.

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
  "current": {
    "_id": "5eab0965c9732214e9b4bdad",
    "entity": {
      "status": "on_route",
      "id": "5eab0839c9732214e9b4bd5f",
      "type": "job"
    },
    "eventType": "action",
    "date": "2020-04-30T17:22:45.281Z",
    "action": "start",
    "values": {},
    "created": "2020-04-30T17:22:45.282Z",
    "__v": 0,
    "job": {
      "id": "5eab0839c9732214e9b4bd5f",
      "due_date": "2020-04-30T17:17:45.737Z",
      "routing": "5eab0397c9732214e9b4bc8e",
      "route": {
        "id": "5eab0821c9732214e9b4bd46",
        "name": "Rota 2"
      },
      "operator": {
        "displayName": "Josué da Silva",
        "documentNumber": "12345667899",
        "license_plate": "ABC-1234",
        "phone": [
          "119999-0909"
        ]
      }
    }
  },
  "previous": null
}
```
</details>

### 6. Rota pausada
Um objeto com o status `on_break` é enviado quando o operador pausa uma rota.

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
  "current": {
    "_id": "5eab098ac9732214e9b4bdbb",
    "entity": {
      "status": "on_break",
      "id": "5eab0839c9732214e9b4bd5f",
      "type": "job"
    },
    "eventType": "action",
    "date": "2020-04-30T17:23:22.208Z",
    "action": "break",
    "values": {},
    "created": "2020-04-30T17:23:22.209Z",
    "__v": 0,
    "job": {
      "id": "5eab0839c9732214e9b4bd5f",
      "due_date": "2020-04-30T17:17:45.737Z",
      "routing": "5eab0397c9732214e9b4bc8e",
      "route": {
        "id": "5eab0821c9732214e9b4bd46",
        "name": "Rota 2"
      },
      "operator": {
        "displayName": "Josué da Silva",
        "documentNumber": "12345667899",
        "license_plate": "ABC-1234",
        "phone": [
          "119999-0909"
        ]
      }
    }
  },
  "previous": null
}
```
</details>

### 7. Finalização de rota
Um objeto com o status `completed` é enviado quando o operador conclui uma rota, com sucesso ou não.

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
  "current": {
    "_id": "5eab09bdc9732214e9b4bdcb",
    "entity": {
      "status": "completed",
      "id": "5eab0839c9732214e9b4bd5f",
      "type": "job"
    },
    "eventType": "action",
    "date": "2020-04-30T17:24:13.172Z",
    "action": "complete",
    "values": {},
    "created": "2020-04-30T17:24:13.173Z",
    "__v": 0,
    "job": {
      "id": "5eab0839c9732214e9b4bd5f",
      "due_date": "2020-04-30T17:17:45.737Z",
      "routing": "5eab0397c9732214e9b4bc8e",
      "route": {
        "id": "5eab0821c9732214e9b4bd46",
        "name": "Rota 2"
      },
      "operator": {
        "displayName": "Josué da Silva",
        "documentNumber": "12345667899",
        "license_plate": "ABC-1234",
        "phone": [
          "119999-0909"
        ]
      }
    }
  },
  "previous": null
}
```
</details>


***

## Eventos de serviço
Os eventos de serviço (task) são os eventos relacionados a cada serviço dentro de uma rota. Por "serviço" generalizamos o que pode ser realizado pelo motorista. Pode ser uma entrega, uma coleta ou um serviço propriamente dito. Os eventos de serviço são identificáveis através do campo: `{current.entity.type: "task"}`. No momento em que o operador inicia um serviço, por exemplo, é gerado um evento de task. Dentro da task, podemos ter diversos eventos, citados abaixo:

### 1. Criação do serviço
Ao atribuir a rota a um operador, a API da RoutEasy irá enviar individualmente um evento informando que o serviço foi criado e está em espera (status `on_hold`).

<details>
<summary> Ver objeto exemplo </summary>

```js
{
  "current": {
    "_id": "5f1f1fb99db11278e2a9e948",
    "entity": {
      "id": "5f1f1fa19db11278e2a9e842",
      "status": "on_hold",
      "type": "task"
    },
    "eventType": "action",
    "action": "create",
    "sender": "55f753f68b0eb0bd25abf98b",
    "user": "55f753f68b0eb0bd25abf98b",
    "values": {},
    "created": "2020-07-27T18:40:57.193Z",
    "date": "2020-07-27T18:40:57.193Z",
    "__v": 0,
    "tracking": "http://localhost:3000/tracking?hash=a1616e8bc6b85d6a13391f39748064e96505939acf5660cc1ecdf04bab0b5433f7ce33e17d0a61822ef7ca2f0b46cac8434d063184eeeeecee5213e8f12efada5f880c5f3fe435a567353c714100ef17",
    "status": "on_hold",
    "services": [
      {
        "name": "GRACIANI & PAULINO LTDA - ME",
        "code": "ABC0000005",
        "invoice_number": "728332",
        "order_number": "728332",
        "shipment_number": null,
        "email": "essetambemtem@email.com",
        "phone": "11910203040"
      },
      {
        "name": "OTORRINODEMAIS OTORRINOLARINGOLOGIA LTDA - ME",
        "code": "ABC0000005",
        "invoice_number": "728332",
        "order_number": "728332",
        "shipment_number": null,
        "email": "essetambemtem@email.com",
        "phone": "11910203040"
      }
    ],
    "job": {
      "id": "5f1f1fb89db11278e2a9e935",
      "due_date": 1595844000000,
      "routing": "5f1f1fa19db11278e2a9e811",
      "route": {
        "id": "5f1f1fa59db11278e2a9e8d8",
        "name": "Rota 1"
      },
      "operator": {
        "displayName": "Tyler Durden",
        "documentNumber": "1154845444884",
        "license_plate": "FIG1557",
        "phone": [
          "(11) 99241-1224"
        ]
      }
    }
  },
  "previous": null
}
```
</details>

### 2. Inicialização do serviço
Objeto com status `on_route` é enviado quando o operador iniciar o serviço.

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
  "current": {
    "_id": "5eab09eac9732214e9b4bddd",
    "entity": {
      "status": "on_route",
      "id": "5eaae657c9732214e9b4b89b",
      "type": "task"
    },
    "eventType": "action",
    "date": "2020-04-30T17:24:58.126Z",
    "action": "start",
    "sender": "5e5d5430cbfb7d851c23d2be",
    "user": "5e5d5430cbfb7d851c23d2be",
    "values": {},
    "created": "2020-04-30T17:24:58.127Z",
    "__v": 0,
    "tracking": "http://localhost:3000/tracking?hash=7f97ba1e170600b2f174ad1bf40d22755a40cf0bc9982d90f912668a2cb171f6e631d6c9195b157eac556b49a02cd4bd965e3dc4a810f104ad8a0324af05731e63b8dce1f494208e5c7e65efd6a4dc55",
    "status": "on_route",
    "services": [{
      "id": "5eaae65dc9732214e9b4b8a5",
      "name": "Cliente 2",
      "invoice_number": "41140502834982004563550010000084111000132248",
      "order_number": "4456521",
      "shipment_number": "0000566"
    }],
    "job": {
      "id": "5eaae67cc9732214e9b4b8b2",
      "due_date": "2020-04-30T14:53:48.323Z",
      "routing": "5eaae657c9732214e9b4b891",
      "route": {
        "id": "5eaae65dc9732214e9b4b8a2",
        "name": "Rota 1"
      },
      "operator": {
        "displayName": "Josué da Silva",
        "documentNumber": "12345667899",
        "license_plate": "ABC-1234",
        "phone": [
          "119999-0909"
        ]
      }
    }
  },
  "previous": null
}
```
</details>

### 3. Check-in realizado no cliente
Um objeto com status `arrived` é enviado quando o operador realizar o check-in no cliente.

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
    "current": {
        "_id": "5c63132e99c38427c2978c13",
        "entity": {
            "status": "arrived",
            "id": "5c61e41c73921910e1a2680f",
            "type": "task"
        },
        "eventType": "action",
        "date": "2019-02-12T18:40:46.387Z",
        "action": "check_in",
        "sender": "5c13a98060b63e7fa39d3238",
        "user": "5b23d1d2614e781179e54c7e",
        "values": {
            "lat": -23.6179656,
            "lng": -46.6378011,
            "device": "39895e3dd0d49dc5"
        },
        "created": "2019-02-12T18:40:46.235Z",
        "__v": 0,
        "tracking": "http://localhost:3000/tracking?hash=9976d5ab2db8744fa6c459c8b635c5381180525d88abc1e7d77c3b950b158337351b26e4f407ff4214aa23a0f0d64ee9f041f42feb85fd2e69ad2a08c065bc5b274eebdb05143ab11dfce03c63df46b4",
        "status": "arrived",
        "services": [{
            "id": "5c61e43873921910e1a26921",
            "code": "19337462000127",
            "name": "SUPERMERCADO NOVA ESPERANCA LTDA ME LTDA",
            "invoice_number": "41140502834982004563550010000084111000132252",
            "order_number": "44070",
            "shipment_number": "0000566"
        }],
        "job": {
            "id": "5eaae67cc9732214e9b4b8b2",
            "due_date": "2020-04-30T14:53:48.323Z",
            "routing": "5eaae657c9732214e9b4b891",
            "route": {
                "id": "5eaae65dc9732214e9b4b8a2",
                "name": "Rota 1"
            },
        "operator": {
            "displayName": "Josué da Silva",
            "documentNumber": "12345667899",
            "license_plate": "ABC-1234",
            "phone": [
            "119999-0909"
            ]
         }
        }
    },
    "previous": null
}
```
</details>

### 4. Operador em serviço
Um objeto com o status `servicing` é enviado quando o operador inicia o serviço, seja ele a descarga do veículo, realização da entrega, retirada de objeto, etc.

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
    "current": {
        "_id": "5c63133b99c38427c2978c18",
        "entity": {
            "status": "servicing",
            "id": "5c61e41c73921910e1a2680f",
            "type": "task"
        },
        "eventType": "action",
        "date": "2019-02-12T18:40:59.542Z",
        "action": "start_service",
        "sender": "5c13a98060b63e7fa39d3238",
        "user": "5b23d1d2614e781179e54c7e",
        "values": {
            "lat": -23.6179656,
            "lng": -46.6378011,
            "device": "39895e3dd0d49dc5"
        },
        "created": "2019-02-12T18:40:59.751Z",
        "__v": 0,
        "tracking": "http://localhost:3000/tracking?hash=9976d5ab2db8744fa6c459c8b635c5381180525d88abc1e7d77c3b950b158337351b26e4f407ff4214aa23a0f0d64ee9f041f42feb85fd2e69ad2a08c065bc5b274eebdb05143ab11dfce03c63df46b4",
        "status": "servicing",
        "services": [{
            "id": "5c61e43873921910e1a26921",
            "code": "19337462000127",
            "name": "SUPERMERCADO NOVA ESPERANCA LTDA ME LTDA",
            "invoice_number": "41140502834982004563550010000084111000132252",
            "order_number": "44070",
            "shipment_number": "0000566"
        }],
       "job": {
            "id": "5eaae67cc9732214e9b4b8b2",
            "due_date": "2020-04-30T14:53:48.323Z",
            "routing": "5eaae657c9732214e9b4b891",
            "route": {
                "id": "5eaae65dc9732214e9b4b8a2",
                "name": "Rota 1"
            },
        "operator": {
            "displayName": "Josué da Silva",
            "documentNumber": "12345667899",
            "license_plate": "ABC-1234",
            "phone": [
            "119999-0909"
            ]
         }
        }
    },
    "previous": null
}
```
</details>

### 5. Finalização de serviço
Um objeto com status `completed` é enviado quando o operador der baixa no aplicativo como Serviço Completo (com sucesso ou não).
Abaixo podemos observar um evento de serviço completo com **sucesso**. Os anexos (assinatura e foto de comprovação da entrega) podem ser obtidos no campo de metadata `values`.


#### Finalização com sucesso
<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
    "current": {
        "_id": "5c6313f299c38427c2978c35",
        "entity": {
            "status": "completed",
            "id": "5c61e41c73921910e1a2680f",
            "type": "task"
        },
        "eventType": "action",
        "date": "2019-02-12T18:44:01.391Z",
        "action": "complete",
        "sender": "5c13a98060b63e7fa39d3238",
        "user": "5b23d1d2614e781179e54c7e",
        "values": {
            "occurrence_code": {
                "_id": "5c6313f299c38427c2978c40",
                "key": "occurrence_code",
                "value": "S01",
                "label": "Código de Ocorrência",
                "type": "info"
            },
            "completion_type": "success",
            "description": {
                "_id": "5c6313f299c38427c2978c3e",
                "key": "description",
                "value": "Entrega efetuada.",
                "label": "Descrição",
                "type": "info"
            },
            "comments": {
                "_id": "5c6313f299c38427c2978c3d",
                "key": "comments",
                "value": "Segue anexo comprovação de entrega",
                "label": "Comentário",
                "type": "info"
            },
            "name": {
                "_id": "5c6313f299c38427c2978c3c",
                "key": "name",
                "value": "Hermanoteu da Pentescopeia",
                "label": "Nome",
                "type": "info"
            },
            "document": {
                "_id": "5c6313f299c38427c2978c3b",
                "key": "document",
                "value": "4563744563",
                "label": "Documento",
                "type": "info"
            },
            "file_signature": {
                "_id": "5c6313f299c38427c2978c3a",
                "key": "file_signature",
                "value": [
                    "https://app-routeasy.s3.amazonaws.com/test/job_confirmation/5c6313f299c38427c2978c35_file_signature_1"
                ],
                "label": "Assinatura",
                "type": "attachment"
            },
            "file_photo": {
                "_id": "5c6313f299c38427c2978c39",
                "key": "file_photo",
                "value": [
                    "https://app-routeasy.s3.amazonaws.com/test/job_confirmation/5c6313f299c38427c2978c35_file_photo_1"
                ],
                "label": "Foto",
                "type": "attachment"
            },
            "lat": -23.617981,
            "lng": -46.6378466,
            "device": "39895e3dd0d49dc5"
        },
        "created": "2019-02-12T18:44:02.547Z",
        "__v": 0,
        "tracking": "http://localhost:3000/tracking?hash=9976d5ab2db8744fa6c459c8b635c5381180525d88abc1e7d77c3b950b158337351b26e4f407ff4214aa23a0f0d64ee9f041f42feb85fd2e69ad2a08c065bc5b274eebdb05143ab11dfce03c63df46b4",
        "status": "completed",
        "services": [{
            "id": "5c61e43873921910e1a26921",
            "code": "19337462000127",
            "name": "SUPERMERCADO NOVA ESPERANCA LTDA ME LTDA",
            "invoice_number": "41140502834982004563550010000084111000132252",
            "order_number": "44070",
            "shipment_number": "0000566"
        }],
        "job": {
            "id": "5eaae67cc9732214e9b4b8b2",
            "due_date": "2020-04-30T14:53:48.323Z",
            "routing": "5eaae657c9732214e9b4b891",
            "route": {
                "id": "5eaae65dc9732214e9b4b8a2",
                "name": "Rota 1"
            },
        "operator": {
            "displayName": "Josué da Silva",
            "documentNumber": "12345667899",
            "license_plate": "ABC-1234",
            "phone": [
            "119999-0909"
            ]
         }
        }
    },
    "previous": null
}
```
</details>

#### Finalização com falha
Quando ocorre uma falha ao executar um serviço, seja por destinatário ausente, objeto errado, etc, o evento de serviço vem com `completion_type: failure`, como pode ser visto no objeto de exemplo abaixo.

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
    "current": {
        "_id": "5c6323442fd2be2e3b1e535e",
        "entity": {
            "status": "completed",
            "id": "5c61e41c73921910e1a2680f",
            "type": "task"
        },
        "eventType": "action",
        "date": "2019-02-12T19:49:23.105Z",
        "action": "complete",
        "sender": "5c13a98060b63e7fa39d3238",
        "user": "5b23d1d2614e781179e54c7e",
        "values": {
            "occurrence_code": {
                "_id": "5c6323442fd2be2e3b1e5369",
                "key": "occurrence_code",
                "value": "F02",
                "label": "Código de Ocorrência",
                "type": "info"
            },
            "completion_type": "failure",
            "description": {
                "_id": "5c6323442fd2be2e3b1e5367",
                "key": "description",
                "value": "Produto avariado.",
                "label": "Descrição",
                "type": "info"
            },
            "comments": {
                "_id": "5c6323442fd2be2e3b1e5366",
                "key": "comments",
                "value": "Minha latinha de Coca veio vazia",
                "label": "Comentário",
                "type": "info"
            },
            "name": {
                "_id": "5c6323442fd2be2e3b1e5365",
                "key": "name",
                "value": "Hermanoteu da Pentescopeia ",
                "label": "Nome",
                "type": "info"
            },
            "document": {
                "_id": "5c6323442fd2be2e3b1e5364",
                "key": "document",
                "value": "55566885666",
                "label": "Documento",
                "type": "info"
            },
            "file_signature": {
                "_id": "5c6323442fd2be2e3b1e5363",
                "key": "file_signature",
                "value": [
                    "https://app-routeasy.s3.amazonaws.com/test/job_confirmation/5c6323442fd2be2e3b1e535e_file_signature_1"
                ],
                "label": "Assinatura",
                "type": "attachment"
            },
            "file_photo": {
                "_id": "5c6323442fd2be2e3b1e5362",
                "key": "file_photo",
                "value": [
                    "https://app-routeasy.s3.amazonaws.com/test/job_confirmation/5c6323442fd2be2e3b1e535e_file_photo_1"
                ],
                "label": "Foto",
                "type": "attachment"
            },
            "lat": -23.6179746,
            "lng": -46.6378697,
            "device": "39895e3dd0d49dc5"
        },
        "created": "2019-02-12T19:49:24.708Z",
        "__v": 0,
        "tracking": "http://localhost:3000/tracking?hash=9976d5ab2db8744fa6c459c8b635c5381180525d88abc1e7d77c3b950b158337351b26e4f407ff4214aa23a0f0d64ee9f041f42feb85fd2e69ad2a08c065bc5b274eebdb05143ab11dfce03c63df46b4",
        "status": "completed",
        "services": [{
            "id": "5c61e43873921910e1a26921",
            "code": "19337462000127",
            "name": "SUPERMERCADO NOVA ESPERANCA LTDA ME LTDA",
            "invoice_number": "41140502834982004563550010000084111000132252",
            "order_number": "44070",
            "shipment_number": "0000566"
        }],
        "job": {
            "id": "5eaae67cc9732214e9b4b8b2",
            "due_date": "2020-04-30T14:53:48.323Z",
            "routing": "5eaae657c9732214e9b4b891",
            "route": {
                "id": "5eaae65dc9732214e9b4b8a2",
                "name": "Rota 1"
            },
        "operator": {
            "displayName": "Josué da Silva",
            "documentNumber": "12345667899",
            "license_plate": "ABC-1234",
            "phone": [
            "119999-0909"
            ]
         }
        }
    },
    "previous": null
}
```
</details>


## Eventos de serviços consolidados
Os eventos de serviços consolidados (`{current.entity.type: "service"}`) são enviados quando há mais de um cliente em um mesmo endereço e configuração de consolidação de serviços está ativa. Se tratando de um serviço consolidado (por exemplo, 3 serviços em um mesmo endereço), a API irá disparar os eventos na seguinte ordem:
- *Início de rota* para todos os serviços (tipo `task`)
- *Check-in* no cliente para todos os serviços (tipo `task`)
- *Em serviço* para todos os serviços (tipo `task`)
- *Serviço finalizado* individualmente para o primeiro cliente finalizado (tipo `service`)
- *Serviço finalizado* individualmente para o segundo cliente finalizado (tipo `service`)
- *Serviço finalizado* individualmente para o terceiro cliente finalizado (tipo `service`)
- *Serviço finalizado* para todos os clientes deste endereço (tipo `task`)

Nas finalizações de serviço individuais, o array de `services` conterá apenas um serviço, que é referente ao cliente que o operador está finalizando.

Abaixo segue um exemplo de uma finalização de serviço de um cliente consolidado (tipo `service`):

<details>
  <summary> Ver objeto exemplo  </summary>

```js
{
  "current": {
    "_id": "5ebf0494cfcab7498f752d1d",
    "entity": {
      "status": "completed",
      "id": "5eb472dc41c591195a8db609",
      "type": "service"
    },
    "eventType": "action",
    "date": "2020-05-15T21:07:26.268Z",
    "action": "complete",
    "sender": "5ebb163e2d55986e21ad0732",
    "user": "5e8233b4c4da01e4666d94a7",
    "values": {
      "occurrence_code": {
        "_id": "5ebf0494cfcab7498f752d24",
        "key": "occurrence_code",
        "value": "0101",
        "label": "Código de Ocorrência",
        "type": "info"
      },
      "completion_type": "success",
      "description": {
        "_id": "5ebf0494cfcab7498f752d22",
        "key": "description",
        "value": "Teste",
        "label": "Descrição",
        "type": "info"
      },
      "name": {
        "_id": "5ebf0494cfcab7498f752d21",
        "key": "name",
        "value": "Icuci",
        "label": "Nome",
        "type": "info"
      },
      "document": {
        "_id": "5ebf0494cfcab7498f752d20",
        "key": "document",
        "value": "Vc c",
        "label": "Documento",
        "type": "info"
      },
      "file_signature": {
        "_id": "5ebf0494cfcab7498f752d1f",
        "key": "file_signature",
        "value": [],
        "label": "Assinatura",
        "type": "attachment"
      },
      "file_photo": {
        "_id": "5ebf0494cfcab7498f752d1e",
        "key": "file_photo",
        "value": [],
        "label": "Foto",
        "type": "attachment"
      }
    },
    "created": "2020-05-15T21:07:32.083Z",
    "__v": 0,
    "tracking": "http://localhost:3000/tracking?hash=c206efe5089f929f89a9feab0261cfce2891ee122482754b2fade224d494af9fa088b18339504fc81236b23d28d6561a02e8c5d3c3822a47197746dfe30e70235e04b597cb6c19dc79d483cb724b4519",
    "services": [
      {
        "name": "Cliente 4",
        "code": "040405",
        "invoice_number": "NF0404124",
        "order_number": "ORDER 341",
        "shipment_number": "RM 120"
      }
    ],
    "job": {
      "id": "5eb4765a41c591195a8db621",
      "due_date": "2020-05-07T20:58:02.327Z",
      "routing": "5eb472dc41c591195a8db5f4",
      "route": {
        "id": "5eb472de41c591195a8db611",
        "name": "Rota 1"
      },
      "operator": {
        "displayName": "Adilson José",
        "documentNumber": "121321232",
        "license_plate": "AFD1561",
        "phone": [
          "(11) 95067-3027"
        ]
      }
    }
  },
  "previous": null
}
```
</details>

## Schema dos eventos de serviços (tipo task e service)
| **Campo**                       |**Tipo**| **Descrição**                                                                               |
|---------------------------------|--------|---------------------------------------------------------------------------------------------|
| current                            | Object | Todas as informações recebidas neste tipo de requisição estarão dentro do objeto current |
| current._id                        | String | ID do evento                                                                             |
| current.created                    | String | Data em que o evento foi gravado no banco de dados [1]                                   |
| current.date                       | String | Data em que o evento realizado pelo operador [1]                                         |
| current.action                     | String | Ação executada (start/check_in/start_service/complete)                                   |
| current.tracking                   | String | URL de monitoramento para o cliente final                                                |
| current.status                     | String | Status da execução deste serviço [2]                                                     |
| current.values                     | Object | Campo de metadata [3]                                                                    |
| current.services                   | Array  | Array com os dados dos clientes (dados enviados previamente no delivery group)           |
| current.services.code              | String | Código do cliente                                                                        |
| current.services.name              | String | Nome do cliente                                                                          |
| current.services.invoice_number    | String | Número da nota fiscal                                                                    |
| current.services.order_number      | String | Número do pedido                                                                         |
| current.services.shipment_number   | String | Número da remessa                                                                        |
| current.job                        | Object | Contém os dados de contato do operador e informações da rota                             |
| current.job.id                     | String | Id do Job                                                                                |
| current.job.due_date               | String | Data final de entrega                                                                    |
| current.job.routing                | String | Id da rota                                                                               |
| current.job.route                  | Object | Contém dados da rota                                                                     |
| current.job.route.id               | String | Id da rota                                                                               |
| current.job.route.name             | String | Nome da rota                                                                             |
| current.job.operador               | Object | Dados do operador                                                                        |
| current.job.operador.displayName   | String | Nome do operador                                                                         |
| current.job.operador.documentNumber| String | Documento do operador                                                                    |
| current.job.operador.license_plate | String | Placa do veículo do operador                                                             |
| current.job.operador.phone         | Array | Telefone(s) o do operador                                                                 |

[1]: Não necessariamente a data em que o evento foi criado é a mesma em que o evento foi enviado. O evento pode ser criado pelo operador às 12:06, mas não enviado por falta de sinal. Ao retomar o sinal, às 12:22 por exemplo, o evento será disparado e o horário armazenado no campo _created_.


### Os status dos serviços podem ser:

| **Campo**     | **Descrição**               |
|-----------|---------------------------------|
| on_route  | Em trânsito para o cliente      |
| arrived   | No local da execução do serviço |
| servicing | Serviço em execução             |
| completed | Serviço finalizado              |

### Informações que podem ser comunicadas em cada evento
Diversas informações podem ser enviadas junto com os eventos comunicados pelo motorista. Essas informações serão apresentados no objeto ``{values}`` e possuem as propriedades: key, value, label e type.


| **Key**           | **Descrição**                                                                                                                  |
|-----------------|----------------------------------------------------------------------------------------------------------------------------|
| occurrence_code | Código da ocorrência. Dentro deste objeto estarão as informações a respeito da ocorrência que foi registrada pelo operador |
| completion_type | Aqui podemos ver se o evento de “completed” foi completo com sucesso ou não. Os valores são success ou failure             |
| description     | Descrição da ocorrência                                                                                                    |
| comments        | Comentários do operador ao finalizar o serviço                                                                             |
| name            | Nome do cliente que atendeu o operador                                                                                     |
| document        | Documento do cliente que atendeu o operador                                                                                |
| file_signature  | Arquivo de assinatura digital. O value deste campo é um array que pode receber múltiplas imagens (em base 64)              |
| file_photo      | Arquivo de foto coletada pelo operador. O value deste campo e um array que pode receber múltiplas imagens (em base 64)     |
| lat             | Latitude do momento do disparo do evento                                                                                   |
| lng             | Longitude do momento do disparo do evento                                                                                  |
| device          | ID do dispositivo usado pelo operador                                                                                      |

Dúvidas? Entre em contato com william.kennedy@routeasy.com.br.