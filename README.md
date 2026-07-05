# 🤖 HR Buddy — Agente de RH com RAG no Telegram

HR Buddy é um agente conversacional de Recursos Humanos construído no n8n, integrado ao Telegram. Ele responde dúvidas de colaboradores sobre políticas internas, férias e banco de horas em linguagem natural — sem depender de um humano disponível no outro lado.

Desenvolvido como projeto final da **ONE | Imersão Agentes de IA** (Alura + Oracle Next Education).

<img width="1690" height="801" alt="projetofinalMeu" src="https://github.com/user-attachments/assets/8730e997-61f6-4164-8e20-7b75ccecb88e" />

<img width="1765" height="799" alt="aula1(1)" src="https://github.com/user-attachments/assets/fcf2740e-86be-46df-b1fb-84e2b5669b49" />


---

## ✨ Funcionalidades

- 💬 Respostas em linguagem natural via Telegram
- 📚 RAG (Retrieval-Augmented Generation) com manual interno da empresa
- 🧠 Memória de conversa por sessão
- 🗃️ Consulta em tempo real ao banco de dados MySQL (férias, banco de horas)
- 📊 Log automático de todas as conversas no Google Sheets
- ⚠️ Tratamento de erros com mensagem amigável ao usuário
- 🚦 Validação de input (recusa mensagens não textuais)

---

## 🏗️ Arquitetura do Fluxo

```
Telegram Trigger
├── Tem texto? (IF)
│   ├── false → Aviso só texto
│   └── true
│       ├── É comando /start? (IF)
│       │   ├── true → Mensagem de boas-vindas
│       │   └── false
│       │       ├── Ação digitando (chat action)
│       │       └── AI Agent
│       │           ├── Cohere Chat Model (LLM)
│       │           ├── Simple Memory (histórico)
│       │           ├── Simple Vector Store + Embeddings Cohere (RAG)
│       │           └── MySQL Tool (dados do funcionário)
│       │               ├── Success → Send message + Log Conversas (Sheets)
│       │               └── Error → Mensagem de erro
```

---

## 🛠️ Stack e Integrações

| Tecnologia | Uso |
|---|---|
| **n8n** | Orquestração do fluxo |
| **Telegram Bot API** | Interface com o usuário |
| **Cohere** | LLM (geração de respostas) + Embeddings (RAG) |
| **Simple Vector Store** | Armazenamento vetorial do manual de RH |
| **MySQL** | Base de dados de funcionários (férias, banco de horas) |
| **Google Sheets** | Log de conversas para auditoria |

---

## 📁 Estrutura do Repositório

```
hr-buddy-rag-agent/
├── Alura-aula1.json                       # Workflow de ingestão de documentos (Vector Store)
├── Final-Melhorado-PROJETOFINAL.json      # Workflow principal do agente HR Buddy
└── README.md
```

---

## 🚀 Como usar

### Pré-requisitos

- Instância do n8n (self-hosted ou cloud)
- Conta na [Cohere](https://dashboard.cohere.com/api-keys) (free tier disponível)
- Bot do Telegram criado via [@BotFather](https://t.me/botfather)
- Banco MySQL com tabela de funcionários
- Planilha no Google Sheets para logs

### Passo 1 — Configure as credenciais no n8n

Antes de importar, crie as seguintes credenciais em **Settings > Credentials**:

| Credencial | Como obter |
|---|---|
| Telegram API | Token gerado pelo @BotFather |
| Cohere API | [dashboard.cohere.com/api-keys](https://dashboard.cohere.com/api-keys) |
| Google Sheets OAuth2 | Google Cloud Console |
| MySQL | Host, porta, usuário, senha e nome do banco |

### Passo 2 — Configure o banco MySQL

```sql
CREATE TABLE funcionarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    saldo_ferias INT,
    banco_horas DECIMAL(5,2)
);
```

### Passo 3 — Configure o Google Sheets

Crie uma planilha com as colunas: `timestamp`, `chat_id`, `pergunta`, `resposta`, `status`.

Copie o ID da planilha da URL e substitua no node **Log Conversas**.

### Passo 4 — Importe os workflows

1. Importe primeiro o `Alura-aula1.json` — ele carrega os documentos no Vector Store
2. Execute-o uma vez para popular os embeddings
3. Importe o `Final-Melhorado-PROJETOFINAL.json`
4. Mapeie as credenciais em cada node
5. Ative o workflow

---

## 🔐 Segurança

Os arquivos JSON neste repositório foram sanitizados — todas as credenciais, tokens e IDs sensíveis foram removidos antes do commit. Nunca suba arquivos JSON originais exportados do n8n sem sanitizar antes.

---

## 👩‍💻 Autora

**Tissiany Delmiro** — Desenvolvedora Frontend com foco em automação e IA

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tissiany%20Delmiro-blue?style=flat&logo=linkedin)](https://linkedin.com/in/tissiany-delmiro)
[![GitHub](https://img.shields.io/badge/GitHub-TissianyDelmiro-black?style=flat&logo=github)](https://github.com/TissianyDelmiro)

---

## 📄 Licença

MIT
