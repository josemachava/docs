# ![](../img/logos/spring-boot.svg){ .wk-logo-h1 } Spring Boot

Publica uma aplicação Spring Boot no Wolke.

## Prepara o projecto

Se ainda não tens um projecto, cria um em [start.spring.io](https://start.spring.io) com a dependência **Spring Web**. O Spring Boot exige Java 17 ou mais recente.

O `pom.xml`, ou o `build.gradle`, fica na raiz do repositório:

```
.
├── mvnw
├── .mvn/
├── pom.xml
└── src/
    └── main/
        ├── java/
        └── resources/
            └── application.properties
```

Faz commit do `mvnw` e da pasta `.mvn`. Não faças commit da pasta `target`.

```java title="src/main/java/com/exemplo/api/HomeController.java"
package com.exemplo.api;

import java.util.Map;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HomeController {

    @GetMapping("/")
    public Map<String, String> index() {
        return Map.of("message", "Olá, Wolke!");
    }
}
```

## Configuração

```properties title="application.properties"
server.port=${PORT:8080}
server.forward-headers-strategy=framework
```

A primeira linha lê a porta da variável `PORT` e usa `8080` se ela não existir. A segunda faz com que os links gerados usem `https://`, porque a aplicação corre atrás de um proxy.

## Testa localmente

```bash
./mvnw clean package
java -jar target/*.jar
```

## Variáveis de ambiente

O Spring Boot lê estas variáveis sem código adicional:

| Variável | Exemplo |
|---|---|
| `SPRING_PROFILES_ACTIVE` | `prod` |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://host:5432/db` |
| `SPRING_DATASOURCE_USERNAME` | O utilizador da base de dados |
| `SPRING_DATASOURCE_PASSWORD` | A palavra-passe da base de dados |
| `JAVA_TOOL_OPTIONS` | `-XX:MaxRAMPercentage=75` |

!!! note "O endereço começa por `jdbc:`"
    Um endereço `postgresql://user:password@host/db` não funciona directamente. Separa o utilizador e a palavra-passe, como na tabela.

## Faz o deploy

1. Clica em **New Application** e conecta o repositório.
2. Adiciona as [variáveis de ambiente](../configuracao/variaveis.md).
3. Escolhe o plano. O Java precisa de mais memória: começa pelo **Grow** e usa o **Scale** se tiveres base de dados e várias dependências.
4. Clica em **Create Application** e acompanha os [logs](../deploys/logs.md).

## Migrações

Com o Flyway ou o Liquibase, as migrações correm quando a aplicação arranca. Não precisas de Pre-Deploy Command.

## Problemas comuns

| Problema | Solução |
|---|---|
| `Permission denied` ao correr `mvnw` | Corre `git update-index --chmod=+x mvnw` e faz commit |
| `UnsupportedClassVersionError` | A aplicação foi compilada para uma versão de Java mais recente. Baixa o `java.version` no `pom.xml` |
| `OutOfMemoryError` ou reinícios constantes | Define `JAVA_TOOL_OPTIONS` ou muda para um plano com mais RAM |
| `Failed to configure a DataSource` | Define as variáveis `SPRING_DATASOURCE_*` |
