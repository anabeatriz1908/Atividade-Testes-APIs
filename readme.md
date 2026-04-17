📌 Automação de Testes de API Moderna

Este projeto foi desenvolvido como parte de um desafio prático de Qualidade de Software (QA), com o objetivo de estruturar uma base completa de testes automatizados para APIs modernas.

Ele cobre testes funcionais, testes declarativos e testes de performance assíncrona utilizando ferramentas amplamente usadas no mercado.

🚀 Tecnologias utilizadas
Python 3.9+
Pytest
Pytest-asyncio
HTTPX
Tavern
FastAPI
📂 Estrutura do projeto
.
├── api_pagamentos.py
├── utils.py
├── test_fluxo_todos.tavern.yaml
├── test_performance.py
├── .gitignore
└── README.md
🧪 Parte 1 — Teste de Contrato com Tavern

Arquivo:

test_fluxo_todos.tavern.yaml
✔ O que foi feito:
Teste declarativo em YAML
Parametrização com múltiplos IDs (1, 5, 15)
Encadeamento de requisições (uso de dados da resposta anterior)
Integração com função Python (utils.py)
🔁 Fluxo testado:
Busca uma tarefa específica (/todos/{id})
Captura o userId
Busca todas as tarefas do usuário (/todos?userId=...)
Valida que a resposta é uma lista válida com a chave completed
⚡ Parte 2 — Teste de Performance Assíncrona

Arquivos:

api_pagamentos.py
test_performance.py
✔ O que foi feito:
Teste assíncrono com pytest-asyncio
Uso de httpx.AsyncClient
Execução sem rede com ASGITransport
Simulação de múltiplas requisições simultâneas
📊 Cenários testados:
5 requisições simultâneas
20 requisições simultâneas
50 requisições simultâneas
🎯 Objetivo:

Garantir que o endpoint é não bloqueante.

Mesmo com alta concorrência, o tempo total deve permanecer abaixo de 3.5 segundos, provando execução paralela eficiente.

🧠 Parte 3 — Boas Práticas

Arquivo:

.gitignore
✔ Configurado para ignorar:
Cache do Python (__pycache__)
Cache do Pytest (.pytest_cache)
Ambientes virtuais (venv)
Arquivos do sistema e IDE
▶️ Como executar o projeto
1. Criar ambiente virtual
python -m venv venv
Ativar:

Windows

venv\Scripts\activate

Linux / Mac

source venv/bin/activate
2. Instalar dependências
pip install pytest pytest-asyncio httpx tavern fastapi uvicorn
3. Executar os testes

Todos os testes:

pytest -v -s

Apenas Tavern:

pytest test_fluxo_todos.tavern.yaml -v -s

Apenas performance:

pytest test_performance.py -v -s
💡 Conceitos aplicados
Testes de contrato de API
Testes declarativos com YAML
Parametrização de testes
Testes assíncronos com asyncio
Concorrência e paralelismo
Execução de testes sem rede (ASGITransport)
🔥 Diferencial técnico

O teste de performance valida que a API é verdadeiramente assíncrona:

Utiliza async/await
Executa múltiplas requisições simultaneamente
Evita bloqueios (como time.sleep)

Caso a implementação fosse síncrona, o tempo de execução aumentaria proporcionalmente ao número de requisições — o que não ocorre neste projeto.

📌 Autor

Desenvolvido por Ana Beatriz Silva Santos 💻
