O Módulo de Gestão de Entregas da RoutEasy é essencial para manter a operação logística 100% sob controle. E com a integração entre sistemas, fica ainda mais fluido o acompanhamento do trajeto das rotas planejadas, permitindo que o cliente possa saber os status de cada entrega a partir de seu próprio sistema.

O trabalho com eventos que o APP da RoutEasy faz, basicamente funciona da seguinte maneira: o motorista vai dar baixa em cada entrega a partir do momento da execução, e quando ele disparar o evento de Iniciar Rota (por exemplo), a requisição vai para os servidores da RoutEasy que o processam, armazenam no banco de dados e logo após faz as verificações de integrações. Quando ele encontra alguma associado à conta, ele monta os objetos que podem ser vistos logo abaixo e o enviam para um endpoint específico. Este endpoint é o cliente quem fornece.

Até o momento, não há a possibilidade de cadastrar o endpoint para receber os eventos de atualização do motorista a partir da plataforma. Para se fazer possível esta integração, o cliente deve ter um plano Enterprise e entrar em contato com William Kennedy (william.kennedy@routeasy.com.br) para enviar o endpoint de recebimento dos eventos.

> _PS: este exemplo foi montado em ambiente de desenvolvimento, portanto além dos ids não serem reais, os lugares onde estão http://localhost:3000 serão substituídos por https://app.routeasy.com.br em ambiente de produção e http://qa-app.routeasy.com.br em ambiente de QA._

### 1. Rota Iniciada
Quando o motorista executar o evento de início de rota, a RoutEasy irá disparar este evento:
```js
{
    "current": {
        "_id": "5c63131f99c38427c2978c0c",
        "entity": {
            "status": "on_route",
            "id": "5c61e41c73921910e1a2680f",
            "type": "task"
        },
        "eventType": "action",
        "date": "2019-02-12T18:40:26.977Z",
        "action": "start",
        "sender": "5c13a98060b63e7fa39d3238",
        "user": "5b23d1d2614e781179e54c7e",
        "values": {
            "device": "39895e3dd0d49dc5"
        },
        "created": "2019-02-12T18:40:31.644Z",
        "__v": 0,
        "tracking": "http://localhost:3000/tracking?hash=9976d5ab2db8744fa6c459c8b635c5381180525d88abc1e7d77c3b950b158337351b26e4f407ff4214aa23a0f0d64ee9f041f42feb85fd2e69ad2a08c065bc5b274eebdb05143ab11dfce03c63df46b4",
        "status": "on_route",
        "service": {
            "id": "5c61e43873921910e1a26921",
            "code": "19337462000127",
            "name": "SUPERMERCADO NOVA ESPERANCA LTDA ME LTDA",
            "invoice_number": "41140502834982004563550010000084111000132252",
            "order_number": "44070",
            "shipment_number": null
        }
    },
    "previous": null
}
```

### 2. Check-in no Cliente
Evento enviado pela RoutEasy quando o motorista realizar o check-in no cliente. O campo `values` contém os dados de geolocalização do motorista no momento do disparo do evento.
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
        }
    },
    "previous": null
}
```

### 3. Em Serviço
Evento enviado pela RoutEasy quando o motorista inicia o serviço, seja ele a descarga do veículo, realização da entrega, retirada de objeto, etc. O campo `values` contém os dados de geolocalização do motorista no momento do disparo do evento.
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
        }
    },
    "previous": null
}
```

### 4.1. Serviço Completo
Ao finalizar, o operador irá dar baixa no aplicativo como Serviço Completo - com sucesso ou não -. Abaixo podemos observar um evento de serviço completo com **sucesso**. Os anexos (assinatura e foto de comprovação da entrega) podem ser obtidos no campo de metadata `values`:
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
    },
    "previous": null
}
```

### 4.2. Serviço Finalizado com Falha
Quando ocorre uma falha ao executar um serviço, seja por destinatário ausente, objeto errado, etc, o evento de serviço vem com `completion_type: failure`, como pode ser visto no objeto de exemplo abaixo:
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
        }
    },
    "previous": null
}
```

## Schema dos eventos
| **Campo**                           | **Tipo**   | **Descrição**                                                                                |
|---------------------------------|--------|------------------------------------------------------------------------------------------|
| current                         | Object | Todas as informações recebidas neste tipo de requisição estarão dentro do objeto current |
| current._id                     | String | ID do evento                                                                             |
| current.created                 | String | Data em que o evento foi gravado no banco de dados [1]                                   |
| current.date                    | String | Data em que o evento realizado pelo operador [1]                                         |
| current.action                  | String | Ação executada (start/check_in/start_service/complete)                                   |
| current.tracking                | String | URL de monitoramento para o cliente final                                                |
| current.status                  | String | Status da execução deste serviço [2]                                                     |
| current.values                  | Object | Campo de metadata [3]                                                                    |
| current.service                 | Object | Objeto com os dados do cliente (dados enviados previamente no delivery group)            |
| current.service.id              | String | ID do cliente                                                                            |
| current.service.code            | String | Código do cliente                                                                        |
| current.service.name            | String | Nome do cliente                                                                          |
| current.service.invoice_number  | String | Número da nota fiscal                                                                    |
| current.service.order_number    | String | Número do pedido                                                                         |
| current.service.shipment_number | String | Número da remessa                                                                        |

[1]: Não necessariamente a data em que o evento foi criado é a mesma em que o evento foi enviado. O evento pode ser criado pelo operador às 12:06, mas não enviado por falta de sinal. Ao retomar o sinal, às 12:22 por exemplo, o evento será disparado e o horário armazenado no campo _created_.

[2]: Os status dos serviços podem ser:

| **Campo**     | **Descrição**               |
|-----------|---------------------------------|
| on_route  | Em trânsito para o cliente      |
| arrived   | No local da execução do serviço |
| servicing | Serviço em execução             |
| completed | Serviço finalizado              |

[3]: Os metadados enviados pelo operador são informações a respeito do serviço sem um schema definido. Dentro do values existem objetos com informações, e quase todos eles possuem as mesmas propriedades: key, value, label e type.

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