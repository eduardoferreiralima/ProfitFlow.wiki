# 🧠 Regras de Negócio e Estados

O **Profit Flow** não é apenas um repositório de dados; ele possui uma camada de inteligência que gerencia automaticamente o estado das transações financeiras e garante a integridade dos relatórios.

---

## 🚦 Estados do Registro Financeiro

O sistema calcula o `status` de um registro de forma dinâmica, baseando-se nas datas fornecidas. Essa lógica é aplicada sempre que um registro é consultado ou salvo.

### Tabela de Decisão de Status

| Condição | Status Resultante | Significado |
| :--- | :--- | :--- |
| `dataPagamento` preenchida | **PAGO / RECEBIDO** | A transação foi concluída financeiramente. |
| `dataPagamento` nula E `dataPrevista` < Hoje | **ATRASADO** | O prazo expirou e o pagamento não foi registrado. |
| `dataPagamento` nula E `dataPrevista` >= Hoje | **PENDENTE** | A transação está dentro do prazo esperado. |

> **Nota:** Um registro com status `ATRASADO` muda automaticamente para `PAGO` assim que o endpoint `/quitar` é acionado ou uma `dataPagamento` válida é inserida via `PUT`.

---

## 📈 Inteligência de Relatórios

O sistema separa a visualização financeira em duas métricas principais para apoiar a tomada de decisão:

### 1. Regime de Caixa (Fluxo de Caixa)
Reflete apenas o **dinheiro real** que entrou ou saiu da conta.
* **Critério:** Somente registros com status `PAGO`.
* **Uso:** Ver se a empresa tem liquidez hoje.

### 2. Regime de Competência (Balanço Mensal)
Reflete a **obrigação financeira**, independente de quando o dinheiro mudou de mãos.
* **Critério:** Todos os registros baseados na `dataPrevista`.
* **Uso:** Planejamento futuro e análise de rentabilidade.



---

## 🛡️ Regras de Integridade e Validação

Para manter a consistência dos dados, o sistema aplica as seguintes restrições:

1. **Unicidade de Tipo:** Um registro deve ser obrigatoriamente `RECEITA` ou `DESPESA`. Nunca ambos.
2. **Validação de Data:** A `dataPagamento` não pode ser uma data futura (não se registra hoje um pagamento que ainda não aconteceu).
3. **Isolamento de Usuário:** Um usuário comum **nunca** consegue acessar, editar ou excluir registros de outro usuário. O filtro é aplicado a nível de banco de dados através do `usuario_id` vinculado ao Token JWT.
4. **Herança de Usuário:** * Se for `PessoaFisica`, o sistema exige e valida o CPF.
    * Se for `PessoaJuridica`, o sistema exige e valida o CNPJ.

---

## 🔄 Fluxo de Quitação

O endpoint `/api/financeiro/{id}/quitar` é o atalho inteligente para o encerramento de um ciclo financeiro.
* Ao ser chamado, ele assume a data atual como `dataPagamento`.
* Dispara a limpeza do **Cache de Relatórios**, garantindo que o próximo acesso ao Fluxo de Caixa já mostre o valor atualizado.