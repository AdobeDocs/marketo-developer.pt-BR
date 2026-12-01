---
title: Operações do Marketo Engage MCP e exemplos de prompt
description: Saiba como descobrir ferramentas do Marketo Engage MCP e adaptar exemplos de prompts para programas, campanhas, públicos, formulários e relatórios de marketing com um assistente de IA.
autotag-review: '2026-06-02T13:31:42.084Z'
TQID: 'https://experienceleague.adobe.com/qvrWbHOCsCCHctduNDxMhkE8JAKxZk8FCYfKvzxfcYA'
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a7170d27-32ab-462b-a333-269abc654483
    internal-label: Smart Campaigns
  - id: b0bb9048-d951-48d8-8232-45cf248a7e27
    internal-label: Forms
  - id: dca84292-69e9-4116-a575-667d31fa060d
    internal-label: APIs
  - id: e64968b2-4ee5-47f9-8cae-0588f184b9eb
    internal-label: Programs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
source-git-commit: e8c0d5ecda58ff6636cd630f50fc88aa1276f119
workflow-type: tm+mt
source-wordcount: '2242'
ht-degree: 0%
---

# [!DNL Marketo Engage] operações de MCP e exemplos de prompts

Descubra operações de MCP [!DNL Marketo Engage] e adapte esses prompts à sua instância.

Para instalação, consulte [servidor MCP](mcp-server.md).

## Descobrir operações disponíveis {#supported-operations}

Peça ao assistente conectado para descobrir as ferramentas atuais:

* &quot;Use a ferramenta `list_tool_categories` do Marketo MCP para listar as categorias de operação disponíveis.&quot;
* &quot;Use a ferramenta `search_tools` do Marketo MCP para encontrar operações para gerenciar campanhas inteligentes.&quot;

Substitua a segunda tarefa conforme necessário. Se as ferramentas de descoberta não estiverem disponíveis, peça ao assistente para listar suas ferramentas MCP [!DNL Marketo].

Os resultados dependem das suas permissões, dos recursos da instância e das restrições do cliente. Eles não são uma referência completa da API REST.

Para conexões que usam credenciais de cliente [!DNL Marketo], os seguintes recursos não têm suporte:

* Ferramentas de SMS
* Ferramentas de notificação por push
* Ferramentas de mensagens no aplicativo e de programas no aplicativo
* Agendando campanhas inteligentes com `schedule_smart_campaign`
* Ferramentas de gerenciamento de usuários

A operação `schedule_campaign` com suporte programa campanhas em lote em programas, não campanhas de gatilho. As alterações podem exigir confirmação e permissões adicionais.

## Use os exemplos de prompt

Substitua os espaços reservados entre colchetes pelos seus valores. Para análises, inclua as [definições de relatórios](#reporting-definitions-and-limits) relevantes. A disponibilidade da ferramenta varia.

Inicie cada tarefa com esta instrução compartilhada:

&quot;Use o Marketo MCP. Descubra as ferramentas e os esquemas necessários, resolva nomes para IDs e pergunte sobre correspondências ambíguas. Mostrar alterações e aguardar aprovação, em seguida, ler as configurações salvas. Exigir autorização separada para ativar, aprovar ativos, agendar, enviar ou compartilhar dados externamente. Relatar falhas e ações não suportadas sem substituir outra ação.&quot;

* Sempre que possível, teste em um espaço de trabalho de teste. Os prompts não substituem permissões ou controles de aprovação do cliente.
* Verifique tipos de objetos e IDs. As IDs para tipos de objetos diferentes não são intercambiáveis.
* Manter relatórios somente leitura. Recuperar todas as páginas, desduplicar por IDs estáveis e divulgar resultados incompletos.
* Solicite apenas os campos necessários. Manter exportações de clientes potenciais em locais aprovados e compartilhar agregados por padrão.
* Arquivos e painéis exigem ferramentas separadas, assim como integrações do CRM e do [!DNL Slack].

## Solicitar exemplos por persona {#prompt-examples}

Escolha uma tarefa e anexe a instrução compartilhada como prefixo.

| Persona | Exemplos de prompt |
| ------- | --------------- |
| Usuário de marketing | [Criar um programa de webinário](#create-a-webinar-program)<br>[Criar um público engajado](#build-an-engaged-audience)<br>[Relatar sobre a aquisição de clientes potenciais](#report-on-lead-acquisition)<br>[Comparar o desempenho do email](#compare-email-performance)<br>[Investigar uma jornada de clientes potenciais](#investigate-a-lead-journey) |
| Administrador | [Clonar um programa regional](#clone-a-regional-program)<br>[Atualizar metadados de campanha](#update-campaign-metadata)<br>[Auditar um público-alvo de reengajamento](#audit-a-re-engagement-audience)<br>[Investigar uma jornada de cliente potencial](#investigate-a-lead-journey) |
| Desenvolvedor | [Alterar uma etapa de espera da campanha](#change-a-campaign-wait-step)<br>[Relatório sobre aquisição de cliente potencial](#report-on-lead-acquisition)<br>[Preparar uma revisão de formulário](#prepare-a-form-revision) |

### Criar um programa de webinário

&quot;Prepare um programa de webinário chamado [nome do programa] na [Pasta de Marketing pai] no [espaço de trabalho] para data e hora do [webinário, incluindo o fuso horário].

1. Verifique os tipos, canais e tags necessários compatíveis. Use Event ou EventWithWebinar somente com um canal e integração compatíveis.
1. Verifique se o pai tem `folderType='Marketing Folder'`, `isSystem=false` e um pai não nulo. Verifique se há nomes de programa duplicados.
1. Proponha as configurações e marcas do programa para [região], [produto] e [proprietário]. Após a aprovação, crie o shell e retorne sua ID, as configurações salvas e a URL, se disponível.
1. Listar verificações de configuração e qualidade restantes. Não descreva o shell como um webinário configurado.&quot;

### Clonar um programa regional

&quot;Prepare uma cópia regional do [programa de modelo] como [novo nome de programa] na [pasta de destino], [espaço de trabalho].

1. Inspecione os ativos de origem e filho, incluindo os tokens. Verifique os canais válidos, as tags necessárias e as duplicatas de destino.
1. Proponha tags para [região], [produto] e [proprietário]. Sinalizar links herdados e detalhes do remetente, além de campanhas ativas ou programadas.
1. Após a aprovação, clone uma vez. Verifique o destino antes de tentar novamente resultados indefinidos. Crie o nome, o valor e o tipo de [token] somente se estiver ausente; não suponha que `create_token` atualize os tokens.
1. Retorne a ID do programa, o inventário de ativos e as alterações regionais restantes. Verificar estados herdados da campanha. Não inicie.&quot;

### Atualizar metadados da campanha

&quot;Inspecione o [nome ou ID da campanha] no [espaço de trabalho], incluindo seu programa pai, a Smart List de propriedade da campanha com regras configuradas, fluxo e execuções agendadas.

1. Proponha o nome [novo nome], descrição [nova descrição] e `dedupByEmail` [verdadeiro ou falso]. Explique como a desduplicação afeta registros que compartilham um email.
1. Após a aprovação, atualize somente os metadados. Preserve o público-alvo e o fluxo e verifique os valores salvos.
1. Avalie uma execução separada em [data, hora e fuso horário] somente para uma campanha em lote em um programa. Verifique a qualificação do público-alvo, a prontidão dos ativos e as execuções duplicadas. Retorna a contagem de qualificação, os bloqueadores, as programações existentes e a hora UTC proposta.
1. Exigir aprovação de programação separada e verificar a execução salva. O agendamento em lote não se aplica a campanhas de acionador.&quot;

### Alterar uma etapa de espera da campanha

&quot;Altere apenas a opção padrão de [etapa ou posição de espera] na campanha [ID da campanha], [espaço de trabalho], para [duração e unidade].

1. Identifique a etapa e as IDs de escolha padrão. Verifique as configurações compatíveis e as restrições de duração. Use IDs de restrição de nível de tipo, não IDs de atributo de instância, e a codificação de valor necessária.
1. Mostrar o diferencial. Se estiver ativo ou programado, concorde primeiro com uma abordagem de manutenção. Não suponha que a desativação seja suportada ou que isso reprograme as pessoas que já estão aguardando.
1. Após a aprovação, atualize a opção padrão e verifique sua duração e unidade. Confirme se ramificações, condições e outras etapas não foram alteradas.&quot;

### Criar um público-alvo engajado

&quot;Prepare o [nome da lista] da [pasta ou programa pai], [espaço de trabalho], para pessoas comercializáveis no [país ou região] que clicaram em um link em [IDs de email do produto] ou preencheram [IDs de formulário do produto] nos 90 dias que terminaram em [data e hora de início, incluindo o fuso horário].

1. Resolver filtros e IDs de ativos. Aplicar [política de consentimento ou campo]; um endereço de email por si só não estabelece consentimento.
1. Proponha regras de qualificação com cancelamentos de inscrição, marketing suspenso e supressões inválidas de email. Usar qualificação `AND` (clique no email `OR` preenchimento de formulário). Defina o tratamento nulo.
1. Após a aprovação, configure todas as regras e a lógica personalizada com a janela UTC exata, substituindo as restrições de data padrão.
1. Verifique as regras e datas salvas antes de retornar a contagem qualificada. Não use uma lista vazia ou não verificada como um público-alvo.&quot;

### Auditoria de um público de reengajamento

&quot;Auditoria da Smart List [ID da Smart List] em [espaço de trabalho] para pessoas qualificadas na [região] que foram criadas antes da janela de 90 dias que termina em [data e hora de início, incluindo fuso horário] e que não clicaram em um email de marketing nem preencheram um formulário de marketing durante essa janela.

1. Inspecionar regras, datas e dependências. Comparar consentimento e supressões com a [política de consentimento]. Divulgar consumidores desconhecidos.
1. Lógica de proposta: `AND` elegível criado antes da janela `AND NOT` clicar na janela `AND NOT` preencheu um formulário na janela. Isso não exclui outros engajamentos.
1. Preservar critérios não relacionados. Para listas compartilhadas ou ativas, pergunte se deseja clonar para [destino aprovado] ou editar no local.
1. Após a aprovação, aplique as alterações, verifique as configurações e compare as contagens. Relatar dependências não resolvidas. Não reconecte campanhas nem envie mensagens.&quot;

### Relatório sobre aquisição de lead

&quot;Produza um relatório de aquisição e envolvimento de cliente potencial somente leitura para [espaço de trabalho ou escopo] durante os 90 dias que terminam em [data e hora de início, incluindo fuso horário]. Use o [fuso horário dos relatórios] para grupos semanais.

1. Confirme campos, tipos de atividade e escopo. Relate restrições de escopo não suportadas em vez de incluir dados não relacionados.
1. Extrair clientes em potencial por tempo de criação em blocos de no máximo 31 dias. Enfileirar e pesquisar tarefas com backoff limitado e, em seguida, recuperar arquivos. Desduplicar por ID de cliente potencial e impor a janela UTC.
1. Mostrar grupos de [origem, região ou campo de produto] da aquisição semanal. Incluir taxas de campos ausentes e qualificação atual usando a [definição de qualificação].
1. Recupere atividades de clique e preenchimento de formulário de coorte. Separe as contagens de eventos de pessoas únicas e calcule o compartilhamento engajado. Não generalize para todo o banco de dados.
1. Retorna tabelas, mapeamentos de campo, cobertura e três conclusões. Inclua um CSV se as ferramentas de arquivo estiverem disponíveis.&quot;

### Comparar desempenho de email

&quot;Analise o [escopo de email ou programa] durante os 90 dias que terminam em [data e hora de início, incluindo o fuso horário], com tendências semanais em [fuso horário de relatórios]. Não altere ativos ou registros de cliente potencial.

1. Resolva IDs de email e tipos de atividades. Recupere todas as páginas para envios, entregas, aberturas, cliques, devoluções e cancelamentos de subscrição na janela UTC e no escopo do ativo.
1. Relate contagens de eventos e pessoas distintas por email. Separe os iniciadores e os cliques brutos das taxas de coorte de recipients definidas abaixo.
1. Classificar emails que atendem a [contagem mínima entregue]. Retorne tabelas de email e semanais, um CSV, se disponível, e três recomendações.
1. Divulgar limites de rastreamento e atribuição. Os bots de filtro ou os envios individuais de atributo são feitos somente com campos confiáveis. Não reivindicar paridade com o relatório nativo de desempenho de email.&quot;

### Investigar uma jornada de cliente potencial

&quot;Crie uma visão geral de interação de 90 dias somente leitura para [email ou ID de cliente potencial], terminando em [data e hora de início, incluindo fuso horário], opcionalmente limitado ao [escopo do programa].

1. Resolva a ID de cliente potencial e os tipos de atividade disponíveis. Pergunte a qual pessoa verificar se o email corresponde a várias IDs.
1. Recuperar interações registradas, incluindo atividades de programa e lista. Incluir ciclo de vida ou alterações de pontuação somente onde estiverem disponíveis.
1. Crie uma linha do tempo em [fuso horário dos relatórios] e resolva as IDs de ativos. Resuma as contagens e o primeiro e o último envolvimento observado, com campos atuais relevantes.
1. Distinguir o histórico registrado do estado atual e divulgar as lacunas. Retorne um CSV de resumo e linha do tempo, se disponível. Omitir informações pessoais não relacionadas. Não inscreva, marque ou entre em contato com o lead.&quot;

### Preparar uma revisão de formulário

&quot;Prepare uma cópia revisada do [nome ou ID do formulário de origem] como [novo nome do formulário] na [pasta ou programa de destino], [espaço de trabalho], sem publicá-lo.

1. Inspecione as configurações e dependências. Resolva os campos Email e API da empresa e verifique se há duplicatas de destino.
1. Proponha o email obrigatório, a Empresa opcional e os rótulos acima das entradas com [rótulos de privacidade aprovados e texto de ajuda]. Preservar todas as outras configurações, incluindo o consentimento e o comportamento de agradecimento.
1. Após a aprovação, clone e aplique as alterações acordadas. Verifique com relação à origem e retorne a ID do formulário, o URL, se disponível, e quaisquer falhas de verificação.
1. Lista as verificações de envio manual para validação de campo, estado do visitante e consentimento. Inclua valores ocultos e navegação de agradecimento. Deixe a publicação e a substituição da incorporação pendentes; as leituras de configuração não verificam os envios.&quot;

## Exemplos adicionais de workflow

Use esses prompts com a instrução compartilhada.

| Tarefa | Exemplo de prompt |
| ---- | -------------- |
| Inspecionar a instância | &quot;No [espaço de trabalho], resuma as pastas, tipos de programas, canais e marcas disponíveis relevantes para a [tarefa de marketing]. Não altere os dados.&quot; |
| Criar um programa e uma campanha | &quot;Proponha o [nome do programa] com o [tipo de programa e canal] no [espaço de trabalho e pasta], e o [nome da campanha] da campanha inteligente nele. Descubra como configurar a campanha como executável e referenciar o [nome ou ID da Smart List]. Mostrar etapas e bloqueadores compatíveis e aguardar aprovação. Não execute nem programe isso.&quot; |
| Atualizar Smart Lists compartilhadas | &quot;Localize as Smart Lists usadas por [programas] e proponha adicionar [filtros]. Relatar consumidores conhecidos e lacunas de descoberta. Mostre cada diferença de regra e lógica e proponha clones para listas compartilhadas ativas. Aguarde a aprovação antes de fazer as alterações.&quot; |
| Mover uma lista estática | &quot;No Workspace padrão, inspecione a lista estática ND Diretors de marketing no ND Nurture Program em Programas de marketing ativos. Proponha a mudança para o Programa de Fomento dos EUA. Verifique as dependências e os conflitos de destino, confirme se existe uma operação de movimentação e aguarde a aprovação. Não substitua a cópia ou a exclusão.&quot; |
| Importar uma lista estática | &quot;Inspecione o arquivo anexado para importação na lista estática ND Marketing Diretors in US Nurture Program, Default Workspace. Proponha mapeamentos de campo, tratamento de duplicatas, criação de lista necessária e atualizações de associação. Aguarde a aprovação antes de importar. Se o upload ou importação de arquivo não estiver disponível, relate as etapas manuais.&quot; |
| Criar um formulário | &quot;Proponha um formulário chamado Convidar líderes técnicos em um programa de apoio em Programas de marketing ativos. Resolva nomes de API de campo para Nome, Sobrenome, Empresa, Endereço de email e Cargo. Confirme os campos obrigatórios e os requisitos de consentimento comigo. Aguarde a aprovação antes da criação e deixe o formulário não publicado.&quot; |
| Comparar resultados do CRM | &quot;Usando conexões aprovadas do Marketo e do CRM, compare [programas] por [métrica de desempenho e janela de data]. Proponha chaves de junção e explique os limites de atribuição. Relatar resultados de conversão agregados e registros sem correspondência. Não alegue que uma interação de marketing causou uma venda.&quot; |
| Preparar uma entrega de cliente em potencial | &quot;Localizar clientes em potencial no [escopo aprovado] com pontuações acima do [limite] que foram criados há mais de [idade em dias]. Retorne apenas [campos aprovados] e um resumo de cobertura. Se o arquivo aprovado e as ferramentas do Slack estiverem conectados, prepare uma planilha no [local aprovado] e uma mensagem de rascunho para [destinatário ou canal]. Verifique o recipient e aguarde aprovação separada antes de compartilhar.&quot; |

## Definições e limites dos relatórios

Inclua essas definições em solicitações de análise.

### Intervalos de tempo e cobertura

Uma janela de 90 dias é de 90 vezes 24 horas, não três meses. Inclua o início e exclua o final. Relate os limites UTC e o fuso horário do agrupamento semanal.

Use `createdAt` para aquisição; `updatedAt` mede a modificação, não o envolvimento. Extratos de leads não são exportações de atividades.

Verifique os limites de recuperação, recupere todas as páginas e desduplique por ID de atividade. Relate a cobertura e o escopo reais, com campos ausentes e limites de recuperação. Rotular resultados incompletos como parciais.

### Métricas de email

Meça pessoas únicas por email na janela, não envios individuais:

* **Destinatários enviados:** IDs de cliente potencial distintas com um envio na janela para o email.
* **Destinatários entregues:** Destinatários enviados que também têm uma entrega na janela para esse email.
* **Abertores:** Entregou destinatários com uma janela aberta para esse email.
* **Clickers:** Entregou recipients com um clique na janela para esse email.

| Métrica | Definição |
| ------ | ---------- |
| Taxa de entrega exclusiva observada | Destinatários entregues divididos por destinatários enviados, expressos como uma porcentagem. |
| Taxa de aberturas únicas | Abertores divididos por recipients entregues, expressos como uma porcentagem. |
| Taxa de cliques únicos | Cliques divididos por recipients entregues, expressos como uma porcentagem. |
| Taxa de cliques para abrir únicos | Pessoas divididas por iniciadores e clicadores, expresso como uma porcentagem. |

Use N/D para denominadores zero. Incluir contagens distintas brutas e contagens de eventos. Não estime deliveries subtraindo devoluções de envios.

Relate eventos sem correspondência e o corte da resposta; os envios e as respostas podem cair em lados opostos da janela. Revelar deliveries ausentes e limites de rastreamento de proxies, scanners ou envios repetidos.

### Estado atual e histórico

Os campos atuais e as contagens de Smart Lists não estabelecem o estado anterior. Use as atividades retidas para o histórico. Os eventos de lista estática não estabelecem o histórico de associação de lista inteligente e os eventos ausentes não provam que uma interação nunca ocorreu.

Para obter informações sobre como os dados são tratados com a IA do [!DNL Marketo] e o servidor MCP [!DNL Marketo Engage], consulte [Informações de Dados](https://experienceleague.adobe.com/pt-br/docs/marketo/using/product-docs/marketo-ai/data-information).