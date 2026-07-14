# Imersão Alura — Agente de IA com Google Gemini

Projeto desenvolvido durante a **Imersão Dev | Agentes de IA com Gemini** da Alura.
Agentes de IA para Service Desk usando LangChain + modelos Gemini.

---

## Aula 01 — Triagem de Service Desk

Classificador automático de chamados. Recebe perguntas sobre políticas internas e retorna uma decisão estruturada.

| Decisão | Quando usar | Exemplo |
|---|---|---|
| `AUTO_RESOLVER` | Pergunta clara sobre regras descritas nas políticas | "Posso reembolsar a internet do home office?" |
| `PEDIR_INFO` | Mensagem vaga, faltam informações | "Preciso de ajuda com uma política" |
| `ABRIR_CHAMADO` | Pedido de exceção, liberação ou aprovação | "Quero exceção para trabalhar 5 dias remoto" |

Além da decisão, retorna urgência (`BAIXA`, `MEDIA`, `ALTA`) e campos faltantes.

**Modelo:** `gemini-3.1-flash-lite`, `temperature=0`
**Saída:** estruturada via `with_structured_output()` + Pydantic (`TriagemOut`)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angelorpt/ai-imersao-alura-agentes-ia-gemini-langchain/blob/main/aula-01-triagem-service-desk.ipynb)

### Personalização

Edite a lista `testes` para testar outras perguntas. Altere o `SYSTEM_MSG_TRIAGEM_PROMPT` para mudar o comportamento — mantenha o schema `TriagemOut` sincronizado com o JSON esperado.

---

## Aula 02 — RAG (Retrieval-Augmented Generation)

Assistente que responde perguntas sobre políticas internas **consultando documentos reais** em PDF com geração aumentada por recuperação (RAG).

### Fluxo

1. **Carregamento:** 3 PDFs de `docs/` via `PyMuPDFLoader`:
   - `Política de Reembolsos (Viagens e Despesas).pdf`
   - `Políticas de Home Office.pdf`
   - `Política de Uso de E-mail e Segurança da Informação.pdf`
2. **Chunking:** `RecursiveCharacterTextSplitter` (chunk_size=300, overlap=50)
3. **Embeddings:** `gemini-embedding-2`
4. **Vector store:** FAISS com busca `similarity_score_threshold` (threshold=0.3, k=4)
5. **Chain:** `gemini-3.1-flash-lite` (`temperature=0.3`) respondendo **apenas com base no contexto** — se não houver informação suficiente, responde "Não sei"
6. **Citações:** resposta inclui documentos-fonte com página e trecho relevante

### Exemplo de saída

```
PERGUNTA DO USUARIO: Posso reembolsar a internet?
RESPOSTA AI: Sim, a internet para home office é reembolsável via subsídio mensal de até R$ 100...
CITACOES
 - Documento: Política de Reembolsos (Viagens e Despesas).pdf
 - Página: 1
 - Trecho: Internet para home office: reembolsável via subsídio mensal de até R$ 100...
```

Perguntas sem contexto nos PDFs recebem "Não sei." (sem citações).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angelorpt/ai-imersao-alura-agentes-ia-gemini-langchain/blob/main/aula-02-rag-service-desk.ipynb)

### Upload dos PDFs para o Colab

O notebook espera os PDFs no diretório `/content/rag/`. Faça o upload:

1. Abra o **painel de arquivos** no Colab (ícone de 📁 no menu lateral esquerdo)
2. Clique no ícone de **⬆️ upload** (ou arraste os arquivos)
3. Selecione os 3 PDFs da pasta `docs/` deste repositório


> 💡 Dica: você pode baixar a pasta `docs/` [clicando aqui](../../tree/main/docs) e fazer upload manual, ou clonar o repositório no Colab com `!git clone <url>`.

### Personalização

- Substitua os PDFs em `docs/` para usar políticas da sua empresa
- Ajuste `chunk_size` e `overlap` para controlar o nível de detalhe dos trechos
- Altere `score_threshold` e `k` no retriever para regular a precisão da busca
- Edite o `prompt_rag` para mudar o tom ou comportamento do assistente

---

## Configuração (ambas as aulas)

### 1. Abrir no Google Colab

Clique nos badges acima ou faça upload manual dos `.ipynb` para o [Google Colab](https://colab.research.google.com/).

### 2. Configurar a chave da API Gemini

1. Acesse [Google AI Studio](https://aistudio.google.com/app/apikey) e crie uma chave
2. No Colab, clique em **🔑 Segredos** (menu lateral)
3. Adicione o segredo:
   - **Nome:** `GEMINI_API_KEY`
   - **Valor:** sua chave
4. Marque "Permitir acesso a este notebook"

> ⚠️ O nome deve ser `GEMINI_API_KEY` (não `GOOGLE_API_KEY`).

### 3. Executar

Execute todas as células na ordem.
As dependências são instaladas automaticamente na primeira célula.

---

## Dependências

**Aula 01:** `langchain`, `langchain-google-genai`, `google-generativeai`, `pydantic`

**Aula 02 (adicional):** `langchain-community`, `faiss-cpu`, `langchain-text-splitters`, `pymupdf`

---

## Estrutura do projeto

```
├── aula-01-triagem-service-desk.ipynb  # Aula 01 — Classificação de chamados
├── aula-02-rag-service-desk.ipynb      # Aula 02 — RAG com PDFs
├── docs/
│   ├── Política de Reembolsos (Viagens e Despesas).pdf
│   ├── Políticas de Home Office.pdf
│   └── Política de Uso de E-mail e Segurança da Informação.pdf
├── AGENTS.md                           # Instruções para agentes OpenCode
└── README.md                           # Este arquivo
```
