# Olá, eu sou o Lucas Carreiro 👋

Desenvolvedor **Java** em Brasília-DF, formado em Análise e Desenvolvimento de Sistemas pelo UniCEUB e certificado **Oracle Certified Foundations Associate – Java (1Z0-811)**.

Antes de migrar para o desenvolvimento, trabalhei 1 ano e 4 meses no Service Desk da SONDA. Hoje me dedico ao back-end com Java e Spring Boot, ao front-end com Angular e à **automação de testes**: escrevo testes unitários, de integração e de concorrência em todos os meus projetos.

🚀 **Em busca de uma oportunidade como Dev Java ou QA/SDET** (Brasília presencial/híbrido ou remoto).

## 💸 Projeto mais recente: LedgerPay

API de pagamentos com **razão contábil de partidas dobradas** (double-entry ledger) e front-end em Angular, feita para lidar com problemas de sistemas financeiros reais.

- Transferências concorrentes com `SELECT ... FOR UPDATE` e ordem fixa de locks (sem deadlock), além de `@Version` e `CHECK` no banco
- **Idempotency-Key** com hash SHA-256 do payload: a mesma requisição reenviada nunca cobra duas vezes
- **Transactional Outbox** publicando eventos no **Apache Kafka**, com consumidor idempotente, retry e dead letter topic
- Métricas de negócio com Micrometer + Prometheus e verificação agendada da integridade do razão
- Front em **Angular 22** (standalone components, signals, interceptors) e ambiente completo com Docker Compose

🔗 [Repositório](https://github.com/lucascarreiroc/ledgerpay)

## 🏦 Projeto em destaque: Mini Banco API

API REST de carteira digital **em produção**, com Java 21 e Spring Boot 3.

- Transferências atômicas com `@Transactional` e controle de concorrência com lock otimista (`@Version`)
- Autenticação stateless com Spring Security + JWT e autorização por dono da conta
- 32 testes automatizados (JUnit 5, Mockito e Testcontainers com PostgreSQL real), incluindo teste de rollback
- CI com GitHub Actions e deploy com Docker no Render (banco no Neon)

🔗 [Repositório](https://github.com/lucascarreiroc/mini-banco-api) · 🌐 [API no ar (Swagger)](https://mini-banco-api-h5fc.onrender.com)

## 🧪 Testes e qualidade

O que já aplico na prática nos projetos acima:

- **Testes unitários** com JUnit 5, Mockito e AssertJ
- **Testes de integração e de API** com MockMvc e Testcontainers (PostgreSQL real em container)
- **Testes de concorrência**: 100 transferências simultâneas sem deadlock, 30 saques concorrentes sem saldo negativo e 20 requisições duplicadas executadas uma única vez (LedgerPay)
- **Testes assíncronos com Kafka embutido** (Embedded Kafka + Awaitility), incluindo reentrega de evento sem duplicar dados
- **Testes de arquitetura** com ArchUnit: o build falha se alguém violar as regras entre camadas
- **Quality gate de cobertura** com JaCoCo (o build falha abaixo de 85% das linhas)
- **Testes de front-end** com Vitest, TestBed e HttpTestingController
- Testes rodando a cada push no **CI com GitHub Actions**

## 🛠️ Tecnologias

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)

**Testes**

![JUnit5](https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-78A641?style=for-the-badge)
![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?style=for-the-badge&logo=testcontainers&logoColor=white)
![ArchUnit](https://img.shields.io/badge/ArchUnit-555555?style=for-the-badge)
![JaCoCo](https://img.shields.io/badge/JaCoCo-B22222?style=for-the-badge)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)

## 📫 Contato

[LinkedIn](https://www.linkedin.com/in/lucascarreiro) · lucascarreiro2004@gmail.com
