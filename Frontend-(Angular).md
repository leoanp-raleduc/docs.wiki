
## Frontend (Angular)

Este projeto utiliza o [Fuse Angular Template](https://angular-material.fusetheme.com/) como base para o desenvolvimento do frontend. O Fuse oferece uma estrutura moderna, baseada em Angular, Angular Material e TailwindCSS, com suporte a layouts dinâmicos, componentes prontos e boas práticas de escalabilidade.

A aplicação foi desenvolvida com foco em modularidade e integração com backend Django. Embora mantenha grande parte da estrutura do Fuse, diversos módulos e componentes foram personalizados ou criados do zero para atender às necessidades do projeto.

---

### Stack e Tecnologias

- **Angular 17+**
- **Angular Material**
- **TailwindCSS**
- **RxJS / Observables**
- **Fuse Angular Template** (Licenciado)
- **Docker** para ambiente local

---

### Organização do Projeto

A pasta principal do frontend está localizada em:

```plaintext
/angular
├── dist/               # Build de produção
├── node_modules/
└── src/
    ├── @fuse/          # Biblioteca Fuse (estilização, layouts, componentes base)
    ├── app/
    │   ├── core/       # Serviços compartilhados, autenticação, usuários, API
    │   ├── layout/     # Componentes de layout padrão (navbar, sidenav, footer)
    │   ├── mock-api/   # Dados mockados para desenvolvimento
    │   └── modules/    # Módulos funcionais da aplicação (admin, auth, landing etc.)
    ├── assets/
    ├── data/
    ├── environments/
    └── index.html
```

---

### Estrutura Modular

O frontend é dividido em módulos independentes dentro de src/app/modules, cada um responsável por uma área específica da aplicação:

Módulo	Função Principal
admin/	Gestão de usuários, contas e permissões
auth/	Login, cadastro, redefinição de senha
landing/	Páginas públicas como Home e Onboarding
pages/	Dashboard, configurações e páginas logadas

Estes módulos seguem o padrão Angular de lazy loading, com rotas definidas por contexto.

---

### Módulo Core

O diretório core/ concentra os serviços e funcionalidades globais da aplicação:
	•	auth/: Interceptores, guards, login/logout, token JWT
	•	user/: Serviços e tipos relacionados ao usuário logado
	•	course/: Lógica de cursos, integração com backend
	•	udemy-api/: Serviço de integração com a API da Udemy
	•	config/: Configurações gerais, helpers e tokens de ambiente

Todos os serviços são injetáveis via providedIn: 'root' e seguem arquitetura reativa usando BehaviorSubject e Observables.

---

### Estilização

O projeto utiliza uma combinação de Angular Material (para componentes) e TailwindCSS (para utilitários e layout). Essa abordagem oferece flexibilidade e controle visual sem depender de estilos pesados ou complexos.

A estrutura visual e responsiva da aplicação é gerenciada pelo sistema de layout do Fuse.

---

### Autenticação e Rotas

A aplicação implementa autenticação via JWT, armazenando os tokens em localStorage. As rotas protegidas são controladas por guards, como:
	•	AuthGuard: Bloqueia acesso a usuários não logados
	•	NoAuthGuard: Impede usuários logados de acessar rotas públicas
	•	StaffGuard: Restringe rotas a usuários com papel administrativo

Os arquivos de rotas estão nos próprios módulos (*.routes.ts).

---

### Desenvolvimento e Build

Para rodar o frontend localmente (via Docker Compose), não é necessário executar comandos manuais. O serviço raleduc-frontend já expõe a aplicação em http://localhost:4200.

Caso precise rodar fora do Docker:

cd angular
npm install
npm start

Para build de produção:

npm run build


---

### Integração com Backend

A comunicação com o backend Django é feita via HTTP usando HttpClient, com base na URL definida nos arquivos de ambiente:
	•	src/environments/environment.ts (desenvolvimento)
	•	src/environments/environment.prod.ts (produção)

As chamadas de API são centralizadas em serviços dentro de core/.

---

### Considerações Finais
	•	O uso do Fuse facilita a prototipação e expansão da UI, mas o foco desta aplicação está nas funcionalidades personalizadas implementadas nos módulos.
	•	O código é modular e segue boas práticas de separação de responsabilidades.
	•	O estilo do código e convenções seguem majoritariamente o padrão do Fuse, com algumas adaptações feitas para atender requisitos específicos do projeto.

Para alterações estruturais ou entendimento mais profundo do Fuse, recomenda-se leitura direta da documentação oficial do Fuse.

---