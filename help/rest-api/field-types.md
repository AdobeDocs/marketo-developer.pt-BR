---
title: Tipos de campos
feature: REST API
description: Lista abrangente de tipos de campo do Marketo com definições, exemplos e formatos, incluindo datetime ISO 8601, limites de área de texto, moeda e booleano.
exl-id: a0ba9e02-ed42-4be3-9cdd-a97fee9a726e
TQID: 'https://experienceleague.adobe.com/Q-L1NCCS1caYip-niSrBAkp6k37ErzmsLCFvn7fRJW0'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: d1d0a9cd-295d-4976-8c39-ddae266f240e
    internal-label: Administration
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
subfeature_v2:
  - id: ad89fb33-8541-4339-afe7-bb13d1633714
    internal-label: Flow Step
  - id: cf1396d8-ab85-4e93-b35d-d9b573024abf
    internal-label: REST APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 8987917abd2a56b0a10101667a69c195f813c6e5
workflow-type: tm+mt
source-wordcount: '473'
ht-degree: 6%
---
# Tipos de campos

A tabela a seguir descreve os tipos de campo disponíveis no Marketo. Para obter mais informações, consulte o [glossário de tipo de campo personalizado](https://experienceleague.adobe.com/pt-br/docs/marketo/using/product-docs/administration/field-management/custom-field-type-glossary) e o [Limites de campo do Marketo por tipo de campo](https://nation.marketo.com/t5/knowledgebase/marketo-field-limits-by-field-type/ta-p/251613).

| Tipo de campo | Descrição | Exemplo |
| --- | --- | --- |
| Data/hora | Usado para inserir uma data e hora. Segue o [formato W3C](https://www.w3.org/TR/NOTE-datetime) (ISO 8601). A prática recomendada é incluir o deslocamento de fuso horário. Data de conclusão mais horas e minutos: AAAA-MM-DDThh:mm:ssTZD onde TZD é &quot;+hh:mm&quot; ou &quot;-hh:mm&quot; Observação: algumas APIs de ativos retornam &quot;Z+0000&quot; como TZD para `updatedAt` e `createdAt`. | 2010-05-07T15:41:32-05:00 |
| Email | Um campo de sequência de caracteres que aceita endereços de email | <example@example.com> |
| Flutuante | Um campo de número que contém Números Reais e pode usar uma casa decimal. | 10,4 |
| Inteiro | Números inteiros | 10 |
| Fórmula | Campos cujos valores são gerados pela manipulação de dados de outros campos presentes em um registro de cliente potencial. Elas não são exportadas e não podem ser usadas em Campanhas inteligentes. | Veja este [artigo](https://experienceleague.adobe.com/pt-br/docs/marketo/using/product-docs/administration/field-management/create-and-use-a-concatenated-string-formula-field) |
| Porcentagem | Uma porcentagem expressa como um número inteiro | 30 |
| URL | Um campo de texto que restringe a entrada para URLs, incluindo o protocolo do URL. | <http://example.com/> |
| Telefone | Número de telefone | 111-111-1111 |
| Área de texto | Texto mais longo. | Suporta até 30.000 bytes. Os caracteres ASCII padrão usam 1 byte por caractere (permitindo até 30.000 caracteres). Caracteres Unicode podem usar até 4 bytes por caractere (reduzindo o número de caracteres permitidos para menos de 30.000 caracteres). |
| String | Texto mais curto | Texto de até 255 caracteres |
| Pontuação | Um campo inteiro que pode ser manipulado com a etapa de fluxo Alterar pontuação | 10 |
| Booleano (caixa de seleção anterior) | Permite aos usuários selecionar um valor Verdadeiro (marcado) ou Falso (desmarcado). | Verdadeiro |
| Moeda | Um campo flutuante que representa o tipo de moeda padrão selecionado para a Assinatura do Marketo | 10,40 |
| Data | Usado para data. Segue o formato W3C. | 2010-05-07 |
| Referência | Um campo de string que contém uma chave para outro registro (uma chave estrangeira). | Empresa do contato |

Os valores Date e DateTime devem estar entre `1000-01-01` e `9999-12-31`.
O intervalo DateTime inclusivo é de `1000-01-01T00:00:00` até `9999-12-31T23:59:59`, após a conversão para América/Chicago. Os valores de data não são convertidos em fuso horário.

Em gravações diretas do Serviço de Objeto, os valores Date e DateTime em forma de ISO fora desse intervalo são ignorados. As atualizações retêm o valor existente e as criações usam o padrão normal. Outros valores malformados mantêm o manuseio existente. O envio de `null` explícito define somente esse atributo para o SQL `NULL` e não exclui o registro. Para gravações MktSync, valores de DateTime e DateTime fora do intervalo são enviados como `null` explícito.
