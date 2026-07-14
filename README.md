# Imersão Alura — Agente de IA com Google Gemini

Projeto desenvolvido durante a **Imersão Dev | Agentes de IA com Gemini** da Alura.
Um agente de **Service Desk** que classifica automaticamente dúvidas sobre políticas internas de uma empresa usando o modelo `gemini-3.1-flash-lite` com saída estruturada.

## Funcionalidade

O agente recebe perguntas em linguagem natural sobre políticas de RH e as classifica em três categorias:

| Decisão | Quando usar | Exemplo |
|---|---|---|
| `AUTO_RESOLVER` | Pergunta clara sobre regras descritas nas políticas | "Posso reembolsar a internet do home office?" |
| `PEDIR_INFO` | Mensagem vaga, faltam informações | "Preciso de ajuda com uma política" |
| `ABRIR_CHAMADO` | Pedido de exceção, liberação ou aprovação | "Quero exceção para trabalhar 5 dias remoto" |

Além da decisão, o agente também retorna um nível de urgência (`BAIXA`, `MEDIA`, `ALTA`) e uma lista de campos faltantes quando necessário.

## Como usar

### 1. Abrir no Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/angelorpt/ai-imersao-alura-agentes-ia-gemini-langchain/blob/main/aula-01-triagem-service-desk.ipynb)

Ou faça upload manual do arquivo `.ipynb` para o [Google Colab](https://colab.research.google.com/).

### 2. Configurar a chave da API Gemini

1. Acesse [Google AI Studio](https://aistudio.google.com/app/apikey) e crie uma chave de API para o Gemini
2. No Colab, clique no ícone de **🔑 chave** (Segredos) no menu lateral esquerdo
3. Adicione um novo segredo com:
   - **Nome**: `GEMINI_API_KEY`
   - **Valor**: sua chave da API
4. Marque a caixa "Permitir acesso a este notebook"

> ⚠️ O nome do segredo deve ser `GEMINI_API_KEY` (e não `GOOGLE_API_KEY`).

### 3. Executar

Execute todas as células do notebook. As células vão:

1. Instalar as dependências (`langchain`, `langchain-google-genai`, `google-generativeai`, `pydantic`)
2. Conectar ao modelo Gemini
3. Executar os testes de exemplo com 4 perguntas

A saída mostrará a classificação de cada pergunta no formato:

```
Pergunta: Posso reembolsar a internet no home office?
-> Resposta da IA: {'decisao': 'AUTO_RESOLVER', 'urgencia': 'BAIXA', 'campos_faltantes': []}
```

## Dependências

- `langchain`
- `langchain-google-genai`
- `google-generativeai`
- `pydantic`

Todas são instaladas automaticamente na primeira célula do notebook.

## Estrutura do projeto

```
├── aula-01-triagem-service-desk.ipynb  # Notebook principal (Aula 01)
├── AGENTS.md                            # Instruções para agentes OpenCode
└── README.md                            # Este arquivo
```

## Personalização

Para testar perguntas diferentes, edite a lista `testes` na penúltima célula do notebook:

```python
testes = [
    "Sua pergunta aqui",
    "Outra pergunta"
]
```

Para alterar o comportamento da classificação, edite o `SYSTEM_MSG_TRIAGEM_PROMPT` — mas mantenha o schema de saída (`TriagemOut`) sincronizado com o JSON esperado no prompt.
