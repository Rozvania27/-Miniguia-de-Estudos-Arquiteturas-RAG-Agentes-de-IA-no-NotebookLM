# Fonte 03: Avaliação de Sistemas RAG e a Tríade da Qualidade

## A Necessidade de Avaliação Sistêmica
Implementar um sistema RAG não garante respostas precisas. É fundamental mensurar objetivamente o desempenho dos componentes de recuperação e geração.

## A Tríade do RAG (RAG Triad)

### 1. Relevância do Contexto (Context Relevance)
- **Pergunta**: O contexto recuperado contém apenas as informações necessárias para responder à consulta?
- **Métrica**: Avalia a presença de ruído nos chunks retornados pela busca vetorial.

### 2. Fidelidade / Ancoragem (Faithfulness / Grounding)
- **Pergunta**: A resposta gerada é 100% suportada pelo contexto fornecido, sem introdução de informações externas ou alucinações?
- **Métrica**: Verificação da taxa de afirmações derivadas estritamente das fontes (*Source-Grounded Ratio*).

### 3. Relevância da Resposta (Answer Relevance)
- **Pergunta**: A resposta gerada atende diretamente à dúvida apresentada pelo usuário?
- **Métrica**: Avaliação semântica entre a pergunta do usuário e a resposta final emitida.

## Frameworks Automatizados de Avaliação
- **Ragas (Retrieval Augmented Generation Assessment)**: Framework Python para computar métricas da tríade utilizando LLMs como juízes (*LLM-as-a-Judge*).
- **TruLens**: Monitoramento de alinhamento e custos de execução em pipelines RAG.
