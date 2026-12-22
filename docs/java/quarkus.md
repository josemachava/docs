# ![](../img/logos/quarkus.svg){ .wk-logo-h1 } Quarkus

Publica uma aplicação Quarkus no Wolke.

## Prepara o projecto

Se ainda não tens um projecto, cria um em [code.quarkus.io](https://code.quarkus.io) ou com a CLI do Quarkus:

```bash
quarkus create app com.exemplo:minha-api --extension='rest-jackson'
cd minha-api
```

As versões actuais do Quarkus pedem JDK 21 ou mais recente. O `pom.xml` fica na raiz do repositório:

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

```java title="src/main/java/com/exemplo/HomeResource.java"
package com.exemplo;

import java.util.Map;

import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;

@Path("/")
public class HomeResource {

    @GET
    public Map<String, String> index() {
        return Map.of("message", "Olá, Wolke!");
    }
}
```

## Configuração

```properties title="application.properties"
quarkus.http.port=${PORT:8080}
quarkus.http.proxy.proxy-address-forwarding=true
```

A primeira linha lê a porta da variável `PORT` e usa `8080` se ela não existir. A segunda faz com que a aplicação reconheça o endereço original do pedido, porque corre atrás de um proxy.

## Testa localmente

Em desenvolvimento:

```bash
./mvnw quarkus:dev
```

Como em produção:

```bash
./mvnw package
java -jar target/quarkus-app/quarkus-run.jar
```

## Variáveis de ambiente

| Variável | Exemplo |
|---|---|
| `QUARKUS_DATASOURCE_JDBC_URL` | `jdbc:postgresql://host:5432/db` |
| `QUARKUS_DATASOURCE_USERNAME` | O utilizador da base de dados |
| `QUARKUS_DATASOURCE_PASSWORD` | A palavra-passe da base de dados |
| `JAVA_TOOL_OPTIONS` | `-XX:MaxRAMPercentage=75` |

!!! note "Escolhe a base de dados durante o build"
    O `quarkus.datasource.db-kind` é fixado no build. Define-o no `application.properties` e não numa variável do Wolke.

## Faz o deploy

1. Clica em **New Application** e conecta o repositório.
2. Adiciona as [variáveis de ambiente](../configuracao/variaveis.md).
3. Escolhe o plano. O **Grow** é um bom ponto de partida para o modo JVM.
4. Clica em **Create Application** e acompanha os [logs](../deploys/logs.md).

## Migrações

Com a extensão do Flyway, corre as migrações no arranque:

```properties title="application.properties"
quarkus.flyway.migrate-at-start=true
```

## Problemas comuns

| Problema | Solução |
|---|---|
| `Permission denied` ao correr `mvnw` | Corre `git update-index --chmod=+x mvnw` e faz commit |
| `UnsupportedClassVersionError` | A aplicação foi compilada para uma versão de Java mais recente do que a disponível. Baixa o `maven.compiler.release`, se a tua versão do Quarkus o permitir |
| Mudaste uma propriedade e nada aconteceu | Algumas propriedades são fixadas no build. Muda-as no `application.properties` e faz um novo deploy |
| `OutOfMemoryError` | Define `JAVA_TOOL_OPTIONS` ou muda para um plano com mais RAM |
