# API de Livros

API REST para cadastrar e consultar livros com Spring Boot, Spring Data JPA e MySQL.

## Requisitos

- Java 17 ou superior
- MySQL em execução
- Banco MySQL chamado `biblioteca`

## Configurar o banco

Crie o banco no MySQL:

```sql
CREATE DATABASE biblioteca;
```

A aplicação lê a conexão das variáveis de ambiente `DB_URL`, `DB_USERNAME` e `DB_PASSWORD`. No PowerShell, antes de iniciar:

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/biblioteca"
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "sua-senha-do-mysql"
.\mvnw.cmd spring-boot:run
```

No IntelliJ, configure essas mesmas variáveis em **Run > Edit Configurations > Environment variables**.

## Rotas

| Método | Rota | Ação |
| --- | --- | --- |
| POST | `/livros` | Cadastra um livro |
| GET | `/livros` | Lista os livros |
| GET | `/livros/{id}` | Busca por ID |
| PUT | `/livros/{id}` | Atualiza um livro |
| DELETE | `/livros/{id}` | Exclui um livro |

Exemplo de JSON:

```json
{
  "titulo": "Livro1",
  "autor": "Autor1",
  "codigoIsbn": "isbn1",
  "preco": 10.00,
  "anoPublicacao": "2025-01-01"
}
```

## Testes e cobertura

Execute os testes e verifique o limite de cobertura configurado no JaCoCo:

```powershell
.\mvnw.cmd verify
```

O relatório HTML é gerado em `target/site/jacoco/index.html`.

