# Atendimento RAG via WhatsApp

Documentacao publica de um agente de atendimento em producao.
**O codigo-fonte e privado** (cliente / ambiente de producao). Este repositorio contem apenas o README.

## Problema

Equipes de atendimento recebem as mesmas duvidas sobre contratos, manuais e PDFs. Sem contexto, o bot responde generico; com contexto demais, mistura assunto e nao sabe quando passar para um humano.

## O que o sistema faz

- Recebe e envia mensagens no WhatsApp (Meta Cloud API / provedores de mensageria).
- Recupera trechos relevantes de documentos com **RAG** (embeddings + busca hibrida).
- Gera resposta com LLM (OpenAI), usando historico da conversa e trechos recuperados.
- Painel de atendimento com historico conversacional.
- Handoff para atendente humano quando o caso sai do escopo.
- Gate de assunto sensivel: nao inventa resposta fora da base e aciona o fluxo humano.

## Stack

**Uso pratico:** Python · FastAPI · OpenAI · LangChain · embeddings · PostgreSQL (pgvector) · WhatsApp

**Conhecimento basico usado no projeto:** Pinecone (alternativa de indice vetorial)

## Aprendizados

- RAG so funciona bem com recorte de assunto e historico controlado — nao e "jogar o PDF no prompt".
- Handoff e gate de assunto sao tao importantes quanto a qualidade da recuperacao.
- Webhook + idempotencia evitam resposta duplicada no WhatsApp.

## Contato

[LinkedIn — Juliano Romeiro Rodrigues](https://www.linkedin.com/in/juliano-romeiro-rodrigues)
