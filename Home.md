# Documentação do SGR

![Imagem do SGR](https://github.com/user-attachments/assets/ae1e38b7-b77c-4356-a339-7f5df998a2cf)

Bem-vindo à documentação de desenvolvimento do SGR, o sistema que automatiza a geração de certificados para cursos da Udemy e fornece análises detalhadas do uso da plataforma. Este repositório foi criado para garantir que o desenvolvimento e a manutenção do sistema ocorram de forma clara e organizada.

## Sobre o Projeto

O SGR integra um backend em Django e um frontend em Angular, utilizando Docker para a implantação e PostgreSQL como banco de dados. Ele sincroniza dados diretamente da API da Udemy para gerar certificados em PDF, criar relatórios e fornecer insights para decisões estratégicas.

**Visão Geral das Funcionalidades:**  
- **Geração de Certificados:** Cria automaticamente certificados em PDF para cursos concluídos, utilizando dados da API da Udemy.  
- **Sincronização de Dados de Curso:** Atualiza periodicamente as informações e métricas dos cursos oferecidos.  
- **Análise de Negócios:** Gera relatórios e visualizações com base nos dados, auxiliando na tomada de decisões.  
- **Gerenciamento de Usuários:** Oferece autenticação segura e gerenciamento de usuários internos e externos.  
- **Design Responsivo:** Desenvolvido com Angular e o tema Fuse, proporciona uma experiência moderna e adaptável.

**Tecnologias Utilizadas:**  
- **Backend:** Django  
- **Frontend:** Angular (com tema Fuse)  
- **Banco de Dados:** PostgreSQL  
- **Integração de API:** Udemy  
- **Implantação:** Docker

**Estrutura do Projeto:**  
O SGR está dividido em duas partes principais:  
- **Backend (Django):** Lida com a lógica central, processamento de dados, integrações e endpoints da API.  
- **Frontend (Angular):** Responsável pela interface do usuário e experiência interativa.

Essa separação facilita a manutenção e evolução do sistema, permitindo que novos desenvolvedores compreendam rapidamente seus componentes.

## Navegação na Documentação

Esta wiki foi organizada para facilitar o entendimento e o desenvolvimento contínuo do SGR. Utilize a barra lateral para acessar as seções principais:

- **[Setup](Setup):** Instruções para configurar o ambiente local, incluindo pré-requisitos, instalação, execução e observações úteis.

- **[Frontend (Angular)](Frontend-(Angular))**: Explica a estrutura do frontend, os módulos principais, a integração com o backend e boas práticas de desenvolvimento.

- **[Backend (Django)](Backend-(Django))**: Detalha a estrutura do backend, incluindo models, views, integrações, geração de relatórios e lógica de negócio.

- **[Infraestrutura de Produção](Infraestrutura-de-Produção):** Mostra como o sistema está implantado na nuvem (GCP e Firebase), como tudo se conecta e como realizar atualizações no ambiente de produção.

Explore os tópicos disponíveis na barra lateral para acessar instruções e referências mais detalhadas sobre cada parte do projeto.
