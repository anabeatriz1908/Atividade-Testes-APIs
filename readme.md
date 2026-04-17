# 🚀 Automação de Testes de API

Projeto desenvolvido para estruturar uma base de testes automatizados para APIs modernas, cobrindo testes funcionais, declarativos e de performance assíncrona.

---

## 🛠️ Tecnologias

- Python 3.9+
- Pytest + pytest-asyncio
- HTTPX
- Tavern
- FastAPI

---

## 📁 Estrutura


.
├── api_pagamentos.py

├── utils.py
├── test_fluxo_todos.tavern.yaml
├── test_performance.py
└── .gitignore


---

## 🧪 Testes implementados

### 🔹 Contrato de API (Tavern)
- Teste declarativo em YAML  
- Parametrização (`1, 5, 15`)  
- Encadeamento de requisições  
- Validação com função Python  

✔ Fluxo:
1. Busca tarefa (`/todos/{id}`)
2. Captura `userId`
3. Busca tarefas do usuário
4. Valida estrutura da resposta

---

### ⚡ Performance Assíncrona
- Testes com `pytest-asyncio`  
- Execução sem rede (`ASGITransport`)  
- Requisições simultâneas com `asyncio.gather`  

📊 Cenários:
- 5, 20 e 50 requisições simultâneas  

🎯 Resultado esperado:
> Tempo total < **3.5s**, comprovando execução não bloqueante

---

## ▶️ Como executar

```bash
# criar ambiente
python -m venv venv

# ativar (Windows)
venv\Scripts\activate

# instalar dependências
pip install pytest pytest-asyncio httpx tavern fastapi uvicorn

# rodar testes
pytest -v -s
💡 Conceitos aplicados
Testes de contrato de API
Parametrização
Concorrência com asyncio
Execução sem rede
Validação automatizada de respostas
🔥 Diferencial

A API foi validada como assíncrona e não bloqueante, mantendo o tempo de resposta mesmo sob alta concorrência.

👩‍💻 Autora

Ana Beatriz Silva Santos
