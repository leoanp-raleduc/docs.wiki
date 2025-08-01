## Setup

Esta seção descreve o processo necessário para configurar e executar o ambiente de desenvolvimento local da aplicação. Toda a aplicação (frontend, backend e banco de dados) é containerizada usando Docker, o que simplifica o processo de inicialização, evitando instalações manuais de dependências.

### Pré-requisitos

Certifique-se de ter os seguintes softwares instalados em sua máquina:

- **Docker**: Necessário para executar os containers da aplicação.
- **Docker Compose**: Geralmente incluído na instalação do Docker Desktop.
- **Git**: Usado para clonar o repositório.

### Instalação

Siga os passos abaixo para configurar o ambiente local:

1. **Clone o repositório:**

   ```bash
   git clone https://github.com/raleduc/sgr
   cd sgr
   ```

2. **Adicione os arquivos privados necessários:**

   Os seguintes arquivos são essenciais para a execução local e não estão versionados no repositório público. Eles devem ser obtidos via pasta privada do Google Drive ou fornecidos por um administrador do projeto.

   | Arquivo             | Localização | Descrição                                                                  |
   | ------------------- | ----------- | -------------------------------------------------------------------------- |
   | `.env.dev`          | `project/`  | Variáveis de ambiente para o backend (Django).                             |
   | `creds.json`        | `project/`  | Credenciais do Google Cloud para autenticação do Cloud SQL Proxy.          |
   | `entrypoint.dev.sh` | `project/`  | Script usado no processo de inicialização do container em desenvolvimento. |

3. **Inicie os containers:**

   Com os arquivos corretamente posicionados, execute o seguinte comando:

   ```bash
   docker compose up -d
   ```

   Isso irá criar e iniciar os seguintes serviços:

   * **raleduc-db**: Banco de dados PostgreSQL.
   * **raleduc-backend**: Backend Django utilizando Gunicorn com suporte a ASGI.
   * **raleduc-frontend**: Frontend Angular, servido via `ng serve` com hot reload.
   * **cloudsqlproxy**: Proxy de conexão com o banco de dados do Google Cloud (opcional para produção).

---

### Executando a Aplicação

Após a inicialização dos containers, os serviços estarão disponíveis nos seguintes endereços:

* **Frontend Angular:** `http://localhost:4200`
* **Backend Django:** `http://localhost:8000`
* **Admin Django:** `http://localhost:8000/admin`

Para acessar a interface administrativa, é necessário criar um superusuário:

```bash
docker exec -it raleduc-backend python manage.py createsuperuser
```

---

### Observações

* O container `raleduc-frontend` usa bind mount com o diretório `angular/src`, permitindo hot reload durante o desenvolvimento.
* O backend Django está configurado com Gunicorn e Uvicorn Worker para compatibilidade com ASGI.
* O banco de dados local é isolado por volume (`postgres_data`) e exposto na porta `2345` localmente.
* O serviço `cloudsqlproxy` é necessário apenas para ambientes que exigem conexão com bancos gerenciados no Google Cloud. Para desenvolvimento local, o container `raleduc-db` é suficiente.

---

Com esses passos, o ambiente de desenvolvimento estará funcional e pronto para uso.
