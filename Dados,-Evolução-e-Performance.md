Esta página detalha como o **Profit Flow** gerencia a persistência de dados, a evolução do esquema do banco de dados e as estratégias de otimização de performance.

---

## 📊 Modelo Lógico

O modelo de dados foi projetado para suportar herança de usuários e um controle rigoroso de transações financeiras.

![Modelo Lógico - Profit Flow](https://github.com/user-attachments/assets/66cf9a42-b6d3-4ba6-b8f5-bf4bdf31f9dc)

### Entidades Principais:


* **Usuário (Base):** Contém credenciais e informações comuns.
* **Pessoa Física / Jurídica:** Extensões da entidade Usuário (Herança), especializando documentos como CPF ou CNPJ.
* **Registro Financeiro:** Entidade central que armazena transações, vinculada a um Usuário e categorizada como RECEITA ou DESPESA.

---

## 🛠️ Guia de Persistência e Evolução (Flyway)

Para garantir que o banco de dados evolua de forma segura e versionada em todos os ambientes (Dev, Test, Prod), utilizamos o **Flyway**.

### Como funciona o Versionamento:
As migrações de banco de dados estão localizadas em: `src/main/resources/db/migration`.

* **Nomenclatura:** `V<Versão>__<Descrição>.sql` (Ex: `V1__create_tables.sql`).
* **Regra de Ouro:** **Nunca** altere um arquivo de migração que já foi aplicado (comitado). Se precisar corrigir algo, crie uma nova versão (ex: `V3`).

### Comandos Úteis:
* **Reparar Checksum:** Se houver erro de validação em desenvolvimento:
  ```bash
  mvn flyway:repair

```

* **Reset de Banco (Dev only):**
```bash
docker-compose down -v && docker-compose up -d

```



---

## ⚡ Estratégia de Cache e Performance

Para evitar cálculos repetitivos em relatórios pesados, utilizamos a abstração de cache do Spring com foco em **latência mínima**.

### 1. Pontos de Cache (`@Cacheable`)

O cache é aplicado principalmente no módulo de **Relatórios**:

* **Fluxo de Caixa:** Os cálculos diários de entradas e saídas são cacheados.
* **Balanço Mensal:** O resumo do mês é armazenado em memória após a primeira consulta.

### 2. Invalidação Inteligente (`@CacheEvict`)

Para garantir que o saldo exibido não esteja desatualizado, utilizamos uma política de limpeza automática:

* **Gatilho:** Qualquer operação de Escrita (`POST`, `PUT`, `DELETE` ou `PATCH`) no módulo financeiro dispara a limpeza total do cache de relatórios.
* **Resultado:** O usuário sempre recebe dados consistentes sem sacrificar a performance nas leituras frequentes.

