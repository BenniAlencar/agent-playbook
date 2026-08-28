# MÓ¹DULO 1 — FUNDAMENTOS DE AGENTES

> **Tempo estimado:** 4-6 horas | **NÍ¹vel:** Iniciante → IntermediÁ¹rio

---

## 1.1 O QUE É UM AGENTE DE IA

### DefiniÇ¹Ã£o Formal

Um **agente de IA** é um sistema autô¹¢�omo que:

1. **Percebe** o ambiente através de inputs (texto, API, arquivos, eventos)
2. **Raciocina** usando um modelo de linguagem (LLM) para tomar decisõ¹µµes
3. **Age** através de ferramentas e APIs externas
4. **Aprende** com memória de curto e longo prazo
5. **Itera** observando resultados e ajustando comportamento

### Arquitetura Base

```
┌─────────────┐
│   INPUT     │ → Texto, API, Arquivo, Evento
└──────┬──────┘
       ↓
┌─────────────┐
│   LLM       │ → RaciocÍ¹nio, Planejamento, DecisÁ¹o
│  (Cé¹µÕµrebro) │
└──────┬──────┘
       ↓
┌─────────────┐
│   TOOLS     │ → Funç¹µÕµes, APIs, MCP Connectors
│  (MÁ¹os)    │
└──────┬──────┘
       ↓
┌─────────────┐
│  OUTPUT     │ → Resposta, AçÁ¹o, Resultado
└─────────────┘
       ↓
┌─────────────┐
│   MEMORY    │ → HistÓ¹rico, Contexto, Aprendizado
└─────────────┘
```

### Exemplo PrÁ¹tico

**Agente de Suporte:**

```
INPUT: "Meu pedido #12345 ainda não chegou"

LLM:
  1. Identifica intenç¹£o: status do pedido
  2. Extrai dado: order_id = 12345
  3. Seleciona tool: get_order_status(order_id)
  4. Executa tool → API call
  5. Recebe resultado: {"status": "shipped", "eta": "2026-08-30"}
  6. Formula resposta: "Seu pedido está a caminho, chega em 30/08"

OUTPUT: "Seu pedido #12345 está a caminho e deve chegar em 30/08/2026."

MEMORY: Salva interaç¹£o para contexto futuro
```

---

## 1.2 PADRÕ¹Ã£ES DE ARQUITETURA

### 1. Single-Agent (Agente Único)

**Descriç¹µÕµes:** Um único agente executa toda a tarefa do início ao fim.

**Quando usar:**
- Tasks simples e bem definidas
- Baixo risco de erro
- Não requer especializaç¹£o mÚ¹ltipla

**Exemplo:**
```python
# Agente único que responde perguntas de FAQ
class FAQAgent:
    def __init__(self, llm):
        self.llm = llm
        self.tools = [search_faq, create_ticket]
    
    def run(self, user_input):
        # LLM decide qual tool usar
        tool = self.llm.select_tool(user_input, self.tools)
        result = tool.execute(user_input)
        return self.llm.format_response(result)
```

**PrÓ¹s:** Simples, barato, fácil de debugar
**Contras:** Limitado em tasks complexas, não escala bem

---

### 2. Multi-Agent (MÚ¹ltiplos Agentes)

**Descriç¹µÕµes:** MÚ¹ltiplos agentes especializados trabalham em paralelo ou sequê¹¢ncialmente.

**Quando usar:**
- Tasks complexas com mÚ¹ltiplas etapas
- Requer especializaç¹£o (ex: um agente para cÓ¹digo, outro para testes)
- Paralelismo aumenta velocidade

**Exemplo:**
```python
# Sistema multi-agente para desenvolvimento de features
class DevTeam:
    def __init__(self):
        self.architect = Agent(role="architect", tools=[design_system])
        self.coder = Agent(role="coder", tools=[write_code, git_commit])
        self.tester = Agent(role="tester", tools=[run_tests, lint_code])
        self.reviewer = Agent(role="reviewer", tools=[code_review, approve_pr])
    
    def build_feature(self, spec):
        # Pipeline sequencial
        design = self.architect.run(spec)
        code = self.coder.run(design)
        tests = self.tester.run(code)
        review = self.reviewer.run(code, tests)
        return review
```

**PrÓ¹s:** Especializaç¹£o, paralelismo, escalabilidade
**Contras:** Mais complexo, custo maior, coordenaç¹£o necessÁ¹ria

---

### 3. Orchestration (Orquestraç¹£o)

**Descriç¹µÕµes:** Um agente central (orquestrador) coordena sub-agentes especializados.

**Quando usar:**
- Workflows empresariais complexos
- Requer coordenaç¹£o centralizada
- Decisõ¹µµes de alto nÍ¹vel precisam de visÁ¹o global

**Exemplo:**
```python
class Orchestrator:
    def __init__(self):
        self.manager = Agent(role="manager")  # Orquestrador
        self.agents = {
            "research": Agent(tools=[search_web, read_pdf]),
            "write": Agent(tools=[write_doc, format_markdown]),
            "review": Agent(tools=[grammar_check, fact_check]),
            "publish": Agent(tools=[upload_cms, schedule_post])
        }
    
    def execute_workflow(self, task):
        # Orquestrador planeja
        plan = self.manager.plan(task)
        
        # Executa cada etapa com agente apropriado
        for step in plan:
            agent = self.agents[step.agent_role]
            result = agent.run(step.input)
            step.output = result
        
        return plan
```

**PrÓ¹s:** Coordenaç¹£o clara, visÁ¹o global, fÁ¹cil de modificar workflow
**Contras:** Orquestrador pode virar bottleneck, single point of failure

---

### 4. Workflow Engine (Engine de Workflow)

**Descriç¹µÕµes:** Fases determinÍ¹sticas com validaç¹µÕµes entre cada etapa.

**Quando usar:**
- Produção, compliance, auditoria
- Requer validaç¹µÕµes explÍ¹citas entre etapas
- Processos regulados (financeiro, saÚ¹de, jurÍ¹dico)

**Exemplo:**
```python
class ApprovalWorkflow:
    def __init__(self):
        self.stages = [
            {"name": "draft", "validator": validate_draft},
            {"name": "review", "validator": validate_review},
            {"name": "approve", "validator": validate_approval},
            {"name": "publish", "validator": validate_publish}
        ]
    
    def execute(self, content):
        state = {"content": content, "stage": 0, "approved": False}
        
        for i, stage in enumerate(self.stages):
            # Valida antes de avanç¹µÕµar
            if not stage["validator"](state):
                return {"error": f"Validation failed at {stage['name']}"}
            
            # Executa etapa
            state = self.execute_stage(stage, state)
            state["stage"] = i + 1
        
        return state
```

**PrÓ¹s:** AuditÁ¹vel, seguro, compliance-friendly
**Contras:** Menos flexÍ¹vel, mais lento, overhead de validaç¹µÕµes

---

## 1.3 MEMORY SYSTEMS

### 1. Procedural Memory (MemÓ¹ria Procedural)

**O que é:** Instruç¹µÕµes de comportamento, regras, playbooks.

**Storage:** System prompt do LLM

**Exemplo:**
```python
SYSTEM_PROMPT = """
Você¹µÕµ é um agente de suporte tÉ¹cnico.

REGRAS:
1. Sempre saÚ¹de o cliente pelo nome
2. Nunca prometa prazos que não pode cumprir
3. Se não souber a resposta, crie um ticket
4. Use tom empÁ¹tico e profissional

PLAYBOOK DE REFUNDS:
- Se cliente pede refund → verificar elegibilidade
- ElegÍ¹vel: compra < 7 dias, uso < 1 hora
- Não elegÍ¹vel: explicar polÍ¹tica, oferecer crédito
"""
```

**Quando usar:** Comportamento consistente, regras de negÓ¹cio, compliance

---

### 2. Contextual Memory (MemÓ¹ria Contextual)

**O que é:** Contexto da task atual, histÓ¹rico da conversa, estado temporÁ¹rio.

**Storage:** RAM, session, context window do LLM

**Exemplo:**
```python
session_context = {
    "user_id": "usr_123",
    "conversation": [
        {"role": "user", "content": "Quero cancelar minha assinatura"},
        {"role": "assistant", "content": "Posso ajudar. Qual o motivo?"},
        {"role": "user", "content": "EstÁ¹ muito caro"}
    ],
    "current_task": "cancellation_request",
    "metadata": {
        "plan": "pro",
        "mrr": 97,
        "tenure_months": 3
    }
}
```

**Quando usar:** Manter coerê¹ªncia na conversa, contexto de task, estado temporÁ¹rio

---

### 3. Long-Term Memory (MemÓ¹ria de Longo Prazo)

**O que é:** Fatos, preferê¹ªncias, histÓ¹rico permanente do usuÁ¹rio.

**Storage:** Vector DB, SQL, NoSQL

**Exemplo:**
```python
user_profile = {
    "user_id": "usr_123",
    "preferences": {
        "language": "pt-BR",
        "timezone": "America/Sao_Paulo",
        "communication_style": "direct"
    },
    "history": {
        "purchases": ["playbook_v1", "bundle_pro"],
        "support_tickets": 3,
        "last_login": "2026-08-28"
    },
    "learned_facts": [
        "Prefere ÁÁ¹udio a texto",
        "JÁ¹ comprou produto similar em 2025",
        "Trabalha com marketing digital"
    ]
}
```

**Quando usar:** Personalizaç¹£o, recomendaç¹µÕµes, experiê¹ªncia adaptativa

---

## 1.4 TOOL USE & FUNCTION CALLING

### O Que é Function Calling

**Function calling** é como o LLM "chama" funç¹µÕµes definidas por vocÍ¹ê¹¢.

**Fluxo:**
1. VocÍ¹ê¹¢ define funç¹µÕµes disponíveis (schema JSON)
2. LLM decide qual funç¹µÕµo chamar baseado no input
3. VocÍ¹ê¹¢ executa a funç¹µÕµo no seu cÓ¹digo
4. Retorna resultado para o LLM
5. LLM formula resposta final

### Exemplo Completo

**1. Definir Tools:**
```json
{
  "tools": [
    {
      "name": "get_weather",
      "description": "Get current weather for a location",
      "parameters": {
        "type": "object",
        "properties": {
          "location": {
            "type": "string",
            "description": "City name, e.g., 'Sao Paulo'"
          }
        },
        "required": ["location"]
      }
    },
    {
      "name": "create_calendar_event",
      "description": "Create a new calendar event",
      "parameters": {
        "type": "object",
        "properties": {
          "title": {"type": "string"},
          "date": {"type": "string", "format": "date"},
          "time": {"type": "string", "format": "time"}
        },
        "required": ["title", "date", "time"]
      }
    }
  ]
}
```

**2. LLM Decide:**
```
USER: "Qual a temperatura em São Paulo?"

LLM (tool call):
{
  "name": "get_weather",
  "arguments": {"location": "Sao Paulo"}
}
```

**3. VocÍ¹ê¹¢ Executa:**
```python
def get_weather(location):
    # API call para serviço de weather
    response = requests.get(f"https://api.weather.com/{location}")
    return response.json()  # {"temp": 28, "condition": "sunny"}

result = get_weather("Sao Paulo")
```

**4. Retorna para LLM:**
```python
llm_response = llm.chat(
    messages=[...],
    tool_result={"name": "get_weather", "result": {"temp": 28}}
)
```

**5. Resposta Final:**
```
ASSISTANT: "A temperatura em São Paulo é 28Â°C e está ensolarado."
```

---

## 1.5 EXERCÍ¹CIOS PRÁ¹TICOS

### ExercÍ¹cio 1: Desenhe um Agente

**Task:** Desenhe a arquitetura de um agente que:
- Recebe emails de clientes
- Classifica intenç¹£o (suporte, vendas, refund)
- Executa açÌ§ÄµÌ§o apropriada (responde, cria ticket, processa refund)

**EntregÁ¹vel:** Diagrama com:
- Input → LLM → Tools → Output
- Memory systems usados
- Tools necessÁ¹rias

---

### ExercÍ¹cio 2: Defina Tools

**Task:** Defina 3 tools em JSON schema para um agente de e-commerce:
- `get_order_status(order_id)`
- `process_refund(order_id, reason)`
- `update_shipping_address(order_id, new_address)`

**EntregÁ¹vel:** Arquivo JSON com as 3 tool definitions

---

### ExercÍ¹cio 3: Implemente um Agente Simples

**Task:** Crie um agente em Python que:
- Tem 2 tools: `search_faq(query)` e `create_ticket(issue)`
- Usa LLM para decidir qual tool chamar
- Retorna resposta formatada

**Template:**
```python
class SimpleAgent:
    def __init__(self, llm):
        self.llm = llm
        self.tools = [search_faq, create_ticket]
    
    def run(self, user_input):
        # TODO: Implementar lÓ¹gica
        pass
```

---

## 1.6 CHECKLIST DE VALIDAÇ¹Ã£O

Antes de avanç¹µÕµar para o MÓ¹dulo 2, valide:

- [ ] Entendi a arquitetura base de um agente (input → LLM → tools → output)
- [ ] Consigo explicar diferenç¹µÕµa entre single-agent e multi-agent
- [ ] Entendi os 3 tipos de memory (procedural, contextual, long-term)
- [ ] Sei definir uma tool em JSON schema
- [ ] Completei pelo menos 1 exercÍ¹cio prÁ¹tico

---

## 1.7 RECURSOS ADICIONAIS

### Leituras Recomendadas

- [Agent System Design Patterns (Databricks)](https://docs.databricks.com/aws/en/agents/agent-system-design-patterns)
- [What Are AI Agents? (Arize)](https://arize.com/guides/ai-agent-handbook/)
- [AI Agent Architecture (Mastra)](https://mastra.ai/articles/ai-agent-architecture)

### VÍ¹deos

- [Á¹udio Overview do MÓ¹dulo 1](assets/audio/modulo-1-overview.mp3)
- [Demonstraç¹µÕµes PrÁ¹ticas](assets/video/modulo-1-demos.mp4)

### Downloads

- [Templates de Tool Definitions](downloads/tool-templates.json)
- [ExercÍ¹cios em PDF](downloads/modulo-1-exercises.pdf)

---

**PrÓ¹ximo:** [MÓ¹dulo 2 — Conectores MCP](../02-mcp/README.md)
