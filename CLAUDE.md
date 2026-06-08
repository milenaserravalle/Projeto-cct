# Projeto CCT — Simulação n8n + Pipefy (conta pessoal)

## Objetivo

Simulação funcional do fluxo real de CCT usando contas gratuitas pessoais.
Meta: demonstrar o fluxo completo para depois implantar nos pipes oficiais.

## Stack

| Componente        | Solução                          | Custo          |
|-------------------|----------------------------------|----------------|
| Orquestração      | n8n Cloud (free tier)            | Grátis         |
| Pipes             | Pipefy free (conta pessoal)      | Grátis         |
| IA para resumo    | Gemini API (gemini-2.0-flash)    | Grátis         |
| Documento fonte   | Google Drive (pasta monitorada)  | Grátis         |

## Fluxo completo

```
📁 Google Drive — pasta "SINDICATO" — novo PDF detectado
         (padrão do nome: "CCT 100.pdf" → 100 = Código Domínio)
        ↓
   n8n: baixa o arquivo PDF
        ↓
   n8n: extrai Código Domínio do nome do arquivo
        ↓
   Gemini API → gera Resumo Sindical estruturado
        ↓
   n8n: converte resumo em PDF
        ↓
   n8n: busca card em [DP] Controle Sindicatos
        pelo campo c_digo_dom_nio = Código Domínio extraído
        (card já criado manualmente com dados do sindicato)
        ↓
   n8n: anexa PDF no campo resumo_cct_ia do card
        ↓
   Equipe revisa o PDF no Pipefy
   e marca "Resumo aprovado?" = Sim
        ↓
   n8n polling a cada 5 min → detecta aprovação
        ↓
   n8n: busca cards em [DP] Departamento Pessoal
        onde c_digo_do_sindicato_no_dom_nio = Código Domínio
        ↓
   Para cada empresa encontrada:
   n8n: cria card em [DP] Notificação Sindical
        com dados copiados do [DP] Departamento Pessoal
```

---

## Pipes e estrutura real

### [DP] Controle Sindicatos — ID: `307191227`

**Campos do formulário inicial:**

| Field ID             | Label                  | Tipo        |
|----------------------|------------------------|-------------|
| `sindicato_patronal` | Sindicato Patronal     | short_text  |
| `sindicato_laboral`  | Sindicato Laboral      | short_text  |
| `cnpj_laboral`       | CNPJ Laboral           | cnpj        |
| `c_digo_dom_nio`     | Código Domínio         | short_text  |
| `data_base`          | Data Base              | select      |

**Fases:**

| Phase ID      | Nome                          | Campos                                                                 |
|---------------|-------------------------------|------------------------------------------------------------------------|
| `343364880`   | CCT: Pesquisa Data Base       | `approval_status` (CCT está vigente? — radio)                          |
| `343364881`   | CCT: Disponíveis para Resumo  | `resumo_cct_ia` (attachment), `resumo_status` (Resumo aprovado? — radio)|

> Chave de ligação: `c_digo_dom_nio`

---

### [DP] Departamento Pessoal — ID: `307191262`

**Campos do formulário inicial:**

| Field ID                          | Label                          | Tipo       |
|-----------------------------------|--------------------------------|------------|
| `raz_o_social`                    | Razão Social                   | short_text |
| `cnpj`                            | CNPJ                           | cnpj       |
| `email`                           | Email                          | email      |
| `sindicato`                       | Sindicato                      | short_text |
| `c_digo_do_sindicato_no_dom_nio`  | Código do Sindicato no Domínio | short_text |

**Fases:**

| Phase ID      | Nome           |
|---------------|----------------|
| `343365140`   | Início         |
| `343365141`   | Processamento  |
| `343365142`   | Finalizado     |

> Chave de ligação: `c_digo_do_sindicato_no_dom_nio`

---

### [DP] Notificação Sindical — ID: `307191272`

**Campos do formulário inicial (todos preenchidos pelo n8n):**

| Field ID                          | Label                          | Tipo       | Origem                          |
|-----------------------------------|--------------------------------|------------|---------------------------------|
| `raz_o_social`                    | Razão Social                   | short_text | [DP] Departamento Pessoal       |
| `cnpj`                            | CNPJ                           | cnpj       | [DP] Departamento Pessoal       |
| `sindicato`                       | Sindicato                      | short_text | [DP] Departamento Pessoal       |
| `c_digo_do_sindicato_no_dom_nio`  | Código do sindicato no domínio | short_text | [DP] Departamento Pessoal       |
| `e_mail`                          | E-mail                         | email      | [DP] Departamento Pessoal       |

**Fases:**

| Phase ID      | Nome            | Campos                                                              |
|---------------|-----------------|---------------------------------------------------------------------|
| `343365207`   | Caixa de Entrada| `anexo_resumo` (attachment), `task_status` (Resumo anexado? — radio)|
| `343365208`   | DP - Follow Up  | follow_up_method, follow_up_date, follow_up_outcome, next_steps     |

> Título do card: `Notif — [Razão Social] — [Sindicato] — [Código Domínio]`

---

## Workflows n8n

### Workflow 1 — Resumo CCT (trigger: Google Drive)

| Nó | Tipo | Ação |
|----|------|------|
| 1 | Google Drive Trigger | Detecta novo PDF na pasta "SINDICATO" |
| 2 | Google Drive | Baixa o arquivo PDF |
| 3 | Code | Extrai Código Domínio do nome do arquivo (ex: "CCT 100.pdf" → "100") |
| 4 | HTTP Request | Chama Gemini API com o PDF em base64 |
| 5 | Code | Converte resumo texto em PDF binário |
| 6 | HTTP Request | Pipefy GraphQL — busca card pelo Código Domínio |
| 7 | HTTP Request | Pipefy GraphQL — anexa PDF no campo `resumo_cct_ia` |

### Workflow 2 — Notificação Sindical (trigger: Schedule a cada 5 min)

| Nó | Tipo | Ação |
|----|------|------|
| 1 | Schedule Trigger | Executa a cada 5 minutos |
| 2 | HTTP Request | Pipefy GraphQL — busca cards na fase `343364881` com `resumo_status = Sim` |
| 3 | IF | Verifica se encontrou cards aprovados |
| 4 | HTTP Request | Pipefy GraphQL — busca cards em [DP] Departamento Pessoal pelo Código Domínio |
| 5 | Loop | Para cada empresa encontrada |
| 6 | HTTP Request | Pipefy GraphQL — cria card em [DP] Notificação Sindical |

---

## Queries GraphQL Pipefy

### Buscar card em [DP] Controle Sindicatos pelo Código Domínio
```graphql
query {
  pipe(id: "307191227") {
    cards(search: { fieldId: "c_digo_dom_nio", fieldValue: "100" }) {
      edges {
        node {
          id
          title
          fields { field { id } value }
        }
      }
    }
  }
}
```

### Buscar cards em [DP] Departamento Pessoal pelo Código Domínio
```graphql
query {
  phase(id: "343365140") {
    cards {
      edges {
        node {
          id
          title
          fields { field { id } value }
        }
      }
    }
  }
}
```

### Buscar cards aprovados em [DP] Controle Sindicatos (polling)
```graphql
query {
  phase(id: "343364881") {
    cards {
      edges {
        node {
          id
          title
          fields { field { id } value }
        }
      }
    }
  }
}
```

### Criar card em [DP] Notificação Sindical
```graphql
mutation {
  createCard(input: {
    pipe_id: "307191272"
    title: "Notif — Empresa X — Sindicato Y — 100"
    fields_attributes: [
      { field_id: "raz_o_social",                   field_value: "Empresa X Ltda" }
      { field_id: "cnpj",                           field_value: "00.000.000/0001-00" }
      { field_id: "sindicato",                      field_value: "SINDMETAL-SP" }
      { field_id: "c_digo_do_sindicato_no_dom_nio", field_value: "100" }
      { field_id: "e_mail",                         field_value: "rh@empresa.com" }
    ]
  }) {
    card { id }
  }
}
```

---

## Chamada Gemini API no n8n (nó HTTP Request)

**URL:**
```
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key={{$env.GEMINI_API_KEY}}
```

**Headers:**
```
Content-Type: application/json
```

**Body (JSON) — envia o PDF em base64:**
```json
{
  "contents": [{
    "parts": [
      {
        "inline_data": {
          "mime_type": "application/pdf",
          "data": "{{ $binary.data.toString('base64') }}"
        }
      },
      {
        "text": "Você é especialista em direito trabalhista. Leia a convenção coletiva e retorne um resumo estruturado com:\n- Sindicato Patronal\n- Sindicato Laboral\n- Código Domínio\n- Vigência (início e fim)\n- Reajuste salarial (%)\n- 3 cláusulas mais importantes"
      }
    ]
  }]
}
```

**Extrair resposta:** `{{ $json.candidates[0].content.parts[0].text }}`

**Obter chave gratuita:** aistudio.google.com → "Get API key"

---

## Ponto de atenção: Webhook vs Polling

O plano free do Pipefy não inclui webhooks de saída.
- **Solução adotada**: n8n Scheduled Trigger a cada 5 min → consulta GraphQL buscando cards na fase `343364881` (CCT: Disponíveis para Resumo) onde `resumo_status = Sim`

---

## IDs de referência

```
PIPE1_ID ([DP] Controle Sindicatos)      = 307191227
PIPE2_ID ([DP] Departamento Pessoal)     = 307191262
PIPE3_ID ([DP] Notificação Sindical)     = 307191272

PHASE_PESQUISA_DATA_BASE  (Pipe 1)       = 343364880
PHASE_DISPONIVEIS_RESUMO  (Pipe 1)       = 343364881

PHASE_INICIO              (Pipe 2)       = 343365140
PHASE_PROCESSAMENTO       (Pipe 2)       = 343365141
PHASE_FINALIZADO          (Pipe 2)       = 343365142

PHASE_CAIXA_ENTRADA       (Pipe 3)       = 343365207
PHASE_DP_FOLLOWUP         (Pipe 3)       = 343365208

PIPEFY_TOKEN              = (preencher)
GEMINI_API_KEY            = (preencher)
GOOGLE_DRIVE_FOLDER_ID    = (preencher — pasta "SINDICATO")
```
