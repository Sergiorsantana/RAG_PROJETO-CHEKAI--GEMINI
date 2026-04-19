# RAG_PROJETO-CHECKAI--GEMINI
# 📚 RAG com Gemini + Streamlit (PDF QA)

Sistema de **RAG (Retrieval-Augmented Generation)** que permite fazer perguntas sobre PDFs usando IA (Google Gemini).

---

## 🚀 Funcionalidades

* Upload de múltiplos PDFs
* Indexação automática com embeddings
* Busca semântica com ChromaDB
* Respostas com IA (Gemini)
* Interface web com Streamlit
* Acesso público via ngrok (Colab)

---

## 🧠 Arquitetura

```
PDF → Extração → Chunking → Embeddings → ChromaDB
                                      ↓
Pergunta → Embedding → Busca → Contexto → Gemini → Resposta
```

---

## 📦 Tecnologias usadas

* Python
* Streamlit
* ChromaDB
* Sentence Transformers
* PyMuPDF (fitz)
* Google Generative AI (Gemini)
* ngrok

---

## ⚙️ Pré-requisitos

* Conta no Google AI (para API do Gemini)
* Token do ngrok
* Google Colab ou Python 3.10+

---

## 🔑 Configuração de chaves

No código:

```python
os.environ["GEMINI_API_KEY"] = getpass("GEMINI API KEY: ")
ngrok.set_auth_token("SEU_TOKEN_AQUI")
```

---

## ▶️ Como rodar no Google Colab (RECOMENDADO)

### 1. Instalar dependências

```python
!pip install streamlit chromadb sentence-transformers pymupdf google-generativeai pyngrok
```

---

### 2. Rodar o script

Cole todo o código no Colab e execute.

---

### 3. Acessar aplicação

Após rodar, aparecerá algo como:

```
🔥 RAG GEMINI RODANDO:
https://xxxx.ngrok-free.app
```

👉 Clique no link para abrir o sistema

---

## 💻 Como rodar localmente (VSCode)

### 1. Criar ambiente virtual

```bash
python -m venv venv
```

### 2. Ativar ambiente

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

---

### 3. Instalar dependências

```bash
pip install streamlit chromadb sentence-transformers pymupdf google-generativeai
```

---

### 4. Criar variável de ambiente

Windows:

```bash
set GEMINI_API_KEY=sua_chave
```

Linux/Mac:

```bash
export GEMINI_API_KEY=sua_chave
```

---

### 5. Rodar aplicação

```bash
streamlit run app.py
```

---

## 📄 Como usar

1. Faça upload de um ou mais PDFs
2. Clique em **Processar**
3. Digite uma pergunta
4. Clique em **Buscar**
5. Veja a resposta baseada no documento

---

## ⚠️ Problemas comuns

### 🔴 Erro de dependência (opentelemetry)

Se aparecer:

```
pip's dependency resolver...
```

👉 Solução:

```bash
pip install opentelemetry-api==1.39.0 opentelemetry-sdk==1.39.0
```

---

### 🔴 API KEY não configurada

Verifique se:

```python
os.environ["GEMINI_API_KEY"]
```

está definida corretamente.

---

## 📌 Melhorias futuras

* [ ] RAG multimodal (imagens)
* [ ] Histórico de perguntas
* [ ] Interface mais avançada
* [ ] Deploy em produção (Docker)

---

## 🧑‍💻 Autor

Sérgio Santana

---

## ⭐ Contribuição

Sinta-se livre para abrir issues ou pull requests.

---

## 📜 Licença

MIT

