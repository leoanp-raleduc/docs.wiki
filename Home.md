# Documentação SGR

## Introdução

### Propósito
O propósito desta aplicação web fullstack é fornecer uma plataforma para gerenciamento de certificados de conclusão de curso para clientes que concluíram cursos na Udemy. A aplicação serve tanto uma parte voltada para o cliente, para gerar e baixar seus certificados, quanto uma parte interna para análises de negócios e tomadas de decisão.

### Visão Geral das Funcionalidades
- **Geração de Certificados:** Gerar automaticamente certificados em PDF para cursos concluídos usando dados da API Udemy.
- **Sincronização de Dados de Curso:** Sincronizar regularmente dados de curso e métricas de conclusão da Udemy.
- **Análise de Negócios:** Utilizar dados de curso e usuário para gerar relatórios e visualizações que auxiliem em decisões estratégicas de negócios.
- **Gerenciamento de Usuários:** Autenticação segura e gerenciamento de usuários para clientes e funcionários internos.
- **Design Responsivo:** Interface frontend moderna e responsiva construída usando Angular e o tema Fuse.

### Tecnologias Utilizadas
- **Backend:** Django
- **Frontend:** Angular com tema Fuse
- **Banco de Dados:** PostgreSQL
- **Integração de API:** API Udemy
- **Implantação:** Docker

### Estrutura do Projeto
O projeto é organizado em duas partes principais:
- **Backend (Django):** Trata da lógica central da aplicação, endpoints da API, processamento de dados e integrações.
- **Frontend (Angular):** Fornece a interface do usuário, construída usando o tema Fuse para uma aparência moderna.

A aplicação é estruturada para permitir fácil manutenção e escalabilidade, garantindo que futuros desenvolvedores possam navegar e entender rapidamente seus componentes.

---

## Começando

Esta seção irá guiá-lo através do processo de configuração da aplicação localmente para fins de desenvolvimento e teste.

### Pré-requisitos

Antes de começar, certifique-se de ter o seguinte software instalado em sua máquina:

- **Python 3.8+**: Necessário para executar o backend Django.
- **Node.js 14+**: Necessário para o desenvolvimento Angular.
- **npm 6+**: Usado para gerenciar pacotes JavaScript.
- **Docker**: Para conteinerização e implantação.
- **Git**: Sistema de controle de versão para clonar o repositório.

### Instalação

Siga estes passos para configurar a aplicação:

1. **Clone o Repositório:**

   ```bash
   git clone https://github.com/your-repo/project.git
   cd project
   ```

2. **Configuração do Backend (Django):**

   - Crie e ative um ambiente virtual:

     ```bash
     python -m venv venv
     source venv/bin/activate  # No Windows use `venv\Scripts\activate`
     ```

   - Instale as dependências do Python:

     ```bash
     pip install -r requirements.txt
     ```

   - Aplique as migrações do banco de dados:

     ```bash
     python manage.py migrate
     ```

   - Crie uma conta de superusuário para a interface de administração do Django:

     ```bash
     python manage.py createsuperuser
     ```

3. **Configuração do Frontend (Angular):**

   - Navegue até o diretório Angular:

     ```bash
     cd angular
     ```

   - Instale as dependências do Node.js:

     ```bash
     npm install
     ```

4. **Configuração de Ambiente:**

   - Copie a configuração de ambiente de exemplo e personalize-a:

     ```bash
     cp project/settings.example.py project/settings.py
     ```

   - Certifique-se de substituir os espaços reservados por valores reais (por exemplo, chaves de API, URL do banco de dados).

### Configuração

- **Variáveis de Ambiente:**
  Defina as variáveis de ambiente necessárias conforme especificado em `project/settings.py` ou no arquivo `.env`.

  - `DJANGO_SECRET_KEY`: Sua chave secreta do Django para a aplicação.
  - `UDEMY_API_KEY`: Chave de API para acessar dados da Udemy.
  - `DATABASE_URL`: URL do banco de dados de produção, se diferente do SQLite.

### Executando a Aplicação

1. **Inicie o Servidor Backend:**

   Certifique-se de que seu ambiente virtual esteja ativado, então execute:

   ```bash
   python manage.py runserver
   ```

   O servidor de desenvolvimento Django começará em `http://127.0.0.1:8000/`.

2. **Inicie o Servidor Frontend:**

   Abra uma nova janela de terminal, navegue até o diretório Angular e execute:

   ```bash
   ng serve
   ```

---

## Implantação

### Configuração do Docker
Instruções sobre como configurar e usar o Docker para a aplicação.

### Variáveis de Ambiente
Liste e explique as variáveis de ambiente necessárias.

### Considerações para Produção
Discuta considerações e configurações para implantar em um ambiente de produção.

### Pipeline CI/CD
Visão geral da configuração do pipeline CI/CD para a aplicação.

---

## Testes

### Testes Unitários
Explique a estratégia de testes unitários e a cobertura.

### Testes de Integração
Discuta os testes de integração e como diferentes partes da aplicação são testadas em conjunto.

---

## Contribuindo

### Código de Conduta
Descreva o comportamento esperado e o código de conduta para colaboradores.

### Diretrizes de Contribuição
Forneça diretrizes sobre como contribuir para o projeto.

---

## Licença
Inclua informações de licenciamento para o projeto.
