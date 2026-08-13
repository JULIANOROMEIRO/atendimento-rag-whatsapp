# Atendimento RAG via WhatsApp

Documentacao publica de um agente de atendimento em producao.
**O codigo-fonte e privado** (cliente / ambiente de producao). Este repositorio contem apenas o README.

## Problema

Equipes de atendimento recebem as mesmas duvidas sobre contratos, manuais e PDFs. Sem contexto, o bot responde generico; com contexto demais, mistura assunto e nao sabe quando passar para um humano.

## O que o sistema faz

- Recebe e envia mensagens no WhatsApp (Meta Cloud API / provedores de mensageria).
- Recupera trechos relevantes de documentos com **RAG** (embeddings + busca hibrida).
- Gera resposta com LLM (OpenAI/Azure), usando historico da conversa e trechos recuperados.
- Painel de atendimento com historico conversacional e handoff humano.
- Gate de assunto sensivel: nao inventa resposta fora da base e aciona o fluxo humano.

## Aurora — command center multiagente (mesmo app)

Camada gerencial sobre o atendimento:

- Agentes especialistas (Visita Tecnica, Agendamento, HSM, Atendimento, RAG, SQL, Tarefas).
- **Deepgram** (STT): microfone no HUD → transcript pt-BR → turno do agente.
- **ElevenLabs** (TTS, eleven_flash_v2_5): VOZ ON fala o resumo curto; detalhe no PDF/Excel. Fallback Azure Speech.
- Chat-to-SQL read-only, relatorios PDF/Excel, saude HSM, tarefas agendadas com aviso WhatsApp.

## Stack

**Uso pratico:** Python · FastAPI · Azure OpenAI · LangChain · embeddings · PostgreSQL · WhatsApp · Deepgram · ElevenLabs

## Aprendizados

- RAG so funciona bem com recorte de assunto e historico controlado.
- Handoff e gate de assunto sao tao importantes quanto a qualidade da recuperacao.
- Voz (Deepgram + ElevenLabs) acelera a supervisao sem misturar com o canal do cliente no WhatsApp.

## Contato

[LinkedIn — Juliano Romeiro Rodrigues](https://www.linkedin.com/in/juliano-romeiro-rodrigues)