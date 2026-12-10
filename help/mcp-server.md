---
title: Servidor MCP do Marketo Engage
description: Saiba como conectar um assistente de IA ao servidor MCP do Marketo Engage e configurar credenciais do cliente.
exl-id: ab446e56-6250-4af5-b03e-162991d09a5c
autotag-review: '2026-06-02T13:31:15.329Z'
TQID: 'https://experienceleague.adobe.com/PJJm7yv8HmbwMB2fsnfDCXs8zprDJK5Q5z2uiiCJRZI'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: b13bd2ad-8e65-49e5-9691-2a0d31067b35
    internal-label: Integrations
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: c2dbad80-0f5c-4d96-a798-2a65f93b8721
    internal-label: Assets
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e2290edd-b061-4880-9d79-dee306cf5aa9
    internal-label: Implementation
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
  - id: f82558ea-6af5-44eb-a424-5b3389abb0a3
    internal-label: Templates
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: 65731bff35cc3480b29193e745d0d38096696787
workflow-type: tm+mt
source-wordcount: '2622'
ht-degree: 1%
---

# [!DNL Marketo Engage] servidor MCP

O Protocolo de contexto de modelo (MCP) é um padrão aberto que conecta ferramentas de IA a serviços externos. O servidor MCP [!DNL Marketo Engage] conecta seu assistente de IA ao [!DNL Marketo]. Use esta página para configurar e verificar a conexão. Para obter exemplos de descoberta de ferramenta, requisitos de disponibilidade e prompt de marketing, consulte [operações de MCP e exemplos de prompt](mcp-server-operations.md).

Quando a ferramenta de IA chama o servidor MCP, o servidor usa as credenciais nessa solicitação para executar a chamada de API REST correspondente. Não é necessário instalar, implantar ou executar software do lado do servidor.

>[!IMPORTANT]
>
>O Protocolo de contexto de modelo (MCP) é um padrão de código aberto emergente e apresenta riscos de segurança ou confiabilidade. As integrações do servidor Adobe MCP e a documentação relacionada são fornecidas &quot;no estado em que se encontram&quot;, sem garantias de nenhum tipo.
>Conectar clientes ou servidores MCP a produtos Adobe é uma configuração escolhida pelo cliente, e os clientes são responsáveis por avaliar a segurança e a adequação de qualquer integração MCP. O Adobe não é responsável por problemas resultantes de configuração incorreta, uso incorreto do MCP, vulnerabilidades em implementações de terceiros ou ações não intencionais executadas por meio de fluxos de trabalho habilitados para MCP.
>Para reduzir os riscos, a Adobe incentiva o teste de integrações em um ambiente de sandbox antes do uso produtivo e a análise e validação cuidadosas de todas as ações e respostas iniciadas pelo MCP antes de confirmar ou confiar nelas.

## Casos de uso

Para encontrar um prompt para sua função, consulte [Exemplos de prompt por persona](mcp-server-operations.md#prompt-examples).

O servidor fornece acesso a dados e operações do [!DNL Marketo]. O assistente de IA usa os dados retornados para analisar resultados ou coordenar um fluxo de trabalho. São exemplos:

| Função | Meta | Exemplo de fluxo de trabalho |
| ---- | ---- | ---------------- |
| Usuário de marketing | Entender a instância | Inspecionar programas, pastas, canais e atividades gravadas de um cliente potencial. |
| Usuário de marketing | Analisar desempenho | Comparar o engajamento por email em uma janela de relatório definida e preparar um relatório baixável. |
| Usuário de marketing | Preparar ativos de marketing | Crie um programa, um público ou prepare um formulário de registro para revisão. |
| Administrador | Controlar ativos compartilhados | Revise tags de programa, cópias de programa regionais e Smart Lists usadas por várias campanhas antes de alterá-las. |
| Desenvolvedor | Atualizar configuração da campanha | Inspecione as regras da Smart List ou as configurações do fluxo de campanha e aplique uma alteração aprovada. |
| Administrador ou desenvolvedor | Combinar dados entre sistemas | Compare a atividade de marketing com os resultados do CRM ou prepare um resumo de clientes potenciais para um destino [!DNL Slack] aprovado. |

O acesso ao CRM, as mensagens de [!DNL Slack] e a geração de arquivos exigem ferramentas e permissões separadas no assistente de IA. Eles não são recursos fornecidos pelo servidor MCP [!DNL Marketo]. Descubra as ferramentas disponíveis antes de tentar um fluxo de trabalho e revise as alterações e os destinos de compartilhamento de dados antes de aprová-los.

## O que o MCP [!DNL Marketo Engage] faz ou não faz

Compreender o escopo do MCP ajuda a definir expectativas antes de conectar sua ferramenta de IA.

**O MCP faz:**

* Fornecer acesso aos dados e recursos do [!DNL Marketo] por meio de APIs REST padrão
* Executar chamadas de API em seu nome usando credenciais fornecidas com cada solicitação
* Suporte a vários usuários simultâneos, cada um conectado com suas próprias credenciais
* Manipule a atualização automática do token OAuth. Não é necessário gerenciar a expiração do token
* Operar em ambientes isolados de locatários para que seus dados nunca cruzem com a sessão de outro usuário

**O MCP não:**

* Use, hospede ou execute modelos de aprendizado de máquina ou IA. Sua ferramenta de IA executa todo o processamento de IA, não o MCP
* Treine ou aprenda com quaisquer dados, incluindo os dados do cliente
* Gerar previsões, recomendações ou decisões. A tomada de decisões é da responsabilidade do utilizador ou da ferramenta de IA a jusante
* Armazenar ou reter credenciais, dados de solicitação ou estado de sessão entre solicitações
* Exigir a instalação, implantação ou gerenciamento de qualquer software do lado do servidor

As solicitações e respostas do MCP podem incluir dados de nível de lead e informações pessoais. Solicite somente os campos necessários para a sua tarefa e siga as políticas da organização antes de exportar dados ou compartilhá-los com outro serviço.

## Pré-requisitos

* Uma instância [!DNL Marketo] com acesso à API REST habilitado
* Acesso ao MCP ativado para sua ID de conta da Munchkin
* Acesso de administrador para criar credenciais de API no [!DNL Marketo] LaunchPoint
* Um cliente de IA compatível com MCP que oferece suporte a cabeçalhos de solicitação HTTP e personalizados
* Acesso de rede à URL do servidor MCP: `https://marketo-mcp.adobe.io/mcp`

## Obter credenciais do Marketo

Você precisa dos seguintes valores da sua instância [!DNL Marketo]:

* **ID do cliente**
* **Segredo do cliente**
* **ID da Conta da Munchkin**

Se já os tiver, pule para [Configurar a ferramenta de IA](#configure-your-ai-tool).

### ID do cliente e segredo do cliente

1. Vá para **[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**.
1. Selecione seu serviço de API. Se você não tiver um, selecione **[!UICONTROL Novo]** > **[!UICONTROL Novo serviço]**, escolha **[!UICONTROL Personalizado]** como o tipo de serviço e atribua um usuário de API dedicado.
1. Selecione **[!UICONTROL Exibir Detalhes]** e copie os valores de **[!UICONTROL ID do Cliente]** e **[!UICONTROL Segredo do Cliente]**.

### ID da conta do Munchkin

1. Vá para **[!UICONTROL Admin]** > **[!UICONTROL Munchkin]**.
1. Copie a **[!UICONTROL ID da Conta da Munchkin]**. O formato é `XXX-XXX-XXX` e corresponde ao prefixo da URL da instância.

## Configurar a ferramenta de IA

As configurações diferem levemente dependendo da ferramenta. Esta seção fornece exemplos de conexão para ferramentas comuns.

>[!TIP]
>
>Para se conectar a várias instâncias do [!DNL Marketo], adicione entradas separadas na configuração do MCP com nomes exclusivos: `marketo-prod` e `marketo-staging`, cada uma com as credenciais correspondentes.

>[!BEGINTABS]

>[!TAB Claude Desktop]

### Claude Desktop/Web {#claude-desktop}

Claude se conecta diretamente ao servidor MCP hospedado. Não é necessário instalar Node.js, baixar uma ponte ou editar `claude_desktop_config.json`.

1. Vá para **[!UICONTROL Personalizar]** > **[!UICONTROL Conectores]**.
1. Select **[!UICONTROL Adicionar]** > **[!UICONTROL Adicionar conector personalizado]**.
1. Digite `https://marketo-mcp.adobe.io/mcp` e selecione **[!UICONTROL Continuar]**.
1. Insira um nome de conector e selecione **[!UICONTROL Sem entrada]** para o método de entrada.
1. Em **[!UICONTROL Outras opções]**, selecione **[!UICONTROL Adicionar cabeçalho extra]**, role até Cabeçalho Personalizado... e adicione cada cabeçalho necessário:

   | Header | Valor |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | Sua ID do cliente |
   | `X-Marketo-Client-Secret` | Segredo do cliente |
   | `X-Marketo-Munchkin-Id` | Sua ID de conta da Munchkin |

1. Selecione **[!UICONTROL Adicionar]**.

Para planos de Equipe e Empresa, um proprietário ou administrador autorizado deve adicionar o conector em **[!UICONTROL Configurações da organização]** > **[!UICONTROL Conectores]** para que os membros possam se conectar a ele. Se Claude não aprovar um nome de cabeçalho personalizado, entre em contato com o suporte da Anthropic para solicitar aprovação.

Depois de adicionar o conector, ative-o no compositor do chat para cada conversa em que deseja usá-lo. Consulte a [ajuda do conector MCP remoto de Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp){target="_blank"}.

>[!TAB Cursor]

### Cursor {#cursor}

Adicione a entrada `marketo` em `mcpServers` em `~/.cursor/mcp.json` para sua conta de usuário ou `.cursor/mcp.json` no diretório do projeto. Preserve todos os servidores existentes e substitua os espaços reservados para credenciais por seus valores:

```json
{
  "mcpServers": {
    "marketo": {
      "url": "https://marketo-mcp.adobe.io/mcp",
      "headers": {
        "X-Marketo-Client-Id": "YOUR-CLIENT-ID",
        "X-Marketo-Client-Secret": "YOUR-CLIENT-SECRET",
        "X-Marketo-Munchkin-Id": "YOUR-MUNCHKIN-ID"
      }
    }
  }
}
```

Confirme se o servidor está ligado nas configurações de MCP do cliente. Consulte a [Ajuda do MCP do cursor](https://docs.grok.com/build/agents-window/mcp){target="_blank"}.

>[!TAB CLI do código Claude]

### Código Claude (CLI) {#claude-code}

Execute o seguinte comando no terminal, substituindo suas credenciais:

```bash
claude mcp add --transport http marketo \
  https://marketo-mcp.adobe.io/mcp \
  --header "X-Marketo-Client-Id: YOUR-CLIENT-ID" \
  --header "X-Marketo-Client-Secret: YOUR-CLIENT-SECRET" \
  --header "X-Marketo-Munchkin-Id: YOUR-MUNCHKIN-ID"
```

O comando adiciona o servidor para o projeto atual e sua conta de usuário. Para disponibilizá-lo em projetos, adicione `--scope user`. Para verificar a conexão no Código Claude, execute `/mcp`. Consulte a ajuda do MCP do [Claude Code](https://code.claude.com/docs/en/mcp){target="_blank"}.

O comando armazena os valores de cabeçalho fornecidos na configuração do cliente.

>[!TAB OpenAI Codex]

### OpenAI Codex {#codex}

Adicione o seguinte a `~/.codex/config.toml`, preservando qualquer configuração existente:

```toml
[mcp_servers.marketo]
url = "https://marketo-mcp.adobe.io/mcp"

[mcp_servers.marketo.env_http_headers]
X-Marketo-Client-Id = "MARKETO_CLIENT_ID"
X-Marketo-Client-Secret = "MARKETO_CLIENT_SECRET"
X-Marketo-Munchkin-Id = "MARKETO_MUNCHKIN_ID"
```

Defina `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` e `MARKETO_MUNCHKIN_ID` no ambiente do processo que executa o Codex. Os valores em `env_http_headers` são nomes de variáveis de ambiente, não credenciais.

Inicie uma nova sessão do Codex e execute `/mcp` para verificar a conexão. Consulte a [ajuda do Codex MCP do OpenAI](https://learn.chatgpt.com/docs/extend/mcp?surface=cli){target="_blank"}.

>[!TAB CLI do Gemini]

### CLI do Gemini

Para adicionar o servidor MCP [!DNL Marketo Engage] à sua configuração de usuário, defina `MARKETO_CLIENT_ID`, `MARKETO_CLIENT_SECRET` e `MARKETO_MUNCHKIN_ID` em seu ambiente de shell. Em seguida, execute o seguinte comando:

```bash
gemini mcp add --transport http -s user marketo https://marketo-mcp.adobe.io/mcp \
  -H "X-Marketo-Client-Id: $MARKETO_CLIENT_ID" \
  -H "X-Marketo-Client-Secret: $MARKETO_CLIENT_SECRET" \
  -H "X-Marketo-Munchkin-Id: $MARKETO_MUNCHKIN_ID"
```

Os valores do cabeçalho salvo são credenciais, não referências de variáveis de ambiente. Proteja o arquivo de configuração e não o confirme no controle de versão.

Para adicionar o servidor a um projeto, omita `-s user` e execute o comando no diretório do projeto. Para configurar o servidor manualmente, adicione os mesmos valores de servidor e cabeçalho em `mcpServers` em `.gemini/settings.json` ou `~/.gemini/settings.json`.

Reinicie a sessão e execute `/mcp` para verificar a conexão. Consulte a [ajuda do MCP da CLI do Gemini](https://geminicli.com/docs/tools/mcp-server/){target="_blank"}.

>[!TAB Código VS com GitHub Copilot]

### Código VS com Copilot do GitHub {#vscode}

Para adicionar o servidor ao Copilot com a configuração guiada:

1. Em uma sessão de bate-papo do Copilot, selecione a interface do Copilot.
1. Execute o **[!UICONTROL Chat: Abra as Personalizações]** e selecione **[!UICONTROL Servidores MCP]** > **[!UICONTROL Adicionar Servidor]**.
1. Insira um nome de servidor e `https://marketo-mcp.adobe.io/mcp`.
1. Select **[!UICONTROL HTTP]**, e escolha **[!UICONTROL Global]** > **[!UICONTROL Copilot Global]**.
1. Adicione os três cabeçalhos necessários:

   | Header | Valor |
   | ------ | ----- |
   | `X-Marketo-Client-Id` | `${MARKETO_CLIENT_ID}` |
   | `X-Marketo-Client-Secret` | `${MARKETO_CLIENT_SECRET}` |
   | `X-Marketo-Munchkin-Id` | `${MARKETO_MUNCHKIN_ID}` |

1. Defina as três variáveis de ambiente no ambiente que executa o código VS ou o host remoto.
1. Salve a configuração e inicie uma nova sessão do Copilot.

Revise todos os prompts de confiança do servidor. Em seguida, peça ao Copilot para listar os [!DNL Marketo] canais disponíveis para verificar a conexão.

Para configurar o servidor sem a configuração guiada, adicione esta entrada a `mcpServers` em `~/.copilot/mcp-config.json`, ou em `$COPILOT_HOME/mcp-config.json` se você definir `COPILOT_HOME`. Preservar os servidores existentes:

```json
{
  "mcpServers": {
    "marketo": {
      "type": "http",
      "url": "https://marketo-mcp.adobe.io/mcp",
      "tools": ["*"],
      "headers": {
        "X-Marketo-Client-Id": "${MARKETO_CLIENT_ID}",
        "X-Marketo-Client-Secret": "${MARKETO_CLIENT_SECRET}",
        "X-Marketo-Munchkin-Id": "${MARKETO_MUNCHKIN_ID}"
      }
    }
  }
}
```

A configuração nativa do Copilot usa referências `mcpServers` e `${MARKETO_CLIENT_ID}`. Arquivos gerenciados pelo editor, como `.vscode/mcp.json`, usam o formato `servers` separado e as referências `${env:MARKETO_CLIENT_ID}`. A configuração do Copilot não lê esses arquivos diretamente; somente as definições qualificadas podem ser encaminhadas. Não misture os dois formatos. Consulte a ajuda da configuração de MCP do [VS Code](https://code.visualstudio.com/docs/agents/reference/mcp-configuration){target="_blank"}.

>[!TAB Copilot Studio]

### Copilot Studio

Ative a orquestração gerativa para seu agente antes de adicionar ferramentas MCP. Use um conector personalizado para definir todos os três cabeçalhos [!DNL Marketo] necessários. O cabeçalho de chave de API única do assistente de integração de MCP não fornece todos os três valores.

Na página **[!UICONTROL Ferramentas]** do seu agente, selecione **[!UICONTROL Adicionar uma ferramenta]** > **[!UICONTROL Nova ferramenta]** > **[!UICONTROL Conector personalizado]**. No Power Apps, crie um conector personalizado e use o **[!UICONTROL editor do Swagger]** para inserir a seguinte definição:

```yaml
swagger: '2.0'
info:
  title: Marketo MCP Server
  description: Connect to the Marketo MCP server.
  version: 1.0.0
host: marketo-mcp.adobe.io
basePath: /
schemes:
  - https
paths:
  /mcp:
    post:
      summary: Marketo MCP Server
      description: Invoke the Marketo MCP server.
      operationId: InvokeServer
      x-ms-agentic-protocol: mcp-streamable-1.0
      parameters:
        - name: X-Marketo-Client-Id
          in: header
          description: Client ID.
          type: string
          required: true
        - name: X-Marketo-Client-Secret
          in: header
          description: Client secret.
          type: string
          required: true
        - name: X-Marketo-Munchkin-Id
          in: header
          description: Munchkin ID.
          type: string
          required: true
      responses:
        '200':
          description: Immediate Response
securityDefinitions: {}
security: []
```

Salve ou atualize o conector e retorne ao Copilot Studio. Adicione o conector ao agente e abra a seção **[!UICONTROL Entradas]** do conector. Adicione cada cabeçalho como uma entrada e forneça seu valor a partir da conexão ou de uma expressão Power Fx controlada. Não inclua credenciais na definição de OpenAPI e instruções do agente.

Se você atualizar a definição OpenAPI de um conector existente, remova e adicione novamente o conector em cada agente que o utiliza. O agente deve atualizar suas entradas de conector antes que as alterações estejam disponíveis.

>[!IMPORTANT]
>
>O suporte ao cabeçalho personalizado do Copilot Studio teve problemas ao encaminhar nomes de cabeçalho que começam com `X-`. Verifique se todos os três nomes exatos do cabeçalho do Marketo chegam ao servidor. Se um cabeçalho não for encaminhado, entre em contato com o suporte da Microsoft; não renomeie-o, pois o servidor MCP do Marketo requer esses nomes.

Consulte a [ajuda da Microsoft para conectar um agente a um servidor MCP existente](https://learn.microsoft.com/en-us/microsoft-copilot-studio/mcp-add-existing-server-to-agent){target="_blank"} e [adicionar cabeçalhos personalizados a conectores MCP no Copilot Studio](https://microsoft.github.io/mcscatblog/posts/mcp-custom-headers/){target="_blank"}.

>[!TAB Obter]

### Glean {#glean}

Para adicionar `https://marketo-mcp.adobe.io/mcp`, siga a [ajuda da instalação do servidor MCP do Glean](https://docs.glean.com/administration/tools/connect-remote-mcp-servers-to-glean){target="_blank"}. Verifique primeiro o catálogo **[!UICONTROL Conectores]**. Para um servidor personalizado ou não listado, use o **[!UICONTROL Admin Console]** > **[!UICONTROL Platform]** > **[!UICONTROL Tools]** > **[!UICONTROL Import tools from MCP server]**.

A [equipe de suporte do Glean deve configurar os cabeçalhos personalizados](https://docs.glean.com/administration/tools/mcp-custom-headers){target="_blank"} abaixo. Inclua o nome do servidor, o URL e os nomes de cabeçalho necessários em sua solicitação de suporte e coordene o tratamento seguro dos valores da credencial. Uma conexão de chave de API padrão sozinha não fornece os três cabeçalhos.

| Header | Valor |
| ------ | ----- |
| `X-Marketo-Client-Id` | Sua ID do cliente |
| `X-Marketo-Client-Secret` | Segredo do cliente |
| `X-Marketo-Munchkin-Id` | Sua ID de conta da Munchkin |

Depois que o Glean confirmar que os cabeçalhos estão ativos, teste a conexão com uma solicitação somente leitura antes de disponibilizar as ferramentas para outros usuários.

>[!TAB Outras ferramentas]

### Outras ferramentas {#other-tools}

O Adobe hospeda o servidor MCP [!DNL Marketo] e o expõe em uma URL pública. Qualquer cliente MCP que suporte servidores remotos por meio de transporte HTTP simplificável se conecta a ele.
Os clientes que oferecem suporte a conexões HTTP remotas diretas não precisam de uma ponte ou de um software de servidor instalado localmente. Se sua ferramenta não estiver listada acima, use os detalhes de conexão abaixo para configurá-la manualmente.

**Detalhes da conexão:**

| Configuração | Valor |
| ------- | ----- |
| Transporte | HTTP (HTTP dinamizável) |
| URL do servidor | `https://marketo-mcp.adobe.io/mcp` |

**Cabeçalhos de autenticação:**

Envie todos os três cabeçalhos com cada solicitação. O local em que você insere o URL e os cabeçalhos do servidor depende da ferramenta. Consulte a documentação do MCP.

| Header | Valor |
| ------ | ----- |
| `X-Marketo-Client-Id` | Sua ID do cliente |
| `X-Marketo-Client-Secret` | Segredo do cliente |
| `X-Marketo-Munchkin-Id` | Sua ID de conta da Munchkin |

Se a ferramenta aceitar uma configuração JSON, comece com os exemplos de [Cursor](#cursor) ou [Código VS](#vscode) e ajuste as chaves e a sintaxe da variável de ambiente para corresponder ao esquema da ferramenta.

>[!ENDTABS]

Após a conexão, peça ao seu assistente de IA para usar o servidor MCP [!DNL Marketo] para listar os canais disponíveis sem alterar os dados. Inspecione a chamada de ferramenta e sua resposta para confirmar se a solicitação usa o servidor desejado e retorna os dados sem um erro de conexão ou autenticação.

## Operações disponíveis {#available-operations}

Use o assistente conectado para descobrir as ferramentas atuais, em vez de depender de uma lista de comandos fixa. Consulte [Descobrir operações disponíveis](mcp-server-operations.md#supported-operations) para obter prompts de descoberta e restrições de credenciais de cliente.

Para exemplos orientados a tarefas que abrangem programas, campanhas, públicos, formulários e relatórios, consulte [Exemplos de prompts](mcp-server-operations.md#prompt-examples).

## Solução de problemas

| Erro | Causa | Corrigir |
| ------- | ------- | ----- |
| &quot;Credenciais do Marketo não fornecidas&quot; | Um ou mais de `X-Marketo-Client-Id`, `X-Marketo-Client-Secret` ou `X-Marketo-Munchkin-Id` está(ão) ausente(s). | Verifique se todos os cabeçalhos de credencial de cliente Marketo estão presentes em sua configuração. |
| &quot;401 Não autorizado&quot; | Suas credenciais estão ausentes, inválidas ou expiradas. Com as credenciais do cliente Marketo, a ID do cliente ou o Segredo do cliente está incorreto. Com um token IMS, o token é inválido ou expirou. | Verifique as credenciais do método de autenticação. Para obter as credenciais do cliente, verifique novamente a **[!UICONTROL ID do Cliente]** e o **[!UICONTROL Segredo do Cliente]** em **[!UICONTROL Admin]** > **[!UICONTROL LaunchPoint]**. Para um token IMS, gere um novo token e atualize o cabeçalho `Authorization`. |
| &quot;403 Proibido&quot; | Suas credenciais são válidas, mas a instância [!DNL Marketo] não está habilitada para acesso MCP. | Contate o administrador do MCP [!DNL Marketo] para habilitar o acesso ao MCP para sua ID de Conta da Munchkin. |
| &quot;Muitas solicitações&quot; (limite de taxa) | Você enviou muitas solicitações em um curto período ou muitas solicitações ao mesmo tempo e atingiu os limites da API da instância [!DNL Marketo]. | Reduza a frequência e o número de solicitações enviadas de uma só vez e aguarde um pouco antes de tentar novamente. Use um usuário de API dedicado para rastrear e gerenciar sua cota. |
| Tempo limite de conexão ou recusado | O servidor MCP está inacessível na sua rede. | Confirme se você pode acessar o URL do servidor do seu ambiente. Verifique os requisitos de VPN, se aplicável. |
| As chamadas de ferramenta retornam resultados vazios | O usuário da API não tem permissões para o tipo de ativo solicitado. | Peça ao administrador do [!DNL Marketo] para revisar a função de usuário e as permissões da API. |

## Considerações de segurança

>[!IMPORTANT]
>
>Use um usuário da API dedicado no [!DNL Marketo] com apenas as permissões necessárias para seu trabalho. Não reutilize credenciais de administrador para acessar a API.

* **Credenciais por solicitação.** A ID do cliente, o segredo do cliente e a Munchkin ID são transmitidos em cabeçalhos HTTP com cada solicitação. O servidor não mantém as credenciais do cliente.
* **Isolamento de vários locatários.** Cada solicitação usa seu próprio conjunto de credenciais. Seus dados não fazem interseção com a sessão de nenhum outro usuário.
* **incluo na lista de permissões de Munchkin ID.** O servidor só aceita solicitações para [!DNL Marketo] instâncias aprovadas. As solicitações que usam uma Munchkin ID não autorizada são rejeitadas com um erro 403.
* **Limites de taxa de API.** O servidor MCP herda os limites de taxa da API da sua instância [!DNL Marketo]. Use um usuário de API dedicado para rastrear e gerenciar o consumo de cotas.
* **Manter credenciais fora do controle de versão.** Use o tratamento secreto suportado pelo cliente ou a sintaxe da variável de ambiente. A sintaxe difere por cliente, e a expansão do shell em um comando de configuração ainda pode salvar credenciais literais em um arquivo de configuração. Proteger arquivos de configuração pessoais e arquivos de repositório.

## Governança e retenção de dados

### Manuseio de credenciais

* O serviço não mantém as credenciais do cliente e o cliente as fornece por solicitação, o que ajuda a limitar a exposição das credenciais no serviço.

### Modelo de interação de API

* Uso do agente: os agentes usam o servidor MCP para chamar APIs Marketo compatíveis.
* Alinhamento do modelo de autenticação: o serviço usa o mesmo modelo de autenticação de API externa documentado para APIs do Marketo.

### Autenticação e autorização

* Privilégio mínimo: as permissões efetivas são herdadas do usuário somente API do Marketo atribuído ao serviço LaunchPoint do cliente, permitindo a administração do privilégio mínimo na configuração Marketo do cliente.
* Nenhuma persistência de token do lado do servidor: o serviço continua a evitar o armazenamento do lado do servidor de credenciais ou tokens do cliente.  

### Registro e monitoramento

* Registro de segurança: os registros JSON estruturados são roteados por meio do Fluent Bit para o Splunk, com mascaramento de dados confidenciais e filtragem adicional para oferecer suporte aos requisitos de conformidade.
* Suporte de auditoria: esses controles oferecem suporte ao monitoramento contínuo da disponibilidade de serviços, eventos relevantes para a segurança e qualidade operacional.
* Nenhum armazenamento secreto do lado do servidor: a implantação do MCP não armazena credenciais do cliente, e os clientes devem fornecê-las conforme solicitação.
* Manuseio de token: os tokens de acesso têm vida curta, as respostas de token são marcadas como sem armazenamento e os tokens são aceitos por meio de mecanismos de autorização padrão em vez de transmissão de sequência de consulta.
* Acesso operacional com base em função: o acesso à implantação administrativa é regido pelas funções da infraestrutura do Adobe e pelos controles com base em grupo, enquanto as permissões do plano de dados são herdadas da configuração do usuário da API do Marketo do cliente.
* Auditoria e capacidade de observação: registro, mascaramento, monitoramento e alertas de segurança estão habilitados para oferecer suporte à investigação, ao rastreamento da integridade do serviço e à supervisão operacional.
