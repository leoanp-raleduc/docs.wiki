# Documentação do Backend

## Visão Geral
Este documento descreve os principais componentes do backend do projeto, com foco em como cada arquivo contribui para o funcionamento geral da integração com a API da Udemy e o gerenciamento de usuários e relatórios. A maior parte da lógica se encontra dentro do app `api_integration`, que é responsável pela comunicação com a Udemy, cálculos, atualizações de dados e geração de relatórios. O app `users` lida com a autenticação dos usuários.

## Estrutura Geral

```plaintext
project/
├── api_integration/   # Integrações com APIs externas e lógica de domínio
├── users/             # Gerenciamento de usuários internos
├── project/           # Configurações globais (ASGI, settings, urls)
```
---

## Models (`api_integration/models`)

### `udemy_api.py`

Define o modelo `UdemyAPI`, que armazena as credenciais e informações do cliente para autenticação com a API da Udemy. Também mantém dados auxiliares como datas de execução e número total de licenças disponíveis.

### `user_activity.py`

Define o modelo `UserActivity`, responsável por armazenar informações agregadas de atividade do usuário, como número de cursos iniciados, vídeos assistidos, e visitas ao sistema.

### `user_course_activity.py`

Define o modelo `UserCourseActivity`, que relaciona usuários e cursos. É responsável por registrar informações detalhadas do progresso de um usuário em um curso específico.

---

## Scripts (`api_integration/scripts`)

### `udemy.py`

Contém funções que iniciam o processo de atualização de atividades dos usuários a partir da API da Udemy. Utiliza o modelo `UdemyAPI` para identificar quais clientes devem ser atualizados e delega a lógica principal à função `create_users_course_activities`, localizada nos utilitários.

---

## Serializers (`api_integration/serializers`)

Os serializers seguem um padrão comum. Cada arquivo define um `ModelSerializer` que simplesmente expõe todos os campos de seu respectivo modelo, utilizando `fields = "__all__"`. Esses arquivos existem para permitir a serialização/deserialização automática dos modelos:

* `udemy_api.py`
* `user_activity.py`
* `user_course_activity.py`

---

## Utils (`api_integration/utils`)

### `cloud_tasks.py`

Implementa integração com o Google Cloud Tasks para enviar tarefas HTTP assinadas com OIDC para outras partes da infraestrutura, geralmente endpoints internos.

### `custom_authentication.py`

Define o middleware de autenticação personalizada `CustomJWTAuthentication` que valida tokens JWT emitidos pelo Google (via OAuth) e autentica os usuários no backend com base nesses tokens.

### `udemy.py`

Contém a maior parte da lógica de integração com a API da Udemy. É responsável por:

* Obter dados de atividades dos usuários e dos cursos.
* Validar as credenciais fornecidas.
* Paginar os dados recebidos e persistir no banco de dados (`UserActivity` e `UserCourseActivity`).

A função principal é `get_user_course_activity`, que executa múltiplas chamadas à API da Udemy, salva os dados localmente e registra logs sobre o progresso. Funções auxiliares incluem:

* `create_users_course_activities`
* `check_udemy_credentials`
* `get_course_details`
* `save_users_course_activities_data`
* `save_user_activity_data`

Essas funções manipulam os dados crus recebidos da Udemy, filtram e os armazenam nos modelos apropriados.

---

## Views (`api_integration/views`)

Os arquivos nesta pasta definem os endpoints e lógicas de controle da API REST da integração Udemy. Eles lidam com autenticação, retorno de dados, geração de certificados e relatórios, envio de tarefas para fila e upload de arquivos.

### `views/download_report.py`

Define o endpoint `download_report`, usado para gerar e retornar um relatório PDF com as atividades de usuários de uma conta Udemy. Permite filtro por datas (`start_date`, `end_date`) e faz verificação de permissões entre usuários internos e externos.

### `views/upload_logo.py`

Contém a `UploadLogoView`, responsável por receber um arquivo de imagem (logo) via `POST`, armazená-lo no Google Cloud Storage e salvar a URL pública no objeto `UdemyAPI` correspondente.

### `views/remove_logo.py`

Define a `RemoveLogoView`, que remove um logo previamente armazenado no Google Cloud Storage e limpa o campo `logo_url` da conta. O endpoint exige autenticação.

### `views/udemy_api.py`

Contém a `UdemyAPIViewSet`, que permite listar e atualizar configurações de uma conta Udemy através da API. Também implementa os seguintes endpoints auxiliares:

* `check_on_pull`: verifica se a sincronização está ativa (`on_pull`).
* `manual_udemy_update`: força uma atualização manual dos dados de usuários.
* `udemy_update`: endpoint público usado por tarefas assíncronas para iniciar uma atualização de dados.
* `udemy_update_task`: lógica real usada para buscar dados da API da Udemy e atualizar o banco.

### `views/user_activity.py`

Define a `UserActivityViewSet`, responsável por exibir e editar os dados agregados de atividade dos usuários em uma conta. Permite filtragem por `client_id`.

### `views/user_course_activity.py`

Contém a `UserCourseActivityViewSet`, que permite acesso e modificação das atividades de usuários por curso. Também inclui o endpoint `download_certificates`, que gera certificados em PDF com base nas atividades e retorna um arquivo único ou um ZIP, dependendo da quantidade de certificados solicitados.
