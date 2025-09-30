# Cadence API 🎶

**API REST para o projeto Cadence, uma ferramenta criativa e educacional para músicos explorarem, criarem e salvarem progressões de acordes.**


---

### 📖 Sobre o Projeto

O `cadence-api` é o cérebro por trás da aplicação Cadence. Ele foi projetado para ser mais do que uma simples ferramenta de consulta de teoria musical; é um **playground harmônico** onde os usuários podem não apenas aprender sobre estruturas de acordes, mas também criar, personalizar e salvar suas próprias ideias musicais.

Este backend serve a dois propósitos principais:
1.  **Fornecer uma base de conhecimento musical:** Oferece endpoints públicos para consultar campos harmônicos e sugestões de progressões por gênero, com dados iniciais carregados na inicialização do serviço.
2.  **Ser uma ferramenta de usuário personalizada:** Oferece endpoints seguros para que os usuários possam se registrar, fazer login e gerenciar um acervo pessoal de suas próprias progressões de acordes.

---

### 🏛️ Arquitetura

Este projeto foi construído como um **Monolito com Arquitetura em Camadas (Layered Monolith)**. A escolha por um monolito foi deliberada para priorizar a simplicidade no desenvolvimento, teste e implantação, permitindo foco total na entrega de funcionalidades robustas.

A organização do código segue as melhores práticas, separando as responsabilidades em:
* **Controllers:** Camada de entrada da API (REST).
* **Services:** Camada de lógica de negócio.
* **Repositories:** Camada de acesso a dados (JPA).
* **Security:** Camada responsável pela autenticação e autorização com Spring Security e JWT.

Essa estrutura, inspirada no padrão MVC, garante um código limpo, coeso e de fácil manutenção, ao mesmo tempo que desacopla o backend do frontend através de uma interface **REST API** bem definida.

---

### ✨ Funcionalidades

#### Funcionalidades Públicas
-   **Gerador de Campo Harmônico:** Calcula e retorna todos os acordes de uma determinada tonalidade e escala.
-   **Biblioteca de Progressões:** Oferece uma lista de progressões de acordes comuns, filtradas por gênero musical. Os dados são carregados a partir de um arquivo `JSON` na inicialização da aplicação (Database Seeding).

#### Funcionalidades de Usuário (Requer Autenticação)
-   **Autenticação Segura:** Cadastro e login de usuários com senhas criptografadas e autenticação baseada em **JWT (JSON Web Tokens)**.
-   **Criação de Progressões:** Permite que usuários salvem suas próprias progressões de acordes, nomeando-as e associando-as a uma tonalidade.
-   **Gerenciamento Completo (CRUD):** Usuários podem listar, visualizar, atualizar e deletar suas progressões salvas.

---

### 🛠️ Tecnologias e Dependências Principais

-   **Java 17**
-   **Spring Boot 3**
-   **Spring Web:** Para criação dos controllers REST.
-   **Spring Data JPA:** Para persistência de dados com o banco.
-   **Spring Security:** Para a camada de autenticação e autorização.
-   **Hibernate:** Implementação JPA para mapeamento objeto-relacional.
-   **H2 Database:** Banco de dados em memória para ambiente de desenvolvimento.
-   **PostgreSQL (Planejado):** Banco de dados para ambiente de produção.
-   **JJWT (Java JWT):** Para geração e validação dos tokens JWT.
-   **Maven:** Gerenciador de dependências e build.
