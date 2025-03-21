## Setup

Esta seção irá guiá-lo através do processo de configuração da aplicação localmente para fins de desenvolvimento, teste e implantação.

---

### 📦 Pré-requisitos

Antes de começar, certifique-se de ter os seguintes softwares instalados em sua máquina:

- **Python 3.8+**: Necessário para executar o backend Django.
- **Node.js 14+**: Necessário para o desenvolvimento Angular.
- **npm 6+**: Usado para gerenciar pacotes JavaScript.
- **Docker + Docker Compose**: Para conteinerização e orquestração de ambientes.
- **Git**: Para clonar o repositório.
- **Firebase CLI**: Para implantar o frontend no Firebase Hosting.

Instale o Firebase CLI globalmente:

```bash
npm install -g firebase-tools
```


⸻

📁 Clonando o Repositório

git clone https://github.com/your-repo/project.git
cd project



⸻

⚙️ Configuração do Ambiente

Alguns arquivos de configuração não devem ser incluídos no repositório por questões de segurança. Siga os passos abaixo para configurar esses arquivos:
	1.	Arquivo .env.dev (para desenvolvimento local):
Crie um arquivo .env.dev na raiz do projeto com base no conteúdo abaixo:

DEBUG=1
SECRET_KEY=your-secret-key
DJANGO_ALLOWED_HOSTS="*"
SQL_ENGINE=django.db.backends.postgresql
SQL_DATABASE=raleduc
SQL_USER=raleduc
SQL_PASSWORD=your-db-password
SQL_HOST=raleduc-db
SQL_PORT=5432
DATABASE=postgres

ADMIN_USERNAME=admin
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=password
ADMIN_CLIENT_ID=your-client-id
ADMIN_CLIENT_SECRET=your-client-secret
ADMIN_ACCOUNT_ID=your-account-id
ADMIN_ACCOUNT_NAME=your-account-name

POSTMARK_API_KEY=your-postmark-api-key
FRONTEND_DOMAIN=http://localhost:4200

PYTHON_ENV=dev
PORT=8000
GS_BUCKET_NAME=sgr-storage
USE_CLOUD_SQL_AUTH_PROXY=False
GOOGLE_CLOUD_PROJECT=sistema-raleduc
QUEUE_REGION=us-central1
QUEUE_ID=udemy-update
SERVICE_ACCOUNT_EMAIL=svc-app-dev@sistema-raleduc.iam.gserviceaccount.com
BACKEND_DOMAIN=http://localhost:8000

	Importante: Este arquivo não deve ser versionado. Adicione .env.dev ao .gitignore.

	2.	Arquivo creds.json (Service Account - Google Cloud):
Solicite esse arquivo ao responsável pelo projeto ou gere via console do Google Cloud (IAM > Service Accounts > Keys). Salve como creds.json na raiz do projeto.
Também adicione creds.json ao .gitignore.

⸻

🐍 Configuração do Backend (Django)
	1.	Crie e ative o ambiente virtual:

python -m venv venv
source venv/bin/activate  # No Windows use `venv\Scripts\activate`


	2.	Instale as dependências:

pip install -r requirements.txt


	3.	Aplique as migrações do banco de dados:

python manage.py migrate


	4.	Um superusuário será criado automaticamente na primeira execução via script entrypoint.dev.sh (usando as variáveis do .env.dev).

⸻

🌐 Configuração do Frontend (Angular)
	1.	Navegue até o diretório Angular:

cd angular


	2.	Instale as dependências:

npm install


	3.	Configure o arquivo environment.ts em angular/src/environments/:

export const environment = {
  production: false,
  apiUrl: 'http://localhost:8000', // ou use a URL da nuvem
  recaptcha: {
    siteKey: 'sua-site-key',
  },
};

⚠️ Não versionar chaves sensíveis, como siteKey, em produção. Use variáveis de ambiente ou Firebase Config se necessário.

⸻

🔄 Executando a Aplicação

Backend (Django)

source venv/bin/activate
python manage.py runserver

A aplicação estará disponível em: http://localhost:8000

Frontend (Angular)

Em outro terminal:

cd angular
ng serve

A aplicação estará disponível em: http://localhost:4200

⸻

🚀 Deploy Frontend no Firebase
	1.	Faça login:

firebase login


	2.	Compile o projeto Angular:

ng build


	3.	Inicialize o Firebase no projeto (se ainda não foi feito):

firebase init

	•	Selecione Hosting
	•	Use dist/angular como diretório de build

	4.	Faça o deploy:

firebase deploy



⸻

🔐 Segurança e Boas Práticas
	•	Nunca comite arquivos .env, creds.json ou outros que contenham senhas, tokens, chaves de API.
	•	Use sempre um arquivo .gitignore adequado.
	•	Para produção, armazene essas variáveis usando um gerenciador de segredos (ex: Google Secret Manager).

⸻

🐳 Docker (Opcional)

Você pode usar Docker para rodar o projeto completo em containers. Um exemplo básico com docker-compose será incluído em breve.

⸻

