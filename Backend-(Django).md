## Backend (Django)

### Visão Geral da Aplicação

O backend desta aplicação é construído usando Django, um framework web de alto nível em Python que incentiva o desenvolvimento rápido e um design limpo e pragmático. Ele lida com toda a lógica do lado do servidor, incluindo integrações de API, processamento de dados e geração de PDF, garantindo uma operação de backend perfeita para a aplicação.

### Funcionalidade Principal

- **Integração com API Udemy:** O backend sincroniza dados de cursos da Udemy usando sua API, armazenando os dados no banco de dados local para uso na geração de certificados e relatórios.
- **Geração de Certificados:** A aplicação gera certificados em PDF para usuários que concluíram cursos, utilizando o módulo `pdf_generator.py`.
- **Relatórios de Dados:** Utiliza `report_generator.py` para criar relatórios abrangentes com base em atividades de usuários e dados de conclusão de cursos.

### Integração com API Udemy

A integração com a API Udemy é gerenciada principalmente dentro do aplicativo `api_integration`. Isso inclui:
- **Scripts:** O módulo `scripts/udemy.py` gerencia a extração de dados da API Udemy.
- **Modelos:** Definidos em `models/udemy_api.py`, representando a estrutura de dados para armazenamento de informações de cursos e atividades de usuários.
- **Views:** Localizado em `views/udemy_api.py`, expondo endpoints para recuperação e processamento de dados da Udemy.

### Geração de PDF

A geração de certificados é gerenciada pelo módulo `pdf_generator.py`, que constrói e renderiza documentos PDF com base nos dados de usuários e no status de conclusão de cursos. Os PDFs são armazenados no diretório `media` e podem ser baixados pelos usuários através do frontend.

### Relatórios

Relatórios abrangentes de usuários e cursos são gerados usando `report_generator.py`, fornecendo insights sobre taxas de conclusão de cursos e métricas de engajamento de usuários. Os relatórios são acessíveis através da interface administrativa e podem ser usados para decisões estratégicas.

### Modelos de Dados

A aplicação inclui vários modelos-chave:
- **Dados da API Udemy:** Definidos em `models/udemy_api.py`, modelando dados de conclusão de cursos e usuários.
- **Atividade do Usuário:** Capturado em `models/user_activity.py`, acompanhando interações de usuários e progresso em cursos.
- **Atividade de Curso do Usuário:** Detalhado em `models/user_course_activity.py`, mapeando o progresso dos usuários em diferentes cursos.

### Endpoints de API

Os endpoints de API são definidos em `urls.py` e implementados nos respectivos módulos de visualização:
- **Endpoints de Dados Udemy:** Gerenciados por `views/udemy_api.py`, fornecendo acesso a dados de cursos e usuários.
- **Endpoints de Atividade do Usuário:** Gerenciados por `views/user_activity.py` e `views/user_course_activity.py`, expondo dados relevantes às interações de usuários e atividades de cursos.
- **Endpoints de Relatórios:** Incluídos em `views/reports.py`, permitindo que os usuários acessem relatórios gerados.

### Componentes Adicionais

- **Configuração do Admin:** Gerenciado por `admin.py` para administração de modelos de dados.
- **Serializadores:** Localizados em `serializers/`, transformando tipos de dados complexos em JSON e vice-versa.
- **Utilitários:** Funções e classes utilitárias são definidas em `utils/`, incluindo autenticação customizada e gerenciamento de tarefas em nuvem.
- **Testes:** Casos de teste são implementados em `tests.py`, garantindo a robustez e confiabilidade da lógica do backend.

---