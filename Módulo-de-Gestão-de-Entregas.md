O Módulo de Gestão de Entregas da RoutEasy é essencial para manter a operação logística 100% sob controle. E com a integração entre sistemas, fica ainda mais fluido o acompanhamento do trajeto das rotas planejadas, permitindo que o cliente possa saber os status de cada entrega a partir de seu próprio sistema.

O trabalho com eventos que o APP da RoutEasy faz, basicamente funciona da seguinte maneira: o motorista vai dar baixa em cada entrega a partir do momento da execução, e quando ele disparar o evento de Iniciar Rota (por exemplo), a requisição vai para os servidores da RoutEasy que o processam, armazenam no banco de dados e logo após faz as verificações de integrações. Quando ele encontra alguma associado à conta, ele monta os objetos que podem ser vistos logo abaixo e o enviam para um endpoint específico. Este endpoint é o cliente quem fornece.

Para cadastrar um endpoint para receber os eventos do APP, acesse o menu de Configurações na aba API e Integrações e cadastre seu endereço na seção Endpoint para a envio de eventos (baixas realizadas pelos motoristas), com o tipo RoutEasy.

> _PS: este exemplo foi montado em ambiente de desenvolvimento, portanto além dos ids não serem reais, os lugares onde estão http://localhost:3000 serão substituídos por https://app.routeasy.com.br em ambiente de produção e http://qa-app.routeasy.com.br em ambiente de QA._

## Eventos do tipo Job {current.entity.type: "job"}


Os objetos para os eventos do tipo Job são:

### 1. Rota criada para o operador 
Objeto com status `on_hold` é enviado quando o Analista cria a rota ao operador.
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

### 2. Vinculada a rota ao operador
Objeto com status `assigned` enviado quando o Analista atribuí a rota ao operador.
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

### 3. Envia a rota ao operador
Objeto com status `sent` enviado quando o Analista envia a rota ao operador.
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

### 4. Operador aceitou a rota
Objeto com status `accepted` enviado quando o Operador aceita a rota.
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

### 5. Operador iniciou a rota
Objeto com status `on_route` enviado quando o Operador iniciou a rota.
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

### 6. Operador pausou a rota
Objeto com status `on_break` enviado quando o Operador pausou a rota.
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

### 7. Operador finalizou a rota
Objeto com status `completed` enviado quando o Operador concluiu a rota.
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

## Eventos do tipo Task {current.entity.type: "task"}

### 1. Operador iniciou a rota
Objeto com status `on_route` é enviado quando o operador iniciar a rota.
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
    "service": {
      "id": "5eaae65dc9732214e9b4b8a5",
      "name": "Cliente 2",
      "invoice_number": null,
      "order_number": null,
      "shipment_number": null
    },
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

### 2. Operador realizou check-in no cliente
Objeto com status `arrived` é enviado quando o operador realizar o check-in no cliente. 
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
        "service": {
            "id": "5c61e43873921910e1a26921",
            "code": "19337462000127",
            "name": "SUPERMERCADO NOVA ESPERANCA LTDA ME LTDA",
            "invoice_number": "41140502834982004563550010000084111000132252",
            "order_number": "44070",
            "shipment_number": null
        },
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

### 3. Operador em serviço
Objeto com status `servicing` é enviado quando o operador inicia o serviço, seja ele a descarga do veículo, realização da entrega, retirada de objeto, etc.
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
        "service": {
            "id": "5c61e43873921910e1a26921",
            "code": "19337462000127",
            "name": "SUPERMERCADO NOVA ESPERANCA LTDA ME LTDA",
            "invoice_number": "41140502834982004563550010000084111000132252",
            "order_number": "44070",
            "shipment_number": null
        },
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

### 4.1. Operador finalizou serviço
Objeto com status `completed` é enviado quando o operador irá dar baixa no aplicativo como Serviço Completo - com sucesso ou não -
Abaixo podemos observar um evento de serviço completo com **sucesso**. Os anexos (assinatura e foto de comprovação da entrega) podem ser obtidos no campo de metadata `values`.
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
        "service": {
            "id": "5c61e43873921910e1a26921",
            "code": "19337462000127",
            "name": "SUPERMERCADO NOVA ESPERANCA LTDA ME LTDA",
            "invoice_number": "41140502834982004563550010000084111000132252",
            "order_number": "44070",
            "shipment_number": null
        }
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

### 4.2. Operador finalizou o serviço, porém com falhas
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
        "service": {
            "id": "5c61e43873921910e1a26921",
            "code": "19337462000127",
            "name": "SUPERMERCADO NOVA ESPERANCA LTDA ME LTDA",
            "invoice_number": "41140502834982004563550010000084111000132252",
            "order_number": "44070",
            "shipment_number": null
        },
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

## Schema dos eventos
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
| current.service                    | Object | Objeto com os dados do cliente (dados enviados previamente no delivery group)            |
| current.service.id                 | String | ID do cliente                                                                            |
| current.service.code               | String | Código do cliente                                                                        |
| current.service.name               | String | Nome do cliente                                                                          |
| current.service.invoice_number     | String | Número da nota fiscal                                                                    |
| current.service.order_number       | String | Número do pedido                                                                         |
| current.service.shipment_number    | String | Número da remessa                                                                        |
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
|----------------------------------------------------------------------------------------------------------------------------------------|

[1]: Não necessariamente a data em que o evento foi criado é a mesma em que o evento foi enviado. O evento pode ser criado pelo operador às 12:06, mas não enviado por falta de sinal. Ao retomar o sinal, às 12:22 por exemplo, o evento será disparado e o horário armazenado no campo _created_.

[2]: Os status dos Jobs podem ser:

| **Campo** | **Descrição**                    |
|-----------|----------------------------------|
| create    | Rota criada                      |
| assigned  | Rota vinculado ao operado        |
| sent      | Rota enviada ao operador         |
| accepted  | Rota aceita pelo operador        |
| on_route  | Operador na rota                 |
| on_break  | Operador pausou                  |
| completed | Operador finalizou               |


[3]: Os status dos serviços podem ser:

| **Campo**     | **Descrição**               |
|-----------|---------------------------------|
| on_route  | Em trânsito para o cliente      |
| arrived   | No local da execução do serviço |
| servicing | Serviço em execução             |
| completed | Serviço finalizado              |


[4]: Os metadados enviados pelo operador são informações a respeito do serviço sem um schema definido. Dentro do values existem objetos com informações, e quase todos eles possuem as mesmas propriedades: key, value, label e type.

| **Campo**           | **Descrição**                                                                                                                  |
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