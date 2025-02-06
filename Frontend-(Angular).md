## Frontend (Angular)

### Visão Geral da Aplicação

O frontend desta aplicação é construído usando o **Fuse Angular Theme**, um template Angular abrangente e altamente personalizável. A documentação do Fuse pode ser encontrada em [Documentação Fuse](https://angular-material.fusetheme.com/docs/guides). Esta documentação serve como um excelente recurso para entender e utilizar os vários componentes e layouts fornecidos pelo tema.

O Fuse é projetado em torno do Angular, Angular Material e TailwindCSS. Ele fornece:

- **Angular** como o framework principal.
- **Angular Material** para componentes de UI como botões, formulários e abas.
- **TailwindCSS** para estilização baseada em utilitários e configurações de layout.

Para mais detalhes sobre seus recursos, layouts e melhores práticas, consulte os [Guias do Fuse](https://angular-material.fusetheme.com/docs/guides).

### Estrutura de Diretórios

A estrutura de diretórios do Fuse pode parecer extensa e complexa inicialmente devido ao seu design multi-propósito e multi-layout.
Para uma explicação detalhada da estrutura de diretórios, consulte a documentação oficial do Fuse: [Estrutura de Diretórios do Fuse](https://angular-material.fusetheme.com/docs/guides/development/directory-structure).

Abaixo está uma versão simplificada da estrutura de diretórios, enfatizando as partes relevantes para o nosso projeto:

```plaintext
public
src/
@fuse/
app/
  core/
  layout/
  mock-api/
  modules/
    admin/
    auth/
    landing/
  app.component.html
  app.component.scss
  app.component.ts
  app.config.ts
  app.resolvers.ts
  app.routes.ts
styles/
index.html
main.ts
```

#### Notas:
1. **Fuse como um Tema Completo:**  
   O Fuse inclui uma ampla gama de recursos e módulos, muitos dos quais podem não ser usados ativamente nesta aplicação. Embora isso possa parecer inicialmente avassalador, garante flexibilidade para expansões ou integrações futuras.
   
2. **Foco na Personalização:**  
   Esta documentação cobrirá principalmente os aspectos que foram personalizados ou especificamente construídos para esta aplicação. Para todos os outros elementos, consulte a documentação do Fuse.

3. **Curva de Aprendizado:**  
   O Fuse é mais do que um simples template—é um guia estruturado para a construção de aplicações. Passar tempo entendendo a estrutura de diretórios e explorando recursos não utilizados será valioso para tirar o máximo proveito deste tema.

---

### Módulos Principais

O diretório `core` contém serviços essenciais, utilidades e configurações que são compartilhados em toda a aplicação. Abaixo estão os principais módulos e seus propósitos:

#### 1. **Módulo de Autenticação**
O módulo `auth` lida com autenticação e autorização dentro da aplicação. Inclui serviços, interceptores e guardas para gerenciar sessões de usuários, proteger rotas e interagir com o backend para autenticação.

- **Arquivos:**
  - `auth.interceptor.ts`: Intercepta requisições HTTP para adicionar tokens de autenticação.
  - `auth.provider.ts`: Fornece configurações e dependências relacionadas à autenticação.
  - `auth.service.ts`: Gerencia a autenticação do usuário, incluindo login, logout e armazenamento de tokens.
  - `auth.utils.ts`: Funções utilitárias para autenticação, como validação de token.
  - `guards/`: Contém guardas de rota para restringir acesso com base em papéis de usuário e status de autenticação.
    - `auth.guard.ts`: Restringe acesso a usuários autenticados.
    - `noAuth.guard.ts`: Restringe acesso a usuários não autenticados.
    - `staff.guard.ts`: Restringe acesso a usuários com permissões de nível de staff.

#### 2. **Módulo de Cursos**
O módulo `course` gerencia dados e interações relacionados a cursos. Inclui serviços e tipos para buscar, atualizar e exibir informações de cursos.

- **Arquivos:**
  - `course.service.ts`: Lida com chamadas de API para dados de cursos, como busca de detalhes de curso ou inscrição de usuários.
  - `course.types.ts`: Define interfaces e tipos TypeScript para estruturas de dados relacionadas a cursos.

#### 3. **Módulo API Udemy**
O módulo `udemyApi` integra-se com a API Udemy para buscar dados de cursos e outras informações relevantes. Abstrai as interações de API em um serviço reutilizável.

- **Arquivos:**
  - `udemyApi.service.ts`: Gerencia requisições de API para a Udemy, incluindo busca de listas de cursos, detalhes e resultados de pesquisa.
  - `udemyApi.types.ts`: Define interfaces e tipos TypeScript para dados retornados pela API Udemy.

#### 4. **Módulo de Usuário**
O módulo `user` lida com dados e interações relacionadas a usuários. Inclui serviços e tipos para gerenciar perfis de usuários, papéis e permissões.

- **Arquivos:**
  - `user.service.ts`: Gerencia chamadas de API para dados de usuários, como busca de perfis de usuários ou atualização de informações de usuários.
  - `user.types.ts`: Define interfaces e tipos TypeScript para estruturas de dados relacionadas a usuários.

---

## Módulos da Aplicação

O diretório `modules` contém os principais módulos de funcionalidade da aplicação, que representam diferentes seções do frontend. Esses módulos lidam com várias funcionalidades, incluindo administração, autenticação, páginas de aterrissagem e configurações do usuário.

Abaixo está uma visão geral de cada módulo e seus principais componentes.

---

### Módulo Admin
O módulo `admin` é responsável por gerenciar tarefas administrativas dentro da aplicação. Inclui submódulos para configurar contas, gerenciar usuários e outras funções administrativas.

#### **Configuração de Conta**
- **Propósito:** Gerencia as configurações da conta.
- **Arquivos:**
  - `account-config.component.html`: Define a estrutura HTML.
  - `account-config.component.ts`: Implementa a lógica para configuração de conta.
  - `account-config.routes.ts`: Gerencia a navegação e roteamento para este componente.

#### **Exemplo**
- **Propósito:** Um componente de exemplo para funcionalidades administrativas.
- **Arquivos:**
  - `example.component.html`
  - `example.component.ts`
  - `example.routes.ts`

#### **Gestão**
- **Propósito:** Gerencia configurações administrativas e permissões de usuários.
- **Arquivos:**
  - `management.component.html`
  - `management.component.ts`
  - `management.routes.ts`

---

### Módulo Auth
O módulo `auth` é responsável pela autenticação, incluindo login, registro e gerenciamento de senhas.

#### **Confirmação Necessária**
- **Propósito:** Exibe uma mensagem de confirmação quando a verificação do usuário é necessária.
- **Arquivos:**
  - `confirmation-required.component.html`
  - `confirmation-required.component.ts`
  - `confirmation-required.routes.ts`

#### **Confirmação de E-mail**
- **Propósito:** Gerencia a verificação de e-mail após o registro.
- **Arquivos:**
  - `email-confirmation.component.html`
  - `email-confirmation.component.ts`
  - `email-confirmation.routes.ts`

#### **Esqueci a Senha**
- **Propósito:** Fornece uma interface para os usuários redefinirem suas senhas.
- **Arquivos:**
  - `forgot-password.component.html`
  - `forgot-password.component.ts`
  - `forgot-password.routes.ts`

#### **Política**
- **Propósito:** Exibe informações relacionadas às políticas da aplicação.
- **Arquivos:**
  - `politica.component.html`
  - `politica.component.ts`
  - `politica.routes.ts`

#### **Redefinição de Senha**
- **Propósito:** Permite que os usuários redefinam suas senhas.
- **Arquivos:**
  - `reset-password.component.html`
  - `reset-password.component.ts`
  - `reset-password.routes.ts`

#### **Login**
- **Propósito:** Implementa a funcionalidade de login do usuário.
- **Arquivos:**
  - `sign-in.component.html`
  - `sign-in.component.ts`
  - `sign-in.routes.ts`

#### **Logout**
- **Propósito:** Gerencia o logout do usuário.
- **Arquivos:**
  - `sign-out.component.html`
  - `sign-out.component.ts`
  - `sign-out.routes.ts`

#### **Cadastro**
- **Propósito:** Implementa o processo de registro de usuários.
- **Arquivos:**
  - `sign-up.component.html`
  - `sign-up.component.ts`
  - `sign-up.routes.ts`

#### **Termos**
- **Propósito:** Exibe os termos de serviço.
- **Arquivos:**
  - `termos.component.html`
  - `termos.component.ts`
  - `termos.routes.ts`

#### **Desbloquear Sessão**
- **Propósito:** Desbloqueia uma sessão de usuário após inatividade.
- **Arquivos:**
  - `unlock-session.component.html`
  - `unlock-session.component.ts`
  - `unlock-session.routes.ts`

---

### Módulo Landing
O módulo `landing` gerencia as páginas públicas da aplicação.

#### **Home**
- **Propósito:** Exibe a página inicial.
- **Arquivos:**
  - `home.component.html`
  - `home.component.ts`
  - `home.routes.ts`

#### **Configuração Inicial**
- **Propósito:** Guia os usuários pelo processo de configuração inicial.
- **Arquivos:**
  - `setup.component.html`
  - `setup.component.ts`
  - `setup.routes.ts`

---

### Módulo Pages
O módulo `pages` inclui diversas páginas funcionais da aplicação.

#### **Dashboard**
- **Propósito:** Exibe análises chave e informações do usuário.
- **Arquivos:**
  - `dashboard.component.html`
  - `dashboard.component.ts`
  - `dashboard.routes.ts`

#### **Configurações**
O módulo `settings` gerencia preferências do usuário e configurações de conta.

##### **Conta**
- **Propósito:** Gerencia as configurações da conta do usuário.
- **Arquivos:**
  - `account.component.html`
  - `account.component.ts`

##### **API**
- **Propósito:** Gerencia chaves de API e integrações.
- **Arquivos:**
  - `api.component.html`
  - `api.component.ts`

##### **Segurança**
- **Propósito:** Gerencia configurações de segurança, como troca de senha e autenticação em duas etapas (2FA).
- **Arquivos:**
  - `security.component.html`
  - `security.component.ts`

##### **Configurações Gerais**
- **Propósito:** Serve como ponto de entrada para as configurações do usuário.
- **Arquivos:**
  - `settings.component.html`
  - `settings.component.ts`
  - `settings.routes.ts`

---
