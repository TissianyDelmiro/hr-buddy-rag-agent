# Guia de Configuração de Credenciais - Workflows n8n

Este documento lista todos os placeholders que precisam ser substituídos nos arquivos JSON sanitizados antes de importar os workflows no n8n.

## 📋 Lista Completa de Placeholders

### 🔧 Arquivo: Alura-aula1-SANITIZED.json

Este workflow faz o carregamento de documentos para um vector store usando embeddings Cohere.

| Placeholder | Localização | Descrição |
|------------|-------------|-----------|
| `YOUR_COHERE_CREDENTIAL_ID` | `credentials.cohereApi.id` | ID da credencial Cohere no n8n (será gerado automaticamente ao configurar) |
| `YOUR_COHERE_CREDENTIAL_NAME` | `credentials.cohereApi.name` | Nome da credencial Cohere (ex: "Cohere account") |
| `YOUR_VERSION_ID` | `versionId` | ID da versão do workflow (será gerado automaticamente pelo n8n) |
| `YOUR_N8N_INSTANCE_ID` | `meta.instanceId` | ID único da sua instância n8n (encontre em Configurações > Sobre) |
| `YOUR_WORKFLOW_ID` | `id` | ID do workflow (será gerado automaticamente ao importar) |

**API Key necessária:** 
- **Cohere API Key** - Obtenha em https://dashboard.cohere.com/api-keys

---

### 🤖 Arquivo: Final-Melhorado-SANITIZED.json

Este workflow implementa um chatbot de RH integrado ao Telegram, com IA, banco de dados MySQL e logs no Google Sheets.

| Placeholder | Localização | Descrição |
|------------|-------------|-----------|
| `YOUR_TELEGRAM_CREDENTIAL_ID` | `credentials.telegramApi.id` (múltiplos nodes) | ID da credencial do Telegram Bot no n8n |
| `YOUR_TELEGRAM_BOT_NAME` | `credentials.telegramApi.name` (múltiplos nodes) | Nome da credencial (ex: "chocolatech") |
| `YOUR_TELEGRAM_WEBHOOK_ID_1` | Node "Mensagem de boas-vindas" | Webhook ID gerado pelo n8n para este node |
| `YOUR_TELEGRAM_WEBHOOK_ID_2` | Node "Aviso só texto" | Webhook ID gerado pelo n8n para este node |
| `YOUR_TELEGRAM_WEBHOOK_ID_3` | Node "Ação digitando" | Webhook ID gerado pelo n8n para este node |
| `YOUR_TELEGRAM_WEBHOOK_ID_4` | Node "Mensagem de erro" | Webhook ID gerado pelo n8n para este node |
| `YOUR_TELEGRAM_WEBHOOK_ID_5` | Node "Telegram Trigger1" | Webhook ID gerado pelo n8n para este node |
| `YOUR_TELEGRAM_WEBHOOK_ID_6` | Node "Send a text message1" | Webhook ID gerado pelo n8n para este node |
| `YOUR_GOOGLE_SHEET_ID` | Node "Log Conversas" - documentId | ID da planilha Google Sheets (encontre na URL: docs.google.com/spreadsheets/d/**SEU_ID**/) |
| `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID` | `credentials.googleSheetsOAuth2Api.id` | ID da credencial Google Sheets OAuth2 no n8n |
| `YOUR_GOOGLE_SHEETS_CREDENTIAL_NAME` | `credentials.googleSheetsOAuth2Api.name` | Nome da credencial (ex: "teste.n8n") |
| `YOUR_COHERE_CREDENTIAL_ID` | `credentials.cohereApi.id` (múltiplos nodes) | ID da credencial Cohere no n8n |
| `YOUR_COHERE_CREDENTIAL_NAME` | `credentials.cohereApi.name` (múltiplos nodes) | Nome da credencial Cohere |
| `YOUR_MYSQL_CREDENTIAL_ID` | `credentials.mySql.id` | ID da credencial MySQL no n8n |
| `YOUR_MYSQL_CREDENTIAL_NAME` | `credentials.mySql.name` | Nome da credencial MySQL (ex: "MySQL account") |
| `YOUR_VERSION_ID` | `versionId` | ID da versão do workflow (gerado automaticamente) |
| `YOUR_N8N_INSTANCE_ID` | `meta.instanceId` | ID da sua instância n8n |
| `YOUR_WORKFLOW_ID` | `id` | ID do workflow (gerado automaticamente) |

**Credenciais necessárias:**
- **Telegram Bot Token** - Crie um bot via [@BotFather](https://t.me/botfather) no Telegram
- **Cohere API Key** - Obtenha em https://dashboard.cohere.com/api-keys
- **Google Sheets OAuth2** - Configure OAuth2 no Google Cloud Console
- **MySQL** - Host, porta, usuário, senha e nome do banco de dados

---

## 🚀 Instruções de Configuração

### Passo 1: Configure as Credenciais no n8n

Antes de importar os workflows, configure as seguintes credenciais no n8n:

#### Para Telegram:
1. Vá em **Credentials** > **New**
2. Escolha **Telegram API**
3. Cole o **Bot Token** obtido do @BotFather
4. Salve e anote o nome da credencial

#### Para Cohere:
1. Vá em **Credentials** > **New**
2. Escolha **Cohere API**
3. Cole sua **API Key** do Cohere
4. Salve e anote o nome da credencial

#### Para Google Sheets:
1. Vá em **Credentials** > **New**
2. Escolha **Google Sheets OAuth2 API**
3. Siga o fluxo OAuth2 para autenticar
4. Salve e anote o nome da credencial

#### Para MySQL:
1. Vá em **Credentials** > **New**
2. Escolha **MySQL**
3. Preencha:
   - **Host**: endereço do servidor MySQL
   - **Database**: nome do banco de dados
   - **User**: usuário MySQL
   - **Password**: senha MySQL
   - **Port**: porta (padrão: 3306)
4. Salve e anote o nome da credencial

---

### Passo 2: Ajuste os Placeholders (Opcional)

**ATENÇÃO:** Os placeholders de IDs (credential IDs, webhook IDs, version IDs, instance IDs e workflow IDs) serão **gerados automaticamente** pelo n8n quando você importar o workflow. Você NÃO precisa substituí-los manualmente antes de importar.

**O que você DEVE substituir manualmente (se necessário):**
- `YOUR_GOOGLE_SHEET_ID` - ID da sua planilha Google Sheets (apenas se você já tiver uma planilha específica)

**O que será configurado automaticamente ao importar:**
- Todos os IDs de credenciais serão mapeados para suas credenciais configuradas no n8n
- Os webhook IDs serão gerados automaticamente
- Os IDs de versão, instância e workflow serão criados pelo n8n

---

### Passo 3: Importe o Workflow

1. No n8n, clique em **Workflows** > **Import from File**
2. Selecione o arquivo JSON sanitizado
3. O n8n irá automaticamente:
   - Gerar novos IDs únicos (workflow, version, webhooks)
   - Solicitar que você mapeie as credenciais
4. Após importar, configure as credenciais em cada node:
   - Clique no node
   - Selecione a credencial apropriada do dropdown
   - Salve o workflow

---

### Passo 4: Configure o Google Sheet (Final-Melhorado apenas)

Se você ainda não tem uma planilha, crie uma com as seguintes colunas:
- `timestamp`
- `chat_id`
- `pergunta`
- `resposta`
- `status`

Copie o ID da planilha da URL e substitua `YOUR_GOOGLE_SHEET_ID` no node "Log Conversas".

---

### Passo 5: Configure o Banco MySQL (Final-Melhorado apenas)

Crie uma tabela `funcionarios` com a seguinte estrutura mínima:
```sql
CREATE TABLE funcionarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    saldo_ferias INT,
    banco_horas DECIMAL(5,2)
);
```

---

## ⚠️ Observações Importantes

1. **Webhook IDs** são gerados automaticamente pelo n8n ao importar o workflow. Não é necessário substituí-los manualmente.

2. **Instance ID** é único para cada instalação do n8n. Pode ser encontrado em **Configurações > Sobre**.

3. **Credential IDs** são gerados quando você cria credenciais no n8n. Ao importar o workflow, você será solicitado a mapear as credenciais.

4. Os **nomes das credenciais** (`name`) são apenas descritivos e podem ser alterados livremente.

5. Para o workflow **Final-Melhorado**, certifique-se de que o bot do Telegram está configurado para receber webhooks através do n8n.

---

## 🔐 Segurança

- **NUNCA** compartilhe os arquivos JSON originais (não sanitizados) publicamente
- Mantenha suas API Keys seguras e nunca as comite no Git
- Use variáveis de ambiente quando possível
- Revogue e gere novas keys se houver exposição acidental

---

## 📞 Suporte

Se encontrar problemas:
1. Verifique se todas as credenciais estão configuradas corretamente
2. Teste cada node individualmente
3. Verifique os logs de execução do n8n
4. Certifique-se de que os webhooks do Telegram estão ativos

---

**Última atualização:** 2026-07-05
