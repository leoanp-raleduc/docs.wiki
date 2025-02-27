# Documentação do SGR

![Imagem do SGR](https://github.com/user-attachments/assets/ae1e38b7-b77c-4356-a339-7f5df998a2cf)

Bem-vindo à documentação de desenvolvimento do SGR, o sistema que automatiza a geração de certificados para cursos da Udemy e fornece análises detalhadas do uso da plataforma. Este repositório foi criado para garantir que o desenvolvimento e a manutenção do sistema continuem de forma clara e organizada.

## Sobre o Projeto

O SGR integra um backend em Django e um frontend em Angular, utilizando Docker para a implantação e PostgreSQL como banco de dados. Ele sincroniza dados diretamente da API da Udemy para gerar certificados em PDF, gerar relatórios e fornecer insights para decisões estratégicas.

**Visão Geral das Funcionalidades:**  
- **Geração de Certificados:** Cria automaticamente certificados em PDF para os cursos concluídos, utilizando os dados da API da Udemy.  
- **Sincronização de Dados de Curso:** Atualiza periodicamente as informações e métricas dos cursos oferecidos pela Udemy.  
- **Análise de Negócios:** Utiliza os dados de cursos e usuários para gerar relatórios e visualizações que auxiliem nas decisões estratégicas.  
- **Gerenciamento de Usuários:** Oferece autenticação segura e gerenciamento dos usuários, tanto para clientes quanto para a equipe interna.  
- **Design Responsivo:** Desenvolvida com Angular e o tema Fuse, a interface proporciona uma experiência moderna e adaptável a diferentes dispositivos.

**Tecnologias Utilizadas:**  
- **Backend:** Django  
- **Frontend:** Angular (com o tema Fuse)  
- **Banco de Dados:** PostgreSQL  
- **Integração de API:** API Udemy  
- **Implantação:** Docker

**Estrutura do Projeto:**  
O SGR está dividido em duas partes principais:  
- **Backend (Django):** Responsável pela lógica central, processamento de dados, endpoints da API e integrações.  
- **Frontend (Angular):** Responsável pela interface do usuário, garantindo uma experiência moderna e responsiva.  

Esta separação facilita a manutenção e a evolução do sistema, permitindo que futuros desenvolvedores compreendam rapidamente seus componentes.

## Navegação na Documentação

Esta documentação foi estruturada para orientar o desenvolvimento contínuo do SGR. Utilize a barra lateral para acessar os detalhes de cada parte:

- **Setup**: Contém as instruções necessárias para configurar o ambiente de desenvolvimento, incluindo pré-requisitos, instalação, configuração e execução da aplicação.  
  [Veja o Setup](https://github.com/leoanp-raleduc/docs/wiki/Setup#setup)

- **Frontend (Angular)**: Detalha a camada de apresentação do sistema, abordando a visão geral da aplicação, as funcionalidades principais, o roteamento, a hierarquia de componentes e os módulos específicos.  
  [Explore o Frontend](https://github.com/leoanp-raleduc/docs/wiki/Frontend-(Angular))

- **Backend (Django)**: Descreve a lógica de negócios, a integração com a API da Udemy, a geração de PDFs, os relatórios, os modelos de dados e os endpoints da API.  
  [Confira o Backend](https://github.com/leoanp-raleduc/docs/wiki/Backend-(Django))

- **Implantação**: Explica as configurações necessárias para colocar o SGR em produção, como a configuração do Docker, variáveis de ambiente, considerações para produção e o pipeline CI/CD.  
  [Saiba sobre Implantação](https://github.com/leoanp-raleduc/docs/wiki#implantacao)

- **Testes**: Descreve os testes unitários e de integração implementados para garantir a qualidade e estabilidade do sistema.  
  [Veja os Testes](https://github.com/leoanp-raleduc/docs/wiki#testes)

Esta página serve como ponto de partida para compreender o SGR e como a documentação está organizada. Explore os tópicos disponíveis na barra lateral para obter detalhes específicos e aprofundados sobre cada área do projeto.