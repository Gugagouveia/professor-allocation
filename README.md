# Professor Allocation

Projeto Spring Boot para representar departamentos, professores, cursos e alocações de aula usando JPA e relacionamentos unidirecionais.

## Tecnologias

- Java 21
- Spring Boot 3.3.5
- Spring Data JPA
- Spring Web
- MySQL
- Maven

## Modelo

- `Professor` possui um `Department` com `@ManyToOne`.
- `Course` possui um `Department` com `@ManyToOne`.
- `Allocation` possui um `Professor` e um `Course` com `@ManyToOne`.
- Não existem coleções inversas ou `mappedBy`, mantendo os relacionamentos unidirecionais.

## Banco de dados

Por padrão, a aplicação usa:

- Banco: `professor_allocation`
- Usuário: `root`
- Senha: `root`

É possível sobrescrever com as variáveis:

```bash
export DB_URL='jdbc:mysql://localhost:3306/professor_allocation'
export DB_USERNAME='root'
export DB_PASSWORD='sua_senha'
```

## Executar

```bash
mvn spring-boot:run
```
