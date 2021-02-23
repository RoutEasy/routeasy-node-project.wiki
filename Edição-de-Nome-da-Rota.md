Para editar o nome de uma rota ou de múltiplas rotas, basta enviar uma requisição do tipo `POST` para o endpoint abaixo:

`https://company.routeasy.com.br/versions/{{versionId}}/routeName?member={{memberId}}&api_key={{api_key}}`

### Query Parameters

| Campo           | Descrição                                             |
|-----------------|-------------------------------------------------------|
| `versionId`     | ID da versão da roteirização                          |
| `member`        | O membro da organização que está fazendo a requisição |
| `api_key`       | Chave de autenticação na RoutEasy (API Key)           |


### Body

| Campo           | Descrição                                             |
|-----------------|-------------------------------------------------------|
| `newRouteNames` | Array com as informações para realizar a atualização  |
| `idx`           | ID da rota que deseja alterar o nome                  |
| `name`          | Novo nome da rota                                     |

Todos os IDs estão disponíveis dentro da plataforma.

### Exemplo:
`https://company.routeasy.com.br/versions/60s545b6as45as41b017cd43e0/routeName?member=5f2055s5sd5243fbb92b5&api_key={{api_key}}`

Body:
- Única rota
```
{
   "newRouteNames": [
      {"idx":"42074b5cb67a74ab54bcb67a7","name":"Rota 10"}
   ]
}
```

- Múltiplas rotas
```
{
   "newRouteNames": [
      {"idx":"42074b5cb67a74ab54bcb67a7","name":"Rota 10"},
      {"idx":"cb67a742074b5cb67a74ab55d","name":"Rota 11"},
      {"idx":"9e6799494e7c19e67998ca3fd","name":"Rota 12"}
   ]
}
```