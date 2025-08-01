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

Define o modelo `UserActivity`, responsável por armazenar informações agregadas de atividade do usuário, como número de cursos iniciados, vídeos assistidos e visitas ao sistema.

### `user_course_activity.py`

Define o modelo `UserCourseActivity`, que relaciona usuários e cursos. É responsável por registrar informações detalhadas do progresso de um usuário em um curso específico.

---

## Scripts (`api_integration/scripts`)

### `udemy.py`

Contém funções que iniciam o processo de atualização de atividades dos usuários a partir da API da Udemy. Utiliza o modelo `UdemyAPI` para identificar quais clientes devem ser atualizados e delega a lógica principal à função `create_users_course_activities`, localizada nos utilitários.

---

## Serializers (`api_integration/serializers`)

Os serializers seguem um padrão comum. Cada arquivo define um `ModelSerializer` que expõe todos os campos de seu respectivo modelo, utilizando `fields = "__all__"`. Esses arquivos existem para permitir a serialização/deserialização automática dos modelos:

* `udemy_api.py`
* `user_activity.py`
* `user_course_activity.py`

---

## Utils (`api_integration/utils`)

### `cloud_tasks.py`

Implementa integração com o Google Cloud Tasks para enviar tarefas HTTP assinadas com OIDC para outras partes da infraestrutura, geralmente endpoints internos.

### `custom_authentication.py`

Define o middleware de autenticação personalizada `CustomJWTAuthentication`, que valida tokens JWT emitidos pelo Google (via OAuth) e autentica os usuários no backend com base nesses tokens.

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

### `download_report.py`

Define o endpoint `download_report`, usado para gerar e retornar um relatório PDF com as atividades de usuários de uma conta Udemy. Permite filtro por datas (`start_date`, `end_date`) e faz verificação de permissões entre usuários internos e externos.

### `upload_logo.py`

Contém a `UploadLogoView`, responsável por receber um arquivo de imagem (logo) via `POST`, armazená-lo no Google Cloud Storage e salvar a URL pública no objeto `UdemyAPI` correspondente.

### `remove_logo.py`

Define a `RemoveLogoView`, que remove um logo previamente armazenado no Google Cloud Storage e limpa o campo `logo_url` da conta. O endpoint exige autenticação.

### `udemy_api.py`

Contém a `UdemyAPIViewSet`, que permite listar e atualizar configurações de uma conta Udemy através da API. Também implementa os seguintes endpoints auxiliares:

* `check_on_pull`: verifica se a sincronização está ativa (`on_pull`).
* `manual_udemy_update`: força uma atualização manual dos dados de usuários.
* `udemy_update`: endpoint público usado por tarefas assíncronas para iniciar uma atualização de dados.
* `udemy_update_task`: lógica real usada para buscar dados da API da Udemy e atualizar o banco.

### `user_activity.py`

Define a `UserActivityViewSet`, responsável por exibir e editar os dados agregados de atividade dos usuários em uma conta. Permite filtragem por `client_id`.

### `user_course_activity.py`

Contém a `UserCourseActivityViewSet`, que permite acesso e modificação das atividades de usuários por curso. Também inclui o endpoint `download_certificates`, que gera certificados em PDF com base nas atividades e retorna um arquivo único ou um ZIP, dependendo da quantidade de certificados solicitados.

---

## PDF e Geração de Relatórios (`api_integration/pdf_generator.py`, `api_integration/report_generator.py`)

O sistema possui dois componentes principais dedicados à geração de arquivos PDF com base nas atividades dos usuários:

### `pdf_generator.py`

Responsável por gerar os certificados personalizados para cada usuário com base no progresso registrado em cursos da Udemy. Utiliza as bibliotecas ReportLab e PyPDF2 para:

* Sobrepor textos em um template de fundo (`background.pdf`);
* Inserir informações como nome do usuário, nome do curso, carga horária e período de realização;
* Adicionar uma segunda página com os tópicos aprendidos (quando disponíveis via API da Udemy).

A função principal, `generate_certificate_pdf`, recebe um `UserCourseActivity` e um objeto `UdemyAPI`, busca os detalhes do curso via API e retorna o arquivo PDF resultante.

### `report_generator.py`

Responsável por gerar o relatório interno consolidado com dados de atividades dos usuários. O relatório geralmente é retornado via endpoint (`download_report`) e contém dados como cursos mais assistidos, tempos totais e comparações entre usuários.

---

## Configurações do Projeto (`project/`)

A pasta `project/` contém os arquivos de configuração do projeto Django, como `settings.py`, `urls.py`, `asgi.py` e `wsgi.py`. Não é necessário modificá-los diretamente na maioria dos casos, a não ser que você esteja alterando configurações globais como autenticação, variáveis de ambiente ou middlewares.

---

## Users (`users/`)

O app `users` é responsável pelo gerenciamento completo de autenticação, perfil e integração com a API da Udemy. Ele substitui o modelo de usuário padrão do Django por um modelo customizado e lida com fluxos de registro, login (incluindo com token), confirmação de e-mail, redefinição de senha e associação com credenciais da Udemy.

### `models.py`

Contém dois modelos principais:

* `CustomUser`: substitui o modelo nativo de usuário do Django. Inclui campos adicionais como `company`, `location`, `phone`, `language` e um relacionamento com a tabela `UdemyAPI`. O campo `email` é utilizado como identificador (`USERNAME_FIELD`).
* `LoginActivity`: registra os logins realizados por usuários, armazenando o `timestamp` e o usuário correspondente.

Também inclui um sinal (`post_save`) que envia automaticamente um e-mail de confirmação ao criar um novo usuário.

### `admin.py`

Configura a visualização e criação de usuários personalizados no painel administrativo do Django, utilizando os formulários `CustomUserCreationForm` e `CustomUserChangeForm`.

### `serializers.py`

Contém os serializers usados nos endpoints da API:

* `UserSignUpSerializer`: registro de novo usuário.
* `UserProfileUpdateSerializer`: edição de dados (exceto e-mail).
* `UserDetailsSerializer`: retorna os dados do usuário logado, incluindo integração com Udemy.
* `ChangePasswordSerializer` e `ResetPasswordEmailSerializer`: para redefinição de senha.
* `UpdateUserUdemyAPISerializer`: cria ou vincula uma instância `UdemyAPI` ao usuário atual.

### `views.py`

Define os endpoints de autenticação e gerenciamento de conta:

* `sign_up`: cria novo usuário.
* `sign_in`: login com e-mail e senha.
* `sign_in_with_token`: login persistente via token JWT.
* `unlock_session`: validação de senha para operações sensíveis.
* `user_detail`: consulta e edição dos dados do usuário logado.
* `change_password`: troca de senha com confirmação.
* `update_user_udemy_api`: vincula uma nova `UdemyAPI` ao usuário.
* `activate`: confirmação de e-mail via token.

### `signals.py`

Contém dois sinais principais:

* `post_save` em `CustomUser`: envia e-mail de confirmação após registro.
* `reset_password_token_created` (do pacote `django-rest-passwordreset`): envia e-mail com link de redefinição de senha.

Os e-mails utilizam templates HTML e texto simples localizados em `templates/email/`, como `email_confirmation.html` e `password_reset_email.html`.
