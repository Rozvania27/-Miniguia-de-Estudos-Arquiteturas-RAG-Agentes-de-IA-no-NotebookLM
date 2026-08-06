# 📘 Miniguia de Estudos: Arquiteturas RAG & Agentes de IA no NotebookLM

[![NotebookLM Powered](https://img.shields.io/badge/Powered%20by-Google%20NotebookLM-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://notebooklm.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![IA Aprendizagem Ativa](https://img.shields.io/badge/Metodologia-Aprendizagem%20Ativa-green?style=for-the-badge)](#)

---

## 🎯 Contexto e Objetivos

Este projeto explora o uso da **Inteligência Artificial Generativa como uma ferramenta avançada de Aprendizagem Ativa**, utilizando o **Google NotebookLM** (potencializado pelo Gemini 1.5 Pro) para construir um Caderno Temático profundo sobre **Arquiteturas RAG (Retrieval-Augmented Generation) e Agentes de IA Autônomos**.

### 📌 Assunto Escolhido
*Arquiteturas RAG Modernas, Padrões Agentivos e Metodologias de Avaliação Sistêmica de LLMs.*

### 🎯 Objetivos de Estudo
1. **Compreensão Arquitetural**: Dominar o fluxo completo de um pipeline RAG tradicional (ingestão, chunking, embeddings, vector database e geração).
2. **Evolução para RAG Agentivo**: Analisar como agentes tomadores de decisão (LangGraph, CRAG) superam as limitações do RAG ingênuo.
3. **Métricas de Ancoragem (Grounding)**: Avaliar respostas com base na *Tríade do RAG* (Fidelidade, Relevância do Contexto e Relevância da Resposta).
4. **Prática de Aprendizagem Ativa**: Desenvolver engenharia de prompts rigorosa no NotebookLM para síntese, resolução de contradições e geração de material de revisão.


---


## 📚 Curadoria de Fontes

Para garantir rigor técnico e evitar alucinações, foram selecionadas **4 fontes abertas de referência internacional**, devidamente carregadas no repositório local e no NotebookLM:

| # | Fonte / Artigo | Tipo | Foco de Estudo no NotebookLM | Link / Referência |
|---|---|---|---|---|
| **01** | `01-rag-fundamentals.md` | Documento Técnico | Fundamentos do RAG, Embeddings e Vector DBs | [Ver Fonte Local](fontes/01-rag-fundamentals.md) / [ArXiv RAG Survey](https://arxiv.org/abs/2312.10997) |
| **02** | `02-agentic-rag-patterns.md` | Guia de Arquitetura | RAG Agentivo, CRAG e Roteamento de Consultas | [Ver Fonte Local](fontes/02-agentic-rag-patterns.md) / [LangChain Agent Patterns](https://blog.langchain.dev/) |
| **03** | `03-evaluating-rag-systems.md` | Framework de Avaliação | Tríade do RAG, RAGAS e LLM-as-a-Judge | [Ver Fonte Local](fontes/03-evaluating-rag-systems.md) / [Ragas Documentation](https://docs.ragas.io/) |
| **04** | `04-notebooklm-grounding.md` | Artigo Metodológico | Mecânica de Grounding e Citações Inline | [Ver Fonte Local](fontes/04-notebooklm-grounding.md) / [Google NotebookLM Overview](https://notebooklm.google.com/) |

---

## 🧪 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

O desenvolvimento deste caderno temático envolveu testes iterativos de prompts. A tabela abaixo registra a evolução das perguntas e as lições aprendidas (*cicatrizes*) ao tentar extrair o melhor rendimento do NotebookLM.

### 🔄 Histórico de Iteração de Prompts

#### ❌ Tentativa 1: Prompt Vago / Genérico
> **Prompt enviado:** *"Me explique o que é RAG e se ele é melhor que fazer fine-tuning."*
- **Resultado da IA:** Resposta correta do ponto de vista geral, porém genérica. O NotebookLM utilizou seu conhecimento prévio amplo sem citar explicitamente trechos específicos das fontes enviadas.
- **Cicatriz de Aprendizado:** Prompts abertos sem instrução explícita de ancoragem fazem a IA agir como um chatbot comum, desperdiçando a capacidade única de citação do NotebookLM.

#### ⚠️ Tentativa 2: Prompt com Restrição Parcial
> **Prompt enviado:** *"Use as fontes para comparar RAG Tradicional e RAG Agentivo em uma tabela."*
- **Resultado da IA:** A IA gerou a tabela comparativa e incluiu 2 citações, mas ignorou detalhes técnicos cruciais como o *Corrective RAG (CRAG)* citado na Fonte 02.
- **Cicatriz de Aprendizado:** O modelo tendeu a resumir em excesso quando não instruído sobre a profundidade esperada e as seções obrigatórias.

#### ✅ Tentativa 3: Prompt "Nota 10" (Estruturado e Restritivo)
> **Prompt enviado:**
> ```text
> Atue como Arquite de Sistemas de IA. Com base EXCLUSIVAMENTE nas fontes 01, 02 e 03 deste caderno:
> 1. Elabore um quadro comparativo entre RAG Ingênuo e RAG Agentivo contemplando: Mecanismo de Busca, Tratamento de Falhas e Ferramentas Utilizadas.
> 2. Explique como a Fonte 03 propõe avaliar se a resposta gerada é fiel aos chunks recuperados.
> 3. Insira a citação direta (com link da fonte do NotebookLM) para cada item técnico mencionado.
> ```
- **Resultado da IA:** Resposta impecável! Tabela rica com distinção clara entre LangGraph e LlamaIndex, citação exata da métrica de *Faithfulness* da Fonte 03 e mapeamento com 6 citações inline ativas.

---

### 🤕 Tabela de "Cicatrizes" & Resolução de Problemas (Troubleshooting)

> [!WARNING]
> **Desafios reais identificados durante o uso do NotebookLM como ferramenta de estudo:**

| Problema Encontrado | Causa Raiz | Solução Aplicada / Boas Práticas |
|---|---|---|
| **Respostas evasivas sobre termos não idênticos** | Fontes distintas usavam termos diferentes para o mesmo conceito (ex: *Grounding* vs *Fidelidade*). | Incluir um comando de equivalência semântica no prompt (*"Considere Grounding e Fidelidade como sinônimos conforme as fontes 03 e 04"*). |
| **Omissão de citações em sínteses longas** | Prompts muito longos faziam a IA "esquecer" a regra de citação nos parágrafos finais. | Inserir a regra de citação como **condição final e obrigatória** do prompt (*"Regra de Ouro: Nenhuma afirmação pode ficar sem citação"*). |
| **Confusão entre conhecimento prévio da IA e conteúdo das fontes** | O modelo Gemini tentava complementar com dados externos não presentes nos documentos carregados. | Adicionar a cláusula restritiva rigorosa: *"Responda estritamente com base nos documentos fornecidos. Caso o documento não mencione o ponto X, declare explicitamente que a informação está ausente nas fontes."* |

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📑 1. Resumo Estruturado do Assunto

```mermaid
graph TD
    A["Pergunta do Usuário"] --> B{"Roteamento de Consulta (Fonte 02)"}
    B -->|"Busca Simples"| C["Vector Database / Chunks (Fonte 01)"]
    B -->|"Consulta Complexa"| D["Agente Multi-Etapa (LangGraph)"]
    C --> E["Módulo CRAG: Avaliação de Relevância"]
    D --> E
    E -->|"Relevante"| F["Geração de Resposta (LLM)"]
    E -->|"Irrelevante / Ruído"| G["Reescrita de Consulta / Busca Web"]
    G --> C
    F --> H["Validação pela Tríade RAG (Fonte 03)"]
    H --> I["Resposta Ancorada com Citações (Fonte 04)"]
```

#### A. O Ecossistema RAG Tradicional vs. Agentivo
- **RAG Ingênuo (Naive RAG)**: Opera de forma linear: *Pergunta → Embedding → Busca por Cosseno → Contexto + Prompt → Resposta*. Vulnerável a recuperar chunks ruidosos ou irrelevantes.
- **RAG Agentivo (Agentic RAG)**: Adiciona ciclos de decisão e reflexão. O agente avalia a qualidade do contexto recuperado antes de gerar a resposta. Se o contexto for insuficiente, executa *Query Rewriting* ou busca informações complementares.

#### B. A Tríade de Avaliação do RAG
1. **Relevância do Contexto**: Garante que o mecanismo de busca trouxe apenas informações pertinentes.
2. **Fidelidade (Faithfulness / Grounding)**: Mede se a resposta é 100% suportada pelas fontes, prevenindo alucinações.
3. **Relevância da Resposta**: Confirma que a dúvida do usuário foi respondida diretamente.

---

### 📚 2. Glossário de Conceitos Fundamentais

> [!NOTE]
> Glossário construído a partir da curadoria e validação ativa no NotebookLM.

* **Chunking**: Técnica de divisão de documentos em fragmentos de texto (*chunks*) menores para otimizar o limite de contexto e a precisão da busca vetorial.
* **Vector Embedding**: Representação numérica de um texto em um espaço vetorial de alta dimensão, capturando seu significado semântico.
* **Grounding (Ancoragem)**: Processo de restringir e fundamentar a geração da IA exclusivamente em documentos de referência verificáveis.
* **Corrective RAG (CRAG)**: Padrão arquitetural onde um avaliador julga a relevância dos documentos recuperados e aciona estratégias alternativas em caso de baixa qualidade.
* **LLM-as-a-Judge**: Uso de um modelo de linguagem avançado para avaliar automaticamente a qualidade, fidelidade e segurança das respostas de outro modelo.
* **Similarity Search (Busca por Similaridade)**: Algoritmo que calcula a proximidade angular (como similaridade de cosseno) entre o vetor da pergunta e os vetores dos documentos.

---

### 💡 3. Biblioteca de Prompts Reutilizáveis

Estes prompts foram testados e otimizados para reutilização em futuros cadernos de estudo no NotebookLM:

#### 🔹 Prompt 1: Síntese e Matriz Comparativa
```text
Atue como um Professor Universitário especialista em [TEMA]. 
Com base estritamente nos documentos carregados:
1. Monte uma tabela comparativa detalhada sobre [CONCEITO A] e [CONCEITO B].
2. Inclua as colunas: Definição, Vantagens, Limitações e Casos de Uso.
3. Adicione citações ativas do NotebookLM em cada célula da tabela.
```
📌 *Arquivo local:* [`prompts/sintese_conceitual.md`](prompts/sintese_conceitual.md)

#### 🔹 Prompt 2: Simulado de Fixação e Flashcards
```text
Com base EXCLUSIVAMENTE nas fontes deste caderno:
1. Crie 5 questões de múltipla escolha com 4 alternativas cada sobre [TEMA].
2. O nível de dificuldade deve ser intermediário/avançado.
3. Ao final, inclua o gabarito comentado justificando por que a opção está certa com base nos trechos citados.
```
📌 *Arquivo local:* [`prompts/teste_conhecimento.md`](prompts/teste_conhecimento.md)

#### 🔹 Prompt 3: Auditoria de Lacunas e Análise Crítica
```text
Analise o conjunto de fontes carregadas neste caderno e responda:
1. Quais tópicos essenciais sobre [TEMA] NÃO foram cobertos pelos documentos atuais?
2. Existem contradições conceituais entre os autores das fontes enviadas?
3. Liste 3 termos técnicos que precisam de esclarecimento adicional.
```
📌 *Arquivo local:* [`prompts/analise_critica.md`](prompts/analise_critica.md)

---

## 🛠️ Como Clonar e Executar Este Repositório

### 1. Clonar o Repositório
```bash
git clone https://github.com/SEU-USUARIO/miniguia-estudos-notebooklm.git
cd miniguia-estudos-notebooklm
```

### 2. Importar as Fontes no NotebookLM
1. Acesse o [Google NotebookLM](https://notebooklm.google.com/).
2. Crie um novo caderno intitulado **"Estudos: RAG & Agentes IA"**.
3. Faça o upload dos arquivos contidos na pasta [`fontes/`](fontes/).
4. Copie e cole os prompts da pasta [`prompts/`](prompts/) no chat do NotebookLM para iniciar seus estudos ativos!

---

## 📄 Licença

Este projeto está sob a licença [MIT](LICENSE). Sinta-se livre para utilizar, modificar e compartilhar este guia para alavancar seus estudos com Inteligência Artificial!

---
*Desenvolvido como projeto prático de Aprendizagem Ativa e Engenharia de Prompts com IA.* 😎

