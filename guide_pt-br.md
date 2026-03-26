# Certificação Claude Certified Architect -- Foundations

## Guia de Estudo (Baseado no Guia Oficial do Exame)

---

## Introdução

A certificação **Claude Certified Architect -- Foundations** valida que um profissional é capaz de tomar decisões fundamentadas sobre compensações (trade-offs) ao implementar soluções reais baseadas no Claude. O exame avalia conhecimentos fundamentais em Claude Code, Claude Agent SDK, Claude API e Model Context Protocol (MCP) -- as tecnologias principais para criar aplicações de produção com o Claude.

As questões do exame são baseadas em cenários realistas da prática: construção de sistemas de agentes para suporte ao cliente, projeto de pipelines de pesquisa multiagente, integração do Claude Code em CI/CD, criação de ferramentas de produtividade para desenvolvedores e extração de dados estruturados de documentos não estruturados.

---

## Candidato Alvo

O candidato ideal é um **arquiteto de soluções (solution architect)** que projeta e implementa aplicações de produção com o Claude. É necessária experiência prática de pelo menos 6 meses com as seguintes tecnologias:

- **Claude Agent SDK** -- orquestração multiagente, delegação para subagentes, integração de ferramentas, hooks de ciclo de vida
- **Claude Code** -- CLAUDE.md, servidores MCP, Agent Skills, modo de planejamento
- **Model Context Protocol (MCP)** -- ferramentas e recursos para integração com backend
- **Engenharia de Prompt** -- esquemas JSON, exemplos few-shot, padrões de extração de dados
- **Janelas de Contexto** -- trabalho com documentos longos, transferências multiagente
- **Pipelines de CI/CD** -- revisões automáticas de código, geração de testes
- **Escalação e Confiabilidade** -- tratamento de erros, human-in-the-loop

---

## Formato do Exame

| Parâmetro | Valor |
|---|---|
| Tipo de questões | Múltipla escolha (1 correta de 4) |
| Pontuação | Escala de 100--1000, pontuação mínima para aprovação **720** |
| Penalidade por chute | Nenhuma (responda a todas as questões!) |
| Cenários | 4 de 6 possíveis (selecionados aleatoriamente) |

---

## Conteúdo do Exame: 5 Domínios

| Domínio | Peso |
|---|---|
| 1. Arquitetura de Agentes e Orquestração | **27%** |
| 2. Projeto de Ferramentas e Integração MCP | **18%** |
| 3. Configuração e Fluxos de Trabalho do Claude Code | **20%** |
| 4. Engenharia de Prompt e Saída Estruturada | **20%** |
| 5. Gerenciamento de Contexto e Confiabilidade | **15%** |

---

## Cenários do Exame

### Cenário 1: Agente de Suporte ao Cliente
Você está criando um agente para lidar com devoluções, disputas de faturas e problemas de conta usando o Claude Agent SDK. O agente utiliza ferramentas MCP (`get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`). O objetivo é 80%+ de resolução no primeiro contato com escalação correta.

### Cenário 2: Geração de Código com Claude Code
Você utiliza o Claude Code para acelerar o desenvolvimento: geração de código, refatoração, depuração e documentação. É necessário integrá-lo com comandos slash personalizados, configurações CLAUDE.md e entender quando usar o modo de planejamento.

### Cenário 3: Sistema de Pesquisa Multiagente
Um agente coordenador delega tarefas a subagentes especializados: pesquisa na web, análise de documentos, síntese e geração de relatórios. O sistema deve criar relatórios completos com citações.

### Cenário 4: Ferramentas de Produtividade para Desenvolvedores
Um agente ajuda engenheiros a explorar bases de código desconhecidas, gerar código boilerplate e automatizar tarefas rotineiras. São utilizadas ferramentas integradas (Read, Write, Bash, Grep, Glob) e servidores MCP.

### Cenário 5: Claude Code para Integração Contínua
Integração do Claude Code no pipeline de CI/CD para revisões automáticas de código, geração de testes e feedback sobre pull requests. Os prompts devem ser projetados para minimizar falsos positivos.

### Cenário 6: Extração de Dados Estruturados
O sistema extrai informações de documentos não estruturados, valida a saída usando esquemas JSON e mantém alta precisão. Deve lidar corretamente com casos de borda.

---

# Documentação Oficial

| Recurso | URL |
|---|---|
| **Claude API -- Messages** | https://platform.claude.com/docs/en/api/messages |
| **Claude API -- Tool Use** | https://platform.claude.com/docs/en/build-with-claude/tool-use |
| **Claude API -- Message Batches** | https://platform.claude.com/docs/en/build-with-claude/message-batches |
| **Claude Agent SDK -- Visão Geral** | https://platform.claude.com/docs/en/agent-sdk/overview |
| **Claude Agent SDK -- Hooks** | https://platform.claude.com/docs/en/agent-sdk/hooks |
| **Claude Agent SDK -- Subagents** | https://platform.claude.com/docs/en/agent-sdk/subagents |
| **Claude Agent SDK -- Sessions** | https://platform.claude.com/docs/en/agent-sdk/sessions |
| **Model Context Protocol (MCP)** | https://modelcontextprotocol.io/ |
| **MCP -- Tools** | https://modelcontextprotocol.io/docs/concepts/tools |
| **MCP -- Resources** | https://modelcontextprotocol.io/docs/concepts/resources |
| **MCP -- Servers** | https://modelcontextprotocol.io/docs/concepts/servers |
| **Claude Code -- Documentação** | https://code.claude.com/docs/en/overview |
| **Claude Code -- CLAUDE.md e Memória** | https://code.claude.com/docs/en/memory |
| **Claude Code -- Skills (incl. comandos slash)** | https://code.claude.com/docs/en/skills |
| **Claude Code -- Hooks** | https://code.claude.com/docs/en/hooks |
| **Claude Code -- Sub-agents** | https://code.claude.com/docs/en/sub-agents |
| **Claude Code -- MCP Integration** | https://code.claude.com/docs/en/mcp |
| **Claude Code -- GitHub Actions CI/CD** | https://code.claude.com/docs/en/github-actions |
| **Claude Code -- GitLab CI/CD** | https://code.claude.com/docs/en/gitlab-ci-cd |
| **Claude Code -- Headless (modo não interativo)** | https://code.claude.com/docs/en/headless |
| **Guia de Engenharia de Prompt** | https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview |
| **Extended Thinking** | https://platform.claude.com/docs/en/build-with-claude/extended-thinking |
| **Anthropic Cookbook (exemplos de código)** | https://github.com/anthropics/anthropic-cookbook |

---

# PARTE I: BASE TEÓRICA

Nesta parte, toda a teoria necessária para passar com sucesso no exame é analisada detalhadamente. O material é organizado por tecnologias e conceitos, e não por domínios de exame -- isso permite entender cada tópico de forma mais profunda.

---

# Capítulo 1: Claude API -- Bases da Interação com o Modelo

> Documentação: [Messages API](https://platform.claude.com/docs/en/api/messages) | [Prompt Engineering](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)

## 1.1 Estrutura da Requisição API

A API do Claude funciona no princípio de "requisição-resposta". Cada requisição para a Claude Messages API contém:

```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 1024,
  "system": "Você é um assistente útil.",
  "messages": [
    {"role": "user", "content": "Olá!"},
    {"role": "assistant", "content": "Olá!"},
    {"role": "user", "content": "Como você está?"}
  ],
  "tools": [...],
  "tool_choice": {"type": "auto"}
}
```

**Campos principais:**
- `model` -- escolha do modelo (claude-opus-4-6, claude-sonnet-4-6, claude-haiku-4-5)
- `max_tokens` -- número máximo de tokens na resposta
- `system` -- prompt de sistema (define o comportamento do modelo)
- `messages` -- histórico da conversa (obrigatório enviar o histórico completo para manter a coerência)
- `tools` -- definições das ferramentas disponíveis
- `tool_choice` -- estratégia de escolha da ferramenta

## 1.2 Papéis das Mensagens

No array `messages`, são utilizados três papéis:
- `user` -- mensagens do usuário
- `assistant` -- respostas do modelo (incluídas ao enviar o histórico)
- `tool` -- resultados da chamada de ferramentas (o papel não é indicado explicitamente, é um bloco de conteúdo `tool_result`)

**Criticamente importante:** em cada requisição de API, é necessário enviar o **histórico completo da conversa**. O modelo não mantém estado entre requisições -- cada chamada é independente.

## 1.3 Campo stop_reason na Resposta

A resposta da Claude API contém o campo `stop_reason`, que define por que o modelo parou a geração:

| Valor | Descrição | Ação |
|---|---|---|
| `"end_turn"` | O modelo terminou sua resposta | Mostrar o resultado ao usuário |
| `"tool_use"` | O modelo deseja chamar uma ferramenta | Executar a ferramenta, retornar o resultado |
| `"max_tokens"` | Limite de tokens atingido | Resposta cortada, pode ser necessário aumentar o limite |
| `"stop_sequence"` | Sequência de parada encontrada | Processar dependendo da lógica |

Para sistemas de agentes, os mais importantes são `"tool_use"` e `"end_turn"` -- eles controlam o ciclo do agente.

## 1.4 Prompt de Sistema (system prompt)

O prompt de sistema é uma mensagem especial que define o contexto e as regras de comportamento do modelo. Ele:
- Não faz parte do array `messages`, sendo enviado separadamente no campo `system`
- Tem prioridade sobre as mensagens do usuário
- É carregado uma vez e atua durante toda a conversa
- É usado para definir o papel, restrições e formato de saída

**Importante para o exame:** as formulações no prompt de sistema podem criar associações não intencionais com ferramentas. Por exemplo, a instrução "sempre verifique o cliente" pode forçar o modelo a chamar `get_customer` com muita frequência, mesmo quando não for necessário.

## 1.5 Janela de Contexto

A janela de contexto é o volume total de texto (em tokens) que o modelo pode processar simultaneamente. Inclui:
- Prompt de sistema
- Todo o histórico de mensagens
- Definições de ferramentas
- Resultados das chamadas de ferramentas

**Principais problemas da janela de contexto:**

1. **Efeito "perdido no meio" (lost-in-the-middle):** os modelos processam de forma confiável as informações no início e no fim de uma entrada longa, mas podem ignorar dados do meio. A solução é colocar as informações cruciais no início ou no fim.

2. **Acúmulo de resultados de ferramentas:** cada chamada de ferramenta adiciona o resultado ao contexto. Se uma ferramenta retorna mais de 40 campos e apenas 5 são relevantes -- 87% do contexto é desperdiçado.

3. **Sumarização progressiva:** ao condensar o histórico, valores numéricos, porcentagens e datas são perdidos, transformando-se em termos vagos como "aproximadamente", "cerca de", "vários".

---

# Capítulo 2: Ferramentas (Tools) e tool_use

> Documentação: [Tool Use](https://platform.claude.com/docs/en/build-with-claude/tool-use)

## 2.1 O que é tool_use

`tool_use` é o mecanismo que permite ao Claude chamar funções externas. O modelo não executa código diretamente -- ele gera uma requisição estruturada para chamar uma ferramenta, e seu código a executa e retorna o resultado.

## 2.2 Definição da Ferramenta

Cada ferramenta é definida por um esquema JSON:

```json
{
  "name": "get_customer",
  "description": "Procura um cliente por e-mail ou ID. Retorna o perfil do cliente, incluindo nome, e-mail, histórico de pedidos e status da conta. Use esta ferramenta ANTES de lookup_order para verificar a identidade do cliente. Aceita e-mail (formato: usuario@dominio.com) ou customer_id numérico.",
  "input_schema": {
    "type": "object",
    "properties": {
      "email": {"type": "string", "description": "E-mail do cliente"},
      "customer_id": {"type": "integer", "description": "ID numérico do cliente"}
    },
    "required": []
  }
}
```

**Aspectos criticamente importantes da descrição da ferramenta:**

1. **A descrição é o principal mecanismo de escolha.** O LLM escolhe a ferramenta com base em sua descrição. Descrições mínimas ("Recupera informações do cliente") levam a escolhas erradas entre ferramentas semelhantes.

2. **Inclua na descrição:**
   - O que exatamente a ferramenta faz e retorna
   - Formatos de entrada e exemplos de valores
   - Casos de borda e restrições
   - Quando usar esta ferramenta vs alternativas semelhantes

3. **Evite:** descrições idênticas ou sobrepostas para ferramentas diferentes. Se `analyze_content` e `analyze_document` tiverem descrições quase idênticas -- o modelo ficará confuso.

4. **Preferência de ferramentas integradas sobre MCP:** Agentes podem preferir ferramentas integradas (Read, Grep) em vez de ferramentas MCP com funcionalidade análoga. Para evitar isso, reforce as descrições das ferramentas MCP — indique vantagens específicas, dados únicos ou contexto que as ferramentas integradas não fornecem.

## 2.3 Parâmetro tool_choice

O `tool_choice` controla como o modelo seleciona as ferramentas:

| Valor | Comportamento | Quando usar |
|---|---|---|
| `{"type": "auto"}` | O modelo decide: chamar ferramenta ou responder com texto | Por padrão, para a maioria dos casos |
| `{"type": "any"}` | O modelo é **obrigado** a chamar alguma ferramenta | Quando é necessária uma saída estruturada garantida |
| `{"type": "tool", "name": "extract_metadata"}` | O modelo é **obrigado** a chamar uma ferramenta específica | Para forçar a ordem de execução |

**Cenários importantes:**
- `tool_choice: "any"` + várias ferramentas de extração -- o modelo escolherá a adequada, mas retornará garantidamente dados estruturados
- Escolha forçada -- quando é necessário garantir um primeiro passo específico (por exemplo, primeiro `extract_metadata`, depois o enriquecimento)

## 2.4 Esquemas JSON para Saída Estruturada

O uso de `tool_use` com esquemas JSON é a forma **mais confiável** de obter saída estruturada do Claude. Ele:
- Garante a correção sintática do JSON (sem parênteses não fechados, vírgulas extras)
- Garante a conformidade com a estrutura (campos necessários estão presentes)
- **NÃO garante** a correção semântica (os valores podem estar incorretos)

**Design do esquema -- princípios fundamentais:**

```json
{
  "type": "object",
  "properties": {
    "category": {
      "type": "string",
      "enum": ["bug", "feature", "docs", "unclear", "other"]
    },
    "category_detail": {
      "type": ["string", "null"],
      "description": "Detalhes se category = 'other' ou 'unclear'"
    },
    "severity": {
      "type": "string",
      "enum": ["critical", "high", "medium", "low"]
    },
    "confidence": {
      "type": "number",
      "minimum": 0,
      "maximum": 1
    },
    "optional_field": {
      "type": ["string", "null"],
      "description": "Null se a informação não for encontrada na fonte"
    }
  },
  "required": ["category", "severity"]
}
```

**Regras de projeto de esquemas:**
1. **Required vs Optional:** marque campos como required apenas se a informação estiver sempre disponível. Campos obrigatórios forçam o modelo a fabricar valores se eles não estiverem na fonte.
2. **Campos Nullable:** use `"type": ["string", "null"]` para informações que podem estar ausentes. O modelo retornará `null` em vez de inventar.
3. **Enum com "other":** para categorização, adicione `"other"` + string de detalhes, para não perder dados fora das categorias predefinidas.
4. **Enum "unclear":** para casos em que o modelo não pode determinar com precisão a categoria -- é melhor um "unclear" honesto do que uma categoria errada.

## 2.5 Diferença entre Erros Sintáticos e Semânticos

| Tipo de Erro | Exemplo | Solução |
|---|---|---|
| **Sintático** | JSON inválido, tipo de campo incorreto | tool_use com esquema JSON (elimina completamente) |
| **Semântico** | Somas não batem, valor no campo errado, fabricação | Verificações de validação, repetição com feedback, auto-correção |

---

# Capítulo 3: Claude Agent SDK -- Construção de Sistemas de Agentes

> Documentação: [Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview) | [Hooks](https://platform.claude.com/docs/en/agent-sdk/hooks) | [Subagents](https://platform.claude.com/docs/en/agent-sdk/subagents) | [Sessions](https://platform.claude.com/docs/en/agent-sdk/sessions)

## 3.1 O que é o Ciclo do Agente (Agentic Loop)

O ciclo do agente é o padrão principal para a execução autônoma de tarefas. O modelo não apenas responde a uma pergunta, mas executa uma sequência de ações:

```
1. Enviar requisição ao Claude com ferramentas
2. Receber a resposta
3. Verificar stop_reason:
   - "tool_use" -> executar a ferramenta, adicionar o resultado ao histórico, ir para o passo 1
   - "end_turn" -> tarefa concluída, mostrar o resultado ao usuário
4. Repetir até a conclusão
```

**Esta é uma abordagem orientada pelo modelo (model-driven):** o Claude decide por si mesmo qual ferramenta chamar em seguida, com base no contexto e nos resultados das ações anteriores. Isso o diferencia de árvores de decisão predefinidas, onde a sequência de ações é fixada rigidamente.

**Antipadrões (o que evitar):**
- Analisar o texto do assistente para determinar a conclusão ("Tarefa concluída" no texto da resposta)
- Definir um limite arbitrário de iterações (max_iterations=5) como mecanismo principal de parada
- Verificar o conteúdo textual da resposta como indicador de conclusão

**Abordagem correta:** o único sinal confiável de conclusão é `stop_reason == "end_turn"`.

## 3.2 Configuração do AgentDefinition

`AgentDefinition` é o objeto de configuração do agente no Claude Agent SDK:

```python
agent = AgentDefinition(
    name="customer_support",
    description="Lida com solicitações de clientes sobre devoluções e problemas com pedidos",
    system_prompt="Você é um agente de suporte ao cliente...",
    allowed_tools=["get_customer", "lookup_order", "process_refund", "escalate_to_human"],
    # Para o coordenador:
    # allowed_tools=["Task", "get_customer", ...]
)
```

**Parâmetros principais:**
- `name` / `description` -- identificação e descrição do agente
- `system_prompt` -- prompt de sistema com instruções
- `allowed_tools` -- lista de ferramentas permitidas (princípio do privilégio mínimo)

## 3.3 Hub-and-spoke: Coordenador e Subagentes

A arquitetura multiagente é construída segundo o princípio "hub-and-spoke" (topologia em estrela):

```
         Coordenador
        /     |      \
  Subagente1 Subagente2 Subagente3
  (pesquisa)  (análise)  (síntese)
```

**O Coordenador é responsável por:**
- Decomposição da tarefa em subtarefas
- Decidir quais subagentes são necessários (escolha dinâmica, não sempre todo o pipeline)
- Delegar tarefas aos subagentes
- Agregação e validação de resultados
- Tratamento de erros e tentativas de repetição
- Comunicação dos resultados ao usuário

**Princípio crítico: os subagentes têm contexto isolado.**
- Os subagentes **NÃO herdam** o histórico da conversa do coordenador automaticamente
- Todo o contexto deve ser **explicitamente passado** no prompt do subagente
- Os subagentes não compartilham memória entre as chamadas
- Toda a comunicação passa pelo coordenador (para observabilidade e controle de erros)

## 3.4 Ferramenta Task para Geração de Subagentes

Os subagentes são gerados através da ferramenta `Task`:

```python
# allowedTools do coordenador deve incluir "Task"
coordinator_agent = AgentDefinition(
    allowed_tools=["Task", "get_customer"]
)
```

**Passagem explícita de contexto -- obrigatória:**
```
# Ruim: o subagente não conhece o contexto
Task: "Analise o documento"

# Bom: contexto completo no prompt
Task: "Analise o seguinte documento.
Documento: [texto completo do documento]
Resultados da pesquisa anterior: [resultados da pesquisa na web]
Requisitos de formato de saída: [esquema]"
```

**Geração paralela:** o coordenador pode chamar várias `Task` em uma única resposta -- os subagentes serão iniciados em paralelo:

```
# Uma resposta do coordenador contém:
Task 1: "Pesquisa de artigos sobre o tema X"
Task 2: "Análise do documento Y"
Task 3: "Pesquisa de artigos sobre o tema Z"
# Todos os três serão iniciados simultaneamente
```

## 3.5 Hooks no Agent SDK

Hooks são mecanismos de interceptação e transformação em pontos específicos do ciclo de vida do agente.

**PostToolUse** -- intercepta o resultado da ferramenta antes de passá-lo ao modelo:
```python
# Exemplo: normalização de formatos de datas de diferentes ferramentas MCP
@hook("PostToolUse")
def normalize_dates(tool_result):
    # Converter Unix timestamp -> ISO 8601
    # Converter "Mar 5, 2025" -> "2025-03-05"
    return normalized_result
```

**Hook de interceptação de chamadas de saída** -- bloqueia ações que violam a política:
```python
# Exemplo: bloqueio de devoluções superiores a $500
@hook("PreToolUse")
def enforce_refund_limit(tool_call):
    if tool_call.name == "process_refund" and tool_call.args.amount > 500:
        return redirect_to_escalation(tool_call)
```

**Diferença fundamental: hooks vs instruções de prompt**

| Característica | Hooks | Instruções de Prompt |
|---|---|---|
| Garantia | **Determinística** (100%) | **Probabilística** (>90%, mas não 100%) |
| Quando usar | Regras de negócio críticas, operações financeiras, compliance | Preferências gerais, recomendações, formatação |
| Exemplo | Bloqueio de devoluções >$500 | "Tente resolver o problema antes da escalação" |

**Regra:** quando o erro tem consequências financeiras, jurídicas ou de segurança -- use hooks, não prompts.

## 3.6 fork_session e Gerenciamento de Sessões

**`--resume <session-name>`** -- retomada de uma sessão nomeada:
```bash
claude --resume investigation-auth-bug
```
- Continua a conversa anterior com o contexto salvo
- Útil para investigações longas em várias sessões
- Risco: se os arquivos mudaram desde a última sessão, os resultados das ferramentas podem estar desatualizados

**`fork_session`** -- criação de uma ramificação independente de uma base comum:
```
Investigação da base de código
         |
    fork_session
    /           \
Abordagem A:   Abordagem B:
Redux          Context API
```

- Ambos os forks herdam o contexto até o ponto de ramificação
- Depois disso, desenvolvem-se de forma independente
- Útil para comparar abordagens ou testar estratégias

**Quando iniciar uma nova sessão em vez de retomar:**
- Os resultados das ferramentas estão desatualizados (arquivos mudaram)
- Passou muito tempo e o contexto degradou
- É melhor começar com "Aqui está um breve resumo do que descobrimos: ..." do que retomar com dados antigos

---

# Capítulo 4: Model Context Protocol (MCP)

> Documentação: [MCP](https://modelcontextprotocol.io/) | [Tools](https://modelcontextprotocol.io/docs/concepts/tools) | [Resources](https://modelcontextprotocol.io/docs/concepts/resources) | [Servers](https://modelcontextprotocol.io/docs/concepts/servers)

## 4.1 O que é MCP

O Model Context Protocol (MCP) é um protocolo aberto para conectar sistemas externos ao Claude. O MCP define três tipos principais de recursos:

1. **Tools (ferramentas)** -- funções que o agente pode chamar para executar ações (operações CRUD, requisições a APIs, execução de comandos)
2. **Resources (recursos)** -- dados aos quais o agente pode recorrer para obter contexto (documentação, esquemas de BD, catálogos de conteúdo)
3. **Prompts (prompts)** -- modelos de prompts predefinidos para tarefas típicas

## 4.2 Servidores MCP

Um servidor MCP é um processo que implementa o protocolo MCP e fornece ferramentas/recursos. Ao conectar-se a um servidor MCP:
- Todas as ferramentas são descobertas automaticamente
- Ferramentas de todos os servidores conectados estão disponíveis simultaneamente
- As descrições das ferramentas definem como o modelo as utilizará

## 4.3 Configuração de Servidores MCP

**Configuração do projeto (`.mcp.json`)** -- para uso em equipe:
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    },
    "jira": {
      "command": "npx",
      "args": ["-y", "mcp-server-jira"],
      "env": {
        "JIRA_TOKEN": "${JIRA_TOKEN}"
      }
    }
  }
}
```

**Aspectos principais:**
- O arquivo `.mcp.json` é armazenado na raiz do projeto e gerenciado via VCS
- Variáveis de ambiente (`${GITHUB_TOKEN}`) são usadas para segredos -- os próprios tokens não são commitados
- Disponível para todos os participantes do projeto

**Configuração do usuário (`~/.claude.json`)** -- para servidores pessoais/experimentais:
- Armazenado no diretório home do usuário
- Não é transmitido via VCS
- Adequado para experimentos pessoais e testes

**Escolha de servidores:**
- Para integrações padrão (Jira, GitHub, Slack) -- prefira servidores MCP da comunidade existentes
- Servidores próprios -- apenas para fluxos de trabalho únicos específicos da equipe

## 4.4 Flag isError no MCP

Em caso de erro em uma ferramenta MCP, é utilizada a flag `isError: true` na resposta. Isso sinaliza ao agente que a chamada falhou.

**Erro estruturado (correto):**
```json
{
  "isError": true,
  "content": {
    "errorCategory": "transient",
    "isRetryable": true,
    "message": "Serviço temporariamente indisponível. Timeout ao acessar a API de pedidos.",
    "attempted_query": "order_id=12345",
    "partial_results": null
  }
}
```

**Erro genérico (antipadrão):**
```json
{
  "isError": true,
  "content": "A operação falhou"
}
```

Um erro genérico não fornece ao agente informações para tomar uma decisão -- repetir a tentativa? mudar a requisição? escalar?

## 4.5 Recursos MCP (Resources)

Recursos são dados que o agente pode solicitar para obter contexto sem executar ações:

- Catálogos de conteúdo (lista de todas as tarefas no projeto, navegação na hierarquia)
- Esquemas de bases de dados (compreensão da estrutura de dados)
- Documentação (API reference, guias internos)
- Resumos de problemas/tarefas

**Vantagem dos recursos:** o agente não precisa fazer chamadas de ferramentas investigativas para entender os dados disponíveis. O recurso fornece um "mapa" imediatamente.

---

# Capítulo 5: Claude Code -- Configuração e Fluxos de Trabalho

> Documentação: [Claude Code](https://code.claude.com/docs/en/overview) | [Memory / CLAUDE.md](https://code.claude.com/docs/en/memory) | [Skills](https://code.claude.com/docs/en/skills) | [MCP](https://code.claude.com/docs/en/mcp) | [Hooks](https://code.claude.com/docs/en/hooks) | [Sub-agents](https://code.claude.com/docs/en/sub-agents) | [GitHub Actions](https://code.claude.com/docs/en/github-actions) | [Headless](https://code.claude.com/docs/en/headless)

## 5.1 Hierarquia do CLAUDE.md

CLAUDE.md -- arquivo(s) com instruções para o Claude Code. Existe uma hierarquia com três níveis:

```
1. Do usuário: ~/.claude/CLAUDE.md
   - Aplica-se apenas a este usuário
   - NÃO é transmitido via VCS
   - Preferências pessoais, estilo de trabalho

2. Do projeto: .claude/CLAUDE.md ou CLAUDE.md na raiz
   - Aplica-se a todos os participantes do projeto
   - Gerenciado via VCS
   - Padrões de codificação, testes, soluções arquiteturais

3. Do diretório: CLAUDE.md em subpastas
   - Aplica-se ao trabalhar com arquivos neste diretório
   - Convenções específicas para esta parte da base de código
```

**Erro típico:** um novo participante da equipe não recebe as instruções do projeto porque elas foram colocadas em `~/.claude/CLAUDE.md` (nível do usuário) em vez de `.claude/CLAUDE.md` (nível do projeto).

## 5.2 Sintaxe @path (importação de arquivos)

O CLAUDE.md pode referenciar arquivos externos usando a sintaxe `@path`, tornando a configuração modular:

```markdown
# CLAUDE.md do projeto

Padrões de codificação descritos em @./standards/coding-style.md
Requisitos de testes veja em @./standards/testing-requirements.md
Visão geral do projeto em @README.md e dependências em @package.json
```

**Regras da sintaxe `@path`:**
- Use `@` diretamente antes do caminho do arquivo (sem espaço)
- Suporta caminhos relativos e absolutos
- Caminhos relativos são resolvidos em relação ao arquivo que os contém
- Profundidade máxima de importações aninhadas -- 5 níveis

Isso evita a duplicação e permite que cada pacote inclua apenas os padrões relevantes.

## 5.3 Diretório .claude/rules/

`.claude/rules/` -- alternativa ao CLAUDE.md monolítico para organizar as regras por temas:

```
.claude/rules/
  testing.md          -- convenções de teste
  api-conventions.md  -- convenções de API
  deployment.md       -- regras de deploy
  react-patterns.md   -- padrões React
```

**Funcionalidade chave: YAML frontmatter com campo `paths` para carregamento condicional:**

```yaml
---
paths: ["src/api/**/*"]
---

Para arquivos de API, use async/await com tratamento explícito de erros.
Cada endpoint deve retornar um wrapper de resposta padrão.
```

```yaml
---
paths: ["**/*.test.tsx", "**/*.test.ts"]
---

Os testes devem usar blocos describe/it.
Use fábricas de dados em vez de hardcode.
Não use mocks para a base de dados -- use um BD de teste.
```

**Como funciona:**
- A regra é carregada **apenas** quando o Claude Code edita um arquivo que corresponde ao padrão `paths`
- Isso economiza contexto e tokens -- regras irrelevantes não são carregadas
- Padrões Glob permitem aplicar convenções por tipo de arquivo **independentemente da localização** -- ideal para testes espalhados por toda a base de código

**Quando usar `.claude/rules/` com paths vs CLAUDE.md ao nível do diretório:**
- `.claude/rules/` com paths -- quando as convenções se aplicam a arquivos espalhados por muitos diretórios (testes, migrações)
- CLAUDE.md ao nível do diretório -- quando as convenções estão ligadas a um diretório específico e não são necessárias fora dele.

## 5.4 Comandos slash personalizados do usuário e Skills

> **Nota:** na versão atual do Claude Code, os comandos do usuário (`.claude/commands/`) foram unificados com as habilidades (`.claude/skills/`). Ambos os formatos criam comandos chamáveis via `/nome`. O guia do exame refere-se a `.claude/commands/` -- este formato ainda é suportado.

Comandos slash são modelos de prompts reutilizáveis, chamados via `/nome`:

**Formato via `.claude/commands/` (legado, suportado):**
```
.claude/commands/
  review.md        -- /review -- code review padrão
  test-gen.md      -- /test-gen -- geração de testes
```

**Formato via `.claude/skills/` (atual):**
```
.claude/skills/
  review/SKILL.md  -- /review -- com configuração frontmatter
  test-gen/SKILL.md
```

**Comandos do projeto** (`.claude/commands/` ou `.claude/skills/`):
- Armazenados no VCS, disponíveis para todos ao clonar o repositório
- Garantem a uniformidade dos fluxos de trabalho na equipe

**Comandos do usuário** (`~/.claude/commands/` ou `~/.claude/skills/`):
- Comandos pessoais, não transmitidos via VCS
- Para fluxos de trabalho individuais

## 5.5 Habilidades (Skills) -- .claude/skills/

Habilidades são comandos avançados com configuração via SKILL.md frontmatter:

```yaml
---
context: fork
allowed-tools: ["Read", "Grep", "Glob"]
argument-hint: "Caminho para o diretório para análise"
---

Analise a estrutura do código no diretório indicado.
Exiba um relatório sobre dependências e padrões arquiteturais.
```

**Parâmetros de frontmatter:**

| Parâmetro | Descrição |
|---|---|
| `context: fork` | Inicia a habilidade em um subagente isolado. A saída prolixa não polui a sessão principal |
| `allowed-tools` | Restringe as ferramentas disponíveis (segurança -- a habilidade não pode deletar arquivos se não for permitido) |
| `argument-hint` | Dica que solicita o parâmetro ao chamar sem argumentos |

**Quando usar Skill vs CLAUDE.md:**
- **Skill** -- chamada on-demand para uma tarefa específica (review, análise, geração)
- **CLAUDE.md** -- padrões e convenções universais sempre carregados

**Habilidades pessoais (`~/.claude/skills/`):**
- Crie variantes pessoais com outros nomes para não afetar os colegas

## 5.6 Modo de Planejamento (Plan Mode) vs Execução Direta

**Modo de Planejamento:**
- O modelo **apenas** investiga e planeja, sem fazer alterações
- Usa Read, Grep, Glob para investigar a base de código
- O resultado é um plano de implementação, aprovado pelo usuário
- Exploração segura sem efeitos colaterais

**Quando usar o modo de planejamento:**
- Alterações em larga escala (dezenas de arquivos)
- Várias abordagens válidas (microserviços: como definir as fronteiras?)
- Decisões arquiteturais (qual framework? qual estrutura?)
- Base de código desconhecida (necessário entender antes da alteração)
- Migrações de bibliotecas que afetam mais de 45 arquivos

**Quando usar a execução direta:**
- Correções em um único arquivo com stack trace claro
- Adição de uma única verificação de validação
- Alterações bem compreendidas e inequívocas

**Abordagem combinada:**
1. Modo de planejamento para investigação e projeto
2. Aprovação do plano pelo usuário
3. Execução direta para implementação do plano aprovado

**Explore subagent** -- subagente especializado para investigação da base de código:
- Isola a saída prolixa da descoberta do contexto principal
- Retorna apenas um resumo
- Previne o esgotamento da janela de contexto em tarefas multifásicas

## 5.7 Comando /compact

`/compact` -- comando integrado para compactação de contexto:
- Resume o histórico anterior, liberando a janela de contexto
- Usado em sessões longas de investigação, quando o contexto fica cheio com a saída prolixa das ferramentas
- Risco: perdem-se valores numéricos exatos, datas e detalhes específicos na sumarização

## 5.8 Comando /memory

`/memory` -- comando integrado para gerenciar a memória entre sessões:
- Abre o arquivo `CLAUDE.md` para edição, permitindo salvar notas, preferências e contexto
- As informações são salvas entre sessões e carregadas automaticamente ao iniciar
- Útil para armazenar: convenções do projeto, preferências do usuário, comandos frequentemente usados, contexto do trabalho atual
- Alternativa a repetir as mesmas instruções em cada sessão

## 5.9 Claude Code CLI para CI/CD

**Flag `-p` (ou `--print`):**
```bash
claude -p "Analyze this pull request for security issues"
```
- Modo não interativo: processa o prompt, exibe no stdout, finaliza
- Sem espera por entrada do usuário
- **Única forma correta** de execução em pipelines de CI/CD

**Saída estruturada para CI:**
```bash
claude -p "Review this PR" --output-format json --json-schema '{"type":"object",...}'
```
- `--output-format json` -- saída no formato JSON
- `--json-schema` -- validação da saída por esquema
- O resultado pode ser analisado para postagem automática de comentários inline em PRs

**Isolamento do contexto da sessão:**
A mesma sessão do Claude que **gerou** o código é menos eficaz para fazer o seu **review** (o modelo mantém o contexto do raciocínio e está menos propenso a contestar suas decisões). Use uma **instância independente** para o review.

**Prevenção de duplicação de comentários:**
Ao fazer um novo review após novos commits -- inclua os resultados dos reviews anteriores no contexto e instrua o Claude a relatar apenas problemas **novos ou não corrigidos**.

---

# Capítulo 6: Engenharia de Prompt -- Técnicas Avançadas

> Documentação: [Prompt Engineering](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) | [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook)

## 6.1 Few-shot Prompting

Few-shot prompting -- inclusão de 2-4 exemplos de entrada/saída no prompt para demonstrar o comportamento esperado.

**Por que o few-shot é mais eficaz que as descrições em texto:**
- A descrição textual "seja mais preciso" é interpretada de diferentes formas
- O exemplo mostra de forma inequívoca o formato esperado e a lógica das decisões
- O modelo generaliza o padrão para novos casos (não apenas repete os exemplos)

**Tipos de exemplos few-shot e sua aplicação:**

1. **Exemplos para cenários ambíguos:**
```
Solicitação: "Meu pedido está quebrado"
Ação: Chamar get_customer -> lookup_order -> verificar status.
Justificativa: "quebrado" pode significar produto danificado. Necessário verificar os detalhes do pedido.

Solicitação: "Dê-me um gerente"
Ação: Chamar imediatamente escalate_to_human.
Justificativa: O cliente solicita explicitamente um humano. Não tentar resolver autonomamente.
```

2. **Exemplos para formato de saída:**
```
Exemplo de descoberta:
{
  "location": "src/auth/login.ts:42",
  "issue": "Injeção de SQL no parâmetro username",
  "severity": "critical",
  "suggested_fix": "Usar consulta parametrizada"
}
```

3. **Exemplos para distinguir entre código aceitável e problemático:**
```
// Aceitável (não marcar):
const items = data.filter(x => x.active);

// Problema (marcar):
const items = data.filter(x => x.active == true); // Use comparação estrita ===
```

4. **Exemplos para extração de diferentes formatos de documentos:**
```
Documento com citações inline:
"Como demonstrado no estudo (Smith, 2023), o nível é de 42%."
-> {"value": "42%", "source": "Smith, 2023", "type": "inline_citation"}

Documento com bibliografia:
"O nível é de 42%. [1]"
-> {"value": "42%", "source": "reference_1", "type": "bibliography"}
```

5. **Exemplos para medidas informais (informal measurements):**
```
Texto: "aproximadamente dois punhados de arroz"
-> {"amount": "~100g", "original_text": "dois punhados", "precision": "approximate"}

Texto: "uma pitada de sal"
-> {"amount": "~1g", "original_text": "pitada", "precision": "approximate"}
```
O few-shot é especialmente eficaz para a extração de unidades de medida informais e não padronizadas, onde regras textuais não podem abranger toda a diversidade de expressões.

**Regras de normalização de formato nos prompts:**
Ao usar esquemas JSON estritos para saída estruturada, adicione regras de normalização de formato ao prompt:
```
Normalização:
- Datas: sempre ISO 8601 (YYYY-MM-DD), "ontem" -> calcular a data absoluta
- Moeda: valor numérico + código da moeda, "cinco pratas" -> {"amount": 5, "currency": "USD"}
- Porcentagens: fração decimal, "metade" -> 0.5
```
Isso evita erros semânticos, onde o esquema JSON é sintaticamente válido, mas os valores são inconsistentes.

## 6.2 Critérios Explícitos vs Instruções Vagas

**Ruim (vago):**
```
Verifique a precisão dos comentários no código.
Seja conservador, reporte apenas descobertas com alta confiança.
```

**Bom (critérios explícitos):**
```
Marque um comentário como problemático APENAS se:
1. O comentário descreve um comportamento que CONTRADIZ o comportamento real do código
2. O comentário refere-se a uma função ou variável inexistente
3. Comentário TODO/FIXME para um bug que já foi corrigido no código

NÃO marque:
- Comentários que estão apenas desatualizados estilisticamente
- Comentários com pequenas imprecisões nas formulações
- Ausência de comentários (esta é outra categoria)
```

**Definição de critérios de gravidade com exemplos:**
```
CRITICAL: Falha em tempo de execução para os usuários
  Exemplo: NullPointerException ao processar o pagamento

HIGH: Vulnerabilidade de segurança
  Exemplo: Injeção de SQL, XSS, ausência de verificação de direitos

MEDIUM: Erro lógico sem efeito imediato
  Exemplo: Ordenação incorreta, erro off-by-one

LOW: Qualidade do código
  Exemplo: Duplicação, algoritmo subótimo para pequenos dados
```

## 6.3 Prompt Chaining (cadeias de prompts)

Prompt chaining -- divisão de uma tarefa complexa em etapas focadas sucessivas:

```
Passo 1: Análise do arquivo auth.ts (apenas problemas locais)
       -> Resultado: lista de problemas no auth.ts

Passo 2: Análise do arquivo database.ts (apenas problemas locais)
       -> Resultado: lista de problemas no database.ts

Passo 3: Passagem de integração (dependências cross-file)
       -> Resultado: problemas nas junções dos módulos
```

**Por que isso é necessário:**
- Evita a **diluição da atenção (attention dilution)** -- quando o modelo recebe muitos arquivos simultaneamente, ele pode ignorar bugs em alguns arquivos, fornecendo comentários superficiais em outros
- Garante **qualidade estável** da análise para cada arquivo
- Permite analisar **separadamente** as interações cross-file

**Quando usar prompt chaining vs decomposição dinâmica:**
- **Prompt chaining** -- para tarefas previsíveis e repetitivas (review de código, migração de arquivos)
- **Decomposição dinâmica** -- para investigações abertas, onde as subtarefas tornam-se claras apenas durante o processo

## 6.4 Padrão "entrevista"

Antes da implementação da solução, o Claude faz perguntas de esclarecimento ao desenvolvedor:

```
Claude: "Antes da implementação do cache para a API, algumas perguntas:
1. Qual estratégia de invalidação de cache é preferível -- TTL ou baseada em eventos?
2. Uma data obsoleta (stale) é aceitável se o cache estiver indisponível?
3. É necessário fazer o cache ao nível de usuários individuais ou globalmente?
4. Qual o volume de dados esperado para o cache?"
```

**Quando isso é útil:**
- Domínio desconhecido (fintech, medicina, sistemas jurídicos)
- Tarefa com implicações não óbvias (estratégias de cache, modos de falha)
- Várias abordagens válidas, a escolha entre as quais depende do contexto

## 6.5 Validação e retry-with-feedback

Quando os dados extraídos não passam na validação:

```
Passo 1: Extração de dados do documento
Passo 2: Validação (Pydantic, Esquema JSON, regras de negócio)
Passo 3: Se houver erro -- nova solicitação com o contexto:
  - Documento original
  - Extração anterior (errônea)
  - Erro específico: "Campo 'total' = 150, mas a soma de line_items = 145. Verifique os valores."
```

**Quando o retry será eficaz:**
- Erros de formato (data no formato incorreto)
- Erros de estrutura (campo colocado no lugar errado)
- Divergências aritméticas (o modelo pode verificar novamente)

**Quando o retry NÃO ajudará:**
- A informação está ausente na fonte (não está no documento -- a repetição não a adicionará)
- Contexto externo (dados em outro documento, não passados ao modelo)

**Pydantic como ferramenta de validação:**
O Pydantic é uma biblioteca Python para validação de dados baseada em esquemas. No contexto do exame, são importantes:
- **Validação de estrutura:** o Pydantic verifica tipos de campos, obrigatoriedade, valores permitidos (enum) ao nível do código após receber o JSON do Claude
- **Validação semântica:** validadores personalizados verificam a lógica de negócio (soma dos itens = total, data inicial < data final)
- **Ciclos de validação/repetição:** em caso de erro de validação do Pydantic -- formamos uma mensagem de erro e enviamos ao Claude uma nova solicitação com o contexto do erro
- **Geração de esquemas JSON:** modelos Pydantic podem gerar automaticamente esquemas JSON para o parâmetro `tool_use`, garantindo uma fonte única da verdade para o esquema

## 6.6 Self-correction (autocorreção)

Padrão para detectar contradições internas:

```json
{
  "stated_total": "$150.00",
  "calculated_total": "$145.00",
  "conflict_detected": true,
  "line_items": [
    {"name": "Widget A", "price": 75.00},
    {"name": "Widget B", "price": 70.00}
  ]
}
```

O modelo extrai o valor indicado **e** o valor calculado -- se eles divergirem, a flag `conflict_detected` permite processar a divergência.

---

# Capítulo 7: Message Batches API

> Documentação: [Message Batches](https://platform.claude.com/docs/en/build-with-claude/message-batches)

## 7.1 Visão Geral

A Message Batches API permite enviar pacotes de solicitações para processamento assíncrono:

| Característica | Valor |
|---|---|
| Economia | **50%** do custo das chamadas síncronas |
| Janela de processamento | Até **24 horas** (sem garantias de SLA quanto ao atraso) |
| Multi-turn tool calling | **Não suportado** (uma solicitação = uma resposta) |
| Correlação | Campo `custom_id` para vincular a solicitação e a resposta |

## 7.2 Quando usar Batch API vs API síncrona

| Tarefa | API | Razão |
|---|---|---|
| Verificação pre-merge de PR | **Síncrona** | O desenvolvedor espera o resultado; 24 horas são inaceitáveis |
| Relatório noturno sobre dívida técnica | **Batch** | Resultado necessário pela manhã; 50% de economia |
| Auditoria de segurança semanal | **Batch** | Sem pressa; 50% de economia |
| Code review interativo | **Síncrona** | Necessária resposta imediata |
| Processamento de 10.000 documentos | **Batch** | Processamento em massa; a economia é substancial |

## 7.3 Trabalho com custom_id

```json
{
  "custom_id": "doc-invoice-2024-001",
  "params": {
    "model": "claude-sonnet-4-6",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Extraia dados de: ..."}]
  }
}
```

O `custom_id` permite:
- Vincular o resultado ao documento original
- Em caso de falha -- reenviar **apenas** os documentos que falharam
- Não processar documentos bem-sucedidos repetidamente

## 7.4 Tratamento de Falhas em Pacotes

1. Envio de um pacote de 100 documentos
2. 95 processados com sucesso, 5 -- falha (context limit exceeded)
3. Identificação dos que falharam pelo `custom_id`
4. Modificação (divisão de documentos longos em chunks)
5. Reenvio apenas dos 5 que falharam

## 7.5 Cálculo de SLA

Se o resultado for necessário em 30 horas, e a Batch API processa em até 24 horas:
- Janela de envio: 30 - 24 = **6 horas**
- Os pacotes devem ser enviados o mais tardar 24 horas antes do prazo
- Com envios frequentes -- dividir em janelas de 4 horas

---

# Capítulo 8: Estratégias de Decomposição de Tarefas

## 8.1 Pipelines Fixos (Prompt Chaining)

Cada etapa é definida antecipadamente:
```
Documento -> Extração de metadados -> Extração de dados -> Validação -> Enriquecimento -> Saída final
```

**Quando usar:**
- Estrutura da tarefa previsível (review sempre no mesmo modelo)
- Todas as etapas são conhecidas antecipadamente
- Necessária estabilidade e reprodutibilidade

## 8.2 Decomposição Adaptativa Dinâmica

As subtarefas são geradas com base nos resultados intermediários:
```
1. "Adicione testes para a base de código legada"
2. -> Primeiro: mapeamento da estrutura (Glob, Grep)
3. -> Descoberto: 3 módulos sem testes, 2 com cobertura parcial
4. -> Priorização: começar pelo módulo de pagamentos (alto risco)
5. -> No processo: descoberta de dependência de uma API externa
6. -> Adaptação: adicionar mock para a API externa antes de escrever os testes
```

**Quando usar:**
- Tarefas de investigação abertas
- Quando o volume total de trabalho não é conhecido antecipadamente
- Quando cada etapa depende dos resultados da anterior

## 8.3 Review de Código Multi-passagem

Para pull requests com mais de 10 arquivos:

```
Passagem 1 (per-file): Análise do auth.ts -> lista de problemas locais
Passagem 1 (per-file): Análise do database.ts -> lista de problemas locais
Passagem 1 (per-file): Análise do routes.ts -> lista de problemas locais
...
Passagem 2 (integração): Análise das relações entre arquivos
  -> Problemas cross-file: tipos inconsistentes, dependências cíclicas
```

**Por que uma única passagem para 14 arquivos é ruim:**
- Diluição da atenção: análise detalhada de alguns arquivos, superficial de outros
- Comentários contraditórios: o padrão é marcado como problemático em um arquivo, mas aprovado em outro
- Omissão de bugs: erros óbvios são ignorados devido à sobrecarga cognitiva

---

# Capítulo 9: Escalação e Human-in-the-Loop

## 9.1 Quando Escalar para um Humano

**Gatilhos de escalação (regras claras):**

| Situação | Ação |
|---|---|
| O cliente pede explicitamente "dê-me um gerente" | Escalação imediata, sem tentativa de resolver |
| A política não cobre a solicitação do cliente | Escalação (por exemplo, comparação de preços de concorrentes, mas a política é omissa sobre isso) |
| O agente não consegue progredir | Escalação após um número razoável de tentativas |
| Operação financeira acima do limite | Escalação (melhor através de um hook do que via prompt) |
| Múltiplas correspondências ao pesquisar um cliente | Solicitação de identificadores adicionais, não adivinhação |

**O que NÃO é um gatilho confiável:**

| Método não confiável | Por que não funciona |
|---|---|
| Análise de sentimentos | O sentimento do cliente não está correlacionado com a complexidade do caso |
| Autoavaliação de confiança do modelo (1-10) | O modelo já está incorretamente confiante em decisões erradas; mal calibrado |
| Classificador automático | Complexidade excessiva; requer dados de treinamento que podem não existir |

## 9.2 Padrões de Escalação

**Escalação imediata:**
```
Cliente: "Eu quero falar com o gerente"
Agente: [chama imediatamente escalate_to_human]
NÃO: "Eu posso ajudar com sua dúvida, deixe-me..."
```

**Escalação com tentativa de resolução:**
```
Cliente: "Meu refrigerador quebrou 2 dias após a compra"
Agente: [verifica o pedido, oferece troca na garantia]
Se o cliente estiver insatisfeito com a solução -> escalação
```

**Escalação matizada (acknowledge → resolve → escalate on reiteration):**
```
Cliente: "Isto é um absurdo, estou muito insatisfeito com a qualidade!"
Agente: [reconhece a frustração] "Eu entendo sua frustração."
       [oferece solução] "Posso oferecer uma troca ou reembolso."
Cliente: "Não, eu quero falar com alguém!"
Agente: [o cliente insiste repetidamente -> escalação imediata]
```
Princípio chave: primeiro reconhecer a emoção do cliente, depois oferecer uma solução concreta e, somente se ele insistir repetidamente, escalar. Não escalar na primeira expressão de insatisfação (isso não é o mesmo que um pedido de gerente).

**Escalação por lacuna na política:**
```
Cliente: "No concorrente X este produto está 30% mais barato, me dê um desconto"
Política: descreve apenas ajustes de preços para o próprio site
Agente: [escala -- a política não cobre a comparação de preços de concorrentes]
```

## 9.3 Protocolos de Transmissão Estruturados (Handoff)

Na escalação, o agente deve passar para o humano um resumo estruturado:

```json
{
  "customer_id": "CUST-12345",
  "customer_name": "João Silva",
  "issue_summary": "Solicitação de reembolso por produto danificado",
  "order_id": "ORD-67890",
  "root_cause": "O produto chegou danificado, fotos anexadas",
  "actions_taken": [
    "Verificado cliente via get_customer",
    "Confirmado pedido via lookup_order",
    "Oferecida troca padrão -- o cliente insiste no reembolso"
  ],
  "refund_amount": "$89.99",
  "recommended_action": "Aprovar reembolso total",
  "escalation_reason": "O cliente solicitou falar com o gerente"
}
```

O operador humano **não tem acesso ao transcript da conversa** -- ele vê apenas este resumo. Por isso, ele deve ser completo e autossuficiente.

## 9.4 Calibração de Confiança e Controle Humano

Para sistemas de extração de dados:

1. **Field-level confidence scores:** o modelo emite uma avaliação de confiança para cada campo extraído
2. **Calibração:** uso de conjuntos de validação rotulados para ajustar os limites
3. **Roteamento:**
   - Alta confiança + precisão estável -> processamento automático
   - Baixa confiança ou fonte ambígua -> review humano

**Amostragem aleatória estratificada:**
- Mesmo para extrações de alta confiança -- verifique regularmente uma amostra
- A precisão agregada de 97% pode mascarar 40% de erros em um determinado tipo de documento
- Analise a precisão por tipo de documento e por campo, não apenas no geral

---

# Capítulo 10: Tratamento de Erros em Sistemas Multiagente

## 10.1 Categorias de Erros

| Categoria | Exemplos | Repetibilidade | Ação do Agente |
|---|---|---|---|
| **Transient** | Timeout, 503, falha de rede | Sim | Repetir com backoff exponencial |
| **Validation** | Formato de entrada incorreto, campo obrigatório ausente | Não (necessário corrigir a entrada) | Alterar a solicitação e repetir |
| **Business** | Violação da política, limite excedido | Não | Explicar ao usuário, sugerir alternativa |
| **Permission** | Sem permissão de acesso | Não | Escalar |

## 10.2 Antipadrões de Tratamento de Erros

| Antipadrão | Problema | Abordagem Correta |
|---|---|---|
| Status geral "search unavailable" | O coordenador não pode tomar uma decisão de recuperação | Retornar tipo de erro, solicitação, resultados parciais, alternativas |
| Supressão silenciosa (resultado vazio = sucesso) | O coordenador pensa que não há correspondências, quando na verdade houve uma falha | Diferenciar claramente "sem resultados" de "falha na pesquisa" |
| Finalização de todo o processo em uma única falha | Perda de todos os resultados parciais | Continuar com os resultados parciais, anotar as lacunas |
| Repetições infinitas dentro do subagente | Atraso e gasto de recursos | Recuperação local (1-2 repetições), depois propagação ao coordenador |

## 10.3 Erro Estruturado do Subagente

```json
{
  "status": "partial_failure",
  "failure_type": "timeout",
  "attempted_query": "AI impact on music industry 2024",
  "partial_results": [
    {"title": "AI Music Generation Report", "url": "...", "relevance": 0.8}
  ],
  "alternative_approaches": [
    "Tentar uma pesquisa mais específica: 'AI music composition tools'",
    "Usar uma fonte de dados alternativa"
  ],
  "coverage_impact": "Não coberto: impacto da AI na produção musical"
}
```

O coordenador recebe todas as informações para decidir:
- Repetir com uma solicitação modificada?
- Usar resultados parciais?
- Envolver outro subagente?
- Continuar sem esta seção e anotar a lacuna?

## 10.4 Anotações de Cobertura na Síntese Final

```markdown
## Relatório: Impacto da AI nas Indústrias Criativas

### Artes Visuais (COBERTURA TOTAL)
[resultados da pesquisa]

### Música (COBERTURA PARCIAL -- timeout na pesquisa)
[resultados parciais]
⚠️ Nota: a cobertura desta seção é limitada devido ao timeout do agente de pesquisa.

### Literatura (COBERTURA TOTAL)
[resultados da pesquisa]
```

---

# Capítulo 11: Gerenciamento de Contexto em Sistemas de Produção

## 11.1 Extração de Fatos em um Bloco Separado

Em vez de confiar no histórico da conversa (que se degrada com a sumarização), extraia os fatos principais em um bloco estruturado:

```
=== CASE FACTS (atualizado a cada novo fato) ===
Customer ID: CUST-12345
Order ID: ORD-67890
Order Date: 2025-01-15
Order Amount: $89.99
Issue: Produto danificado na entrega
Customer Request: Reembolso total
Status: Aguardando aprovação do gerente
===
```

Este bloco é incluído em **cada** prompt, independentemente da sumarização do histórico.

## 11.2 Trimming de Resultados de Ferramentas

Se `lookup_order` retorna mais de 40 campos e apenas 5 são necessários para a tarefa atual:

```python
# PostToolUse hook: deixar apenas campos relevantes
@hook("PostToolUse", tool="lookup_order")
def trim_order_fields(result):
    return {
        "order_id": result["order_id"],
        "status": result["status"],
        "total": result["total"],
        "items": result["items"],
        "return_eligible": result["return_eligible"]
    }
```

Isso economiza a janela de contexto e reduz o ruído.

## 11.3 Entrada Position-aware

Coloque informações críticas levando em conta o efeito "lost-in-the-middle":

```
[CONCLUSÕES CHAVE -- no início]
Descobertas 3 vulnerabilidades críticas...

[RESULTADOS DETALHADOS -- no meio]
=== Arquivo auth.ts ===
...
=== Arquivo database.ts ===
...

[INSTRUÇÕES DE AÇÃO -- no fim]
Prioridade: corrigir vulnerabilidades do auth.ts antes do merge.
```

## 11.4 Arquivos Scratchpad

Durante uma longa investigação da base de código, o agente pode gravar as descobertas principais em um arquivo scratchpad:

```
# investigation-scratchpad.md
## Descobertas principais
- A classe PaymentProcessor em src/payments/processor.ts herda de BaseProcessor
- O método refund() é chamado de 3 lugares: OrderController, AdminPanel, CronJob
- A API externa PaymentGateway tem um rate limit de 100 req/min
- A migração #47 adicionou o campo refund_reason (NOT NULL) -- 2024-12-01
```

Em caso de degradação do contexto (ou em uma nova sessão), o agente recorre ao scratchpad em vez de repetir a investigação.

## 11.5 Delegação a Subagentes para Proteção do Contexto

```
Agente principal: "Investigue as dependências do módulo de pagamentos"
  -> Subagente (Explore): lê 15 arquivos, rastreia importações
  -> Retorna: "O módulo de pagamentos depende de AuthService, OrderModel e da API externa PaymentGateway"

Agente principal: mantém 1 linha em vez de 15 arquivos no contexto
```

**Camada de contexto separada (separate context layer):**
Em sistemas multiagente, cada subagente trabalha com um orçamento de contexto limitado — ele recebe apenas as informações necessárias para sua tarefa. O coordenador atua como uma camada de contexto separada: agrega os resultados dos subagentes, armazena o estado global e distribui o contexto. Isso evita o "vazamento de contexto", onde um agente consome a janela com informações irrelevantes para os outros.

**Orçamentos de contexto limitados dos subagentes:**
- Passe ao subagente o contexto mínimo: a tarefa específica + os dados necessários
- Instrua o subagente a retornar apenas o resultado estruturado, não os dados brutos
- Use `allowedTools` para restringir o conjunto de ferramentas do subagente — menos ferramentas = menos distrações e gastos de contexto

## 11.6 Armazenamento Estruturado do Estado (para crash recovery)

Cada agente exporta seu estado para um local conhecido:

```json
// agent-state/web-search-agent.json
{
  "status": "completed",
  "queries_executed": ["AI music 2024", "AI music composition"],
  "results_count": 12,
  "key_findings": [...],
  "coverage": ["music composition", "music production"],
  "gaps": ["music distribution", "music licensing"]
}
```

O coordenador carrega o manifesto ao retomar:
```json
// agent-state/manifest.json
{
  "web-search": "completed",
  "doc-analysis": "in_progress",
  "synthesis": "not_started"
}
```

---

# Capítulo 12: Preservação da Origem da Informação (Provenance)

## 12.1 Problema da Perda de Atribuição

Ao sumarizar resultados de várias fontes, perde-se a conexão "afirmação -> fonte":

```
❌ Ruim: "O mercado de AI na música é avaliado em $3.2 bilhões."
   (De onde vem este número? De qual fonte? De qual ano?)

✅ Bom:
{
  "claim": "O mercado de AI na música é avaliado em $3.2 bilhões.",
  "source_url": "https://example.com/report",
  "source_name": "Global AI Music Report 2024",
  "publication_date": "2024-06-15",
  "confidence": 0.9
}
```

## 12.2 Tratamento de Dados Conflitantes

Quando duas fontes fornecem números diferentes:

```json
{
  "claim": "Participação da música gerada por AI nas plataformas de streaming",
  "values": [
    {
      "value": "12%",
      "source": "Spotify Annual Report 2024",
      "date": "2024-03",
      "methodology": "Classificação automática"
    },
    {
      "value": "8%",
      "source": "Music Industry Association Survey",
      "date": "2024-07",
      "methodology": "Pesquisa com 500 selos"
    }
  ],
  "conflict_detected": true,
  "possible_explanation": "Diferença na metodologia e no período de tempo"
}
```

**NÃO** escolha arbitrariamente um valor. Mantenha ambos com atribuição e permita que o coordenador decida.

## 12.3 Inclusão de Datas para Interpretação Correta

Sem datas, diferenças temporais são interpretadas como contradições:

```
❌ "Fonte A diz 10%, fonte B diz 15%. Contradição."
✅ "Fonte A (2023) diz 10%, fonte B (2024) diz 15%. Provável crescimento de 5% no ano."
```

## 12.4 Renderização por Tipo de Conteúdo

Não converta tudo em um único formato:
- **Dados financeiros** -> tabelas
- **Notícias e análise** -> prosa
- **Descobertas técnicas** -> listas estruturadas
- **Séries temporais** -> ordem cronológica

---

# Capítulo 13: Ferramentas Integradas do Claude Code

## 13.1 Guia de Escolha de Ferramentas

| Tarefa | Ferramenta | Exemplo |
|---|---|---|
| Encontrar arquivos por nome/padrão | **Glob** | `**/*.test.tsx`, `src/components/**/*.ts` |
| Encontrar conteúdo nos arquivos | **Grep** | Nome de função, mensagem de erro, import |
| Ler arquivo integralmente | **Read** | Carregamento do arquivo para análise |
| Gravar novo arquivo | **Write** | Criação de novo arquivo do zero |
| Edição pontual de arquivo existente | **Edit** | Substituição de fragmento específico por texto único |
| Executar comando shell | **Bash** | git, npm, execução de testes, build |

## 13.2 Estratégia de Investigação Incremental

Não leia todos os arquivos de uma vez. Construa o entendimento incrementalmente:

```
1. Grep: encontrar pontos de entrada (definição de função, export)
2. Read: ler os arquivos encontrados
3. Grep: encontrar utilizações (import, chamadas)
4. Read: ler os arquivos consumidores
5. Repetir até que o entendimento completo seja construído
```

## 13.3 Fallback: Read + Write em vez de Edit

Quando o Edit falha devido a uma correspondência de texto não única:
1. **Read** -- carregar o conteúdo completo do arquivo
2. Modificar o conteúdo programaticamente
3. **Write** -- gravar a versão atualizada

---

# PARTE II: RESUMO POR DOMÍNIOS DO EXAME

---

# Domínio 1: Arquitetura de Agentes e Orquestração (27%)

## 1.1 Projeto de Ciclos de Agentes para Execução Autônoma de Tarefas

### Conhecimentos chave:
- **Ciclo de vida do ciclo do agente**: envio de requisição ao Claude, verificação de `stop_reason` (`"tool_use"` vs `"end_turn"`), execução de ferramentas, retorno de resultados para a próxima iteração
- Resultados de ferramentas são adicionados ao histórico da conversa para que o modelo possa raciocinar sobre a próxima ação
- **Tomada de decisão pelo modelo** (o Claude decide qual ferramenta chamar) vs árvores de decisão predefinidas

### Habilidades chave:
- Implementação do controle de fluxo: o ciclo continua com `stop_reason = "tool_use"` e termina com `"end_turn"`
- Adição de resultados de ferramentas ao contexto entre iterações
- **Antipadrões a evitar**: analisar o texto do assistente para determinar a conclusão, estabelecer limites arbitrários de iterações como mecanismo principal de parada

## 1.2 Orquestração de Sistemas Multiagente (Coordenador-Subagente)

### Conhecimentos chave:
- **Arquitetura Hub-and-spoke**: o coordenador gerencia toda a comunicação entre agentes, tratamento de erros e roteamento de informações
- Subagentes trabalham com **contexto isolado** -- NÃO herdam o histórico da conversa do coordenador automaticamente
- Papel do coordenador: decomposição de tarefas, delegação, agregação de resultados, escolha dinâmica de subagentes
- Risco de decomposição de tarefas muito estreita pelo coordenador

### Habilidades chave:
- Divisão da cobertura de investigação entre subagentes para minimizar a duplicação
- Implementação de ciclos de refinamento iterativos (o coordenador avalia a síntese, redireciona tarefas)
- Roteamento de toda a comunicação através do coordenador para observabilidade

## 1.3 Configuração de Chamadas de Subagentes, Transferência de Contexto e Geração

### Conhecimentos chave:
- Ferramenta `Task` para gerar subagentes; `allowedTools` deve incluir `"Task"` para o coordenador
- O contexto do subagente **deve ser explicitamente passado** no prompt -- os subagentes não herdam o contexto pai
- Configuração de `AgentDefinition`: descrições, prompts de sistema, restrições de ferramentas
- Gerenciamento de sessões via `fork_session` para investigar abordagens alternativas

### Habilidades chave:
- Inclusão de resultados completos de agentes anteriores no prompt do subagente
- Uso de formatos estruturados para separar dados e metadados ao transferir contexto
- Geração de subagentes paralelos através de várias chamadas `Task` em uma única resposta do coordenador
- Projeto de prompts do coordenador com objetivos e critérios de qualidade, e não instruções passo a passo

## 1.4 Implementação de Fluxos de Trabalho de Várias Etapas com Padrões de Aplicação e Transferência

### Conhecimentos chave:
- Diferença entre **aplicação programática** (hooks, precondições) e **orientação por prompt** para ordenar o fluxo de trabalho
- Quando é necessária uma garantia determinística (verificação de identidade antes de operações financeiras) -- prompts por si só não são suficientes
- Protocolos estruturados de transferência na escalação (ID do cliente, motivo, ação recomendada)

### Habilidades chave:
- Precondições programáticas que bloqueiam chamadas subsequentes até a conclusão das etapas anteriores (bloqueio de `process_refund` até que `get_customer` retorne o ID)
- Decomposição de solicitações multifacetadas de clientes em itens separados
- Elaboração de resumos estruturados na escalação para um humano

## 1.5 Hooks do Agent SDK para Interceptação de Chamadas de Ferramentas e Normalização de Dados

### Conhecimentos chave:
- Padrões de hooks (por exemplo, `PostToolUse`) para interceptar resultados de ferramentas antes do processamento pelo modelo
- Hooks para interceptar chamadas de saída e aplicar regras de conformidade (bloqueio de devoluções acima de um limite)
- Hooks oferecem **garantias determinísticas** vs instruções de prompt oferecem **conformidade probabilística**

### Habilidades chave:
- Hooks `PostToolUse` para normalizar formatos de dados (Unix timestamps, ISO 8601, códigos de status numéricos)
- Hooks de interceptação para bloquear ações que violam a política, com redirecionamento para escalação
- Escolha de hooks em vez de prompts quando as regras de negócio exigem conformidade garantida

## 1.6 Estratégias de Decomposição de Tarefas para Fluxos de Trabalho Complexos

### Conhecimentos chave:
- **Pipelines fixos** (prompt chaining) vs **decomposição adaptativa dinâmica** com base em resultados intermediários
- Prompt chaining: etapas sucessivas (análise de cada arquivo separadamente, depois uma passagem de integração)
- Planos de investigação adaptativos que geram subtarefas com base no que foi descoberto

### Habilidades chave:
- Prompt chaining para reviews multifacetados previsíveis, decomposição dinâmica para investigações abertas
- Divisão de grandes reviews de código em análise per-file + uma passagem de integração cross-file separada
- Decomposição de tarefas abertas: primeiro mapeamento da estrutura, depois plano priorizado

## 1.7 Gerenciamento de Estado da Sessão, Retomada e Forks

### Conhecimentos chave:
- `--resume <session-name>` para continuar sessões nomeadas
- `fork_session` para criar ramificações independentes de investigação a partir de uma base comum
- Importância de informar ao agente sobre mudanças nos arquivos ao retomar sessões
- Uma nova sessão com um resumo estruturado é mais confiável do que retomar com resultados desatualizados

### Habilidades chave:
- Uso do `--resume` para continuar sessões de investigação nomeadas
- `fork_session` para comparação paralela de abordagens
- Escolha entre retomada (contexto ainda atual) e nova sessão (resultados desatualizados)

---

# Domínio 2: Projeto de Ferramentas e Integração MCP (18%)

## 2.1 Projeto de Interfaces de Ferramentas com Descrições Claras

### Conhecimentos chave:
- Descrições de ferramentas -- **principal mecanismo** pelo qual o LLM escolhe uma ferramenta; descrições mínimas levam a escolhas não confiáveis
- Importância de incluir formatos de entrada, exemplos de consultas, casos de borda e limites de aplicabilidade
- Descrições ambíguas ou sobrepostas causam roteamento errôneo
- Formulações no prompt de sistema podem criar associações não intencionais com ferramentas

### Habilidades chave:
- Escrita de descrições que distinguem claramente cada ferramenta de alternativas semelhantes
- Renomeação de ferramentas para eliminar sobreposição funcional (por exemplo, `analyze_content` -> `extract_web_results`)
- Divisão de ferramentas genéricas em especializadas com contratos definidos de entrada/saída

## 2.2 Implementação de Respostas de Erro Estruturadas para Ferramentas MCP

### Conhecimentos chave:
- Flag `isError` no MCP para comunicar erros ao agente
- Diferença entre **erros temporários** (timeouts), **erros de validação** (entrada incorreta), **erros de negócio** (violação da política) e **erros de acesso**
- Respostas de erro genéricas ("A operação falhou") não permitem que o agente tome decisões corretas de recuperação
- Diferença entre erros repetíveis e não repetíveis

### Habilidades chave:
- Retorno de metadados estruturados: `errorCategory` (transient/validation/permission), `isRetryable`, descrição
- `retriable: false` para violações de regras de negócio com explicações compreensíveis para o usuário
- Recuperação local em subagentes em caso de falhas temporárias, propagação apenas de erros irresolvíveis
- Distinção entre falhas de acesso (necessário repetir) e resultados vazios válidos (sem correspondências)

## 2.3 Distribuição de Ferramentas entre Agentes e Configuração de tool_choice

### Conhecimentos chave:
- Excesso de ferramentas em um agente (18 em vez de 4-5) **reduz a confiabilidade** da escolha
- Agentes com ferramentas fora da sua especialidade tendem a usá-las indevidamente
- Scoped tool access: apenas ferramentas para o seu papel + conjunto limitado de ferramentas cross-role para necessidades frequentes
- `tool_choice`: `"auto"`, `"any"`, escolha forçada (`{"type": "tool", "name": "..."}`)

### Habilidades chave:
- Restrição do conjunto de ferramentas de cada subagente ao que é relevante para o seu papel
- Substituição de ferramentas genéricas por alternativas restritas (por exemplo, `fetch_url` -> `load_document`)
- `tool_choice: "any"` para garantir a chamada de uma ferramenta em vez de uma resposta de texto
- Chamada forçada de uma ferramenta específica para garantir a ordem de execução

## 2.4 Integração de Servidores MCP no Claude Code e Fluxos de Trabalho de Agentes

### Conhecimentos chave:
- **Escopo de visibilidade dos servidores MCP**: do projeto (`.mcp.json`) para a equipe vs do usuário (`~/.claude.json`) para experimentos
- Substituição de variáveis de ambiente no `.mcp.json` (por exemplo, `${GITHUB_TOKEN}`) para gerenciamento de segredos
- Ferramentas de todos os servidores MCP conectados são descobertas na conexão e ficam disponíveis simultaneamente
- Recursos MCP como catálogos de conteúdo (resumos de tarefas, esquemas de bases de dados) para reduzir as chamadas de investigação

### Habilidades chave:
- Configuração de servidores MCP compartilhados no `.mcp.json` do projeto com variáveis de ambiente para os tokens
- Servidores pessoais/experimentais em `~/.claude.json`
- Preferência por servidores MCP da comunidade existentes em vez de servidores próprios para integrações padrão

## 2.5 Escolha e Aplicação de Ferramentas Integradas (Read, Write, Edit, Bash, Grep, Glob)

### Conhecimentos chave:
- **Grep** -- busca de conteúdo nos arquivos (nomes de funções, mensagens de erro, importações)
- **Glob** -- busca de arquivos por padrões de nomes e extensões
- **Read/Write** -- operações completas de arquivo; **Edit** -- alterações pontuais com correspondência de texto única
- Quando o Edit falha por correspondência não única -- Read + Write como alternativa

### Habilidades chave:
- Grep para busca pelo conteúdo da base de código, Glob para encontrar arquivos por padrões
- Construção incremental de entendimento: Grep para buscar pontos de entrada, depois Read para rastrear fluxos
- Rastreamento de utilização de funções através de módulos-wrapper

---

# Domínio 3: Configuração e Fluxos de Trabalho do Claude Code (20%)

## 3.1 Configuração do CLAUDE.md com Hierarquia, Escopos e Organização Modular

### Conhecimentos chave:
- **Hierarquia do CLAUDE.md**: do usuário (`~/.claude/CLAUDE.md`), do projeto (`.claude/CLAUDE.md` ou CLAUDE.md na raiz), do diretório (arquivos `CLAUDE.md` em subpastas)
- Configurações do usuário aplicam-se apenas a esse usuário e não são transmitidas via VCS
- Sintaxe `@path` para referências a arquivos externos (por exemplo, `@./standards/coding-style.md`), modularidade do CLAUDE.md
- Diretório `.claude/rules/` para arquivos de regras temáticas em vez de um CLAUDE.md monolítico

### Habilidades chave:
- Diagnóstico de problemas de hierarquia (novo participante não recebe as instruções -- elas estão no user-level em vez de project-level)
- `@path` (por exemplo, `@./standards/testing.md`) para inclusão seletiva de padrões no CLAUDE.md de cada pacote
- Divisão de grandes CLAUDE.md em arquivos no `.claude/rules/` (testing.md, api-conventions.md, deployment.md)

## 3.2 Criação e Configuração de Comandos Slash do Usuário e Skills

### Conhecimentos chave:
- **Comandos do projeto** no `.claude/commands/` (via VCS) vs **do usuário** em `~/.claude/commands/`
- Skills em `.claude/skills/` com arquivos `SKILL.md` com frontmatter: `context: fork`, `allowed-tools`, `argument-hint`
- `context: fork` inicia o skill em um subagente isolado, não polui a sessão principal
- Variantes pessoais de skills em `~/.claude/skills/` com outros nomes

### Habilidades chave:
- Comandos slash do projeto no `.claude/commands/` para disponibilidade para toda a equipe
- `context: fork` para isolamento de skills com saída prolixa
- `allowed-tools` para restringir o acesso a ferramentas na execução do skill
- `argument-hint` para solicitar parâmetros ao desenvolvedor

## 3.3 Aplicação de Regras Path-specific para Carregamento Condicional de Convenções

### Conhecimentos chave:
- Arquivos `.claude/rules/` com campo YAML frontmatter `paths` para ativação condicional de regras por padrões glob
- Regras path-scoped são carregadas **apenas ao editar arquivos correspondentes**, economizando contexto e tokens
- Vantagem dos padrões glob sobre o CLAUDE.md ao nível do diretório para convenções que abrangem várias pastas (por exemplo, arquivos de teste)

### Habilidades chave:
- Criação de arquivos `.claude/rules/` com `paths: ["terraform/**/*"]` para carregar apenas ao trabalhar com matching-files
- Padrões glob (`**/*.test.tsx`) para aplicação de convenções por tipo de arquivo independentemente da localização
- Escolha de regras path-specific em vez de directory CLAUDE.md quando as convenções se estendem a arquivos em toda a base de código

## 3.4 Definição de Quando Usar o Modo de Planejamento vs Execução Direta

### Conhecimentos chave:
- **Modo de planejamento** -- para tarefas complexas com mudanças em larga escala, várias abordagens válidas, decisões arquiteturais
- **Execução direta** -- para mudanças simples e bem compreendidas (adição de uma validação)
- O modo de planejamento permite investigar base de código com segurança antes de fixar as mudanças
- Explore subagent para isolar a saída prolixa da descoberta

### Habilidades chave:
- Modo de planejamento para tarefas com consequências arquiteturais (microserviços, migrações de 45+ arquivos)
- Execução direta para correções com stack trace claro e um único arquivo
- Explore subagent para prevenir o esgotamento da janela de contexto em tarefas multifásicas
- Combinação: planejamento para investigação + execução direta para implementação

## 3.5 Refinamento Iterativo para Melhoria Progressiva

### Conhecimentos chave:
- Exemplos específicos de entrada/saída -- forma mais eficaz de comunicar expectativas
- **Test-driven iteração**: primeiro testes, depois iteração sobre os resultados dos erros
- **Padrão "entrevista"**: o Claude faz perguntas para identificar considerações não óbvias antes da implementação
- Quando fornecer todos os problemas em uma única mensagem (inter-relacionados) vs sequencialmente (independentes)

### Habilidades chave:
- 2-3 exemplos concretos de entrada/saída para clarificar os requisitos de transformação
- Conjuntos de testes com comportamento esperado, casos de borda e desempenho ANTES da implementação
- Padrão entrevista para identificação de aspectos do design (estratégias de invalidação de cache, modos de falha)
- Casos de teste específicos com exemplos de entrada e saída esperada para casos de borda

## 3.6 Integração do Claude Code em Pipelines de CI/CD

### Conhecimentos chave:
- Flag `-p` (ou `--print`) para modo não interativo em pipelines automatizados
- `--output-format json` e `--json-schema` para saída estruturada no CI
- CLAUDE.md como mecanismo de fornecimento de contexto do projeto (padrões de teste, critérios de review) para o Claude Code acionado pelo CI
- **Isolamento do contexto da sessão**: a mesma sessão que gerou o código é menos eficaz para o review em comparação com uma instância independente

### Habilidades chave:
- Execução do Claude Code no CI com flag `-p` para evitar travamento por entrada interativa
- `--output-format json` com `--json-schema` para resultados estruturados (comentários PR inline)
- Inclusão de resultados de reviews anteriores ao reiniciar após novos commits (para reportar apenas novos problemas)
- Documentação de padrões de teste e fixtures disponíveis no CLAUDE.md para aumentar a qualidade dos testes gerados
- Inclusão de arquivos de teste existentes no contexto ao gerar novos testes — previne a duplicação e garante um estilo consistente

---

# Domínio 4: Engenharia de Prompt e Saída Estruturada (20%)

## 4.1 Projeto de Prompts com Critérios Explícitos para Aumentar a Precisão

### Conhecimentos chave:
- Critérios explícitos são mais importantes do que instruções vagas (por exemplo, "marcar comentários apenas em caso de divergência com o código" vs "verificar a precisão dos comentários")
- Instruções gerais do tipo "seja mais conservador" funcionam pior do que critérios categoriais concretos
- Impacto dos falsos positivos na confiança dos desenvolvedores: alto nível de falsos positivos em algumas categorias mina a confiança nas categorias precisas

### Habilidades chave:
- Critérios específicos de review: quais problemas reportar (bugs, segurança) vs ignorar (estilo menor)
- Desativação temporária de categorias com alto nível de falsos positivos
- Definição de critérios explícitos de gravidade com exemplos de código para cada nível

## 4.2 Aplicação de Few-shot Prompting para Melhorar a Consistência da Saída

### Conhecimentos chave:
- Exemplos few-shot -- **método mais eficaz** para uma saída formatada de forma estável e acionável
- Papel do few-shot na demonstração do tratamento de casos ambíguos (escolha de ferramenta, lacunas na cobertura de testes)
- Few-shot permite ao modelo generalizar para novos padrões, não apenas repetir comportamentos predefinidos
- Eficácia do few-shot para redução de alucinações em tarefas de extração

### Habilidades chave:
- 2-4 exemplos direcionados para cenários ambíguos com a justificativa da escolha
- Few-shot demonstrando o formato de saída (localização, problema, gravidade, correção sugerida)
- Exemplos distinguindo padrões de código aceitáveis de problemas reais
- Exemplos de extração correta de documentos com diferentes estruturas

## 4.3 Garantia de Saída Estruturada através de tool_use e Esquemas JSON

### Conhecimentos chave:
- `tool_use` com esquemas JSON -- abordagem **mais confiável** para saída garantida conforme o esquema; elimina erros sintáticos de JSON
- `tool_choice: "auto"` -- o modelo pode retornar texto; `"any"` -- obrigado a chamar ferramenta; escolha forçada -- ferramenta específica
- Esquemas JSON estritos eliminam erros sintáticos, mas **não previnem os semânticos** (somas não batem, valores nos campos errados)
- Design do esquema: campos required vs optional, enum com "other" + string de detalhes para categorias extensíveis

### Habilidades chave:
- Definição de ferramentas de extração com esquemas JSON e extração de dados da resposta do `tool_use`
- `tool_choice: "any"` para garantir saída estruturada com múltiplos esquemas
- Chamada forçada de uma ferramenta específica: `tool_choice: {"type": "tool", "name": "extract_metadata"}`
- Design de campos do esquema como optional (nullable) quando a fonte pode não conter a informação -- prevenção da fabricação de valores
- Valores enum `"unclear"` e `"other"` + campos de detalhes para categorização extensível

## 4.4 Implementação de Validação, Repetições e Feedback para Qualidade da Extração

### Conhecimentos chave:
- **Retry-with-error-feedback**: adição de erros de validação específicos ao prompt na repetição para guiar o modelo para a correção
- Restrições de repetições: ineficazes quando a informação simplesmente está ausente na fonte
- Design do loop de feedback: rastreamento do padrão de código que causou a descoberta (`detected_pattern`)
- Diferença entre **erros semânticos** (valores não batem) e **sintáticos** (eliminados por tool_use)

### Habilidades chave:
- Follow-up solicitações com o documento original, a extração errônea e erros específicos de validação
- Definição de quando a repetição será ineficaz (informação apenas em documento externo)
- Campos `detected_pattern` nas descobertas para análise de falsos positivos
- Design de autocorreção: extração de "calculated_total" e "stated_total" para identificar divergências

## 4.5 Projeto de Estratégias Eficazes de Processamento em Lote

### Conhecimentos chave:
- **Message Batches API**: economia de 50%, janela de processamento de até 24 horas, sem garantias de SLA quanto ao atraso
- Processamento em lote adequado para tarefas **não bloqueantes** (relatórios noturnos, auditorias) e NÃO adequado para tarefas bloqueantes (verificações pre-merge)
- Batch API **não suporta** multi-turn tool calling dentro de uma única solicitação
- Campos `custom_id` para correlação solicitação/resposta em pacotes

### Habilidades chave:
- API síncrona para verificações bloqueantes, Batch API para tarefas noturnas/semanais
- Cálculo da frequência de envio de pacotes considerando o SLA (janelas de 4 horas para garantia de 30 horas com processamento em lote de 24 horas)
- Tratamento de falhas: reenvio apenas dos documentos que falharam (identificação pelo `custom_id`)
- Refinamento do prompt em uma amostra antes do processamento em massa

## 4.6 Projeto de Arquiteturas de Review Multi-instância e Multi-passagem

### Conhecimentos chave:
- **Limitações do auto-review**: o modelo mantém o contexto do raciocínio, menos propenso a contestar as próprias decisões
- Instâncias de review independentes (sem contexto prévio) são mais eficazes para encontrar problemas sutis
- **Review multi-passagem**: análise local per-file + passagem de integração cross-file para evitar diluição da atenção

### Habilidades chave:
- Uso de uma segunda instância independente do Claude para review sem o contexto da geração
- Divisão de reviews multifile em passagens per-file focadas + passagens de integração para análise cross-file de fluxos de dados
- Passagens de verificação com autoavaliação de confiança para roteamento calibrado do review

---

# Domínio 5: Gerenciamento de Contexto e Confiabilidade (15%)

## 5.1 Gerenciamento do Contexto da Conversa para Preservação de Informações Críticas

### Conhecimentos chave:
- **Riscos da sumarização progressiva**: condensação de valores numéricos, porcentagens, datas em resumos vagos
- Efeito **"perdido no meio"**: modelos processam de forma confiável o início e o fim de entradas longas, mas podem ignorar descobertas do meio
- Resultados de ferramentas acumulam-se no contexto de forma desproporcional à sua relevância (40+ campos com 5 necessários)
- Importância de enviar o histórico completo da conversa nas chamadas de API subsequentes

### Habilidades chave:
- Extração de fatos transacionais em um bloco permanente "case facts" fora da história sumarizada
- Trimming de saídas prolixas de ferramentas para campos relevantes
- Colocação de conclusões chave no início de dados agregados com cabeçalhos de seção explícitos
- Requisito de que subagentes incluam metadados (datas, fontes) em saídas estruturadas

## 5.2 Projeto de Padrões Eficazes de Escalação e Resolução de Ambiguidades

### Conhecimentos chave:
- Gatilhos de escalação adequados: solicitação do cliente por um humano, lacunas/exceções na política, impossibilidade de progresso
- Diferença entre escalação imediata (o cliente exige explicitamente) e tentativa de solução (problema na competência do agente)
- Análise de sentimentos e autoavaliação de confiança -- proxies **não confiáveis** para a complexidade do caso
- Múltiplas correspondências de clientes requerem solicitação de identificadores adicionais, não escolha heurística

### Habilidades chave:
- Critérios explícitos de escalação com exemplos few-shot no prompt de sistema
- Execução imediata de solicitações explícitas do cliente por um humano sem investigação prévia
- Escalação em caso de ambiguidade ou silêncio da política em relação a uma solicitação específica
- Solicitação de identificadores adicionais em caso de múltiplas correspondências nos resultados

## 5.3 Implementação de Estratégias de Propagação de Erros em Sistemas Multiagente

### Conhecimentos chave:
- Contexto estruturado do erro (tipo de falha, solicitação, resultados parciais, alternativas) para recuperação inteligente pelo coordenador
- Diferença entre falhas de acesso (timeouts -- necessária decisão de repetir) e resultados vazios válidos (sem correspondências)
- Status genéricos de erros ("search unavailable") escondem contexto valioso do coordenador
- Supressão silenciosa de erros ou finalização de todo o fluxo de trabalho em caso de falha única -- ambos são antipadrões

### Habilidades chave:
- Retorno de contexto estruturado do erro: tipo de falha, o que foi tentado, resultados parciais, possíveis alternativas
- Distinção entre falhas de acesso e resultados vazios válidos
- Recuperação local de subagentes em falhas temporárias, propagação apenas de irresolvíveis com resultados parciais
- Anotações de cobertura na síntese: quais descobertas estão confirmadas vs onde há lacunas

## 5.4 Gerenciamento Eficaz do Contexto ao Investigar Grandes Bases de Código

### Conhecimentos chave:
- **Degradação do contexto** em sessões longas: o modelo começa a dar respostas instáveis, referindo-se a "padrões típicos" em vez de classes específicas
- Arquivos scratchpad preservam as descobertas principais através das fronteiras de contexto
- Delegação a subagentes para isolar a saída prolixa da descoberta
- Persistência estruturada do estado para suporte ao crash recovery

### Habilidades chave:
- Geração de subagentes para questões específicas, mantendo a coordenação de alto nível no agente principal
- Uso de arquivos scratchpad para armazenar descobertas chave e referenciá-las posteriormente
- Resumo das descobertas principais antes de gerar a próxima fase de subagentes
- Uso do `/compact` em investigações longas para reduzir o uso do contexto

## 5.5 Persistência Estruturada do Estado (para crash recovery)

### Conhecimentos chave:
- Exportação do estado de cada agente para um local conhecido para permitir a recuperação após falhas
- Manifestos de estado permitem ao coordenador saber quais tarefas foram concluídas, estão em progresso ou não foram iniciadas
- Diferença entre retomar uma sessão e recuperar o estado a partir de exportações estruturadas

### Habilidades chave:
- Implementação de exportação de estado em subagentes no formato JSON
- Verificação de manifestos de estado pelo coordenador ao retomar fluxos de trabalho interrompidos
- Reconstrução do contexto necessário a partir de resumos de estado em vez de repetir todo o histórico

## 5.6 Preservação da Proveniência da Informação (Provenance)

### Conhecimentos chave:
- Perda de atribuição durante a sumarização de múltiplas fontes se o mapeamento "afirmação -> fonte" não for mantido
- Necessidade de manter o mapeamento estruturado durante a agregação
- Tratamento de estatísticas conflitantes através da anotação dos conflitos com atribuição, em vez de escolher um valor arbitrariamente
- Inclusão de datas de publicação/coleta para evitar a má interpretação de diferenças temporais como contradições

### Habilidades chave:
- Exigência de que os subagentes forneçam mapeamento "afirmação -> fonte" (URL, nome do documento, citação)
- Estruturação do relatório para separar descobertas estáveis de descobertas contestadas
- Preservação de valores conflitantes com anotações e passagem ao coordenador para mediação
- Inclusão de datas de publicação para interpretação correta da cronologia
- Renderização por tipo de conteúdo: tabelas para dados financeiros, prosa para notícias, listas estruturadas para descobertas técnicas

---

# QUESTÕES PRÁTICAS COMENTADAS

---

## Cenário: Agente de Suporte ao Cliente

---

## Questão 1 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Durante os testes, você percebe que o agente frequentemente chama `get_customer` quando os usuários perguntam sobre o status do pedido, embora `lookup_order` fosse mais apropriado. O que deve ser verificado em primeiro lugar para resolver este problema?

**O que deve ser verificado primeiro?**

- A) Implementar um classificador de pré-processamento que identifique as solicitações sobre pedidos e as direcione diretamente para `lookup_order`.
- B) Reduzir a quantidade de ferramentas disponíveis para o agente para simplificar a escolha.
- C) Adicionar exemplos few-shot que cubram todos os padrões possíveis de solicitações sobre pedidos ao prompt de sistema.
- D) Verificar as descrições das ferramentas para garantir que elas distinguem claramente a finalidade de cada uma. **[CORRETO]**

**Por que D:** As descrições das ferramentas são a principal entrada que o modelo utiliza para decidir sobre a chamada de uma ferramenta. Quando o agente escolhe consistentemente a ferramenta errada, o primeiro passo diagnóstico é verificar se as descrições distinguem claramente a finalidade de cada uma e indicam quando cada uma deve ser usada.

---

## Questão 2 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Seu agente lida com solicitações de um único problema com 94% de precisão (por exemplo, "Preciso de um reembolso para o pedido #1234"). No entanto, quando os clientes incluem vários problemas em uma única mensagem (por exemplo, "Preciso de um reembolso para o pedido #1234 e também quero atualizar o endereço de entrega para o pedido #5678"), a precisão da escolha das ferramentas cai para 58%. O agente geralmente resolve apenas um problema ou confunde os parâmetros entre as solicitações. Qual abordagem aumentará mais efetivamente a confiabilidade do processamento de solicitações com vários problemas?

**Qual abordagem é mais eficaz?**

- A) Implementar uma camada de pré-processamento que utilize uma chamada separada do modelo para a decomposição de mensagens com vários problemas em solicitações individuais, processar cada uma independentemente e combinar os resultados.
- B) Combinar ferramentas relacionadas em menos ferramentas universais.
- C) Adicionar exemplos few-shot ao prompt que demonstrem o raciocínio correto e a sequência de ferramentas para solicitações com vários problemas. **[CORRETO]**
- D) Implementar uma validação de respostas que detecte respostas incompletas e solicite automaticamente ao agente a resolução dos problemas omitidos.

**Por que C:** A adição de exemplos few-shot que demonstrem o raciocínio correto e a sequência de chamada de ferramentas para solicitações com vários problemas é a abordagem mais eficaz, pois o agente já lida bem com problemas individuais com 94% de precisão -- ele apenas precisa de orientação sobre o padrão de tratamento de vários problemas em uma única mensagem. Esta é uma técnica de baixo custo e comprovada que ataca diretamente a causa raiz da incapacidade do agente de decompor e rotear corretamente os parâmetros entre várias solicitações.

---

## Questão 3 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Os logs de produção mostram que, para solicitações simples como "reembolso para o pedido #1234", seu agente resolve o problema em 3-4 chamadas de ferramentas com 91% de sucesso. No entanto, para solicitações complexas como "fui cobrado duas vezes, meu desconto não foi aplicado e quero cancelar", o agente executa em média mais de 12 chamadas de ferramentas com apenas 54% de sucesso -- frequentemente investigando os problemas sequencialmente e coletando dados redundantes sobre o cliente para cada um deles. Qual alteração melhorará mais efetivamente o processamento de solicitações complexas?

**Qual alteração é mais eficaz?**

- A) Adicionar pontos de verificação explícitos entre as etapas, exigindo que o agente registre o progresso após resolver cada problema antes de passar para o próximo.
- B) Reduzir o número de ferramentas disponíveis, combinando `get_customer`, `lookup_order` e ferramentas relacionadas a faturamento em uma única ferramenta `investigate_issue`.
- C) Decompor a solicitação em problemas individuais, depois investigar cada um em paralelo usando o contexto comum do cliente antes da síntese da solução. **[CORRETO]**
- D) Adicionar exemplos few-shot que demonstrem as sequências ideais de chamadas de ferramentas para vários cenários de situações de faturamento multifacetadas ao prompt de sistema.

**Por que C:** A decomposição da solicitação em problemas individuais e sua investigação paralela com o contexto comum do cliente ataca diretamente ambos os problemas principais: elimina a coleta redundante de dados através do reuso do contexto entre os problemas e reduz o número total de chamadas de ferramentas através da paralelização das investigações antes da síntese de uma solução única.

---

## Questão 4 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Seu agente atinge 55% de resolução no primeiro contato, o que é significativamente menor do que a meta de 80%. Os logs mostram que ele escala casos simples (trocas padrão de produtos danificados com confirmação por foto), enquanto tenta processar autonomamente situações complexas que exigem exceções na política. Como melhorar mais efetivamente a calibração da escalação?

**Como melhorar mais efetivamente a calibração?**

- A) Forçar o agente a autoavaliar a confiança em uma escala de 1-10 antes de cada resposta e rotear automaticamente as solicitações para humanos quando a confiança cair abaixo de um limite.
- B) Implantar um modelo-classificador separado, treinado em tickets históricos, para prever quais solicitações precisam de escalação antes do início do processamento pelo agente principal.
- C) Adicionar critérios explícitos de escalação ao prompt de sistema com exemplos few-shot demonstrando quando escalar e quando resolver autonomamente. **[CORRETO]**
- D) Implementar análise de sentimentos para determinar o nível de frustração do cliente e escalação automática ao exceder um limite de sentimento negativo.

**Por que C:** A adição de critérios explícitos de escalação com exemplos few-shot ataca diretamente a causa raiz -- fronteiras de decisão pouco claras entre casos simples e complexos. Esta é a primeira intervenção mais proporcional e eficaz, ensinando o agente a identificar com precisão quando escalar e quando resolver autonomamente, sem a necessidade de infraestrutura adicional.

---

## Questão 5 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Após chamar `get_customer` e `lookup_order`, o agente obteve todos os dados do sistema disponíveis, mas enfrenta incerteza. Qual situação representa o gatilho mais fundamentado para chamar `escalate_to_human`?

**Qual situação é a mais fundamentada para a escalação?**

- A) O cliente quer cancelar um pedido enviado ontem com entrega para amanhã. O agente deve escalar porque o cliente pode mudar de ideia após receber o pacote.
- B) O cliente afirma que não recebeu o pedido, mas o rastreamento mostra que ele foi entregue e assinado em seu endereço há três dias. O agente deve escalar porque fornecer evidências contraditórias pode prejudicar o relacionamento com o cliente.
- C) O cliente solicita equiparação de preços com um concorrente. Suas políticas permitem ajustes em caso de queda de preços no seu próprio site em 14 dias, mas não dizem nada sobre preços de concorrentes. O agente deve escalar para interpretação da política. **[CORRETO]**
- D) A mensagem do cliente contém tanto uma pergunta sobre faturamento quanto uma devolução de produto. O agente deve escalar para que um humano possa coordenar o tratamento de ambos os problemas em uma única interação.

**Por que C:** Isso representa uma lacuna real na política, onde as regras da empresa cobrem quedas de preços no próprio site, mas nada dizem sobre equiparação de preços de concorrentes, o que significa que o agente não pode inventar uma política e deve escalar para o julgamento humano sobre como interpretar ou estender as regras existentes.

---

## Questão 6 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Os logs de produção revelam que, em 12% dos casos, seu agente pula o `get_customer` e chama direto o `lookup_order`, usando apenas o nome indicado pelo cliente, o que às vezes leva à identificação errônea de contas e reembolsos incorretos. Qual alteração resolverá mais efetivamente este problema de confiabilidade?

**Qual alteração é mais eficaz?**

- A) Adicionar exemplos few-shot que mostrem que o agente sempre chama o `get_customer` primeiro, mesmo quando os clientes fornecem detalhes do pedido voluntariamente.
- B) Implementar um classificador de roteamento que analise cada solicitação e inclua apenas o subconjunto de ferramentas adequado para esse tipo de solicitação.
- C) Adicionar uma precondição programática que bloqueie as chamadas de `lookup_order` e `process_refund` até que o `get_customer` retorne um identificador de cliente verificado. **[CORRETO]**
- D) Reforçar o prompt de sistema, indicando que a verificação do cliente via `get_customer` é obrigatória antes de qualquer operação com pedidos.

**Por que C:** A adição de uma precondição programática que bloqueie as ferramentas subsequentes até o retorno de um identificador de cliente verificado do `get_customer` garante de forma determinística o cumprimento da sequência necessária. Esta é a abordagem mais eficaz, pois exclui a própria possibilidade de omissão da verificação pelo agente, independentemente do comportamento do LLM.

---

## Questão 7 (Cenário: Agente de Suporte ao Cliente)

**Situação:** As métricas de produção mostram que, na resolução de casos complexos com disputas de faturamento ou devoluções de vários pedidos, as avaliações de satisfação do cliente são 15% menores do que para casos simples -- mesmo quando a solução é tecnicamente correta. A análise de causas raiz revela que o agente fornece soluções precisas, mas explica a justificativa de forma inconsistente: às vezes omitindo detalhes relevantes da política, às vezes pulando informações sobre prazos ou próximos passos. As lacunas específicas no contexto variam de caso para caso. Você quer melhorar a qualidade das soluções sem adicionar controle humano. Qual abordagem é mais eficaz?

**Qual abordagem é mais eficaz?**

- A) Adicionar uma etapa de autocrítica onde o agente avalia o rascunho da resposta quanto à integridade -- certificando-se de que ele resolve o problema do cliente, inclui o contexto relevante e antecipa perguntas adicionais. **[CORRETO]**
- B) Adicionar uma etapa de confirmação onde o agente pergunta "Isso resolve completamente o seu problema?" antes de encerrar, permitindo que os clientes solicitem informações adicionais se necessário.
- C) Aumentar o nível do modelo de Haiku para Sonnet para casos complexos, roteando com base em uma complexidade definida do caso.
- D) Implementar exemplos few-shot no prompt de sistema que mostrem explicações completas de soluções para cinco tipos comuns de casos complexos, demonstrando como incluir o contexto da política, prazos e próximos passos.

**Por que A:** A etapa de autocrítica (padrão avaliador-otimizador) ataca diretamente a causa raiz da integridade inconsistente das explicações, forçando o agente a avaliar seu próprio rascunho segundo critérios específicos -- como contexto da política, prazos e próximos passos -- antes da sua apresentação. Isso identifica lacunas específicas de cada caso que variam em diferentes cenários complexos, sem a necessidade de controle humano.

---

## Questão 8 (Cenário: Agente de Suporte ao Cliente)

**Situação:** As métricas de produção mostram que seu agente executa em média mais de 4 ciclos de API para cada resolução. A análise revela que o Claude frequentemente solicita `get_customer` e `lookup_order` em turnos sequenciais separados, mesmo quando ambos são necessários inicialmente. Como reduzir mais efetivamente o número de ciclos?

**Como reduzir mais efetivamente o número de ciclos?**

- A) Implementar execução especulativa, chamando automaticamente as ferramentas provavelmente necessárias em paralelo com qualquer ferramenta solicitada, retornando todos os resultados independentemente do que foi solicitado.
- B) Aumentar o `max_tokens` para dar ao Claude mais espaço para planejamento e combinação natural de solicitações de ferramentas.
- C) Criar ferramentas compostas como `get_customer_with_orders`, que agrupam combinações comuns de pesquisa em chamadas únicas.
- D) Instruir o Claude no prompt para agrupar solicitações de ferramentas em um único turno e retornar todos os resultados juntos antes da próxima chamada de API. **[CORRETO]**

**Por que D:** Instruir o Claude a agrupar solicitações de ferramentas relacionadas em um único turno e o retorno de todos os resultados juntos antes da próxima chamada de API utiliza a capacidade nativa do Claude de solicitar várias ferramentas simultaneamente. Esta é a abordagem mais eficaz, pois corrige diretamente o padrão de chamadas sequenciais com alterações arquiteturais mínimas.

---

## Questão 9 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Seu agente de suporte utiliza sumarização progressiva -- ao atingir 70% da capacidade do contexto, os turnos mais antigos são sumarizados e os recentes permanecem ipsis litteris. Os logs de produção revelam um padrão: os clientes referem-se a valores específicos ("desconto de 15% sobre o qual eu falei"), mas o agente responde com valores incorretos. A investigação mostra que estes detalhes foram mencionados há mais de 20 turnos e foram condensados em resumos vagos como "discutiu-se precificação promocional". Qual correção é mais eficaz?

**Qual correção é mais eficaz?**

- A) Aumentar o limite de sumarização de 70% para 85% da capacidade, para que as conversas tenham mais espaço antes de acionarem a sumarização.
- B) Armazenar o histórico completo da conversa em um armazenamento externo e implementar a recuperação dele quando o agente detectar frases referenciais como "como eu mencionei".
- C) Extrair fatos transacionais (valores, datas, números de pedidos) em um bloco permanente "case facts", incluído em cada prompt fora da história sumarizada. **[CORRETO]**
- D) Revisar o prompt de sumarização para explicitamente manter todos os valores numéricos, porcentagens, datas e expectativas expressas pelo cliente, de forma literal.

**Por que C:** A sumarização inerentemente perde detalhes precisos. A extração de fatos transacionais (valores, datas, números de pedidos) em um bloco estruturado "case facts" fora da história sumarizada garante que esses fatos estejam disponíveis de forma confiável em cada prompt, independentemente de quantos turnos foram sumarizados.

---

## Questão 10 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Sua ferramenta `get_customer` retorna todas as correspondências ao pesquisar por nome. Atualmente, o Claude escolhe o cliente com o pedido mais recente em caso de múltiplos resultados, mas os dados de produção mostram que isso leva ao trabalho com a conta errada do cliente em 15% dos casos de múltiplas correspondências. Como resolver este problema?

**Como resolver este problema?**

- A) Implementar um sistema de avaliação de confiança que atue automaticamente com confiança acima de 85% e solicite esclarecimentos com confiança abaixo desse limite.
- B) Instruir o Claude a solicitar um identificador adicional (e-mail, telefone ou número do pedido) em caso de múltiplos resultados do `get_customer`, antes de realizar qualquer ação específica do cliente. **[CORRETO]**
- C) Modificar o `get_customer` para retornar apenas uma correspondência mais provável com base em um algoritmo de ranqueamento, simplificando a decisão do Claude através da eliminação de resultados ambíguos.
- D) Adicionar exemplos few-shot que demonstrem ao Claude como usar o contexto da conversa (produtos mencionados, datas) para identificar o cliente correto sem solicitar esclarecimentos.

**Por que B:** A solicitação de um identificador adicional (e-mail, telefone ou número do pedido) ao usuário é a forma mais confiável de resolver a ambiguidade de múltiplas correspondências, pois o usuário possui conhecimento determinado sobre a própria identidade. Um turno adicional de conversa é um pequeno preço para eliminar os 15% de erros causados pela escolha incorreta do cliente.

---

## Questão 11 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Os logs de produção revelam um padrão persistente: quando os clientes incluem a palavra "conta" nas mensagens (por exemplo, "Eu quero verificar minha conta sobre o pedido que fiz ontem"), o agente chama `get_customer` primeiro em 78% dos casos. Quando os clientes formulam solicitações análogas sem "conta" (por exemplo, "Eu quero verificar o pedido que fiz ontem"), ele chama `lookup_order` primeiro em 93% dos casos. As descrições das ferramentas estão bem escritas e são inequívocas. Qual a causa raiz mais provável desta discrepância?

**Qual a causa raiz mais provável?**

- A) O prompt de sistema contém instruções sensíveis a palavras-chave que orientam o comportamento com base em termos como "conta", criando padrões não intencionais de escolha de ferramentas. **[CORRETO]**
- B) O treinamento base do modelo cria associações entre a terminologia de "conta" e operações relacionadas ao cliente que sobrepõem as descrições das ferramentas.
- C) O modelo precisa de mais dados de treinamento sobre mensagens multiconceito e deve ser afinado com exemplos que contenham tanto a terminologia de conta quanto de pedido.
- D) As descrições das ferramentas precisam de exemplos negativos adicionais indicando quando NÃO usar cada ferramenta para prevenir esta confusão causada por palavras-chave.

**Por que A:** Esta é a causa raiz mais provável, pois o padrão sistemático impulsionado por palavras-chave (78% vs 93%) indica fortemente uma lógica de roteamento explícita no prompt de sistema que reage à palavra "conta" e direciona o agente para ferramentas relacionadas ao cliente. Como as descrições das ferramentas já estão claras e inequívocas, a discrepância aponta para instruções ao nível do prompt que criam um direcionamento comportamental não intencional.

---

## Questão 12 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Os logs de produção mostram que o agente frequentemente chama `get_customer` quando os usuários perguntam sobre pedidos (por exemplo, "verificar meu pedido #12345"), em vez de chamar `lookup_order`. Ambas as ferramentas têm descrições mínimas ("Recupera informações do cliente" / "Recupera detalhes do pedido") e aceitam formatos de identificadores que parecem semelhantes. Qual o passo inicial mais eficaz para melhorar a confiabilidade da escolha das ferramentas?

**Qual o passo inicial mais eficaz?**

- A) Implementar uma camada de roteamento que analise a entrada do usuário antes de cada turno e pré-selecione a ferramenta correta com base em palavras-chave e padrões de identificadores detectados.
- B) Combinar ambas as ferramentas em uma única `lookup_entity` que aceite qualquer identificador e determine internamente a qual backend recorrer.
- C) Adicionar exemplos few-shot ao prompt de sistema demonstrando padrões corretos de escolha de ferramentas, com 5-8 exemplos de roteamento de solicitações sobre pedidos para `lookup_order`.
- D) Expandir a descrição de cada ferramenta, incluindo formatos de entrada, exemplos de consultas, casos de borda e limites que expliquem quando usá-la vs ferramentas análogas. **[CORRETO]**

**Por que D:** A expansão das descrições das ferramentas com inclusão de formatos de entrada, exemplos de consultas, casos de borda e limites claros ataca diretamente a causa raiz -- descrições mínimas que não permitem ao LLM distinguir entre ferramentas semelhantes. Este é um passo inicial de baixo custo e alto impacto que melhora o principal mecanismo que o LLM utiliza para a escolha de ferramentas.

---

## Questão 13 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Você está implementando um ciclo de agente para seu agente de suporte. Após cada chamada de API para o Claude, você precisa determinar se deve continuar o ciclo (executar as ferramentas solicitadas e chamar o Claude novamente) ou parar (apresentar a resposta final ao cliente). O que determina esta decisão?

**O que determina esta decisão?**

- A) Verificar o campo `stop_reason` na resposta do Claude -- continuar se for igual a `tool_use` e parar se for igual a `end_turn`. **[CORRETO]**
- B) Analisar o texto da resposta do Claude em busca de frases como "Eu concluí" ou "Posso ajudar em algo mais?" -- estes sinais de linguagem natural indicam a conclusão da tarefa.
- C) Definir um número máximo de iterações (por exemplo, 10 chamadas) e parar ao atingir, independentemente de o Claude indicar necessidade de mais trabalho.
- D) Verificar se a resposta contém conteúdo textual do assistente -- se o Claude gerou texto explicativo, o ciclo deve terminar.

**Por que A:** O campo `stop_reason` é um sinal estruturado explícito do Claude para o controle do ciclo: `tool_use` indica que o Claude quer executar uma ferramenta e receber os resultados de volta, e `end_turn` indica que o Claude concluiu sua resposta e o ciclo deve ser encerrado.

---

## Questão 14 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Os logs de produção mostram que o agente interpreta mal os dados de suas ferramentas MCP: Unix timestamps de `get_customer`, datas ISO 8601 de `lookup_order` e códigos de status numéricos (1=pendente, 2=enviado). Algumas ferramentas são servidores MCP de terceiros que você não pode modificar. Qual abordagem para normalização de formatos de dados é a mais sustentável?

**Qual abordagem é a mais sustentável?**

- A) Usar o hook PostToolUse para interceptar os resultados das ferramentas e aplicar transformações de formatação antes do processamento pelo agente. **[CORRETO]**
- B) Modificar as ferramentas controladas para retornar formatos legíveis por humanos; criar wrappers para as ferramentas de terceiros.
- C) Criar uma ferramenta `normalize_data` que o agente chama após cada recuperação de dados para transformar os valores.
- D) Adicionar documentação detalhada de formatos no prompt de sistema, explicando as convenções de dados de cada ferramenta.

**Por que A:** O uso do hook PostToolUse fornece um ponto centralizado e determinístico para interceptação e normalização de todas as saídas de ferramentas -- incluindo dados de servidores MCP de terceiros -- antes do processamento pelo agente. Esta é a abordagem mais sustentável, pois aplica transformações de forma uniforme através do código, em vez de depender da interpretação do LLM ou do comportamento do agente.

---

## Questão 15 (Cenário: Agente de Suporte ao Cliente)

**Situação:** Os logs de produção revelam que o agente às vezes escolhe `get_customer` quando `lookup_order` seria mais apropriado, especialmente para consultas ambíguas como "Preciso de ajuda com minha compra recente". Você decide adicionar exemplos few-shot ao prompt de sistema para melhorar a escolha das ferramentas. Qual abordagem resolverá o problema de forma mais eficaz?

**Qual abordagem é mais eficaz?**

- A) Adicionar recomendações explícitas de "use quando" e "não use quando" na descrição de cada ferramenta, abrangendo casos ambíguos.
- B) Adicionar exemplos agrupados por ferramenta -- todos os cenários de `get_customer` juntos, depois todos os de `lookup_order`.
- C) Adicionar 4-6 exemplos direcionados a cenários ambíguos, cada um com justificativa de por que uma ferramenta foi escolhida em vez de alternativas plausíveis. **[CORRETO]**
- D) Adicionar 10-15 exemplos de solicitações claras e inequívocas demonstrando a escolha correta da ferramenta para cenários típicos de cada ferramenta.

**Por que C:** Direcionar exemplos few-shot para os cenários ambíguos específicos onde ocorrem os erros, com uma justificativa explícita de por que uma ferramenta é preferível a outra, ensina ao modelo o processo de decisão comparativo necessário para os casos de borda. Esta abordagem é a mais eficaz, pois os exemplos analisados com justificativa funcionam melhor do que regras declarativas para escolhas matizadas de ferramentas.

---

## Cenário: Geração de Código com Claude Code

---

## Questão 16 (Cenário: Geração de Código com Claude Code)

**Situação:** Seu pipeline de CI executa a CLI do Claude Code (em modo `--print`) usando o CLAUDE.md para fornecer o contexto do projeto no review de código, e os desenvolvedores geralmente acham os reviews instrutivos. No entanto, eles relatam que a integração das descobertas no fluxo de trabalho é difícil -- o Claude emite parágrafos narrativos que precisam ser copiados manualmente para comentários no PR. A equipe quer publicar cada descoberta automaticamente como um comentário PR inline individual no local correspondente no código, o que requer dados estruturados com o caminho do arquivo, número da linha, nível de gravidade e correção sugerida. Qual abordagem é a mais eficaz?

**Qual abordagem é a mais eficaz?**

- A) Adicionar uma seção "Formato de saída do review" no CLAUDE.md com exemplos de descobertas estruturadas para que o Claude aprenda o formato esperado a partir do contexto do projeto.
- B) Usar as flags de CLI `--output-format json` e `--json-schema` para forçar a estruturação das descobertas, depois analisar a saída para a publicação de comentários inline via API do GitHub. **[CORRETO]**
- C) Incluir instruções explícitas de formatação no prompt de review, exigindo que cada descoberta siga um modelo analisável como `[FILE:caminho] [LINE:n] [SEVERITY:nível] ...`.
- D) Manter o formato narrativo do review, mas adicionar uma etapa de sumarização usando o Claude para gerar um resumo estruturado em JSON das descobertas.

**Por que B:** O uso de `--output-format json` com `--json-schema` força uma saída estruturada ao nível da CLI, garantindo um JSON corretamente formado com os campos necessários (caminho do arquivo, número da linha, gravidade, correção sugerida), que pode ser analisado de forma confiável e publicado como comentários inline no PR via API do GitHub. Esta é a abordagem mais eficaz, pois utiliza as funcionalidades nativas da CLI projetadas especificamente para forçar a estruturação da saída.

---

## Questão 17 (Cenário: Geração de Código com Claude Code)

**Situação:** Sua equipe usa o Claude Code para gerar sugestões de código, mas você nota um padrão: problemas não óbvios -- otimizações de desempenho que quebram casos de borda, limpezas que mudam inesperadamente o comportamento -- são descobertos apenas quando outro membro da equipe revisa o PR. O raciocínio do Claude durante a geração mostra que ele considerou esses casos, mas concluiu que sua abordagem era correta. Qual abordagem resolve diretamente a causa raiz desta limitação de autocontrole?

**Qual abordagem resolve diretamente a causa raiz?**

- A) Executar uma segunda instância independente do Claude Code para o review das alterações sem acesso ao raciocínio do gerador. **[CORRETO]**
- B) Habilitar o modo de pensamento estendido para a fase de geração, permitindo uma deliberação mais minuciosa antes de emitir sugestões.
- C) Adicionar instruções explícitas de autoverificação no prompt de geração, pedindo ao Claude que critique as próprias sugestões antes de finalizar a saída.
- D) Incluir os arquivos de teste completos e a documentação no contexto do prompt para que o Claude entenda melhor o comportamento esperado durante a geração.

**Por que A:** O uso de uma segunda instância independente do Claude Code sem acesso ao raciocínio do gerador ataca diretamente a causa raiz ao eliminar o viés de confirmação. Esta "nova perspectiva" reflete a vantagem do peer review humano, onde outro revisor percebe problemas que o autor racionalizou.

---

## Questão 18 (Cenário: Geração de Código com Claude Code)

**Situação:** Seu componente de review de código funciona de forma iterativa: o Claude analisa o arquivo alterado, depois pode solicitar arquivos relacionados (importações, classes base, testes) através de chamadas de ferramentas para entender o contexto antes de fornecer o feedback final. Sua aplicação define uma ferramenta que permite ao Claude solicitar o conteúdo de arquivos; o Claude chama essa ferramenta, recebe os resultados e continua a análise. Você está avaliando o processamento em lote para reduzir custos de API. Qual a principal restrição técnica ao considerar o processamento em lote para este fluxo de trabalho?

**Qual a principal restrição técnica?**

- A) O processamento em lote não contém identificadores de correlação de solicitações para mapear a saída com as solicitações de entrada.
- B) O modelo assíncrono não permite executar ferramentas durante a solicitação e retornar os resultados para a continuação da análise do Claude. **[CORRETO]**
- C) A Batch API não suporta definições de ferramentas nos parâmetros da solicitação.
- D) O atraso de processamento de até 24 horas do lote é muito alto para feedback de pull requests, embora o fluxo de trabalho pudesse funcionar de outra forma.

**Por que B:** O modelo assíncrono "send-and-forget" da Batch API significa que não há mecanismo para interceptar uma chamada de ferramenta no meio da solicitação, executar a ferramenta e retornar os resultados para a continuação da análise do Claude. Isso é fundamentalmente incompatível com fluxos de trabalho de chamadas de ferramentas iterativas que requerem várias rodadas de chamada e resposta de ferramentas dentro de uma única interação lógica.

---

## Questão 19 (Cenário: Geração de Código com Claude Code)

**Situação:** Seu sistema de CI/CD executa três tipos de análises baseadas no Claude: (1) verificações rápidas de estilo em cada PR que bloqueiam o merge até a conclusão; (2) auditorias de segurança abrangentes de toda a base de código executadas semanalmente; e (3) geração de casos de teste executada noturnamente para módulos recentemente alterados. A Message Batches API oferece economia de 50%, mas o processamento pode levar até 24 horas. Você quer otimizar os custos de API mantendo uma experiência aceitável para os desenvolvedores. Qual combinação associa corretamente cada tarefa à abordagem de API?

**Qual combinação é correta?**

- A) Usar Message Batches API para todas as três tarefas para economia máxima de 50%, configurando o pipeline para sondar a conclusão do pacote.
- B) Usar chamadas síncronas para as verificações de estilo do PR; usar Message Batches API para auditorias de segurança semanais e geração de testes noturnos. **[CORRETO]**
- C) Usar chamadas síncronas para as três tarefas em busca de tempo de resposta estável, baseando-se no cache de prompts para reduzir os custos em todas as cargas de trabalho.
- D) Usar chamadas síncronas para as verificações de estilo do PR e geração de testes noturnos; usar Message Batches API apenas para as auditorias de segurança semanais.

**Por que B:** As verificações de estilo do PR bloqueiam os desenvolvedores e requerem respostas imediatas via chamadas síncronas, enquanto as auditorias semanais de segurança e a geração noturna de testes são tarefas programadas com prazos flexíveis que aceitam facilmente a janela de processamento em lote de até 24 horas, garantindo economia de 50% em ambas.

---

## Questão 20 (Cenário: Geração de Código com Claude Code)

**Situação:** Seus reviews automáticos identificam problemas reais, mas os desenvolvedores relatam que o feedback não é acionável. As descobertas contêm formulações como "lógica complexa de distribuição de tickets" ou "potencial null pointer" sem indicar exatamente o que precisa ser mudado. Quando você adiciona instruções detalhadas como "sempre incluir sugestões específicas de correção", o modelo ainda fornece um resultado inconsistente -- às vezes detalhado, às vezes vago. Qual técnica de prompt garantirá de forma mais confiável um feedback consistentemente acionável?

**Qual técnica de prompt é mais confiável?**

- A) Refinar ainda mais as instruções com exigências mais explícitas para cada parte do formato de feedback (localização, problema, gravidade, correção sugerida).
- B) Expandir a janela de contexto para incluir uma maior parte da base de código circundante para que o modelo tenha informações suficientes para propor correções específicas.
- C) Implementar uma abordagem de dois passos onde um prompt identifica problemas e o segundo gera as correções, permitindo especialização.
- D) Adicionar 3-4 exemplos few-shot mostrando o formato exato exigido: problema identificado, localização no código, sugestão específica de correção. **[CORRETO]**

**Por que D:** Exemplos few-shot são a técnica mais eficaz para obter um formato de saída estável quando as instruções sozinhas dão resultados variáveis. O fornecimento de 3-4 exemplos mostrando a estrutura exata desejada (problema, localização, correção específica) fornece ao modelo um padrão concreto para seguir, sendo mais confiável que instruções abstratas.

---

## Questão 21 (Cenário: Geração de Código com Claude Code)

**Situação:** Seu pipeline de CI inclui dois modos de review de código baseados no Claude: um hook pre-merge-commit que bloqueia o merge do PR até a conclusão, e uma "análise profunda" executada noturnamente, com sondagem de conclusão de pacote e publicação de sugestões detalhadas no PR. Você quer reduzir os custos de API com a Message Batches API, que oferece economia de 50%, mas requer sondagem e até 24 horas de processamento. Qual modo deve usar o processamento em lote?

**Qual modo deve usar o processamento em lote?**

- A) Apenas o hook pre-merge-commit.
- B) Apenas a análise profunda. **[CORRETO]**
- C) Ambos os modos.
- D) Nenhum dos modos.

**Por que B:** A análise profunda é a candidata ideal para o processamento em lote, pois já é executada noturnamente, aceita atraso e utiliza um modelo de sondagem para verificar a conclusão antes da publicação dos resultados -- isso combina perfeitamente com a arquitetura assíncrona baseada em sondagem da Message Batches API, obtendo a economia de 50%.

---

## Questão 22 (Cenário: Geração de Código com Claude Code)

**Situação:** Seu review automático analisa comentários e docstrings. O prompt atual instrui o Claude a "verificar se os comentários são precisos e atuais". As descobertas frequentemente marcam padrões aceitáveis (marcadores TODO, descrições simples), enquanto omitem comentários que descrevem comportamentos que o código não implementa mais. Qual alteração ataca a causa raiz desta análise inconsistente?

**Qual alteração ataca a causa raiz?**

- A) Incluir dados `git blame` para que o Claude possa identificar comentários que precedem alterações recentes de código.
- B) Adicionar exemplos few-shot de comentários enganosos para ajudar o modelo a reconhecer padrões semelhantes na base de código.
- C) Filtrar padrões de comentários TODO, FIXME e comentários descritivos antes da análise para reduzir o ruído.
- D) Especificar critérios explícitos: marcar comentários apenas quando o comportamento neles declarado contradiz o comportamento real do código. **[CORRETO]**

**Por que D:** A especificação de critérios explícitos -- marcar comentários apenas em caso de contradição entre o comportamento declarado e o comportamento real do código -- ataca diretamente a causa raiz ao substituir uma instrução vaga por uma definição precisa do que é considerado um problema. Isso elimina tanto falsos positivos em padrões aceitáveis quanto omissões de comentários realmente enganosos.

---

## Questão 23 (Cenário: Geração de Código com Claude Code)

**Situação:** Seu sistema de review automático de código mostra avaliações de gravidade inconsistentes -- problemas semelhantes, como riscos de null pointer, recebem o nível "critical" em alguns PRs, mas apenas "medium" em outros. A confiança dos desenvolvedores está caindo, pois as equipes não conseguem prever quais descobertas requerem atenção imediata. Como melhorar mais efetivamente a consistência das avaliações de gravidade?

**Como melhorar mais efetivamente a consistência?**

- A) Incluir critérios explícitos de gravidade no prompt com exemplos de código concretos para cada nível de gravidade. **[CORRETO]**
- B) Modificar o prompt pedindo ao Claude para avaliar a gravidade em relação a outros problemas no mesmo PR, para que o problema mais sério seja sempre marcado como critical e os outros avaliados proporcionalmente.
- C) Adicionar um arquivo CLAUDE.md listando tipos de problemas e sua gravidade por padrão, instruindo o Claude a recorrer a este mapeamento ao atribuir avaliações.
- D) Solicitar ao Claude uma justificativa para cada avaliação de gravidade, depois usar essas justificativas para calibração manual e ajuste das avaliações no review.

**Por que A:** A inclusão de critérios explícitos de gravidade com exemplos de código concretos ataca diretamente a causa raiz da inconsistência, eliminando a ambiguidade na definição de cada nível de gravidade. Esta é uma técnica comprovada de engenharia de prompt que dá ao modelo marcos claros para classificação, levando a avaliações de gravidade mais confiáveis e previsíveis.

---

## Questão 24 (Cenário: Geração de Código com Claude Code)

**Situação:** Seu review automático gera sugestões de casos de teste para cada PR. Ao fazer o review de um PR que adiciona rastreamento de conclusão de cursos, o Claude sugere 10 casos de teste, mas o feedback dos desenvolvedores mostra que 6 duplicam cenários já cobertos pelo conjunto de testes existente. Qual alteração reduzirá de forma mais eficaz a quantidade de sugestões duplicadas?

**Qual alteração é mais eficaz?**

- A) Incluir o arquivo de teste existente no contexto para que o Claude possa identificar quais cenários já foram cobertos. **[CORRETO]**
- B) Reduzir a quantidade de sugestões solicitadas de 10 para 5, assumindo que o Claude priorizará primeiro os casos mais valiosos.
- C) Adicionar instruções direcionando o Claude a focar exclusivamente em casos de borda e condições de erro, em vez de cenários de sucesso.
- D) Implementar um pós-processamento que filtre sugestões cujas descrições coincidam por palavras-chave com nomes de testes existentes.

**Por que A:** A inclusão do arquivo de teste existente no contexto ataca diretamente a causa raiz da duplicação: o Claude só pode evitar sugerir cenários já cobertos se souber quais testes já existem. Isso fornece ao Claude as informações necessárias para identificar quais sugestões serão realmente novas e valiosas.

---

## Questão 25 (Cenário: Geração de Código com Claude Code)

**Situação:** Após um review automático inicial que identificou 12 descobertas, o desenvolvedor envia novos commits para corrigir os problemas. Ao reiniciar o review, ele emite 8 descobertas, mas os desenvolvedores relatam que 5 delas duplicam comentários anteriores sobre códigos que já foram corrigidos nos novos commits. Como eliminar de forma mais eficaz este feedback redundante mantendo o rigor da análise?

**Como eliminar de forma mais eficaz o feedback redundante?**

- A) Executar o review apenas na criação do PR e no estado final pre-merge, pulando commits intermediários.
- B) Adicionar um filtro de pós-processamento que remova descobertas que coincidam com as anteriores por caminhos de arquivos e descrições de problemas, antes da publicação dos comentários.
- C) Limitar o escopo do review apenas aos arquivos alterados no último push, excluindo arquivos de commits anteriores.
- D) Incluir as descobertas anteriores do review no contexto, instruindo o Claude a relatar apenas problemas novos ou ainda não resolvidos. **[CORRETO]**

**Por que D:** A inclusão das descobertas anteriores do review no contexto permite ao Claude distinguir de forma inteligente entre novos problemas e os que já foram resolvidos pelos commits recentes. Esta abordagem mantém o rigor da análise ao usar a capacidade de raciocínio do Claude para evitar feedback redundante sobre códigos corrigidos.

---

## Questão 26 (Cenário: Geração de Código com Claude Code)

**Situação:** Seu script de pipeline executa `claude "Analyze this pull request for security issues"`, mas a tarefa trava infinitamente. Os logs mostram que o Claude Code está esperando por uma entrada interativa. Qual a abordagem correta para executar o Claude Code em um pipeline automatizado?

**Qual a abordagem correta?**

- A) Adicionar a flag `--batch`: `claude --batch "Analyze this pull request for security issues"`.
- B) Adicionar a flag `-p`: `claude -p "Analyze this pull request for security issues"`. **[CORRETO]**
- C) Redirecionar o stdin do `/dev/null`: `claude "Analyze this pull request for security issues" < /dev/null`.
- D) Definir a variável de ambiente `CLAUDE_HEADLESS=true` antes de executar o comando.

**Por que B:** A flag `-p` (ou `--print`) é a forma documentada de executar o Claude Code em modo não interativo. Ele processa o prompt indicado, exibe o resultado no stdout e finaliza sem esperar por entrada do usuário, sendo ideal para pipelines de CI/CD.

---

## Questão 27 (Cenário: Geração de Código com Claude Code)

**Situação:** Um pull request altera 14 arquivos no módulo de rastreamento de estoques. Seu review de passagem única, que analisa todos os arquivos juntos, fornece resultados inconsistentes: feedback detalhado em alguns arquivos, mas comentários superficiais em outros, bugs óbvios ignorados e feedback contraditório -- o padrão é marcado como problemático em um arquivo, mas aprovado em código idêntico em outro arquivo do mesmo PR. Como reestruturar o review?

**Como reestruturar o review?**

- A) Executar três passagens independentes de review no PR completo e marcar apenas problemas que apareçam em pelo menos duas das três execuções.
- B) Dividir em passagens focadas: analisar cada arquivo individualmente para problemas locais, depois executar uma passagem de integração separada para estudar os fluxos de dados entre arquivos. **[CORRETO]**
- C) Exigir que os desenvolvedores dividam PRs grandes em envios menores de 3-4 arquivos antes de executar o review automático.
- D) Migrar para um modelo de nível mais alto com uma janela de contexto maior para dar atenção suficiente a todos os 14 arquivos em uma única passagem.

**Por que B:** A divisão do review em passagens focadas para cada arquivo ataca diretamente a causa raiz da dispersão da atenção, garantindo uma profundidade estável e identificação confiável de problemas locais. Uma passagem separada focada em integração trata então os aspectos inter-arquivos, como dependências de fluxos de dados, cobrindo ambas as dimensões da qualidade do review.

---

## Questão 28 (Cenário: Geração de Código com Claude Code)

**Situação:** Seu review automático de código emite em média 15 descobertas por pull request, com os desenvolvedores relatando uma taxa de falsos positivos de 40%. O gargalo é o tempo de investigação: os desenvolvedores precisam navegar para cada descoberta para ler a justificativa do Claude antes de decidir se corrigem ou ignoram. Seu CLAUDE.md já contém regras abrangentes para padrões aceitáveis, e as partes interessadas rejeitaram qualquer abordagem que filtre descobertas antes da visualização pelos desenvolvedores. Qual alteração resolverá melhor o problema do tempo de investigação?

**Qual alteração resolverá melhor o problema?**

- A) Exigir que o Claude inclua sua justificativa e avaliação de confiança diretamente em cada descoberta. **[CORRETO]**
- B) Adicionar um pós-processador que analise padrões de descobertas e silencie automaticamente aquelas que correspondam a assinaturas históricas de falsos positivos.
- C) Categorizar as descobertas como "problemas bloqueantes" vs "sugestões" com exigências de review diferentes por nível.
- D) Configurar o Claude para exibir apenas descobertas com alta confiança, filtrando flags incertos antes que os desenvolvedores os vejam.

**Por que A:** A inclusão da justificativa e avaliações de confiança diretamente em cada descoberta ataca diretamente o problema do tempo de investigação, permitindo que os desenvolvedores avaliem rapidamente as descobertas sem a necessidade de navegar para cada uma individualmente. Esta abordagem respeita a restrição de não filtragem, pois todas as descobertas permanecem visíveis, enquanto a triagem é significativamente acelerada.

---

## Questão 29 (Cenário: Geração de Código com Claude Code)

**Situação:** A análise de seu review automático de código mostra grandes variações na taxa de falsos positivos por categoria de descoberta. Descobertas de segurança e correção têm 8% de falsos positivos, descobertas de desempenho 18%, descobertas de estilo e nomeação 52% e as de documentação 48%. Pesquisas com desenvolvedores mostram uma confiança decrescente -- muitos começaram a ignorar as descobertas sem ler porque "metade está errada". As categorias com alta taxa de falsos positivos minam a confiança nas categorias precisas. Qual abordagem melhor restaurará a confiança dos desenvolvedores ao mesmo tempo em que melhora o sistema?

**Qual abordagem restaurará melhor a confiança?**

- A) Desativar temporariamente as categorias com alta taxa de falsos positivos (estilo, nomeação, documentação) e manter apenas as categorias altamente precisas enquanto trabalha na melhoria dos prompts. **[CORRETO]**
- B) Manter todas as categorias, mas exibir uma avaliação de confiança com cada descoberta, permitindo que os desenvolvedores decidam quais investigar.
- C) Manter todas as categorias ativadas, adicionando exemplos few-shot para melhorar a precisão de cada categoria ao longo das próximas semanas.
- D) Aplicar uma redução uniforme da severidade em todas as categorias para trazer o nível geral de falsos positivos para um nível aceitável.

**Por que A:** A desativação temporária de categorias com alta taxa de falsos positivos (estilo, nomeação, documentação) interrompe imediatamente a erosão da confiança ao remover o ruído que faz os desenvolvedores ignorarem todas as descobertas, mantendo o valor das categorias altamente precisas como segurança e correção. Esta abordagem dá tempo para a melhoria dos prompts das categorias problemáticas antes da sua reativação, restaurando a confiança através da precisão demonstrada.

---

## Questão 30 (Cenário: Geração de Código com Claude Code)

**Situação:** Sua equipe quer reduzir os custos de API para as análises automatizadas. Atualmente, chamadas síncronas do Claude suportam dois fluxos de trabalho: (1) verificação pre-merge bloqueante que deve terminar antes que os desenvolvedores possam fazer o merge; e (2) relatório de dívida técnica gerado noturnamente para revisão na manhã seguinte. Seu gerente propõe migrar ambos para a Message Batches API para economia de 50%. Como avaliar esta proposta?

**Como avaliar esta proposta?**

- A) Migrar ambos para o processamento em lote com fallback para chamadas síncronas se os pacotes demorarem muito.
- B) Migrar ambos os fluxos de trabalho para o processamento em lote com sondagem de status para verificação da conclusão.
- C) Usar o processamento em lote apenas para os relatórios de dívida técnica; manter chamadas síncronas para verificações pre-merge. **[CORRETO]**
- D) Manter chamadas síncronas para ambos os fluxos de trabalho para evitar problemas de ordenação nos resultados dos pacotes.

**Por que C:** Esta é a abordagem correta, pois o tempo de processamento da Message Batches API de até 24 horas sem garantia de SLA quanto ao atraso torna-a ideal para relatórios noturnos de dívida técnica, mas inaceitável para verificações pre-merge bloqueantes onde os desenvolvedores estão esperando. Isso associa cada fluxo de trabalho à API correspondente com base nos requisitos de latência.

---

## Questão 31 (Cenário: Geração de Código com Claude Code)

**Situação:** Você pediu ao Claude Code para implementar uma função que converte respostas de API em um formato normalizado interno. Após duas iterações, a estrutura de saída ainda não corresponde às expectativas -- alguns campos estão aninhados de forma diferente e os carimbos de data/hora estão formatados incorretamente. Você descreveu os requisitos em forma de prosa, mas o Claude os interpreta de forma diferente a cada vez.

**Qual abordagem é a mais eficaz para a próxima iteração?**

- A) Escrever um esquema JSON descrevendo a estrutura de saída esperada e, após cada iteração, validar o resultado do Claude por esse esquema.
- B) Fornecer 2-3 exemplos concretos de "entrada-saída" demonstrando a conversão esperada para respostas representativas da API. **[CORRETO]**
- C) Reescrever os requisitos com maior precisão técnica, especificando correspondências exatas de campos, regras de aninhamento e strings de formato de data/hora.
- D) Pedir ao Claude para explicar seu entendimento atual dos requisitos para identificar onde as interpretações divergem.

**Por que B:** O fornecimento de exemplos concretos de "entrada-saída" é a abordagem mais eficaz, pois elimina a ambiguidade inerente às descrições textuais, mostrando ao Claude o resultado exato esperado da conversão. Isso ataca diretamente a causa raiz -- a interpretação incorreta dos requisitos textuais -- fornecendo padrões inequívocos para o aninhamento de campos e formatação de datas.

---

## Questão 32 (Cenário: Geração de Código com Claude Code)

**Situação:** Você precisa adicionar o Slack como um novo canal de notificações. Na base de código existente, há padrões claros e estabelecidos para canais de e-mail, SMS e push. No entanto, a API do Slack oferece abordagens fundamentalmente diferentes para integração -- webhooks de entrada (simples, apenas unidirecionais), tokens de bot (permitem confirmar a entrega e gerenciar programaticamente) ou Slack Apps (eventos bidirecionais, exigem aprovação do workspace). Sua tarefa diz "adicionar suporte ao Slack" sem especificar o método de integração ou a necessidade de funções avançadas como rastreamento de entrega.

**Como você deve abordar esta tarefa?**

- A) Iniciar a execução direta usando webhooks de entrada para corresponder ao padrão existente de notificações unidirecionais.
- B) Mudar para o modo de planejamento para investigar as opções de integração e suas implicações arquiteturais, e então apresentar uma recomendação antes da implementação. **[CORRETO]**
- C) Iniciar a execução direta criando a estrutura da classe do canal Slack segundo os padrões existentes, adiando a decisão do método de integração para depois.
- D) Iniciar a execução direta usando a abordagem de token de bot para garantir a possibilidade de confirmação de entrega.

**Por que B:** Esta é a resposta correta, pois a integração com o Slack envolve várias abordagens válidas com implicações arquiteturais significativamente diferentes, e os requisitos são ambíguos. O uso do modo de planejamento para investigar os trade-offs entre webhooks, tokens de bot e Slack Apps permite tomar uma decisão fundamentada e alinhar a abordagem com a equipe antes de iniciar a implementação.

---

## Questão 33 (Cenário: Geração de Código com Claude Code)

**Situação:** Seu arquivo CLAUDE.md cresceu para mais de 400 linhas, contendo padrões de codificação, convenções de teste, um checklist detalhado para review de PR, instruções de deploy e procedimentos de migração de banco de dados. Você quer que o Claude sempre siga os padrões de codificação e convenções de teste, mas aplique as recomendações de review de PR, deploy e migrações apenas ao realizar as tarefas correspondentes.

**Qual abordagem de reestruturação é a mais eficaz?**

- A) Mover todas as recomendações para arquivos Skills separados, organizados por tipo de fluxo de trabalho, deixando no CLAUDE.md apenas uma breve descrição do projeto.
- B) Manter todo o conteúdo no CLAUDE.md, mas usar a sintaxe @import para organizar em arquivos mantidos separadamente por categorias.
- C) Dividir o CLAUDE.md em arquivos no `.claude/rules/` com padrões glob vinculados a caminhos, para que cada regra seja carregada apenas para os tipos de arquivos correspondentes.
- D) Manter os padrões universais no CLAUDE.md e criar Skills para fluxos de trabalho específicos (review de PR, deploy, migrações) com palavras-chave gatilho. **[CORRETO]**

**Por que D:** Esta é a abordagem mais eficaz, pois o conteúdo do CLAUDE.md é carregado em cada sessão, garantindo a aplicação constante dos padrões de codificação e convenções de teste, enquanto os Skills são chamados sob demanda quando o Claude detecta palavras-chave gatilho correspondentes, o que é ideal para fluxos de trabalho específicos como review de PR, deploy e migrações.

---

## Questão 34 (Cenário: Geração de Código com Claude Code)

**Situação:** Foi lhe atribuída a tarefa de reestruturar uma aplicação monolítica da equipe em microsserviços. Isso envolverá alterações em dezenas de arquivos e exigirá decisões sobre as fronteiras dos serviços e dependências dos módulos.

**Qual abordagem você deve escolher?**

- A) Mudar para o modo de planejamento para investigar a base de código, entender as dependências e projetar a abordagem de implementação antes de fazer as alterações. **[CORRETO]**
- B) Iniciar no modo de execução direta e mudar para o modo de planejamento apenas se encontrar uma complexidade inesperada durante o processo de implementação.
- C) Iniciar com a execução direta e fazer as alterações incrementalmente, permitindo que a implementação revele as fronteiras naturais dos serviços.
- D) Usar a execução direta com instruções preliminares detalhadas, descrevendo minuciosamente a estrutura de cada serviço.

**Por que A:** O uso do modo de planejamento para investigar a base de código, entender as dependências e projetar a abordagem antes de fazer as alterações é a estratégia correta para uma reestruturação arquitetural complexa, como a divisão de um monólito. Isso permite investigar e tomar decisões fundamentadas sobre as fronteiras dos serviços antes de commitar alterações potencialmente caras em dezenas de arquivos.

---

## Questão 35 (Cenário: Geração de Código com Claude Code)

**Situação:** Sua equipe criou o skill `/analyze-codebase`, que realiza uma análise complexa de código -- escaneamento de dependências, contagem de cobertura de testes e métricas de qualidade de código. Após a execução deste comando, os membros da equipe relatam que o Claude torna-se menos responsivo na sessão e perde o contexto da tarefa original.

**Como resolver este problema da forma mais eficaz, mantendo todas as capacidades de análise?**

- A) Adicionar `context: fork` no frontmatter do skill para executar a análise em um contexto de subagente isolado. **[CORRETO]**
- B) Adicionar `model: haiku` no frontmatter para usar um modelo mais rápido e eficiente na análise.
- C) Dividir o skill em três skills menores, cada um gerando menos saída.
- D) Adicionar instruções no skill para compactar todos os resultados em um breve resumo antes da exibição.

**Por que A:** O uso de `context: fork` no frontmatter do skill executa a análise em um contexto de subagente isolado, o que evita que a janela de contexto da sessão principal seja entulhada com a saída volumosa e que o Claude perca o rastro da tarefa original. Isso mantém as capacidades completas de análise, sustentando a responsividade da sessão principal.

---

## Questão 36 (Cenário: Geração de Código com Claude Code)

**Situação:** Você criou o skill `/commit` em `.claude/skills/commit/SKILL.md`, que sua equipe utiliza. Um dos desenvolvedores quer customizá-lo para seu fluxo de trabalho pessoal (outro formato de mensagens de commit, verificações adicionais), sem afetar os colegas.

**O que você recomenda?**

- A) Criar uma versão pessoal em `~/.claude/skills/` com outro nome, por exemplo `/my-commit`. **[CORRETO]**
- B) Adicionar lógica condicional baseada no nome do usuário no frontmatter do skill do projeto.
- C) Criar uma versão pessoal no caminho `~/.claude/skills/commit/SKILL.md` com o mesmo nome.
- D) Definir `override: true` no frontmatter do skill pessoal para ter prioridade sobre a versão do projeto.

**Por que A:** Esta é a resposta correta. Como os skills do projeto têm prioridade sobre os skills pessoais com o mesmo nome, o desenvolvedor deve usar outro nome de skill (por exemplo, `/my-commit`) em seu diretório pessoal `~/.claude/skills/`, para que sua versão pessoal esteja disponível ao lado do skill do projeto da equipe.

---

## Questão 37 (Cenário: Geração de Código com Claude Code)

**Situação:** Sua equipe usa o Claude Code há vários meses. Recentemente, três desenvolvedores relataram que o Claude segue corretamente a recomendação "sempre incluir tratamento de erros abrangente", mas um quarto desenvolvedor, que acaba de se juntar à equipe, relata que o Claude não segue essa recomendação. Todos os quatro desenvolvedores trabalham no mesmo repositório e têm o código atualizado.

**Qual a causa mais provável e como corrigir?**

- A) A recomendação está nos arquivos `~/.claude/CLAUDE.md` (nível de usuário) dos desenvolvedores originais, e não no `.claude/CLAUDE.md` do projeto. Deve-se mover a instrução para o arquivo de nível de projeto para que todos os participantes da equipe a recebam. **[CORRETO]**
- B) O arquivo `~/.claude/CLAUDE.md` do novo desenvolvedor contém instruções conflitantes que sobrepõem as configurações do projeto. Ele deve remover a seção conflitante de sua configuração pessoal.
- C) O Claude Code forma modelos de preferências para cada usuário através de interações repetidas ao longo do tempo. O novo desenvolvedor precisa indicar repetidamente o requisito de tratamento de erros até que o Claude memorize suas preferências.
- D) O Claude Code faz cache do conteúdo do CLAUDE.md após a primeira leitura. Os desenvolvedores originais têm as versões em cache, enquanto o novo desenvolvedor carregou o arquivo após sua alteração. Todos os desenvolvedores devem limpar o cache do Claude Code.

**Por que A:** Esta é a causa mais provável: se a recomendação sobre o tratamento de erros foi adicionada ao `~/.claude/CLAUDE.md` pessoal de cada um dos desenvolvedores originais, e não ao `.claude/CLAUDE.md` do projeto, os novos participantes da equipe não a receberão. A migração da instrução para o arquivo de configuração de nível de projeto garante que todos os participantes atuais e futuros da equipe recebam automaticamente essa recomendação.

---

## Questão 38 (Cenário: Geração de Código com Claude Code)

**Situação:** Você descobriu que a inclusão de 2-3 exemplos completos de implementação de endpoints como contexto melhora significativamente a consistência ao gerar novos endpoints de API. No entanto, este contexto é útil apenas ao criar novos endpoints -- não ao corrigir erros, fazer review de código ou outro trabalho no diretório de API.

**Qual abordagem de configuração é a mais eficaz?**

- A) Adicionar os exemplos de código de endpoints com a documentação de padrões no arquivo CLAUDE.md do projeto, para que estejam automaticamente disponíveis.
- B) Referenciar manualmente os exemplos de endpoints em cada solicitação de geração, copiando o código correspondente para o prompt.
- C) Configurar regras para caminhos específicos em `.claude/rules/api/`, incluindo os exemplos de código e ativando-as ao trabalhar no diretório de API.
- D) Criar um skill que referencie os exemplos de endpoints e contenha instruções sobre como seguir os padrões, chamado sob demanda via comando slash. **[CORRETO]**

**Por que D:** A criação de um skill com exemplos de endpoints e instruções sobre como seguir os padrões permite chamá-lo sob demanda via comando slash, garantindo o carregamento do contexto apenas ao gerar novos endpoints, e não durante tarefas não relacionadas como correção de erros ou review de código.

---

## Questão 39 (Cenário: Geração de Código com Claude Code)

**Situação:** Sua equipe criou o skill `/migration`, que gera arquivos de migração de banco de dados. O skill aceita o nome da migração via `$ARGUMENTS`. Em produção, observam-se três problemas: (1) os desenvolvedores frequentemente chamam o skill sem argumentos, o que leva a arquivos mal nomeados, (2) o skill às vezes usa detalhes do esquema do banco de dados de conversas anteriores não relacionadas, e (3) um desenvolvedor acidentalmente executou uma limpeza destrutiva de testes quando o skill tinha amplo acesso às ferramentas.

**Qual abordagem de configuração resolve os três problemas?**

- A) Usar parâmetros posicionais `$1` e `$2` em vez de `$ARGUMENTS` para forçar a indicação de entradas específicas, incluir referências explícitas ao arquivo de esquema via sintaxe @ para controle do contexto e adicionar um frontmatter description com um aviso sobre operações destrutivas.
- B) Adicionar `argument-hint` no frontmatter para solicitar os parâmetros obrigatórios, usar `context: fork` para isolar a execução e restringir o `allowed-tools` a operações de gravação de arquivos. **[CORRETO]**
- C) Dividir em skills separados `/migration-create` e `/migration-apply`, adicionar instruções em cada SKILL.md para solicitar o nome da migração se não for indicado, e usar diferentes escopos de `allowed-tools` para cada skill.
- D) Incluir instruções de validação no SKILL.md do skill, orientando o Claude a verificar se `$ARGUMENTS` contém um nome válido, adicionar prompts para ignorar o contexto anterior da conversa e listar as operações proibidas que o Claude deve evitar.

**Por que B:** Esta abordagem utiliza corretamente três funções diferentes de configuração de skills para resolver cada problema: `argument-hint` no frontmatter mostra os parâmetros esperados no autocompletar (resolve o problema de argumentos ausentes), `context: fork` isola a execução no contexto do subagente, separado do histórico da conversa (previne o vazamento de contexto de conversas anteriores), e `allowed-tools` restringe o acesso às ferramentas apenas a operações de gravação de arquivos (previne ações destrutivas).

---

## Questão 40 (Cenário: Geração de Código com Claude Code)

**Situação:** Na sua base de código, existem diferentes áreas com diferentes convenções de codificação: componentes React usam estilo funcional com hooks, tratadores de API usam async/await com um tratamento de erros específico, e modelos de banco de dados seguem o padrão repository. Os arquivos de teste estão distribuídos por toda a base de código ao lado do código testado (por exemplo, Button.test.tsx ao lado de Button.tsx), e você quer que todos os testes sigam as mesmas convenções independentemente da localização.

**Qual a forma mais sustentável de garantir que o Claude aplique automaticamente as convenções corretas ao gerar código?**

- A) Unificar todas as convenções no arquivo CLAUDE.md na raiz sob cabeçalhos para cada área, confiando na capacidade do Claude de identificar qual seção é aplicável.
- B) Criar skills no `.claude/skills/` para cada tipo de código, incluindo as convenções correspondentes nos arquivos SKILL.md.
- C) Colocar um arquivo CLAUDE.md separado em cada subdiretório, contendo as convenções para essa área.
- D) Criar arquivos de regras no `.claude/rules/` com YAML frontmatter, indicando padrões glob para a aplicação condicional das convenções baseada nos caminhos dos arquivos. **[CORRETO]**

**Por que D:** O uso de arquivos de regras no `.claude/rules/` com YAML frontmatter e padrões glob (por exemplo, `**/*.test.tsx`, `src/api/**/*.ts`) permite aplicar as convenções de forma automática e determinística baseada nos caminhos dos arquivos, independentemente da sua localização na estrutura de diretórios. Esta é a abordagem mais sustentável, pois trata tarefas transversais, como arquivos de teste espalhados por toda a base de código, sem duplicação ou intervenção manual.

---

## Questão 41 (Cenário: Geração de Código com Claude Code)

**Situação:** Você quer criar um comando slash personalizado `/review`, que inicie o checklist padrão de review de código de sua equipe. Este comando deve estar disponível para cada desenvolvedor ao clonar ou receber atualizações do repositório.

**Onde deve ser criado o arquivo deste comando?**

- A) Em `~/.claude/commands/` no diretório home de cada desenvolvedor.
- B) No diretório `.claude/commands/` no repositório do projeto. **[CORRETO]**
- C) No arquivo `.claude/config.json` com o array commands.
- D) No arquivo CLAUDE.md na raiz do projeto.

**Por que B:** A colocação de comandos slash personalizados no diretório `.claude/commands/` dentro do repositório do projeto é o correto, pois esses arquivos ficam sob controle de versão e estão automaticamente disponíveis para cada desenvolvedor que clona ou recebe atualizações do repositório. Este é o local destinado para comandos personalizados de nível de projeto no Claude Code.

---

## Questão 42 (Cenário: Geração de Código com Claude Code)

**Situação:** O arquivo CLAUDE.md da sua equipe cresceu para mais de 500 linhas, misturando convenções TypeScript, recomendações de teste, padrões de API e procedimentos de deploy. Os desenvolvedores têm dificuldade em encontrar e atualizar as seções necessárias.

**Qual abordagem o Claude Code suporta para organizar as instruções de nível de projeto em módulos temáticos focados?**

- A) Definir o arquivo `.claude/config.yaml`, mapeando padrões de arquivos para seções específicas dentro do CLAUDE.md.
- B) Criar arquivos markdown separados no `.claude/rules/`, cada um cobrindo um tema (por exemplo, `testing.md`, `api-conventions.md`). **[CORRETO]**
- C) Dividir as instruções em arquivos README.md nos subdiretórios correspondentes, que o Claude carrega automaticamente como instruções.
- D) Criar vários arquivos com o nome CLAUDE.md em diferentes níveis da árvore de diretórios, cada um sobrepondo as instruções do pai.

**Por que B:** O Claude Code suporta o diretório `.claude/rules/`, onde é possível criar arquivos markdown separados para recomendações temáticas (por exemplo, `testing.md`, `api-conventions.md`), permitindo que as equipes organizem grandes conjuntos de instruções em módulos focados e fáceis de manter.

---

## Questão 43 (Cenário: Geração de Código com Claude Code)

**Situação:** Você está criando um skill personalizado `/explore-alternatives`, que sua equipe utiliza para brainstorming e avaliação de diferentes abordagens de implementação antes da escolha de uma delas. No entanto, os desenvolvedores relatam que, após a execução deste skill, as respostas subsequentes do Claude estão sob a influência da discussão das opções -- às vezes o Claude refere-se a abordagens rejeitadas ou mantém um contexto investigativo que atrapalha o trabalho real de implementação.

**Como configurar este skill de forma mais eficaz?**

- A) Usar o prefixo `!` no skill para executar a lógica de investigação como um sub-processo bash.
- B) Adicionar `context: fork` no frontmatter do skill. **[CORRETO]**
- C) Dividir o skill em dois separados -- `/explore-start` e `/explore-end` -- para marcar as fronteiras de quando o contexto investigativo deve ser descartado.
- D) Criar o skill em `~/.claude/skills/` em vez de `.claude/skills/`.

**Por que B:** A opção `context: fork` no frontmatter inicia o skill em um contexto de subagente isolado, portanto a discussão das opções não entulha o histórico da conversa principal. Isso evita a influência de abordagens rejeitadas e do contexto investigativo no trabalho subsequente de implementação.

---

## Questão 44 (Cenário: Geração de Código com Claude Code)

**Situação:** Sua equipe quer adicionar um servidor MCP do GitHub para pesquisa de PRs e verificação do status do CI através do Claude Code. Cada um dos seis desenvolvedores possui seu próprio token de acesso pessoal do GitHub. Você quer garantir a uniformidade do ferramental na equipe sem commitar credenciais no sistema de controle de versão.

**Qual abordagem de configuração é a mais eficaz?**

- A) Cada desenvolvedor configurar o servidor no escopo do usuário usando `claude mcp add --scope user`.
- B) Criar um wrapper do servidor MCP que leia os tokens de um arquivo `.env` e faça o proxy das solicitações para a API do GitHub, e então adicionar este wrapper no `.mcp.json` do projeto.
- C) Adicionar o servidor no `.mcp.json` do projeto com a substituição de variáveis de ambiente (`${GITHUB_TOKEN}`) para autenticação e documentar a variável de ambiente exigida no README do projeto. **[CORRETO]**
- D) Configurar o servidor no escopo do projeto com um token-fantasia, e então instruir os desenvolvedores a sobrepô-lo em sua configuração local.

**Por que C:** O uso do `.mcp.json` do projeto com a substituição de variáveis de ambiente (`${GITHUB_TOKEN}`) é a abordagem idiomática: ela fornece uma fonte única e versionável da verdade para a configuração MCP da equipe, permitindo que cada desenvolvedor forneça suas próprias credenciais através de variáveis de ambiente. A documentação da variável exigida no README garante a facilidade do onboarding sem o commit de segredos.

---

## Questão 45 (Cenário: Geração de Código com Claude Code)

**Situação:** Você está adicionando wrappers de tratamento de erros para chamadas externas de API em uma base de código de 120 arquivos. A tarefa consiste em três fases: (1) descoberta de todos os locais e padrões de chamadas de API, (2) projeto conjunto da abordagem de tratamento de erros e (3) implementação consistente dos wrappers. Durante a Fase 1, o Claude gera uma saída volumosa, listando centenas de locais de chamadas com contexto. Sua janela de contexto enche rapidamente antes mesmo da conclusão da descoberta.

**Qual abordagem é a mais eficaz para concluir a tarefa mantendo a consistência da implementação?**

- A) Usar o subagente Explore para a Fase 1, para isolar a saída volumosa e retornar um resumo, depois continuar as Fases 2-3 na conversa principal. **[CORRETO]**
- B) Continuar todas as fases na conversa principal, usando periodicamente o `/compact` para reduzir o uso do contexto conforme avança pelos arquivos.
- C) Mudar para o modo headless com `--continue`, passando resumos explícitos de contexto entre as chamadas em lote para manter a continuidade.
- D) Definir o padrão de tratamento de erros no CLAUDE.md, depois processar os arquivos em pacotes em várias sessões, confiando no arquivo comum de memória para a consistência.

**Por que A:** O uso do subagente Explore para a Fase 1 é ideal, pois ele isola a saída volumosa da descoberta em um contexto separado, retornando à conversa principal apenas um breve resumo. Isso preserva a janela de contexto da conversa principal para as fases de projeto conjunto e implementação consistente, onde o contexto mantido é mais valioso.

---

## Cenário: Agente de Pesquisa Multiagente

---

## Questão 46 (Cenário: Agente de Pesquisa Multiagente)

**Situação:** O agente coordenador dividiu a tarefa de pesquisa sobre "O impacto da computação quântica na criptografia moderna" entre dois subagentes: Pesquisa Web e Análise Técnica. O subagente de Pesquisa Web retorna um volume enorme de artigos populares e notícias, ocupando 60% da janela de contexto do coordenador com informações superficiais. O coordenador agora tem dificuldade em processar a análise técnica profunda devido à diluição da atenção e limites de tokens. Qual o melhor ajuste arquitetural?

**Qual o melhor ajuste arquitetural?**

- A) Instruir o subagente de Pesquisa Web a retornar apenas um resumo estruturado com os pontos principais e links, em vez do conteúdo completo dos artigos. **[CORRETO]**
- B) Aumentar o limite de tokens da sessão do coordenador.
- C) Executar os subagentes de forma sequencial, onde o Pesquisa Web termina e seu contexto é resumido antes do início da Análise Técnica.
- D) Criar um terceiro subagente "Filtrador" para processar a saída do Pesquisa Web antes que chegue ao coordenador.

**Por que A:** O coordenador atua como uma camada de integração. Ao exigir que os subagentes retornem apenas resumos estruturados e dados essenciais, você evita o "vazamento de contexto" e a diluição da atenção. Isso mantém a janela de contexto do coordenador limpa para o raciocínio de alto nível e integração de diferentes fontes.

---

## Questão 47 (Cenário: Agente de Pesquisa Multiagente)

**Situação:** Você percebe que o coordenador frequentemente gera subagentes redundantes para o mesmo tópico quando a tarefa é complexa. Por exemplo, para pesquisar sobre "carros elétricos", ele gera um subagente para "infraestrutura de carregamento" e outro para "estações de recarga", resultando em trabalho duplicado e desperdício de tokens.

**Como resolver isso de forma mais eficiente?**

- A) Fornecer ao coordenador um conjunto fixo de subtópicos permitidos.
- B) Instruir o coordenador no prompt de sistema a realizar um mapeamento inicial da estrutura do tópico e planejar todos os subagentes necessários em um único passo antes da execução. **[CORRETO]**
- C) Implementar um mecanismo de memória compartilhada onde os subagentes verificam o que outros já pesquisaram.
- D) Reduzir o número de subagentes que o coordenador pode criar.

**Por que B:** O planejamento antecipado (planning mode) permite que o coordenador visualize a decomposição completa da tarefa. Ao projetar o plano de pesquisa integralmente antes de instanciar os subagentes, o coordenador pode identificar e eliminar sobreposições conceituais, garantindo uma cobertura abrangente sem redundância.

---

## Questão 48 (Cenário: Agente de Pesquisa Multiagente)

**Situação:** Um subagente de Análise de Documentos falha ao tentar processar um arquivo PDF corrompido. Atualmente, isso faz com que toda a tarefa de pesquisa do coordenador falhe. Qual a estratégia de propagação de erros mais adequada?

**Qual a estratégia mais adequada?**

- A) O subagente deve ignorar o erro e retornar um resultado vazio para não interromper o fluxo.
- B) O subagente deve retornar um erro estruturado indicando o tipo de falha, o arquivo específico e, se possível, resultados parciais de outros documentos processados com sucesso. **[CORRETO]**
- C) O coordenador deve tentar reiniciar o subagente automaticamente até 5 vezes.
- D) O sistema deve escalar imediatamente para um humano sempre que um subagente encontrar um erro de arquivo.

**Por que B:** Em sistemas multiagente, a visibilidade estruturada de falhas parciais permite que o coordenador tome decisões informadas. Ele pode decidir continuar com os dados disponíveis e anotar a lacuna no relatório final, ou tentar uma abordagem alternativa, em vez de simplesmente desistir ou ignorar o problema.

---

## Questão 49 (Cenário: Agente de Pesquisa Multiagente)

**Situação:** O relatório final gerado pelo coordenador contém afirmações técnicas fortes, mas não está claro qual subagente ou fonte forneceu cada informação. Isso torna a verificação humana difícil. Como garantir a proveniência dos dados?

**Como garantir a proveniência?**

- A) Exigir que cada subagente inclua metadados de fonte (URL, título, data) em cada bloco de informação retornado ao coordenador, e instruir o coordenador a manter essas referências no relatório final. **[CORRETO]**
- B) Salvar todos os registros de chamadas de API para auditoria manual posterior.
- C) Instruir o coordenador a apenas usar um subagente por parágrafo no relatório.
- D) Usar uma ferramenta de busca externa para verificar as afirmações do relatório após a sua geração.

**Por que A:** A manutenção da linhagem de dados (data lineage) é crucial em sistemas de pesquisa. Ao forçar uma estrutura onde a informação e sua fonte estão acopladas desde a origem (subagente) até o destino (relatório final), você garante transparência e permite a validação rápida dos fatos apresentados.

---

## Questão 50 (Cenário: Agente de Pesquisa Multiagente)

**Situação:** O coordenador envia uma tarefa para um subagente Pesquisador Web: "Encontre estatísticas sobre adoção de energia solar". O subagente retorna: "Não encontrei nada relevante". No entanto, uma busca manual revela milhares de resultados. Qual a causa mais provável?

**Qual a causa mais provável?**

- A) O subagente Pesquisador Web tem uma janela de contexto muito pequena.
- B) A descrição da ferramenta de busca web do subagente é vaga ou o prompt do subagente não fornece contexto suficiente para formular consultas eficazes. **[CORRETO]**
- C) O modelo Claude utilizado pelo subagente é muito avançado para esta tarefa.
- D) A internet estava fora do ar no momento da requisição.

**Por que B:** Subagentes têm contextos isolados. Se o coordenador não passar detalhes suficientes (como termos de busca específicos, intervalos de datas ou tipos de dados esperados) ou se as ferramentas do subagente não estiverem bem descritas, o subagente terá dificuldade em executar a tarefa com sucesso, resultando em "falsos negativos".

---

## Cenário: Extração de Dados Estruturados

---

## Questão 51 (Cenário: Extração de Dados Estruturados)

**Situação:** Você está projetando um sistema para extrair dados de faturas hospitalares complexas. O esquema JSON exige o campo `patient_id`. No entanto, em algumas faturas antigas, este ID não existe. O Claude, tentando ser prestativo e cumprir o esquema "required", começa a inventar números de ID (alucinação). Como corrigir isso?

**Como corrigir isso?**

- A) Remover o campo `patient_id` do esquema JSON.
- B) Alterar o esquema para tornar o campo `patient_id` opcional (ou nullable) e instruir o modelo no prompt para retornar `null` se a informação não estiver explicitamente presente no documento. **[CORRETO]**
- C) Instruir o Claude no prompt a "nunca mentir", mantendo o campo como obrigatório.
- D) Usar um modelo menor que seja menos propenso a alucinações.

**Por que B:** Forçar o modelo a preencher um campo obrigatório quando a informação não existe é uma causa primária de alucinação. Ao permitir valores `null` ou tornar o campo opcional, você remove a pressão sobre o modelo para fabricar dados, resultando em extrações muito mais precisas e honestas.

---

## Questão 52 (Cenário: Extração de Dados Estruturados)

**Situação:** Sua extração de dados financeiros de relatórios anuais funciona bem para 90% dos casos. Para os 10% restantes, a validação de soma falha (a soma das linhas não bate com o total extraído). Qual o padrão de "autocorreção" mais eficaz?

**Qual o padrão mais eficaz?**

- A) Descartar as extrações que falham na validação.
- B) Implementar um loop de feedback: quando a validação falha, enviar ao Claude o documento original, a extração incorreta e a mensagem de erro específica ("A soma dos itens é 100, mas o total extraído foi 110. Reavalie."), pedindo uma nova tentativa. **[CORRETO]**
- C) Simplesmente repetir a mesma requisição original até que o resultado venha correto.
- D) Pedir ao Claude para realizar a extração e a validação em um único passo no primeiro prompt.

**Por que B:** O padrão de retry com feedback é extremamente poderoso. Ao fornecer o erro específico, você direciona a "atenção" do modelo para a discrepância, permitindo que ele use suas capacidades de raciocínio para localizar onde cometeu o erro (seja na extração dos itens ou do total) e se corrija.

---

## Questão 53 (Cenário: Extração de Dados Estruturados)

**Situação:** Você precisa processar 50.000 documentos de termos de serviço para extrair cláusulas de arbitragem. O custo e a latência da API síncrona são proibitivos. A tarefa não é urgente e pode ser concluída em até 24 horas. Qual a recomendação técnica?

**Qual a recomendação técnica?**

- A) Usar o Claude Code em modo headless.
- B) Usar a Message Batches API da Anthropic para processar os documentos de forma assíncrona com 50% de desconto. **[CORRETO]**
- C) Dividir os documentos em grupos de 10 e processar manualmente.
- D) Usar o Claude Haiku com cache de prompt ativado para todas as requisições.

**Por que B:** A Message Batches API é desenhada exatamente para este cenário: processamento massivo de dados de forma assíncrona, onde a economia de custo é priorizada sobre a latência imediata. O desconto de 50% é uma vantagem econômica decisiva para grandes volumes.

---

## Questão 54 (Cenário: Extração de Dados Estruturados)

**Situação:** Ao extrair dados de formulários médicos preenchidos à mão (OCR), o Claude frequentemente confunde o "8" com "B". O sistema de extração usa `tool_use` com um esquema JSON estrito. Como melhorar a precisão nestes casos ambíguos?

**Como melhorar a precisão?**

- A) Desativar o `tool_use` e usar apenas saída de texto puro.
- B) Adicionar exemplos few-shot no prompt mostrando imagens (ou representações de texto OCR) de casos ambíguos e o resultado de extração correto, enfatizando o contexto (ex: "em campos de data, 'B' é provavelmente '8'"). **[CORRETO]**
- C) Usar uma verificação gramatical na saída do Claude.
- D) Aumentar a temperatura do modelo para permitir mais criatividade.

**Por que B:** Exemplos few-shot com orientação contextual ajudam o modelo a entender os padrões de erro comuns do OCR e a usar o raciocínio semântico para desambiguar caracteres. O modelo passa a entender que em certos campos (como datas ou valores monetários) determinados caracteres são mais prováveis que outros.

---

## Questão 55 (Cenário: Extração de Dados Estruturados)

**Situação:** Você extrai metadados de contratos jurídicos de 200 páginas. O modelo às vezes "esquece" cláusulas importantes localizadas no meio do documento, mas identifica bem as do início e do fim. Como mitigar este efeito?

**Como mitigar este efeito?**

- A) Usar o modelo com a maior janela de contexto disponível e colocar todas as instruções no final.
- B) Dividir o documento em chunks menores e processar cada chunk separadamente, consolidando os resultados no final. **[CORRETO]**
- C) Instruir o modelo a ler o documento "muito cuidadosamente".
- D) Repetir o documento inteiro três vezes no mesmo prompt para reforçar a memória.

**Por que B:** Este é o clássico efeito "lost-in-the-middle". Modelos de linguagem tendem a focar mais no início e no fim de sequências longas. A segmentação (chunking) garante que cada parte do documento receba atenção total do modelo como um "início" ou "fim" de uma tarefa menor, eliminando o ponto cego do meio do documento.

---

## Cenário: Ferramentas de Produtividade para Desenvolvedores

---

## Questão 56 (Cenário: Ferramentas de Produtividade)

**Situação:** Você está usando o Claude Code para investigar um bug em um repositório que você nunca viu antes. O bug está relacionado a uma falha de autenticação. Qual a sequência mais eficiente de ferramentas integradas para começar a investigação?

**Qual a sequência mais eficiente?**

- A) `Write` para criar um log, `Bash` para rodar os testes.
- B) `Glob` para encontrar arquivos relacionados a "auth", `Grep` para buscar por mensagens de erro específicas, `Read` para analisar o código encontrado. **[CORRETO]**
- C) `Edit` em todos os arquivos para adicionar prints de debug.
- D) `Bash` para listar todos os arquivos do sistema e `Read` no primeiro arquivo da lista.

**Por que B:** A investigação incremental é a chave. Primeiro você localiza os arquivos candidatos (`Glob`), depois busca pontos de falha específicos (`Grep`) e só então investe tokens na leitura detalhada do código relevante (`Read`). Isso economiza contexto e tempo.

---

## Questão 57 (Cenário: Ferramentas de Produtividade)

**Situação:** Você quer automatizar a geração de documentação de API para todos os arquivos no diretório `src/api`. No entanto, você quer que o Claude ignore arquivos de teste (`.test.ts`). Como configurar o Claude Code?

**Como configurar?**

- A) Instruir o Claude verbalmente em cada sessão para não ler arquivos de teste.
- B) Usar um padrão glob negativo na ferramenta de busca.
- C) Adicionar um arquivo `.claude/rules/api-docs.md` com YAML frontmatter contendo `paths: ["src/api/**/*.ts"]` e `ignore: ["**/*.test.ts"]`, definindo as instruções de documentação. **[CORRETO]**
- D) Deletar todos os arquivos de teste antes de rodar o Claude Code.

**Por que C:** O uso de `.claude/rules/` permite uma configuração persistente, modular e baseada em caminhos. Definir exatamente quais arquivos devem ser processados e quais ignorados através de frontmatter garante que o Claude aplique as regras corretas automaticamente sempre que atuar naquela parte da base de código.

---

## Questão 58 (Cenário: Ferramentas de Produtividade)

**Situação:** Sua equipe usa um padrão muito específico para tratamento de erros em React que não é o padrão comum da indústria. Como garantir que o Claude Code sempre gere código seguindo este padrão interno?

**Como garantir?**

- A) Colocar exemplos do padrão interno e instruções claras no arquivo `CLAUDE.md` na raiz do projeto. **[CORRETO]**
- B) Reclamar com o Claude sempre que ele gerar o código "errado".
- C) Criar um servidor MCP customizado para substituir a funcionalidade de escrita de arquivos.
- D) Não há como garantir isso, o Claude sempre usará seus dados de treinamento.

**Por que A:** O `CLAUDE.md` é a "memória do projeto". Ele é desenhado especificamente para fornecer o contexto local, padrões de codificação e preferências da equipe que sobrepõem as tendências gerais do modelo, garantindo que o código gerado seja idiomático para aquele projeto específico.

---

## Questão 59 (Cenário: Ferramentas de Produtividade)

**Situação:** O Claude Code está tentando corrigir um erro de compilação, mas cada tentativa de correção gera dois novos erros. Ele está em um loop de 10 iterações sem progresso. O que você deve fazer?

**O que fazer?**

- A) Deixar ele continuar até atingir o limite de 50 iterações.
- B) Interromper a execução, usar `/compact` para limpar o contexto de tentativas falhas e fornecer uma pista manual ou o stack trace completo do erro original para redirecionar o modelo. **[CORRETO]**
- C) Reiniciar o computador.
- D) Apagar o arquivo `CLAUDE.md`.

**Por que B:** Agentes podem entrar em loops de raciocínio ineficazes quando o contexto fica poluído com falhas anteriores. Interromper, limpar o ruído do contexto (`/compact`) e fornecer uma orientação humana (human-in-the-loop) é a forma mais rápida de colocar o agente de volta nos trilhos.

---

## Questão 60 (Cenário: Ferramentas de Produtividade)

**Situação:** Você criou um Skill personalizado para gerar mensagens de commit. Ele funciona bem, mas às vezes sugere commits que incluem arquivos temporários `.log` que não deveriam ser commitados. Como melhorar o Skill?

**Como melhorar?**

- A) Adicionar `allowed-tools: ["Read", "Grep"]` ao frontmatter do Skill, removendo o acesso a ferramentas de escrita.
- B) No arquivo `SKILL.md`, incluir instruções explícitas para ignorar arquivos que correspondam a padrões definidos no `.gitignore` e fornecer exemplos few-shot de boas mensagens de commit excluindo arquivos irrelevantes. **[CORRETO]**
- C) Mudar o nome do Skill para `/commit-clean`.
- D) Apagar os arquivos `.log` manualmente antes de chamar o Skill.

**Por que B:** A melhoria de um Skill passa por refinar as instruções e fornecer exemplos claros do que fazer e do que não fazer. Instruir o modelo a respeitar o contexto do projeto (como o `.gitignore`) e dar exemplos de saídas desejadas (few-shot) aumenta drasticamente a confiabilidade da automação.

---

# Exercícios Práticos

## Exercício 1: Agente Multi-ferramenta com Lógica de Escalação

**Objetivo:** Projetar um ciclo de agente com integração de ferramentas, tratamento estruturado de erros e escalação.

**Etapas:**
1. Defina 3-4 ferramentas MCP com descrições detalhadas (inclua duas semelhantes para testar a escolha)
2. Implemente um ciclo de agente com verificação de `stop_reason` (`"tool_use"` / `"end_turn"`)
3. Adicione respostas de erro estruturadas: `errorCategory`, `isRetryable`, descrição
4. Implemente um hook interceptador para bloquear operações acima do limite com redirecionamento para escalação
5. Teste com solicitações multi-aspecto

**Domínios:** 1 (Arquitetura de Agentes), 2 (Ferramentas e MCP), 5 (Contexto e Confiabilidade)

---

## Exercício 2: Configuração do Claude Code para Desenvolvimento em Equipe

**Objetivo:** Configuração do CLAUDE.md, comandos do usuário, regras path-specific e servidores MCP.

**Etapas:**
1. Crie um CLAUDE.md de projeto com padrões universais
2. Arquivos `.claude/rules/` com YAML frontmatter para diferentes áreas do código (`paths: ["src/api/**/*"]`, `paths: ["**/*.test.*"]`)
3. Skill de projeto em `.claude/skills/` com `context: fork` e `allowed-tools`
4. Servidor MCP no `.mcp.json` com variáveis de ambiente + pessoal em `~/.claude.json`
5. Teste: modo de planejamento vs execução direta em tarefas de diferentes complexidades

**Domínios:** 3 (Configuração do Claude Code), 2 (Ferramentas e MCP)

---

## Exercício 3: Pipeline de Extração de Dados Estruturados

**Objetivo:** Esquemas JSON, tool_use para saída estruturada, ciclos de validação/repetição, processamento em lote.

**Etapas:**
1. Defina uma ferramenta de extração com esquema JSON (campos required/optional, enum com "other", campos nullable)
2. Ciclo de validação: em caso de erro -- repetição com o documento, a extração errônea e o erro específico
3. Exemplos few-shot para documentos com diferentes estruturas
4. Processamento em lote via Message Batches API: 100 documentos, tratamento de falhas pelo `custom_id`
5. Roteamento para humano: avaliações de confiança ao nível de campos, análise por tipo de documento

**Domínios:** 4 (Engenharia de Prompt), 5 (Contexto e Confiabilidade)

---

## Exercício 4: Projeto e Depuração de Pipeline de Pesquisa Multiagente

**Objetivo:** Orquestração de subagentes, transferência de contexto, propagação de erros, síntese com rastreamento de fontes.

**Etapas:**
1. Coordenador com 2+ subagentes (`allowedTools` inclui `"Task"`, contexto passado explicitamente no prompt)
2. Execução paralela de subagentes através de várias chamadas `Task` em uma única resposta
3. Saída estruturada dos subagentes: afirmação, citação, URL da fonte, data de publicação
4. Simulação de timeout de subagente: contexto estruturado do erro para o coordenador, continuação com resultados parciais
5. Teste com dados conflitantes: preservação de ambos os valores com atribuição, divisão em descobertas confirmadas e contestadas

**Domínios:** 1 (Arquitetura de Agentes), 2 (Ferramentas e MCP), 5 (Contexto e Confiabilidade)

---

# Apêndice: Tecnologias e Conceitos

| Tecnologia | Aspectos Chave |
|---|---|
| **Claude Agent SDK** | AgentDefinition, ciclos de agente, `stop_reason`, hooks (PostToolUse), geração de subagentes via Task, `allowedTools` |
| **Model Context Protocol (MCP)** | Servidores MCP, ferramentas, recursos, `isError`, descrições de ferramentas, `.mcp.json`, variáveis de ambiente |
| **Claude Code** | Hierarquia do CLAUDE.md, `.claude/rules/` com padrões glob, `.claude/commands/`, `.claude/skills/` com SKILL.md, modo de planejamento, `/compact`, `--resume`, `fork_session` |
| **Claude Code CLI** | `-p` / `--print` para modo não interativo, `--output-format json`, `--json-schema` |
| **Claude API** | `tool_use` com esquemas JSON, `tool_choice` ("auto"/"any"/forçada), `stop_reason`, `max_tokens`, prompts de sistema |
| **Message Batches API** | Economia de 50%, janela de até 24 horas, `custom_id`, sem multi-turn tool calling |
| **JSON Schema** | Required vs optional, campos nullable, tipos enum, `"other"` + detalhes, modo estrito |
| **Pydantic** | Validação de esquemas, erros semânticos, ciclos de validação/repetição |
| **Ferramentas Integradas** | Read, Write, Edit, Bash, Grep, Glob -- finalidade e critérios de escolha |
| **Few-shot Prompting** | Exemplos direcionados para situações ambíguas, generalização para novos padrões |
| **Prompt Chaining** | Decomposição sequencial em passagens focadas |
| **Janela de Contexto** | Orçamentos de tokens, sumarização progressiva, "perdido no meio", arquivos scratchpad |
| **Gerenciamento de Sessões** | Retomada, `fork_session`, sessões nomeadas, isolamento de contexto |
| **Calibração de Confiança** | Avaliações ao nível de campos, calibração em conjuntos rotulados, amostragem estratificada |

---

# Temas Fora do Escopo do Exame (Out-of-Scope)

Os seguintes temas relacionados **NÃO** estarão no exame:

- Fine-tuning de modelos Claude ou treinamento de modelos customizados
- Autenticação da Claude API, faturamento ou gerenciamento de contas
- Implementação detalhada em linguagens de programação ou frameworks específicos (exceto o necessário para configuração de ferramentas e esquemas)
- Implantação ou hospedagem de servidores MCP (infraestrutura, redes, orquestração de containers)
- Arquitetura interna do Claude, processo de treinamento ou pesos do modelo
- Constitutional AI, RLHF ou metodologias de treinamento de segurança
- Modelos de embedding ou detalhes de implementação de bancos de dados vetoriais
- Computer use (automação de navegador, interação com desktop)
- Capacidades de análise de imagens (Vision)
- Streaming API ou server-sent events
- Rate limiting, cotas ou cálculos de custos de API
- OAuth, rotação de chaves de API ou detalhes de protocolos de autenticação
- Configurações de provedores de nuvem específicos (AWS, GCP, Azure)
- Benchmarks de desempenho ou métricas de comparação de modelos
- Detalhes de implementação de cache de prompts (além do conhecimento da existência)
- Algoritmos de contagem de tokens ou especificidades da tokenização

---

# Recomendações de Preparação

1. **Crie um agente com o Claude Agent SDK** -- ciclo de agente completo com chamada de ferramentas, tratamento de erros e gerenciamento de sessões. Pratique subagentes e transferência de contexto.

2. **Configure o Claude Code para um projeto real** -- CLAUDE.md com hierarquia, regras path-specific em `.claude/rules/`, habilidades com `context: fork` e `allowed-tools`, integração de servidor MCP.

3. **Projete e teste ferramentas MCP** -- descrições que separam ferramentas semelhantes, erros estruturados com categorias e flags de repetição, teste em solicitações ambíguas.

4. **Construa um pipeline de extração de dados** -- `tool_use` com esquemas JSON, ciclos de validação/repetição, campos optional/nullable, processamento em lote via Message Batches API.

5. **Pratique engenharia de prompt** -- exemplos few-shot para cenários ambíguos, critérios explícitos de review, arquiteturas multi-passagem para grandes reviews de código.

6. **Estude padrões de gerenciamento de contexto** -- extração de fatos de saídas prolixas, arquivos scratchpad, delegação a subagentes para gerenciamento de limites de contexto.

7. **Entenda a escalação e human-in-the-loop** -- quando escalar (lacunas na política, solicitação do usuário, impossibilidade de progresso), fluxos de trabalho com roteamento baseado em confiança.

8. **Faça o exame simulado** antes do real. Ele utiliza os mesmos cenários e formato.
