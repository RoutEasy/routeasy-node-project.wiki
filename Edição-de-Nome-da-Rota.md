Para editar o nome da rota, basta enviar uma requisição do tipo POST para o endpoint abaixo:

https://company.routeasy.com.br/versions/{{versionId}}/routeName?idx={{routeId}}&member={{memberId}}&name={{Nome+%20+desejado}}&api_key={{api_key}}

| Campo     | Valor                                                 |
|-----------|-------------------------------------------------------|
| `versionId` | ID da versão da roteirização                          |
| `idx`       | ID da rota que deseja alterar o nome                  |
| `member`    | O membro da organização que está fazendo a requisição |
| `name`      | Novo nome da rota                                     |

Todos os IDs estão disponíveis dentro da plataforma.

### Exemplo:
https://company.routeasy.com.br/versions/60s545b6as45as41b017cd43e0/routeName?idx=60099b6as45as41b017c1a2s152&member=5f2055s5sd5243fbb92b5&name=Nome+%20+desejado