


## Setup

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

   - Configure os arquivos de ambiente:
     - Para ambiente de desenvolvimento (`src/environments/environment.ts`):
       ```typescript
       export const environment = {
           production: false,
           apiUrl: 'http://172.16.32.120:8000',
           recaptcha: {
               siteKey: '6Lf-kNMpAAAAAKizwxmjv29k3EYO_RCoakBIJgVx',
           },
       };
       ```
     - Para ambiente de produção (`src/environments/environment.prod.ts`):
       ```typescript
       export const environment = {
           production: true,
           apiUrl: 'https://sgr-qnbs3y4hbq-uc.a.run.app'
       };
       ```


### Configuração

- **Variáveis de Ambiente:**
  Defina as variáveis de ambiente necessárias conforme especificado em `project/settings.py` ou no arquivo `.env`.

  - `DJANGO_SECRET_KEY`: Sua chave secreta do Django para a aplicação.
  - `UDEMY_API_KEY`: Chave de API para acessar dados da Udemy.
  - `DATABASE_URL`: URL do banco de dados de produção, se diferente do SQLite.
### Arquivos Privados

Alguns arquivos essenciais para o funcionamento da aplicação não estão no repositório público, pois contêm informações sensíveis. Esses arquivos devem ser obtidos através de um repositório privado ou uma pasta segura no Google Drive. Abaixo estão os arquivos privados, sua função e onde devem ser colocados:

- **.env.dev / .env**: Contém configurações do ambiente de desenvolvimento e produção, como credenciais do banco de dados e chaves de API. Deve ser colocado na raiz do projeto.
- **creds.json**: Arquivo de credenciais do Google Cloud para autenticação do serviço. Deve ser armazenado na raiz do backend.
- **entrypoint.dev.sh**: Script usado para inicializar o ambiente de desenvolvimento no Docker. Deve estar na raiz do backend.

**Acesso aos Arquivos Privados:**

Esses arquivos estão disponíveis em uma pasta privada do Google Drive. Para acessá-los, solicite permissão ao administrador do projeto. O link da pasta privada será compartilhado separadamente.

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

