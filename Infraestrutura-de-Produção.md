Este projeto está implantado na **Google Cloud Platform**, com separação entre o backend (Django) e o frontend (Angular).

## Backend (Django)

* Hospedado no **Google Cloud Run** como container Docker personalizado
* Configurações sensíveis gerenciadas pelo **Google Secret Manager** (segredo: `django_app_settings`)
* Banco de dados **PostgreSQL** usando **Cloud SQL**, acessado via `DATABASE_URL` ou Cloud SQL Auth Proxy
* Autenticação com JWT via `SimpleJWT`
* Armazenamento de arquivos (mídia e estáticos) no **Google Cloud Storage**
* Serviço de email integrado com **Postmark**
* Credenciais gerenciadas via **Application Default Credentials** vinculadas à conta de serviço do Cloud Run

## Frontend (Angular)

* Hospedado no **Firebase Hosting**
* Domínio de produção: [https://sgr.raleduc.com.br/](https://sgr.raleduc.com.br)
* Build e deploy com os comandos:

  ```bash
  npm install -g firebase-tools
  firebase login
  ng build
  firebase deploy
  ```
* Também é possível realizar o deploy e acompanhar o status pelo painel online do Firebase

## Integração geral

* O frontend se comunica com o backend via chamadas HTTP autenticadas com JWT
* O backend está configurado para aceitar requisições CORS vindas do domínio de produção do frontend
* Os serviços da Google Cloud utilizados (como Storage e Secret Manager) funcionam com permissões atribuídas automaticamente ao serviço do Cloud Run

## Atualização do ambiente de produção

1. Atualize o código do backend e gere nova imagem Docker
2. Faça o push para o Container Registry e execute `gcloud run deploy`
3. Verifique se os segredos no Secret Manager estão atualizados
4. Para o frontend, execute `firebase deploy` ou use o painel do Firebase Hosting

Logs e diagnósticos podem ser acessados diretamente nos consoles do Cloud Run (para o backend) e Firebase (para o frontend).