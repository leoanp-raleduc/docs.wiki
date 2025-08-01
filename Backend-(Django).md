
# Documentação do Backend

## Visão Geral

Este backend é uma aplicação Django estruturada para centralizar integrações com a API da Udemy, expor endpoints para um frontend Angular, processar dados de usuários e cursos, além de gerar relatórios em PDF sob demanda.

Ele está dividido em apps com responsabilidades bem definidas, com destaque para `api_integration` e `users`, que concentram a maior parte da lógica de negócio e integrações externas.

A seguir está a estrutura da documentação separada por domínio funcional e localização no projeto.

---

## Estrutura Geral

```plaintext
project/
├── api_integration/   # Integrações com APIs externas e lógica de domínio
├── users/             # Gerenciamento de usuários internos
├── project/           # Configurações globais (ASGI, settings, urls)
```

⸻

1. API Integration

Este é o núcleo da aplicação, responsável por:
	•	Coleta de dados da Udemy via API
	•	Armazenamento e atualização de dados em banco
	•	Geração de relatórios PDF
	•	Exposição de endpoints para o frontend
	•	Tarefas agendadas e atualizações periódicas

1.1. Udemy API

Responsável por:
	•	Requisições à API da Udemy
	•	Armazenamento de cursos
	•	Atualização de dados
	•	Upload/download de logos personalizados

Arquivos relevantes:
	•	models/udemy_api.py
	•	serializers/udemy_api.py
	•	views/udemy_api.py
	•	scripts/udemy.py

1.2. Atividade de Usuário

Consolida estatísticas de uso dos cursos:

Responsável por:
	•	Registro de acessos a cursos
	•	Cálculo de progresso por usuário
	•	Histórico de uso

Arquivos relevantes:
	•	models/user_activity.py
	•	serializers/user_activity.py
	•	views/user_activity.py

1.3. Atividade por Curso

Complementa os dados acima com uma granularidade por curso.

Arquivos relevantes:
	•	models/user_course_activity.py
	•	serializers/user_course_activity.py
	•	views/user_course_activity.py

1.4. Geração de Relatórios

Responsável pela criação de PDFs com base nas métricas consolidadas.

Arquivos relevantes:
	•	pdf_generator.py
	•	views/reports.py

1.5. Tarefas e Utilitários

Inclui lógica assíncrona, agendamentos e autenticação customizada.

Arquivos relevantes:
	•	utils/cloud_tasks.py
	•	utils/custom_authentication.py
	•	scripts/udemy.py

⸻

2. Usuários

App responsável por autenticação, criação e gerenciamento de usuários internos.

Inclui:
	•	Modelos customizados
	•	Serializers e views
	•	Permissões específicas

Arquivos relevantes:
	•	users/models.py
	•	users/views.py
	•	users/serializers.py

⸻

3. Configuração do Projeto

Arquivos centrais do Django:

project/project/
├── settings.py
├── urls.py
├── asgi.py
├── wsgi.py


⸻

Desenvolvimento Local

Docker

O projeto utiliza Docker para isolamento de serviços:
	•	PostgreSQL: porta 2345
	•	Backend (Gunicorn/Uvicorn): porta 8000
	•	Cloud SQL Proxy: porta 5432 (localhost)

Comando principal:

docker compose up -d


⸻