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
