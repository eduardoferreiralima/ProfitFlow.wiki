# 🗺️ Mapa da API (Endpoints)

O **Profit Flow** organiza seus recursos em módulos lógicos. A API está disponível em:
* **Desenvolvimento:** `http://localhost:8888`
* **Produção:** `https://profitflow-profitflow.zgx7iz.easypanel.host`

---

## 🔐 Autenticação (Auth)
Gerencia o acesso ao sistema e tokens JWT.

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Cadastra um novo usuário no sistema. |
| `POST` | `/api/auth/login` | Autentica e retorna o Bearer Token. |
| `POST` | `/api/auth/logout` | Invalida o token JWT (Blacklist). |
| `GET` | `/api/auth/profile` | Retorna os dados do usuário logado. |

---

## 💰 Registro Financeiro
Controle central de entradas (Receitas) e saídas (Despesas).

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/financeiro` | Lista todas as transações do usuário. |
| `POST` | `/api/financeiro` | Cria uma nova Receita ou Despesa. |
| `GET` | `/api/financeiro/{id}` | Busca detalhes de um registro específico. |
| `PUT` | `/api/financeiro/{id}` | Atualiza dados de uma transação. |
| `PATCH` | `/api/financeiro/{id}/quitar` | Marca como PAGO ou RECEBIDO. |
| `DELETE` | `/api/financeiro/{id}` | Remove um registro financeiro. |
| `GET` | `/api/financeiro/tipo` | Filtra por `RECEITA` ou `DESPESA`. |
| `GET` | `/api/financeiro/status` | Filtra por `PENDENTE`, `PAGO` ou `ATRASADO`. |
| `GET` | `/api/financeiro/periodo` | Filtra registros entre duas datas. |
| `GET` | `/api/financeiro/categoria` | Busca por categoria (ex: Marketing). |

---

## 📊 Relatórios
Consultas consolidadas para tomada de decisão.

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/relatorios/situacao-financeira` | Resumo geral de saldos. |
| `GET` | `/api/relatorios/fluxo-caixa` | Fluxo diário baseado no Regime de Caixa. |
| `GET` | `/api/relatorios/balanco-mensal` | Balanço consolidado do mês informado. |

---

## 👥 Administração de Usuários (`ADMIN`)
Operações restritas para gestão de usuários.

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/admin/usuarios/findAll` | Lista todos os usuários cadastrados. |
| `GET` | `/api/admin/usuarios/search/{nome}` | Busca por nome, CPF ou CNPJ. |
| `PATCH` | `/api/admin/usuarios/setUserAdmin/{id}` | Promove um usuário para o cargo de ADMIN. |
| `DELETE` | `/api/admin/usuarios/{id}` | Remove permanentemente um usuário. |

---

## 📥 Importação de Dados (Importer)
Processamento em lote via arquivos.

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `POST` | `/api/importer/uploadFile` | Upload de arquivo para importação em lote. |
| `GET` | `/api/importer/template` | Baixa o modelo padrão de planilha. |

---

## 🛠️ Detalhes Técnicos
* **Segurança:** Todos os endpoints (exceto login/register) exigem o Header `Authorization: Bearer <TOKEN>`.
* **Formato de Data:** A API espera e retorna datas no padrão ISO `YYYY-MM-DD` (ex: `2025-11-30`).
* **Erros Comuns:** * `401 Unauthorized`: Token ausente ou expirado.
  * `403 Forbidden`: Você não tem a Role (`ADMIN`, `GERENTE`) necessária.