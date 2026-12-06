# Sistema de Vendas de Ingressos Online 🎟️

Aplicação **Full-Stack** para gerenciamento de eventos, lotes e venda de ingressos online com emissão automática de **QR Code**, desenvolvida na disciplina de **Programação III** do **Curso Técnico em Informática** do **Instituto Federal de Sergipe (IFS)**.

O projeto integra uma **API RESTful em Java 21 com Spring Boot 3** a um **front-end modular em HTML5, CSS3 e JavaScript puro (ES Modules)**, contemplando tanto o fluxo de compra do cliente quanto um painel administrativo de gestão.

> **Nota de Escopo (Contexto Acadêmico):** Projeto desenvolvido com finalidade didática para exercitar arquitetura em camadas no Spring Boot, persistência com JPA/Hibernate, tratamento global de exceções, geração de QR Code no servidor e consumo de APIs REST via `fetch` sem uso de frameworks de front-end.

---

## ✨ Funcionalidades

### 🛒 Área Pública e Fluxo de Compra
- **Vitrine de eventos:** listagem dinâmica dos eventos cadastrados com data, horário, descrição e localização.
- **Seleção de lotes por evento:** visualização dos lotes disponíveis, preços e quantidades para o evento escolhido.
- **Cadastro de clientes e usuários:** formulário unificado com máscaras de CPF e celular no front-end e validação de integridade no back-end (`@CPF`, `@Email`, `@Past`).
- **Checkout e emissão de ingresso com QR Code:** validação automática de estoque disponível no lote, incremento transacional da quantidade vendida e geração de **QR Code em Base64** contendo os dados do evento, lote, cliente e data da compra.

### 🔧 Painel Administrativo (`admin.html`)
- Gerenciamento centralizado (criação, listagem, edição, exclusão e ordenação de colunas) para:
  - **Eventos**
  - **Lotes**
  - **Tipos de Ingressos**
  - **Clientes**
  - **Ingressos emitidos**

---

## 🚀 Tecnologias Utilizadas

### Back-end (`Backend/`)
- **Java 21**
- **Spring Boot 3.3.5**
  - **Spring Web:** construção dos endpoints RESTful e configuração de CORS.
  - **Spring Data JPA / Hibernate:** mapeamento objeto-relacional e persistência de dados.
  - **Jakarta Bean Validation & Hibernate Validator:** validações declarativas (`@NotBlank`, `@NotNull`, `@Email`, `@CPF`, `@Past`, `@FutureOrPresent`, `@Min`).
- **Google ZXing 3.5.2:** geração dinâmica da imagem PNG do QR Code codificada em Base64.
- **ModelMapper 3.0.0:** conversão entre entidades JPA (`Model`) e objetos de transferência (`DTO`).
- **SpringDoc OpenAPI 2.6.0 (Swagger UI):** documentação interativa da API.
- **Lombok:** redução de código *boilerplate* nas entidades e DTOs.
- **Bancos de Dados:**
  - **H2 Database:** banco em memória pré-configurado para o perfil `desenvolvimento`.
  - **Microsoft SQL Server:** configuração preparada no perfil `homologacao`.
- **Apache Maven** (com Maven Wrapper `mvnw` / `mvnw.cmd` incluso).

### Front-end (`Frontend/`)
- **HTML5 & CSS3:** estruturação semântica e folhas de estilo dedicadas por página (`global`, `admin`, `checkout`, `ingresso`, `login`, `cadastro`).
- **JavaScript (ES6+ Modules):** arquitetura modular dividida em camadas de consumo HTTP (`scripts/fetch/`), renderização de DOM (`scripts/render/`) e utilitários (`scripts/utils/` para máscaras de CPF/celular e ordenação de tabelas).

---

## 🏗️ Arquitetura e Estrutura do Repositório

```text
ingressos/
├── Backend/                                  # API RESTful em Spring Boot (Java 21)
│   └── src/main/java/br/com/balada/ingressos/
│       ├── config/                           # Configurações de CORS (WebConfig) e OpenAPI/Swagger
│       ├── exception/                        # Exceções de domínio e Handler global (@ControllerAdvice)
│       ├── model/                            # Entidades JPA (Evento, Lote, TipoIngresso, Cliente, Usuario, Ingresso)
│       ├── repository/                       # Interfaces Spring Data JPA
│       ├── rest/
│       │   ├── controller/                   # Controladores REST
│       │   └── dto/                          # Data Transfer Objects
│       ├── service/                          # Regras de negócio, controle de estoque de lotes e geração de QR Code
│       └── IngressosApplication.java         # Classe principal da aplicação
│
└── Frontend/                                 # Interface Web estática modular
    ├── assets/imgs/                          # Logomarca e recursos visuais
    ├── pages/                                # Páginas de Login, Cadastro, Lotes, Checkout, Ingresso e Admin
    ├── scripts/
    │   ├── fetch/                            # Módulos de requisições HTTP para cada recurso da API
    │   ├── render/                           # Módulos de manipulação do DOM e eventos de interface
    │   └── utils/                            # URL base da API, máscaras de entrada e ordenação de tabelas
    ├── styles/                               # Estilos CSS modulares por tela
    └── index.html                            # Página inicial (vitrine de eventos)
```

---

## 📌 Principais Endpoints da API

> Todas as rotas possuem o prefixo base `/api` (ex.: `http://localhost:8080/api/evento/obtertodos`).

| Recurso | Rota Base | Operações Disponíveis |
| :--- | :--- | :--- |
| **Eventos** | `/api/evento` | `GET /obtertodos` · `GET /obterporid/{id}` · `POST /cadastrar` · `PUT /atualizar/{id}` · `DELETE /deletar/{id}` |
| **Lotes** | `/api/lote` | `GET /obtertodos` · `GET /obtertodosporevento/{id}` · `GET /obterporid/{id}` · `POST /cadastrar` · `PUT /atualizar/{id}` · `DELETE /deletar/{id}` |
| **Tipos de Ingresso** | `/api/tipoIngresso` | `GET /obtertodos` · `GET /obterporid/{id}` · `POST /cadastrar` · `PUT /atualizar/{id}` · `DELETE /deletar/{id}` |
| **Clientes** | `/api/cliente` | `GET /obtertodos` · `GET /obterporid/{id}` · `POST /cadastrar` · `PUT /atualizar/{id}` · `DELETE /deletar/{cpf}` |
| **Usuários** | `/api/usuario` | `GET /obtertodos` · `POST /cadastrar` · `PUT /atualizar/{id}` · `DELETE /deletar/{id}` |
| **Ingressos** | `/api/ingresso` | `GET /obtertodos` · `GET /obterporid/{id}` · `POST /cadastrar` · `PUT /atualizar/{id}` · `DELETE /deletar/{id}` |

---

## 🛠️ Como Executar Localmente

### Pré-requisitos

- **[Java JDK 21](https://adoptium.net/)** ou superior
- **Servidor HTTP estático** para servir o front-end com suporte a ES Modules (ex.: extensão **Live Server** do VS Code ou Node.js com `npx serve`)

### 1️⃣ Executando o Back-end (Spring Boot)

Por padrão, o perfil `desenvolvimento` já vem ativo utilizando o banco em memória **H2**, sem necessidade de configurar banco de dados externo.

1. Acesse a pasta do back-end:
   ```bash
   cd Backend
   ```

2. Inicie a API utilizando o **Maven Wrapper**:

   **No Windows (PowerShell / CMD):**
   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

   **No Linux / macOS:**
   ```bash
   ./mvnw spring-boot:run
   ```

3. Com o servidor rodando na porta `8080`, os seguintes recursos estarão disponíveis:

   | Recurso | URL | Observações |
   | :--- | :--- | :--- |
   | **URL Base da API** | `http://localhost:8080/api` | Prefixo configurado em `Frontend/scripts/utils/config.js` |
   | **Swagger UI (OpenAPI)** | `http://localhost:8080/api/swagger-ui/index.html` | Documentação interativa para testar os endpoints |
   | **Console H2 Database** | `http://localhost:8080/api/h2` | **JDBC URL:** `jdbc:h2:mem:IngressosDB` · **User:** `sa` · **Password:** *(vazio)* |

### 2️⃣ Executando o Front-end

Como os scripts utilizam ES Modules (`<script type="module">`), sirva a pasta `Frontend` por meio de um servidor HTTP local:

- **Via VS Code:** clique com o botão direito em `Frontend/index.html` e selecione **"Open with Live Server"**.
- **Via terminal (Node.js):**
  ```bash
  npx serve Frontend
  ```

---

## 📄 Licença

Este projeto está sob a licença **MIT**. Consulte o arquivo [LICENSE](./LICENSE) para mais detalhes.

---

## 👨‍💻 Autor

**Igor Martins Silva**  
[GitHub](https://github.com/Igorx26) · [LinkedIn](https://www.linkedin.com/in/igorms12)
