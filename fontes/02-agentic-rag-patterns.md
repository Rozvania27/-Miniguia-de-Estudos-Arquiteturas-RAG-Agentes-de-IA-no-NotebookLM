# Fonte 02: Padrões de Agentes de IA e RAG Agentivo (Agentic RAG)

## O que é RAG Agentivo?
Diferente do RAG ingênuo (*Naive RAG*), que realiza uma busca linear e estática de um passo, o **RAG Agentivo** introduz tomadores de decisão baseados em LLM que orquestram dinamicamente o fluxo de recuperação, avaliação e geração.

## Padrões Arquiteturais Fundamentais

### 1. Roteamento de Consultas (Query Routing)
- O agente analisa a intenção da pergunta do usuário e decide qual ferramenta ou base de conhecimento consultar (ex: documentos PDF técnicos, banco de dados SQL, ou busca na web em tempo real).

### 2. Auto-Reflexão e Correção (Corrective RAG - CRAG)
- Após a recuperação dos documentos, um módulo avaliador verifica se os chunks recuperados são realmente suficientes e relevantes para responder à questão.
- Se a qualidade for baixa, o agente pode reescrever a consulta (*Query Rewriting*) ou acionar fontes complementares.

### 3. Planejamento Multi-Etapa (Multi-step Reasoning)
- Para perguntas complexas que exigem síntese de múltiplas fontes, o agente decompõe a dúvida principal em sub-questões, executa consultas sequenciais e consolida os resultados.

## Ferramentas e Orquestradores Populares
- **LangGraph**: Grafos de estado para fluxos cíclicos de agentes.
- **LlamaIndex Workflows**: Orquestração orientada a eventos para busca avançada.
- **CrewAI & AutoGen**: Multi-agentes colaborativos com funções especializadas.
