# Cadastro de Produtos - UniCesumar

Aplicação Spring Boot para gerenciamento de cadastro de produtos com operações CRUD completas.

## 🚀 Tecnologias Utilizadas

- **Java 17**
- **Spring Boot 3.2.0**
- **Spring Web** – API REST
- **Spring Data JPA** – Persistência de dados
- **H2 Database** – Banco de dados em memória

## 📁 Estrutura do Projeto

```
src/main/java/com/unicesumar/cadastroprodutos/
├── CadastroProdutosApplication.java   # Classe principal
├── controller/
│   └── ProdutoController.java         # Endpoints da API
├── entity/
│   └── Produto.java                   # Entidade JPA
├── enums/
│   └── StatusProduto.java             # Enum de status
├── repository/
│   └── ProdutoRepository.java         # Repositório JPA
└── service/
    └── ProdutoService.java            # Regras de negócio
```

## 🏷️ Entidade Produto

| Atributo             | Tipo    | Descrição                         |
|----------------------|---------|-----------------------------------|
| id                   | Long    | Identificador único               |
| nome                 | String  | Nome do produto                   |
| preco                | Double  | Preço do produto                  |
| quantidadeEmEstoque  | Integer | Quantidade disponível no estoque  |
| status               | Enum    | StatusProduto                     |

## 🔖 Enum StatusProduto

- `DISPONIVEL`
- `SEM_ESTOQUE`
- `DESCONTINUADO`

## 📡 Endpoints da API

| Método | Endpoint        | Descrição                    |
|--------|-----------------|------------------------------|
| GET    | /produtos       | Listar todos os produtos     |
| GET    | /produtos/{id}  | Buscar produto por ID        |
| POST   | /produtos       | Cadastrar novo produto       |
| PUT    | /produtos/{id}  | Atualizar produto existente  |
| DELETE | /produtos/{id}  | Remover produto              |

## ▶️ Como Executar

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/cadastro-produtos.git

# Entre na pasta do projeto
cd cadastro-produtos

# Execute com Maven
./mvnw spring-boot:run
```

A aplicação estará disponível em: `http://localhost:8080`

Console H2: `http://localhost:8080/h2-console`
- JDBC URL: `jdbc:h2:mem:cadastroprodutos`
- Username: `sa`
- Password: *(deixar em branco)*

## 📋 Exemplos de Requisição

### POST /produtos – Cadastrar produto
```json
{
  "nome": "Notebook Dell",
  "preco": 3500.00,
  "quantidadeEmEstoque": 10,
  "status": "DISPONIVEL"
}
```

### PUT /produtos/{id} – Atualizar produto
```json
{
  "nome": "Notebook Dell Atualizado",
  "preco": 3200.00,
  "quantidadeEmEstoque": 5,
  "status": "SEM_ESTOQUE"
}
```

## 📌 Commits

- **Commit 1:** Estrutura inicial do projeto e configuração do Spring Boot
- **Commit 2:** Criação da entidade Produto, enum StatusProduto e repositório JPA
- **Commit 3:** Implementação do Service e Controller com endpoints CRUD completos
