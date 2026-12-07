---
title: Fragmentos
feature: REST API
description: Use a API REST do Marketo Asset para recuperar fragmentos, gerenciar o conteúdo e o estado de aprovação e inspecionar dependências.
exl-id: 9dd532d1-1dd7-4581-86dd-1943fab66cbb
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
source-git-commit: 653aace6d3cef4cb20c1e395a52bc85a03d2ee12
workflow-type: tm+mt
source-wordcount: '1401'
ht-degree: 8%
---
# Fragmentos

Os fragmentos são ativos de conteúdo reutilizáveis que podem ser referenciados por outros ativos, como emails.

Consulte a [referência do ponto de extremidade do fragmento](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New)) para obter o esquema completo da API.

Fragmentos criados com o novo designer de email podem aparecer em respostas de ponto de extremidade de trecho v1, como [Obter trechos](https://developer.adobe.com/marketo-apis/api/asset#operation/getSnippetUsingGET) (`GET /rest/asset/v1/snippets.json`). Alguns campos podem ser nulos ou incompletos. Para obter detalhes completos sobre o ativo, use os endpoints neste artigo. Para listar fragmentos, use o [ponto de extremidade do filtro](#filter) (`GET /rest/asset/v2/fragment/filter`).

Os fragmentos são identificados pelo ativo `id` (por exemplo, `699d6a06ee4ffd32f6a3604a`). Use essa ID no caminho e nos seguintes campos:

* `contentId`
* `assetId`
* `assetIds`

A Marketo ID do fragmento é retornada em `externalId`.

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
| [Obter fragmento por ID](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_fragment) | Assets somente leitura ou Assets de leitura e gravação no espaço de trabalho do fragmento |
| [Obter fragmentos em massa](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_fragment) | Assets somente leitura ou Assets de leitura e gravação no espaço de trabalho de cada fragmento |
| [Listar fragmentos](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_fragment) | Assets Somente Leitura ou Assets de Leitura/Gravação no espaço de trabalho solicitado (ou no espaço de trabalho de `folderId`) |
| [Criar fragmento](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_fragment) | Assets de leitura/gravação no espaço de trabalho de destino |
| [Atualizar fragmento](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_fragment) | Assets de leitura-gravação no espaço de trabalho do fragmento |
| [Clonar fragmento](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_fragment) | Assets de leitura/gravação nos espaços de trabalho do fragmento de origem e de destino |
| [Atualizar status do fragmento](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_fragment) | Assets de leitura-gravação no espaço de trabalho do fragmento |
| [Excluir fragmento](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_fragment) | Assets de leitura-gravação no espaço de trabalho do fragmento |
| [Fragmentos de exclusão em massa](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_fragment) | Assets de leitura/gravação no espaço de trabalho de cada fragmento |
| [Obter Fragmento Usado Por](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_fragment) | Assets somente leitura ou Assets de leitura e gravação |
| [Obter Fragmentos Em Massa Usados Por](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_fragment) | Assets somente leitura ou Assets de leitura e gravação |

Quando uma solicitação fornece `workspaceId` junto com um `folderId`, `workspaceId` deve corresponder ao espaço de trabalho dessa pasta.

## Respostas

As respostas com êxito contêm `success`, `requestId` e, para a maioria dos pontos de extremidade, um `result`. A maioria dos pontos de extremidade retorna `result` como uma matriz de [objetos de fragmento](#fragment-object). O ponto de extremidade do filtro retorna um [objeto de página](#filter). Os pontos de extremidade de exclusão não retornam `result`.

### Objeto de fragmento

Os objetos de fragmento contêm os seguintes campos:

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `id` | string | ID do ativo do fragmento. |
| `name` | string | Nome do fragmento. |
| `description` | string | Descrição do fragmento. |
| `appType` | string | Tipo de aplicativo do ativo. |
| `metadata` | objeto | Informações de auditoria do ativo. Consulte [Metadados](#metadata). |
| `settings` | objeto | Configurações de fragmento. Contém `fragmentType` (sequência de caracteres), `fragmentSubType` (sequência de caracteres) e `supportedChannels` (matriz de sequências). |
| `thumbnail` | objeto | Contém `url`: a imagem da miniatura, normalmente um URI de dados codificado na base64. |
| `status` | string | Status do fragmento. |
| `state` | string | Estado desta versão do fragmento. |
| `virtualId` | string | Identificador compartilhado por todas as versões do fragmento. |
| `associatedStates` | matriz | Versões/estados do ativo (por exemplo, rascunho ou aprovado). Cada entrada contém `contentId`, `externalId` e `state`. |
| `appData` | objeto | Localização do fragmento. Contém `editorType`, `folderId` e `workspaceId`. |
| `externalId` | string | Marketo ID do fragmento. |
| `editorContext` | objeto | Contexto do editor. Contém `dynamicContent` (objeto). |
| `scriptEngine` | string | Mecanismo de script usado para o fragmento. |
| `themeId` | string | ID do tema associado ao fragmento. |
| `data` | objeto | Conteúdo do fragmento. Contém `html.body` (cadeia de caracteres), `text.body` (cadeia de caracteres) e `text.syncFromHtml` (booleano). Retornado por:<ul><li>Obter por ID</li><li>Obtenção em massa</li><li>Criar</li><li>Atualização</li><li>Clonar</li><li>Atualizar status do fragmento</li></ul>Não retornado pelo Filtro. |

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

Você pode recuperar metadados do fragmento por ID do ativo, por uma lista de IDs ou com o endpoint do filtro.

### Por ID

Retorna um único fragmento, incluindo seu conteúdo.

#### Solicitação

```http
GET /rest/asset/v2/fragment/{id}
x-app-type: marketo
```

#### Resposta

```json
{
  "success": true,
  "requestId": "fa0f#1900ab15001",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "description": "Test fragment",
      "appType": "marketo",
      "metadata": {
        "createdBy": "defaultUser",
        "createdAt": "2026-02-24T09:06:14Z+0000",
        "createdById": "apiuser@example.com",
        "createdByAepId": "defaultUser",
        "modifiedBy": "defaultUser",
        "modifiedAt": "2026-02-24T09:06:14Z+0000",
        "modifiedById": "apiuser@example.com",
        "modifiedByAepId": "defaultUser"
      },
      "settings": {
        "fragmentType": "visual",
        "supportedChannels": [
          "email"
        ]
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "699d6a06ee4ffd32f6a36049",
      "associatedStates": [
        {
          "contentId": "699d6a06ee4ffd32f6a3604a",
          "externalId": "1",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "1364"
      },
      "externalId": "1",
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<div><h1>Fragment content</h1></div>"
        },
        "text": {
          "body": "Fragment content",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Obtenção em massa

Recupera vários fragmentos por ID em uma única solicitação, incluindo o conteúdo. `assetIds` é obrigatório. Cada solicitação aceita no máximo 20 ativos.

#### Solicitação

```http
POST /rest/asset/v2/fragment/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### Resposta

A resposta tem o mesmo formato que [Por ID](#by-id), com um [objeto de fragmento](#fragment-object) por ativo em `result`.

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
| `name` | string | Filtra os resultados por nome de fragmento. |
| `fragmentType` | string | Filtra os resultados por tipo de fragmento. |
| `sortKey` | string | Seleciona o campo usado para classificar os resultados. |
| `sortOrder` | string | Define a direção da classificação: `ASC` ou `DESC`. |
| `isCreatedByMe` | booleano | Limita os resultados aos ativos criados pelo usuário atual. |
| `isModifiedByMe` | booleano | Limita os resultados aos ativos modificados pela última vez pelo usuário atual. |
| `scriptEngine` | string | Filtra os resultados pela configuração do mecanismo de script. |
| `isValueNonNullable` | string | Filtra com base no fato de o valor não ser anulável. |
| `includeArchived` | booleano | Inclui ativos arquivados nos resultados. |

Para localizar um fragmento por nome, use o parâmetro `name`.

#### Solicitação

```http
GET /rest/asset/v2/fragment/filter?workspaceId=1&fragmentType=visual&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Resposta

`result` é um objeto de página contendo `totalItems`, `pageSize`, `currentPage` e uma matriz `items` de [objetos de fragmento](#fragment-object). Os itens não incluem `data`.

```json
{
  "success": true,
  "requestId": "f9cc#1900ab1504a",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "699d6a06ee4ffd32f6a3604a",
        "name": "Test Fragment - 1",
        "description": "Test fragment",
        "appType": "marketo",
        "metadata": {
          "createdBy": "defaultUser",
          "createdAt": "2026-02-24T09:06:14Z+0000",
          "createdById": "apiuser@example.com",
          "createdByAepId": "defaultUser",
          "modifiedBy": "defaultUser",
          "modifiedAt": "2026-02-24T09:06:14Z+0000",
          "modifiedById": "apiuser@example.com",
          "modifiedByAepId": "defaultUser"
        },
        "settings": {
          "fragmentType": "visual",
          "supportedChannels": [
            "email"
          ]
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "699d6a06ee4ffd32f6a36049",
        "associatedStates": [
          {
            "contentId": "699d6a06ee4ffd32f6a3604a",
            "externalId": "1",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "1364"
        },
        "externalId": "1",
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Criar

Para criar um fragmento, envie uma carga JSON. `name`, `appData` e `settings` são obrigatórios. `appData` deve incluir pelo menos um de `folderId` ou `workspaceId`, e `settings` deve incluir `fragmentType` e `supportedChannels`.

### Criar campos

A solicitação aceita os seguintes campos:

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `name` | string | Obrigatório. Nome do fragmento. |
| `description` | string | Descrição do fragmento. |
| `appData` | objeto | Obrigatório. Onde o fragmento é armazenado e como ele é editado: `editorType`, `folderId`, `workspaceId`. |
| `settings` | objeto | Obrigatório. `fragmentType` (obrigatório) identifica a categoria do fragmento. `fragmentSubType` define o formato do fragmento. `supportedChannels` (obrigatório) lista os canais nos quais o fragmento pode ser usado. |
| `data` | objeto | Conteúdo do fragmento: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | objeto | Contexto do editor: `dynamicContent`. |

### Solicitação

```http
POST /rest/asset/v2/fragment
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1",
  "description": "Test fragment",
  "appData": {
    "workspaceId": "1",
    "folderId": "1364"
  },
  "settings": {
    "fragmentType": "visual",
    "supportedChannels": [
      "email"
    ]
  },
  "data": {
    "html": {
      "body": "<div><h1>Fragment content</h1></div>"
    }
  }
}
```

### Resposta

Retorna o fragmento criado como um [objeto de fragmento](#fragment-object), no mesmo formato de [Por ID](#by-id).

## Atualização

Para atualizar um fragmento, especifique a ID do ativo e envie os campos que deseja alterar. Todas as propriedades são opcionais e nenhum campo `settings` é obrigatório. A solicitação aceita os seguintes campos, conforme descrito em [Criar](#create):

* `name`
* `description`
* `data`
* `editorContext`
* `settings`

### Solicitação

```http
POST /rest/asset/v2/fragment/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test Fragment - 1 v2",
  "description": "Updated test fragment",
  "data": {
    "html": {
      "body": "<div><h1>Updated fragment content</h1></div>"
    }
  }
}
```

### Resposta

Retorna o fragmento atualizado como um [objeto de fragmento](#fragment-object), no mesmo formato de [Por ID](#by-id).

## Gerenciar estado

Os fragmentos usam um ciclo de vida de rascunho e aprovado. Para alterar o estado de aprovação de um fragmento, use o ponto de extremidade de transição de estado. `contentId` e `action` são obrigatórios.

Os valores válidos de `action` são:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Solicitação

```http
POST /rest/asset/v2/fragment/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "699d6a06ee4ffd32f6a3604a",
  "action": "approve"
}
```

### Resposta

Retorna o fragmento após a transição como um [objeto de fragmento](#fragment-object), no mesmo formato que [Por ID](#by-id).

## Clonar

Para criar uma cópia de um fragmento existente, use o endpoint do clone. `assetId`, `newAsset.name` e `newAsset.appData` são obrigatórios. `newAsset.description` é opcional.

`newAsset.appData` identifica a pasta ou o espaço de trabalho de destino. Deve incluir pelo menos um de `folderId` ou `workspaceId`. Quando ambos são fornecidos, `workspaceId` deve corresponder ao espaço de trabalho da pasta.

### Solicitação

```http
POST /rest/asset/v2/fragment/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
  "newAsset": {
    "name": "Test Fragment - 1 copy",
    "description": "Cloned fragment",
    "appData": {
      "workspaceId": "1",
      "folderId": "1364"
    }
  }
}
```

### Resposta

Retorna o novo fragmento como um [objeto de fragmento](#fragment-object), no mesmo formato de [Por ID](#by-id).

## Excluir

Para excluir um fragmento, especifique a ID do ativo.

### Solicitação

```http
POST /rest/asset/v2/fragment/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Esse ponto de extremidade pega a ID do fragmento no caminho e não define um corpo de solicitação.

### Resposta

```json
{
  "success": true,
  "requestId": "2e6b#1900ab15112"
}
```

### Exclusão em massa

Exclui vários fragmentos por ID em uma única solicitação. `assetIds` é obrigatório. Cada solicitação aceita no máximo 20 ativos.

Para excluir ativos mesmo que outros ativos façam referência a eles, defina `ignoreUsedBy` como `true`.

#### Solicitação

```http
POST /rest/asset/v2/fragment/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ],
  "ignoreUsedBy": false
}
```

#### Resposta

```json
{
  "success": true,
  "requestId": "4f8d#1900ab15123"
}
```

## Usado por

Para recuperar ativos que fazem referência a um fragmento, use o ponto de extremidade `usedby`. `assetId` é obrigatório. `pageIndex`, `pageSize` e `type` são opcionais.

### Solicitação

```http
POST /rest/asset/v2/fragment/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "699d6a06ee4ffd32f6a3604a",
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
  "requestId": "6a1c#1900ab15134",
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

Retorna se cada fragmento especificado é usado e o número de locais em que é usado (`count`). Ela não retorna os ativos de referência em si. `assetIds` é obrigatório. Cada solicitação aceita no máximo 50 ativos.

#### Solicitação

```http
POST /rest/asset/v2/fragment/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "699d6a06ee4ffd32f6a3604a",
    "699d6a06ee4ffd32f6a36050"
  ]
}
```

#### Resposta

```json
{
  "success": true,
  "requestId": "8c3e#1900ab15145",
  "result": [
    {
      "id": "699d6a06ee4ffd32f6a3604a",
      "name": "Test Fragment - 1",
      "count": 1,
      "used": true
    },
    {
      "id": "699d6a06ee4ffd32f6a36050",
      "name": "Test Fragment - 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Observações

* A obtenção e a exclusão em massa aceitam no máximo 20 ativos por solicitação. O volume usado por aceita no máximo 50.
* O `pageSize` do ponto de extremidade do filtro tem um valor máximo de 50.
* Use a [referência de ponto de extremidade](https://developer.adobe.com/marketo-apis/api/asset#tag/Fragments-(New)) para o esquema completo dos campos disponíveis.
