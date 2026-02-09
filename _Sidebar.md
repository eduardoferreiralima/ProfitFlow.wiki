Este guia fornece as instruções necessárias para configurar seu ambiente de desenvolvimento e colocar o **Profit Flow** para rodar localmente.

## 🛠 Requisitos Binários
Antes de iniciar, certifique-se de ter instalado em sua máquina:
* **Java SDK 21** (Recomendado: Amazon Corretto ou Oracle OpenJDK).
* **Maven 3.9+** para gerenciamento de dependências e build.
* **Docker & Docker Compose** para subir a infraestrutura de banco de dados.

---

## ⚙️ Configuração de Ambiente

O sistema utiliza variáveis de ambiente para proteger dados sensíveis e facilitar a portabilidade entre desenvolvimento, teste e produção.

### 1. Variáveis de Ambiente Necessárias
Você deve configurar estas variáveis no seu sistema operacional ou no seu ambiente de execução (IDE). 

| Variável | Valor de Exemplo | Descrição |
| :--- | :--- | :--- |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://localhost:5432/profitflowdb` | URL de conexão com o banco |
| `SPRING_DATASOURCE_USERNAME` | `seu-user` | Usuário do Banco |
| `SPRING_DATASOURCE_PASSWORD` | `sua-pass` | Senha do Banco |
| `SPRING_DATASOURCE_DRIVER` | `org.postgresql.Driver` | Driver JDBC do Postgres |
| `POSTGRES_DB` | `profitflowdb` | Nome do banco no container |
| `SPRING_SECURITY_SECRET` | `minha-chave-secreta-muito-segura-123` | Chave para assinatura do JWT |
| `SPRING_SECURITY_ISSUER` | `profit-flow` | Emissor do Token |
| `SPRING_SECURITY_EXPIRE_ACCESS_TOKEN` | `120` | Expiração em minutos (2h) |
| `SPRING_SECURITY_EXPIRE_REFRESH_TOKEN` | `1440` | Expiração em minutos (24h) |

### 2. Ambiente de Testes (`application-test.yml`)
O projeto possui um perfil de teste isolado que utiliza o banco em memória **H2**.
* Localização: `src/test/resources/application-test.yml`.
* Para executar a suíte de testes:
  ```bash
  ./mvnw test -Dspring.profiles.active=test

```

---

## 🐳 Execução via Docker (Recomendado)

A infraestrutura do banco de dados está containerizada para evitar a necessidade de instalar o PostgreSQL localmente.

### Passo a Passo:

1. **Subir os Containers:**
Abra o terminal na raiz do projeto e execute:
```bash
docker-compose up -d

```

A aplicação estará disponível em: [ProfitFlow](http://localhost:8888/api/docs)