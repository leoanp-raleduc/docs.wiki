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

