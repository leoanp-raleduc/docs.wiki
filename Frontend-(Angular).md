# Visão Geral do Frontend

O frontend desta aplicação é baseado no **Fuse Angular Theme**, um template Angular abrangente e altamente personalizável. O Fuse fornece uma infraestrutura robusta para o desenvolvimento de aplicações, combinando **Angular**, **Angular Material** e **TailwindCSS** para criação de interfaces modernas e responsivas.

Para uma visão detalhada dos recursos, layouts e componentes do Fuse, consulte a documentação oficial: [Documentação do Fuse](https://angular-material.fusetheme.com/docs/guides). 

Embora esta aplicação utilize o Fuse como base, algumas páginas e funcionalidades foram personalizadas para atender às necessidades específicas do projeto. Esta documentação se concentra nessas personalizações e na integração com o backend. Para informações sobre os elementos padrões do Fuse, recomenda-se a consulta direta à sua documentação oficial.

## Estrutura de Diretórios

A estrutura de diretórios do Fuse pode parecer extensa devido ao seu design modular e flexível. Abaixo, destacamos a organização geral do projeto, com ênfase nas partes mais relevantes:

```plaintext
├── angular
│   ├── dist
│   ├── node_modules
│   └── src
│       ├── app
│       │   ├── core   # Módulos essenciais da aplicação
│       │   ├── layout
│       │   ├── mock-api
│       │   └── modules   # Módulos específicos da aplicação
│       ├── assets
│       ├── data
│       ├── environments
│       └── @fuse
```

## Como Navegar na Documentação

Esta página oferece uma visão geral do frontend da aplicação, mas para uma compreensão mais detalhada das funcionalidades e implementações específicas, consulte as seções dedicadas:

- **[Módulos Core](https://github.com/leoanp-raleduc/docs/wiki/core):** Explora os componentes essenciais da aplicação, como autenticação, serviços de usuário, navegação e integração de APIs. Aqui você encontra detalhes sobre arquivos como `auth.service.ts`, `user.service.ts` e `udemyApi.service.ts`.
  
- **[Módulos Específicos](https://github.com/leoanp-raleduc/docs/wiki/modules):** Documenta os módulos personalizados desenvolvidos para a aplicação, incluindo a interface administrativa, gestão de usuários e configurações. Explica a funcionalidade de arquivos como `dashboard.component.ts`, `settings.component.ts` e `account-config.component.ts`.

Se precisar de ajuda com um componente específico, consulte essas páginas para uma análise mais detalhada de cada funcionalidade. A compreensão da estrutura do Fuse e das personalizações feitas facilitará a manutenção e expansão da aplicação.

