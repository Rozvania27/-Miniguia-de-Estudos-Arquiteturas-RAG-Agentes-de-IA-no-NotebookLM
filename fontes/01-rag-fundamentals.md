# Fonte 01: Fundamentos de Arquitetura RAG (Retrieval-Augmented Generation)

## Contexto Geral
A arquitetura RAG (Retrieval-Augmented Generation) combina o poder dos Modelos de Linguagem de Grande Porte (LLMs) com mecanismos externos de busca e recuperação de informação em bases de conhecimento proprietárias ou específicas.

## Principais Componentes do RAG Tradicional

### 1. Ingestão e Processamento de Documentos
- **Chunking (Segmentação)**: Divisão de documentos longos em fragmentos menores (ex: 512 ou 1024 tokens) com sobreposição (*overlap*) para manter a continuidade do contexto.
- **Embeddings Vetoriais**: Transformação dos chunks de texto em vetores numéricos denso de alta dimensão usando modelos de representação semântica.
- **Vector Database (Banco de Dados Vetorial)**: Armazenamento indexado dos embeddings (ex: Pinecone, ChromaDB, Qdrant) utilizando busca por similaridade de cosseno ou distância euclidiana.

### 2. Recuperação (Retrieval)
- Dada uma pergunta do usuário, a busca converte a consulta em um embedding e recupera os *Top-K* chunks mais relevantes no espaço vetorial.

### 3. Geração (Generation)
- O prompt enviado ao LLM é composto por:
  - Instruções de sistema (*System Prompt*)
  - Chunks recuperados como contexto de apoio (*Grounding Data*)
  - A pergunta original do usuário

## Benefícios do RAG
- Redução drástica de alucinações.
- Atualização dinâmica do conhecimento sem a necessidade de re-treinamento (*fine-tuning*) do modelo.
- Rastreabilidade e auditabilidade por meio de citações das fontes originais.
