O **Profit Flow** é uma solução robusta de back-end projetada para centralizar e automatizar a gestão financeira empresarial. O foco principal é transformar o caos de lançamentos manuais em informações estratégicas para a tomada de decisão.

---

## 🎯 Objetivo do Projeto

Muitas pequenas e médias empresas sofrem com a falta de visibilidade sobre o seu fluxo de caixa real. O Profit Flow resolve isso através de:
* **Automação de Status:** O sistema entende sozinho o que está pago, pendente ou atrasado.
* **Relatórios Inteligentes:** Visão clara de Regime de Caixa e Competência.
* **Segurança de Dados:** Isolamento total entre contas de usuários e diferentes níveis de permissão.

---

## 🛠️ Stack Tecnológica

A aplicação foi construída utilizando o que há de mais moderno no ecossistema Java, focando em manutenibilidade e escalabilidade:

* **Linguagem:** Java 21 (LTS)
* **Framework:** Spring Boot 3.x
* **Segurança:** Spring Security + JWT (Stateless)
* **Banco de Dados:** PostgreSQL
* **Migrações:** Flyway
* **Cache:** Spring Cache (Abstração para Redis/Caffeine)
* **Documentação:** OpenAPI 3.0 (Swagger)
* **Infraestrutura:** Docker & Docker Compose

---

## 🧱 Arquitetura de Alto Nível

O sistema segue o padrão de **Arquitetura em Camadas (Layered Architecture)**, garantindo que as regras de negócio fiquem isoladas da infraestrutura e dos controladores.



### Fluxo de uma Requisição:
1. **Security Filter:** Valida o Token JWT e identifica o usuário.
2. **Controller:** Recebe o DTO de entrada e valida os dados básicos.
3. **Service:** Onde reside a inteligência (cálculo de status, validação de saldos e regras de negócio).
4. **Repository:** Comunicação otimizada com o PostgreSQL via Spring Data JPA.
5. **Cache Layer:** Intercepta consultas de relatórios para evitar processamento desnecessário no banco.

---

## 📂 Módulos do Sistema

A API é dividida em quatro grandes pilares:

1. **Módulo de Autenticação:** Registro, Login e gestão de perfis (`ADMIN`, `GERENTE`, `USUARIO`).
2. **Módulo Financeiro:** Gestão de Receitas, Despesas e o processo de Quitação.
3. **Módulo de Relatórios:** Geração de Balanço Mensal e Fluxo de Caixa Diário.
4. **Módulo de Importação:** Processamento em lote de dados via arquivos estruturados.

---

## 📈 Roadmap & Evolução

O Profit Flow foi desenhado para evoluir. Atualmente, o sistema foca em operações essenciais (Core), mas a arquitetura já está preparada para:
* Integração com gateways de pagamento.
* Notificações automáticas de contas atrasadas via e-mail/WhatsApp.
* Dashboard analítico (Front-end em React/Next.js).

---
**Desenvolvido com foco em performance e confiabilidade por Eduardo Lima**