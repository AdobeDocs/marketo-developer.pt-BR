---
title: Modelos de email
feature: REST API
description: Use a API REST do Marketo Asset para recuperar modelos de email, gerenciar o conteúdo e o estado de aprovação e inspecionar dependências.
exl-id: 50bb0047-d6ea-4c94-a900-18c37b17a147
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 741b289cb5f7ee7fb3d3fe73730b56b86cd0d955
workflow-type: tm+mt
source-wordcount: '1435'
ht-degree: 7%
---
# Modelos de email

Os modelos de email definem a estrutura e o layout reutilizável usados ao criar emails.

Consulte a [referência de ponto de extremidade de modelo de email](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New)) para obter o esquema completo da API.

Os modelos de email criados com o novo designer de email aparecem nas respostas do ponto de extremidade do modelo de email v1, como [Obter Modelos de Email](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailTemplatesUsingGET) (`GET /rest/asset/v1/emailTemplates.json`). Alguns campos são nulos ou incompletos. Para obter detalhes completos sobre o ativo, use os endpoints neste artigo. Para listar modelos de email, use o [ponto de extremidade de filtro](#filter) (`GET /rest/asset/v2/emailtemplate/filter`).

O ativo `id` (por exemplo, `699d693f27db741b95231274`) identifica modelos de email. Use essa ID no caminho e nos seguintes campos:

* `contentId`
* `assetId`
* `assetIds`

A Marketo ID do modelo é retornada em `externalId`.

## Cabeçalhos de solicitação

Para autenticar solicitações, envie um token de acesso no cabeçalho `Authorization`. Consulte [Autenticação](authentication.md) para obter detalhes. As solicitações também exigem o cabeçalho `x-app-type`, definido como `marketo`:

Os modelos de email são identificados pelo ativo `id` (por exemplo, `699d693f27db741b95231274`). Use essa ID no caminho e nos seguintes campos:

* `contentId`
* `assetId`
* `assetIds`

A Marketo ID do modelo é retornada em `externalId`.

## Cabeçalhos de solicitação {#access}

Para autenticar solicitações, envie um token de acesso no cabeçalho `Authorization`. Consulte [Autenticação](authentication.md) para obter detalhes. As solicitações também exigem o cabeçalho `x-app-type`, definido como `marketo`:

```text
Authorization: Bearer <access_token>
x-app-type: marketo
```

## Permissões

Para usuários somente API, as permissões são verificadas por espaço de trabalho. A função de API deve conceder a permissão no espaço de trabalho que contém o ativo.

| Terminal | Permissão necessária |
| --- | --- |
| [Obter Modelo de Email por ID](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_emailtemplate) | Assets somente leitura ou Assets de leitura e gravação no espaço de trabalho do modelo |
| [Obter Modelos de Email em Massa](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_emailtemplate) | Assets somente leitura ou Assets de leitura e gravação no espaço de trabalho de cada modelo |
| [Listar Modelos de Email](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_emailtemplate) | Assets Somente Leitura ou Assets de Leitura/Gravação no espaço de trabalho solicitado (ou no espaço de trabalho de `folderId`) |
| [Criar Modelo de Email](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_emailtemplate) | Assets de leitura/gravação no espaço de trabalho de destino |
| [Atualizar Modelo de Email](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_emailtemplate) | Assets de leitura/gravação no espaço de trabalho do modelo |
| [Clonar Modelo de Email](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_emailtemplate) | Assets de Leitura/Gravação tanto no espaço de trabalho do modelo de origem quanto no espaço de trabalho de destino |
| [Atualizar Status do Modelo de Email](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_emailtemplate) | Assets de leitura/gravação no espaço de trabalho do modelo |
| [Excluir Modelo de email](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_emailtemplate) | Assets de leitura/gravação no espaço de trabalho do modelo |
| [Excluir Modelos de Email em Massa](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_emailtemplate) | Assets de leitura/gravação no espaço de trabalho de cada modelo |
| [Obter Modelo De Email Usado Por](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_emailtemplate) | Assets somente leitura ou Assets de leitura e gravação |
| [Modelos De Obtenção De Email Em Massa Usados Por](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_emailtemplate) | Assets somente leitura ou Assets de leitura e gravação |

Quando uma solicitação fornece `workspaceId` junto com um `folderId`, `workspaceId` deve corresponder ao espaço de trabalho dessa pasta.

## Respostas

As respostas com êxito contêm `success`, `requestId` e, para a maioria dos pontos de extremidade, um `result`. A maioria dos pontos de extremidade retorna `result` como uma matriz de [objetos de modelo de email](#email-template-object). O ponto de extremidade do filtro retorna um [objeto de página](#filter). Os pontos de extremidade de exclusão não retornam `result`.

### Objeto de modelo de email

Os objetos de modelo de email contêm os seguintes campos:

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `id` | string | ID do ativo do modelo de email. |
| `name` | string | Nome do modelo de email. |
| `description` | string | Descrição do modelo de email. |
| `appType` | string | Tipo de aplicativo do ativo. |
| `metadata` | objeto | Informações de auditoria do ativo. Consulte [Metadados](#metadata). |
| `status` | string | Status do modelo de email. |
| `state` | string | Estado desta versão do modelo de email. |
| `virtualId` | string | Identificador compartilhado por todas as versões do modelo de email. |
| `associatedStates` | matriz | Versões/estados do ativo (por exemplo, rascunho ou aprovado). Cada entrada contém `contentId`, `externalId` e `state`. |
| `version` | inteiro | Número de versão do modelo de email. |
| `appData` | objeto | Localização do modelo de email. Contém `editorType`, `folderId` e `workspaceId`. |
| `externalId` | string | Marketo ID do modelo de email. |
| `scriptEngine` | string | Mecanismo de script usado para o modelo de email. |
| `data` | objeto | Conteúdo do modelo de email. Contém `html.body` (cadeia de caracteres), `text.body` (cadeia de caracteres) e `text.syncFromHtml` (booleano). Retornado por:<ul><li>Obter por ID</li><li>Obtenção em massa</li><li>Criar</li><li>Atualização</li><li>Clonar</li><li>Atualizar status do modelo de e-mail</li></ul>Não retornado pelo Filtro. |

#### Metadados

Os metadados contêm os seguintes campos de auditoria:

| Campo | Tipo |
| --- | --- |
| `createdBy` | sequência de caracteres |
| `createdAt` | sequência de caracteres |
| `createdById` | sequência de caracteres |
| `createdByAepId` | sequência de caracteres |
| `modifiedBy` | sequência de caracteres |
| `modifiedAt` | sequência de caracteres |
| `modifiedById` | sequência de caracteres |
| `modifiedByAepId` | string |

### Erros

As respostas de erro contêm `success`, `requestId` e uma matriz `errors`. Cada entrada pode conter os seguintes campos:

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `key` | string | Chave de erro. |
| `message` | string | Mensagem de erro. |
| `code` | string | Código de erro. |
| `dynamicMessage` | string | Mensagem de erro com valores dinâmicos. |
| `type` | string | Severidade da entrada: `info`, `warning` ou `error`. |
| `source` | string | Origem da entrada. São exemplos:<ul><li>`validation`</li><li>`template`</li><li>`fragment`</li><li>`message_render`</li><li>`asset_publish`</li></ul> |
| `errorMessage` | string | Mensagem de erro. |
| `errorPosition` | objeto | Localização no conteúdo à qual a entrada se refere (para erros de script/validação). |

## Consultar

Você pode recuperar metadados de modelo de email por ID de ativo, por uma lista de IDs ou com o endpoint de filtro.

### Por ID

Retorna um único modelo de email, incluindo seu conteúdo.

#### Solicitação

```http
GET /rest/asset/v2/emailtemplate/{id}
x-app-type: marketo
```

#### Resposta

```json
{
  "success": true,
  "requestId": "14f9e#1900ab14001",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "description": "Clone of original",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:02:55Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:02:55Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d693f27db741b95231273",
      "associatedStates": [
        {
          "contentId": "699d693f27db741b95231274",
          "externalId": "1038",
          "state": "draft"
        }
      ],
      "version": 0,
      "appData": {
        "workspaceId": "1",
        "folderId": "1360"
      },
      "externalId": "1038",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
        },
        "text": {
          "body": "Template content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Obtenção em massa

Recupera vários modelos de email por ID em uma única solicitação, incluindo seu conteúdo. `assetIds` é obrigatório. Cada solicitação aceita no máximo 20 ativos.

#### Solicitação

```http
POST /rest/asset/v2/emailtemplate/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### Resposta

A resposta tem o mesmo formato que [Por ID](#by-id), com um [objeto de modelo de email](#email-template-object) por ativo em `result`.

### Filtro

O endpoint de filtro pesquisa em um espaço de trabalho. O parâmetro `workspaceId` é obrigatório.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `workspaceId` | string | Obrigatório. Identificador Workspace usado para determinar o escopo da solicitação de filtro. |
| `folderId` | string | Filtra os resultados para uma única pasta ou programa. |
| `folderType` | string | Tipo de `folderId`: `Folder` ou `Program`. |
| `status` | matriz de strings | Parâmetro repetido que filtra por um ou mais status. |
| `pageIndex` | inteiro | Índice de página com base em zero para resultados paginados. |
| `pageSize` | inteiro | Número máximo de resultados a serem retornados por página. O valor máximo é 50. |
| `createdAtStart` | string | Retorna ativos criados nesse carimbo de data e hora ou depois dele. |
| `createdAtEnd` | string | Retorna ativos criados nesse carimbo de data e hora ou antes dele. |
| `modifiedAtStart` | string | Retorna ativos modificados em ou após esse carimbo de data e hora. |
| `modifiedAtEnd` | string | Retorna ativos modificados nesse carimbo de data e hora ou antes dele. |
| `name` | string | Filtra resultados por nome de modelo de email. |
| `sortKey` | string | Seleciona o campo usado para classificar os resultados. |
| `sortOrder` | string | Define a direção da classificação: `ASC` ou `DESC`. |
| `isCreatedByMe` | booleano | Limita os resultados aos ativos criados pelo usuário atual. |
| `isModifiedByMe` | booleano | Limita os resultados aos ativos modificados pela última vez pelo usuário atual. |
| `scriptEngine` | string | Filtra os resultados pela configuração do mecanismo de script. |
| `isValueNonNullable` | string | Filtra com base no fato de o valor não ser anulável. |
| `includeArchived` | booleano | Inclui ativos arquivados nos resultados. |

Para localizar um modelo por nome, use o parâmetro `name`.

#### Solicitação

```http
GET /rest/asset/v2/emailtemplate/filter?workspaceId=1&folderId=1360&folderType=Folder&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Resposta

`result` é um objeto de página contendo `totalItems`, `pageSize`, `currentPage` e uma matriz `items` de [objetos de modelo de email](#email-template-object). Os itens não incluem `data`.

```json
{
  "success": true,
  "requestId": "33c4#1900ab1402f",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d693f27db741b95231274",
        "name": "Cloned Email Template - 1",
        "description": "Clone of original",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:02:55Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:02:55Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d693f27db741b95231273",
        "associatedStates": [
          {
            "contentId": "699d693f27db741b95231274",
            "externalId": "1038",
            "state": "draft"
          }
        ],
        "version": 0,
        "appData": {
          "workspaceId": "1",
          "folderId": "1360"
        },
        "externalId": "1038",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Criar

Para criar um modelo de email, envie uma carga JSON. `name` e `appData` são obrigatórios. `appData` deve incluir pelo menos um de `folderId` ou `workspaceId`.

### Criar campos

A solicitação aceita os seguintes campos:

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `name` | string | Obrigatório. Nome do modelo de email. |
| `description` | string | Descrição do modelo de email. |
| `appData` | objeto | Obrigatório. Onde o modelo está armazenado e como ele é editado: `editorType`, `folderId`, `workspaceId`. |
| `data` | objeto | Conteúdo do modelo de email: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | objeto | Contexto do editor: `dynamicContent`. |

### Solicitação

```http
POST /rest/asset/v2/emailtemplate
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template",
  "description": "Core responsive template",
  "appData": {
    "workspaceId": "1",
    "folderId": "1360"
  },
  "data": {
    "html": {
      "body": "<html><body><table><tr><td>Template content</td></tr></table></body></html>"
    },
    "text": {
      "syncFromHtml": true
    }
  }
}
```

### Resposta

Retorna o modelo de email criado como um [objeto de modelo de email](#email-template-object), no mesmo formato que [Por ID](#by-id).

## Atualização

Para atualizar um modelo, especifique a ID do ativo e envie os campos que deseja alterar. Todas as propriedades são opcionais. A solicitação aceita os seguintes campos, conforme descrito em [Criar](#create):

* `name`
* `description`
* `data`
* `editorContext`

### Solicitação

```http
POST /rest/asset/v2/emailtemplate/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Newsletter Template v2",
  "description": "Updated responsive template"
}
```

### Resposta

Retorna o modelo de email atualizado como um [objeto de modelo de email](#email-template-object), no mesmo formato que [Por ID](#by-id).

## Gerenciar estado

Os modelos de e-mail usam um ciclo de vida de rascunho e aprovado. Para alterar o estado de aprovação de um modelo, use o ponto de extremidade de transição de estado. `contentId` e `action` são obrigatórios.

Os valores válidos de `action` são:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Solicitação

```http
POST /rest/asset/v2/emailtemplate/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d693f27db741b95231274",
  "action": "approve"
}
```

### Resposta

Retorna o modelo de email após a transição como um [objeto de modelo de email](#email-template-object), no mesmo formato que [Por ID](#by-id).

## Clonar

Para criar uma cópia de um modelo existente, use o endpoint de clonagem. `assetId`, `newAsset.name` e `newAsset.appData` são obrigatórios. `newAsset.description` é opcional.

`newAsset.appData` identifica a pasta ou o espaço de trabalho de destino. Deve incluir pelo menos um de `folderId` ou `workspaceId`. Quando ambos são fornecidos, `workspaceId` deve corresponder ao espaço de trabalho da pasta.

### Solicitação

```http
POST /rest/asset/v2/emailtemplate/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
  "newAsset": {
    "name": "Cloned Email Template - 2",
    "description": "Clone of original",
    "appData": {
      "workspaceId": "1",
      "folderId": "1360"
    }
  }
}
```

### Resposta

Retorna o novo modelo de email como um [objeto de modelo de email](#email-template-object), no mesmo formato que [Por ID](#by-id).

## Excluir

Para excluir um modelo, especifique a ID do ativo.

### Solicitação

```http
POST /rest/asset/v2/emailtemplate/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Esse endpoint pega a ID do modelo no caminho e não define um corpo de solicitação.

### Resposta

```json
{
  "success": true,
  "requestId": "5b2e#1900ab140d1"
}
```

### Exclusão em massa

Exclui vários modelos de email por ID em uma única solicitação. `assetIds` é obrigatório. Cada solicitação aceita no máximo 20 ativos.

Para excluir ativos mesmo que outros ativos façam referência a eles, defina `ignoreUsedBy` como `true`.

#### Solicitação

```http
POST /rest/asset/v2/emailtemplate/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ],
  "ignoreUsedBy": false
}
```

#### Resposta

```json
{
  "success": true,
  "requestId": "7a3c#1900ab140e2"
}
```

## Usado por

Para recuperar ativos que fazem referência a um modelo, use o ponto de extremidade `usedby`. `assetId` é obrigatório. `pageIndex`, `pageSize` e `type` são opcionais.

### Solicitação

```http
POST /rest/asset/v2/emailtemplate/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d693f27db741b95231274",
  "pageIndex": 0,
  "pageSize": 20,
  "type": "all"
}
```

### Resposta

`result` é uma matriz de ativos de referência. Cada entrada contém os seguintes campos:

* `id`
* `name`
* `appData`, contendo `editorType`, `folderId` e `workspaceId`
* `channel`
* `contentType`
* `externalId`

`pageDetails` contém `totalItems`, `pageSize` e `currentPage`.

```json
{
  "success": true,
  "requestId": "9d4f#1900ab140f3",
  "result": [
    {
      "id": "6a3d138255aab02cd7ace5fc",
      "name": "Test email",
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "channel": "email",
      "contentType": "email",
      "externalId": "146"
    }
  ],
  "pageDetails": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### Em massa usada por

Retorna se cada modelo de email especificado é usado e o número de locais usados (`count`). Ela não retorna os ativos de referência em si. `assetIds` é obrigatório. Cada solicitação aceita no máximo 50 ativos.

#### Solicitação

```http
POST /rest/asset/v2/emailtemplate/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d693f27db741b95231274",
    "699d693f27db741b95231280"
  ]
}
```

#### Resposta

```json
{
  "success": true,
  "requestId": "b15e#1900ab14104",
  "result": [
    {
      "id": "699d693f27db741b95231274",
      "name": "Cloned Email Template - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d693f27db741b95231280",
      "name": "Cloned Email Template - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Observações

* A obtenção e a exclusão em massa aceitam no máximo 20 ativos por solicitação. O volume usado por aceita no máximo 50.
* O `pageSize` do ponto de extremidade do filtro tem um valor máximo de 50.
* Use a [referência de ponto de extremidade](https://developer.adobe.com/marketo-apis/api/asset#tag/Email-Templates-(New)) para o esquema completo dos campos disponíveis.
