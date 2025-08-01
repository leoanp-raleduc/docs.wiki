# Documentação do Frontend

## Visão Geral

O frontend desta aplicação é baseado no **Fuse Angular Theme**, um template altamente personalizável que combina **Angular**, **Angular Material** e **TailwindCSS** para criar interfaces modernas e responsivas.

O Fuse possui uma documentação oficial abrangente, que cobre detalhes sobre seus componentes, layouts e convenções:

**Documentação oficial:** [https://angular-material.fusetheme.com/docs/guides](https://angular-material.fusetheme.com/docs/guides)

A documentação a seguir é focada apenas nas customizações, estruturas e integrações específicas do projeto. Para informações mais detalhadas sobre o funcionamento do Fuse, recomenda-se a consulta direta à documentação acima.

---

## Estrutura do Projeto

O diretório principal do frontend é `angular/`, onde está localizada toda a base de código da aplicação Angular.

```plaintext
angular/
├── dist/
├── node_modules/
└── src/
    ├── app/
    │   ├── core/        # Serviços, autenticação, integrações
    │   ├── layout/      # Estrutura de layout base (barra lateral, cabeçalho, etc)
    │   ├── modules/     # Módulos principais da aplicação
    │   └── mock-api/    # Simulações de APIs (utilizado pelo Fuse)
    ├── assets/
    ├── environments/
    └── @fuse/           # Componentes e temas fornecidos pelo Fuse
```

---

## Módulos da Aplicação

A aplicação é dividida em módulos lógicos, localizados em `src/app/modules/`. Cada módulo representa uma área funcional da aplicação e possui seus próprios componentes e rotas.

### Admin

Responsável por funcionalidades administrativas:

* Gerenciamento de contas
* Configurações administrativas
* Permissões de usuários

### Auth

Cuida de toda a autenticação do sistema:

* Login, cadastro e logout
* Recuperação de senha
* Verificação de e-mail
* Termos, políticas e sessão

### Landing

Contém as páginas públicas:

* Página inicial
* Tela de configuração inicial do sistema

### Pages

Módulo com páginas funcionais internas:

* Dashboard com métricas e informações do usuário
* Configurações da conta, segurança e API

---

## Módulos Centrais (`core/`)

O diretório `core/` agrupa serviços reutilizáveis e lógica de negócio da aplicação. Aqui estão abstraídas funcionalidades essenciais que são compartilhadas entre diferentes módulos.

### Autenticação (`auth/`)

* Gerencia a sessão do usuário
* Contém guardas de rota e interceptadores

### Cursos (`course/`)

* Integração com backend e API da Udemy
* Manipula informações sobre cursos e matrículas

### Usuários (`user/`)

* Busca e atualiza perfis de usuário
* Gerencia permissões

### UdemyAPI (`udemy-api/`)

* Responsável por toda comunicação com a API da Udemy
* Permite atualizar os dados sincronizados via `fetchUdemyApi()`
* Disponibiliza o download dos relatórios por conta e período
* Gerencia o upload e remoção de logotipo personalizado por conta
* 

Esses serviços estão organizados por domínio, cada um com seus modelos, tipos e chamadas de API.
---

## Desenvolvimento Local

Para rodar o frontend localmente (via Docker Compose), não é necessário executar comandos manuais. O serviço `raleduc-frontend` é iniciado automaticamente e a aplicação fica acessível em:

**[http://localhost:4200](http://localhost:4200)**

Caso queira rodar fora do Docker (por exemplo, para debugging mais direto):

```bash
cd angular
npm install
ng serve
```

---

## Integração com Backend

O frontend se comunica com a API do backend (rodando em Cloud Run ou localmente) por meio de serviços centralizados em `core/`, especialmente o módulo `auth/` para autenticação e `user/` para perfis e permissões.

O token JWT é armazenado localmente e inserido automaticamente nos headers das requisições via `auth.interceptor.ts`.

A URL base da API é definida nos arquivos de ambiente localizados em:

```
src/environments/
```

---

## Observações Finais

* A documentação do Fuse é a principal referência para entendimento do funcionamento geral da aplicação e de seus componentes visuais.
* Esta documentação cobre apenas os aspectos personalizados da aplicação para auxiliar na manutenção e extensão do projeto.
* Para o deploy em produção e integração com Firebase Hosting, consulte a seção "Deploy / Produção".

---
