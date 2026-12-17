# Portfólio de Automações com n8n e IA

Olá! Este repositório reúne meus protótipos de automação desenvolvidos no **n8n**, focados em atendimento consultivo com Inteligência Artificial e automação de processos de conteúdo.

> **Observação:** Por questões de segurança, nenhum arquivo `.json` deste portfólio contém credenciais, senhas ou chaves de API. Os fluxos estão em evolução contínua.

---

## 1. Agente de IA Consultivo | Atendimento, Orçamento e Agenda (WhatsApp)
- **Status:** 🚧 Protótipo em evolução (estrutura e lógica concluídas)
- **O que resolve:** Agrupa mensagens picadas enviadas pelo cliente no WhatsApp antes de acionar a IA, detalha o serviço de forma consultiva, consulta disponibilidade na agenda e calcula rotas de deslocamento.
- **Tecnologias:** n8n, WhatsApp, Google Gemini (AI Agent + Memory), Google Calendar, Google Routes API (`HTTP Request`), Code (JavaScript) e Data Table.
- **Visão geral:**
![Fluxo Agente Consultivo WhatsApp](Captura%20de%20tela%202026-12-16%20204938.png)

---

## 2. Máquina de Produção, Aprovação, Postagem e Atendimento de Leads — Instagram
- **Status:** 🚧 Protótipo em evolução
- **O que resolve:** Gerencia o fluxo completo de aprovação de conteúdo pelo cliente (aprovação, pedido de correção ou modo automático), agendamento no banco de dados e publicação automática no Instagram (Foto, Carrossel e Reels/Vídeos) com controle de status e limite de tentativas.
- **Tecnologias:** n8n, Webhook, Switch/IF, Banco de Dados (SQL), HTTP Request (API do Instagram), Schedule Trigger e tratamento de erros.
- **Visão geral:**
![Fluxo Máquina de Conteúdo Instagram](Captura%20de%20tela%202026-12-16%20205007.png)
