---
title: Emails
feature: REST API
description: Use a API REST do Marketo Asset para recuperar emails, gerenciar o conteúdo e o estado de aprovação e inspecionar dependências.
exl-id: b41a3ae5-2b25-4103-84b4-320fc2c44bd6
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
source-wordcount: '1631'
ht-degree: 10%
---
# Emails

Emails são registros de ativos que definem a configuração de metadados de mensagens e conteúdo. Eles também definem configurações e estado de aprovação.

Consulte a [referência de ponto de extremidade de email](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New)) para obter o esquema completo da API.

Emails criados com o novo designer de email podem aparecer em respostas de ponto de extremidade de email v1, como [Obter Emails](https://developer.adobe.com/marketo-apis/api/asset#operation/getEmailUsingGET) (`GET /rest/asset/v1/emails.json`). Alguns campos podem ser nulos ou incompletos. Para obter detalhes completos sobre o ativo, use os endpoints neste artigo. Para listar emails, use o [ponto de extremidade de filtro](#filter) (`GET /rest/asset/v2/email/filter`).

Os emails são identificados pela ID de email Marketo (por exemplo, `146`). Use essa ID no caminho e nos seguintes campos:

* `contentId`
* `assetId`
* `assetIds`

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
| [Obter Email por Id](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsingGET_email) | Assets somente leitura ou Assets de leitura e gravação no espaço de trabalho do email |
| [Obter emails em massa](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkGetUsingPOST_email) | Assets somente leitura ou Assets de leitura e gravação no espaço de trabalho de cada email |
| [Listar Emails](https://developer.adobe.com/marketo-apis/api/asset#operation/filterContentUsingGET_email) | Assets Somente Leitura ou Assets de Leitura/Gravação no espaço de trabalho solicitado (ou no espaço de trabalho de `folderId`) |
| [Criar email](https://developer.adobe.com/marketo-apis/api/asset#operation/createContentUsingPOST_email) | Assets de leitura/gravação no espaço de trabalho de destino |
| [Atualizar email](https://developer.adobe.com/marketo-apis/api/asset#operation/updateContentUsingPOST_email) | Assets de leitura e gravação no espaço de trabalho do email |
| [Clonar email](https://developer.adobe.com/marketo-apis/api/asset#operation/cloneContentUsingPOST_email) | Assets de leitura-gravação no espaço de trabalho do email de origem e no espaço de trabalho de destino |
| [Atualizar status do email](https://developer.adobe.com/marketo-apis/api/asset#operation/stateTransitionUsingPOST_email) | Assets de leitura e gravação no espaço de trabalho do email |
| [Excluir email](https://developer.adobe.com/marketo-apis/api/asset#operation/deleteContentUsingPOST_email) | Assets de leitura e gravação no espaço de trabalho do email |
| [Excluir Emails em Massa](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkDeleteUsingPOST_email) | Assets de leitura e gravação no espaço de trabalho de cada email |
| [Obter Email Usado Por](https://developer.adobe.com/marketo-apis/api/asset#operation/getContentUsedByUsingPOST_email) | Assets somente leitura ou Assets de leitura e gravação |
| [Obter Emails Em Massa Usados Por](https://developer.adobe.com/marketo-apis/api/asset#operation/bulkUsedByUsingPOST_email) | Assets somente leitura ou Assets de leitura e gravação |

Quando uma solicitação fornece `workspaceId` junto com um `folderId` ou `programId`, o `workspaceId` deve corresponder ao espaço de trabalho dessa pasta ou programa.

## Respostas

As respostas com êxito contêm `success`, `requestId` e, para a maioria dos pontos de extremidade, um `result`. A maioria dos pontos de extremidade retorna `result` como uma matriz de [objetos de email](#email-object). O ponto de extremidade do filtro retorna um [objeto de página](#filter). Os pontos de extremidade de exclusão não retornam `result`.

### Objeto de email

Os objetos de email contêm os seguintes campos:

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `id` | string | Marketo ID do email. |
| `name` | string | Nome do email. |
| `description` | string | Descrição do email. |
| `appType` | string | Tipo de aplicativo do ativo. |
| `headers` | objeto | Cabeçalhos da mensagem. Consulte [Cabeçalhos](#headers). |
| `metadata` | objeto | Informações de auditoria do ativo. Consulte [Metadados](#metadata). |
| `settings` | objeto | Configurações de email. Consulte [Configurações](#settings). |
| `status` | string | Status do email. |
| `state` | string | Estado desta versão do email. |
| `virtualId` | string | Identificador compartilhado por todas as versões do email. |
| `associatedStates` | matriz | Versões/estados do ativo (por exemplo, rascunho ou aprovado). Cada entrada contém `contentId`, `externalId` e `state`. |
| `appData` | objeto | Localização e contexto de programa do email. Consulte [Dados do aplicativo](#app-data). |
| `templateId` | string | ID do modelo de email no qual o email se baseia. |
| `externalId` | string | Identificador externo do email. |
| `editorContext` | objeto | Contexto do editor. Contém `dynamicContent` (objeto). |
| `scriptEngine` | string | Mecanismo de script usado para o email. |
| `data` | objeto | Conteúdo de email. Contém `html.body` (cadeia de caracteres), `text.body` (cadeia de caracteres) e `text.syncFromHtml` (booleano). Retornado por:<ul><li>Obter por ID</li><li>Obtenção em massa</li><li>Criar</li><li>Atualização</li><li>Clonar</li><li>Atualizar status de email</li></ul>Não retornado pelo Filtro. |

#### Cabeçalhos

Os cabeçalhos de mensagem contêm os seguintes campos:

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `subject` | string | Assunto do email. Obrigatório ao criar. |
| `fromName` | string | Nome do remetente. |
| `fromEmail` | string | Endereço de email do remetente. |
| `replyEmail` | string | Endereço de email para resposta. |
| `preheader` | string | Texto do pré-cabeçalho. |
| `ccEmails` | matriz de strings | Destinatários CC. |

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

#### Configurações

A tabela a seguir mostra quais configurações são aceitas em solicitações e retornadas em respostas:

| Campo | Tipo | Solicitação | Resposta |
| --- | --- | --- | --- |
| `isOperational` | booleano | Sim | Sim |
| `isTextOnly` | booleano | Sim | Sim |
| `isWebPageView` | booleano | Sim | Sim |
| `enableUrlTracking` | booleano | Sim | Sim |
| `brandedDomain` | string | Sim | Sim |
| `dedicatedIp` | string | Sim | Não |
| `disableOpenTracking` | booleano | Não | Sim |

#### Dados do aplicativo

Os dados do aplicativo descrevem a localização do email e o contexto do programa:

| Campo | Tipo | Solicitação | Resposta | Descrição |
| --- | --- | --- | --- | --- |
| `editorType` | string | Sim | Sim | Tipo de editor. |
| `workspaceId` | string | Sim | Sim | Workspace ID. |
| `folderId` | string | Sim | Sim | ID da pasta. |
| `programId` | string | Sim | Sim | ID do programa. Nas respostas do, presente somente quando o email estiver em um programa. |
| `programName` | string | Não | Sim | Nome do programa. Presente somente quando o email estiver em um programa. |
| `programType` | string | Não | Sim | Tipo de programa. Presente somente quando o email estiver em um programa. |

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

Recupere metadados de email por ID de email do Marketo, por uma lista de IDs ou com o endpoint do filtro.

### Por ID

Retorna um único email, incluindo seu conteúdo.

#### Solicitação

```http
GET /rest/asset/v2/email/{id}
x-app-type: marketo
```

#### Resposta

```json
{
  "success": true,
  "requestId": "7b3c#1900ab12cd3",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "appType": "marketo",
      "headers": {
        "subject": "Test email",
        "fromEmail": "sender@example.com",
        "fromName": "Example Sender",
        "replyEmail": "sender@example.com"
      },
      "metadata": {
        "createdBy": "Example User",
        "createdAt": "2026-06-25T11:39:46Z+0000",
        "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
        "modifiedBy": "Example User",
        "modifiedAt": "2026-08-07T09:42:08Z+0000",
        "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
        "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
      },
      "settings": {
        "isOperational": false,
        "isWebPageView": false,
        "isTextOnly": false,
        "disableOpenTracking": false,
        "enableUrlTracking": false,
        "brandedDomain": "www.example.com"
      },
      "status": "draft",
      "state": "draft",
      "virtualId": "6a3d138255aab02cd7ace5fb",
      "associatedStates": [
        {
          "contentId": "146",
          "externalId": "146",
          "state": "draft"
        }
      ],
      "appData": {
        "workspaceId": "1",
        "folderId": "11715"
      },
      "templateId": "BodeaNewsletter",
      "externalId": "146",
      "editorContext": {
        "dynamicContent": {}
      },
      "scriptEngine": "VELOCITY",
      "data": {
        "html": {
          "body": "<html><body><h1>Test email</h1></body></html>"
        },
        "text": {
          "body": "Test email",
          "syncFromHtml": true
        }
      }
    }
  ]
}
```

### Obtenção em massa

Recupera vários emails por ID em uma única solicitação, incluindo o conteúdo. `assetIds` é obrigatório. Cada solicitação aceita no máximo 20 ativos.

#### Solicitação

```http
POST /rest/asset/v2/email/bulk/get
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### Resposta

A resposta tem o mesmo formato que [Por ID](#by-id), com um [objeto de email](#email-object) por ativo em `result`.

### Filtro

O endpoint de filtro pesquisa em um espaço de trabalho e oferece suporte a parâmetros de consulta adicionais. `workspaceId` é obrigatório.

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `workspaceId` | string | Obrigatório. Identificador Workspace usado para determinar o escopo da solicitação de filtro. |
| `folderId` | string | Filtra os resultados para uma única pasta ou programa. |
| `folderType` | string | Tipo de `folderId`: `Folder` ou `Program`. |
| `status` | matriz de strings | Parâmetro repetido que filtra por um ou mais status de email. |
| `pageIndex` | inteiro | Índice de página com base em zero para resultados paginados. |
| `pageSize` | inteiro | Número máximo de resultados a serem retornados por página. O valor máximo é 50. |
| `createdAtStart` | string | Retorna ativos criados nesse carimbo de data e hora ou depois dele. |
| `createdAtEnd` | string | Retorna ativos criados nesse carimbo de data e hora ou antes dele. |
| `modifiedAtStart` | string | Retorna ativos modificados em ou após esse carimbo de data e hora. |
| `modifiedAtEnd` | string | Retorna ativos modificados nesse carimbo de data e hora ou antes dele. |
| `name` | string | Filtra resultados por nome de email. |
| `sortKey` | string | Seleciona o campo usado para classificar os resultados. |
| `sortOrder` | string | Define a direção da classificação: `ASC` ou `DESC`. |
| `isCreatedByMe` | booleano | Limita os resultados aos ativos criados pelo usuário atual. |
| `isModifiedByMe` | booleano | Limita os resultados aos ativos modificados pela última vez pelo usuário atual. |
| `templateId` | string | Filtra resultados por identificador de modelo. |
| `scriptEngine` | string | Filtra os resultados pela configuração do mecanismo de script. |
| `isValueNonNullable` | string | Filtra com base no fato de o valor não ser anulável. |
| `includeArchived` | booleano | Inclui ativos arquivados nos resultados. |

Para localizar um email por nome, use o parâmetro `name`.

#### Solicitação

```http
GET /rest/asset/v2/email/filter?workspaceId=1&folderId=11715&folderType=Folder&status=draft&pageIndex=0&pageSize=20
x-app-type: marketo
```

#### Resposta

`result` é um objeto de página contendo `totalItems`, `pageSize`, `currentPage` e uma matriz `items` de [objetos de email](#email-object). Os itens não incluem `data`.

A contagem `totalItems` inclui variantes de teste A/B. No entanto, os próprios emails da variante de teste A/B não são retornados em `items`.

```json
{
  "success": true,
  "requestId": "5dd1#1900ab13011",
  "result": {
    "totalItems": 1,
    "pageSize": 20,
    "currentPage": 0,
    "items": [
      {
        "id": "146",
        "name": "Test email",
        "appType": "marketo",
        "headers": {
          "subject": "Test email",
          "fromEmail": "sender@example.com",
          "fromName": "Example Sender",
          "replyEmail": "sender@example.com"
        },
        "metadata": {
          "createdBy": "Example User",
          "createdAt": "2026-06-25T11:39:46Z+0000",
          "createdById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "createdByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e",
          "modifiedBy": "Example User",
          "modifiedAt": "2026-08-07T09:42:08Z+0000",
          "modifiedById": "3f1c9a2e-5b7d-4e8a-9c0f-1a2b3c4d5e6f@adobe.com",
          "modifiedByAepId": "0A1B2C3D4E5F6A7B8C9D0E1F@1a2b3c4d5e6f7a8b9c0d1e.e"
        },
        "settings": {
          "isOperational": false,
          "isWebPageView": false,
          "isTextOnly": false,
          "disableOpenTracking": false,
          "enableUrlTracking": false,
          "brandedDomain": "www.example.com"
        },
        "status": "draft",
        "state": "draft",
        "virtualId": "6a3d138255aab02cd7ace5fb",
        "associatedStates": [
          {
            "contentId": "146",
            "externalId": "146",
            "state": "draft"
          }
        ],
        "appData": {
          "workspaceId": "1",
          "folderId": "11715"
        },
        "templateId": "BodeaNewsletter",
        "externalId": "146",
        "editorContext": {
          "dynamicContent": {}
        },
        "scriptEngine": "VELOCITY"
      }
    ]
  }
}
```

## Criar

Para criar um email, envie uma carga JSON. `name`, `appData` e `headers` são obrigatórios. `headers.subject` é obrigatório e `appData` deve incluir pelo menos um de `folderId`, `workspaceId` ou `programId`.

### Criar campos

A solicitação aceita os seguintes campos:

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `name` | string | Obrigatório. Nome do email. |
| `description` | string | Descrição do email. |
| `appData` | objeto | Obrigatório. Onde o email é criado e como ele é editado. Consulte [Dados do aplicativo](#app-data) para obter os campos de solicitação. |
| `headers` | objeto | Obrigatório. Cabeçalhos da mensagem. `subject` é obrigatório. Consulte [Cabeçalhos](#headers) para obter os campos. |
| `settings` | objeto | Configurações de email. Consulte [Configurações](#settings) para obter campos de solicitação. |
| `data` | objeto | Conteúdo do email: `html.body`, `text.body`, `text.syncFromHtml`. |
| `editorContext` | objeto | Contexto do editor: `dynamicContent`. |
| `templateId` | string | ID do modelo de email a partir do qual criar o email. Quando fornecido, o conteúdo do modelo substitui qualquer `data` enviado na solicitação. |

### Solicitação

```http
POST /rest/asset/v2/email
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "name": "Test email",
  "appData": {
    "workspaceId": "1",
    "folderId": "11715"
  },
  "headers": {
    "subject": "Test email",
    "fromName": "Example Sender",
    "fromEmail": "sender@example.com",
    "replyEmail": "sender@example.com"
  },
  "settings": {
    "isOperational": false,
    "isTextOnly": false,
    "isWebPageView": false,
    "enableUrlTracking": false
  },
  "templateId": "BodeaNewsletter"
}
```

### Resposta

Retorna o email criado como um [objeto de email](#email-object), no mesmo formato de [Por ID](#by-id).

## Atualização

Para atualizar um email, especifique sua ID de email do Marketo e envie os campos que deseja alterar. Todas as propriedades são opcionais e nenhum campo de cabeçalho é necessário. A solicitação aceita os seguintes campos, conforme descrito em [Criar](#create):

* `name`
* `description`
* `headers`
* `settings`
* `data`
* `editorContext`
* `templateId`

Quando `templateId` é fornecido, o conteúdo do modelo substitui o conteúdo existente do email e qualquer `data` enviado na solicitação.

### Solicitação

```http
POST /rest/asset/v2/email/{id}/update
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "description": "Updated test email",
  "headers": {
    "subject": "Test email - updated",
    "preheader": "Read the latest release notes"
  },
  "settings": {
    "enableUrlTracking": true
  }
}
```

### Resposta

Retorna o email atualizado como um [objeto de email](#email-object), no mesmo formato de [Por ID](#by-id).

## Gerenciar estado

Os emails usam um ciclo de vida de rascunho e aprovado. Para alterar o estado de aprovação de um email, use o endpoint de transição de estado. `contentId` e `action` são obrigatórios.

Os valores válidos de `action` são:

* `approve`
* `unapprove`
* `discard`
* `create_draft`

### Solicitação

```http
POST /rest/asset/v2/email/state/transition
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "contentId": "146",
  "action": "approve"
}
```

### Resposta

Retorna o email após a transição como um [objeto de email](#email-object), no mesmo formato de [Por ID](#by-id).

## Clonar

Para criar uma cópia de um email existente, use o endpoint de clonagem. `assetId`, `newAsset.name` e `newAsset.appData` são obrigatórios. `newAsset.description` é opcional.

`newAsset.appData` identifica a pasta, o programa ou o espaço de trabalho de destino. Deve incluir pelo menos um de `folderId`, `workspaceId` ou `programId`. Quando `workspaceId` é fornecido junto com `folderId` ou `programId`, ele deve corresponder ao espaço de trabalho dessa pasta ou programa.

### Solicitação

```http
POST /rest/asset/v2/email/clone
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
  "newAsset": {
    "name": "Test email - copy",
    "description": "Cloned from Test email",
    "appData": {
      "workspaceId": "1",
      "folderId": "11715"
    }
  }
}
```

### Resposta

Retorna o novo email como um [objeto de email](#email-object), no mesmo formato de [Por ID](#by-id).

## Excluir

Para excluir um email, especifique sua ID de email do Marketo.

### Solicitação

```http
POST /rest/asset/v2/email/{id}/delete
Content-Type: application/json
x-app-type: marketo
```

Esse ponto de extremidade pega o ativo `id` no caminho e não define um corpo de solicitação.

### Resposta

```json
{
  "success": true,
  "requestId": "4c1a#1900ab13a02"
}
```

### Exclusão em massa

Exclui vários emails por ID em uma única solicitação. `assetIds` é obrigatório. Cada solicitação aceita no máximo 20 ativos.

Para excluir ativos mesmo que outros ativos façam referência a eles, defina `ignoreUsedBy` como `true`.

#### Solicitação

```http
POST /rest/asset/v2/email/bulk/delete
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ],
  "ignoreUsedBy": false
}
```

#### Resposta

```json
{
  "success": true,
  "requestId": "8e2d#1900ab13b44"
}
```

## Usado por

Para recuperar ativos que fazem referência a um email, use o ponto de extremidade `usedby`. `assetId` é obrigatório. `pageIndex`, `pageSize` e `type` são opcionais.

### Solicitação

```http
POST /rest/asset/v2/email/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetId": "146",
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

A resposta a seguir é para um email que nenhum outro ativo faz referência:

```json
{
  "success": true,
  "requestId": "a71f#1900ab13c55",
  "result": [],
  "pageDetails": {
    "totalItems": 0,
    "pageSize": 20,
    "currentPage": 0
  }
}
```

### Em massa usada por

Retorna se cada email especificado é usado e o número de locais usados (`count`). Ela não retorna os ativos de referência em si. `assetIds` é obrigatório. Cada solicitação aceita no máximo 50 ativos.

#### Solicitação

```http
POST /rest/asset/v2/email/bulk/usedby
Content-Type: application/json
x-app-type: marketo
```

```json
{
  "assetIds": [
    "146",
    "147"
  ]
}
```

#### Resposta

```json
{
  "success": true,
  "requestId": "c93b#1900ab13d66",
  "result": [
    {
      "id": "146",
      "name": "Test email",
      "count": 0,
      "used": false
    },
    {
      "id": "147",
      "name": "Test email 2",
      "count": 0,
      "used": false
    }
  ]
}
```

## Observações

* A obtenção e a exclusão em massa aceitam no máximo 20 ativos por solicitação. O volume usado por aceita no máximo 50.
* O `pageSize` do ponto de extremidade do filtro tem um valor máximo de 50.
* Use a [referência de ponto de extremidade](https://developer.adobe.com/marketo-apis/api/asset#tag/Emails-(New)) para o esquema completo dos campos disponíveis.
