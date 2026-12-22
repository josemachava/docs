# ![](../img/logos/gin.svg){ .wk-logo-h1 } Gin

Publica uma API em Go com o Gin no Wolke.

## Prepara o projecto

O `go.mod` e o `main.go` ficam na raiz do repositório.

```
.
├── go.mod
├── go.sum
└── main.go
```

Se ainda não tens um projecto, cria um:

```bash
mkdir minha-api && cd minha-api
go mod init minha-api
go get github.com/gin-gonic/gin
```

```go title="main.go"
package main

import (
	"net/http"
	"os"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"message": "Olá, Wolke!"})
	})

	r.GET("/healthz", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"status": "ok"})
	})

	port := os.Getenv("PORT")
	if port == "" {
		port = "8080"
	}

	r.Run(":" + port)
}
```

O código lê a porta da variável `PORT` e usa `8080` se ela não existir.

!!! warning "Não uses `localhost` no `Run`"
    Com `r.Run("localhost:8080")`, a aplicação só aceita pedidos de dentro do próprio contentor. Usa `":" + port`.

## Testa localmente

```bash
go mod tidy
go run .
```

Abre `http://localhost:8080`. Faz commit do `go.mod` e do `go.sum`.

## Variáveis de ambiente

| Variável | Valor |
|---|---|
| `GIN_MODE` | `release`, para desligar o modo de debug |
| `DATABASE_URL` | O endereço da tua base de dados, se usares uma |

## Faz o deploy

1. Clica em **New Application** e conecta o repositório.
2. Adiciona as [variáveis de ambiente](../configuracao/variaveis.md).
3. Escolhe o plano e clica em **Create Application**.
4. Confirma nos [logs](../deploys/logs.md) que a linguagem foi detectada e que a aplicação arrancou.

## Proxy e endereço do cliente

A aplicação corre atrás de um proxy. O Gin confia em todos os proxies por omissão e avisa disso nos logs. Se não precisas do endereço do cliente, desliga essa confiança:

```go title="main.go"
r.SetTrustedProxies(nil)
```

## Problemas comuns

| Problema | Solução |
|---|---|
| `missing go.sum entry` | Corre `go mod tidy` e faz commit do `go.sum` |
| O build pede uma versão mais recente do Go | Baixa a versão na linha `go` do `go.mod`, se o teu código o permitir |
| O endereço devolve erro 502 | Confirma que a aplicação não escuta só em `localhost` |
