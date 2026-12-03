<h1 align="center">NestJS Ticket Rush</h1>

<p align="center">
  Sistema de venda de ingressos sob alta concorrência: fila virtual, reserva temporária com TTL e <b>zero overselling</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-em%20desenvolvimento-yellow" />
</p>

---

## O problema

Um show tem **500 ingressos**. As vendas abrem às 10h00 e, no mesmo segundo, **10.000 pessoas** clicam em "comprar".

O sistema precisa garantir que:

- **Nunca** seja vendido o ingresso 501 (overselling)
- Quem chegou primeiro tenha prioridade
- O sistema **degrade sem cair** sob o pico de acessos
- Quem conseguiu reservar tenha **10 minutos** para pagar; caso contrário, o ingresso volta à venda

Este projeto implementa e **compara diferentes estratégias de concorrência** para resolver esse problema, medindo cada uma com testes de carga.

---

## Cenários de falha tratados

| Cenário | Problema | Como é tratado |
|---|---|---|
| Race condition | Dois requests leem "1 disponível" e ambos compram | Lock / operação atômica |
| Duplo clique / retry | Usuário gera duas reservas | Idempotency key |
| Reserva expirada + pagamento tardio | Webhook de pagamento chega após o TTL | Validação de estado + estorno |
| Thundering herd | Milhares de requests derrubam o banco | Fila virtual (sala de espera) |
| Reserva fantasma | Ingresso fica preso para sempre | Expiração automática com TTL |
| Abuso / múltiplas abas | Usuário tenta furar a fila | Limite por usuário + rate limiting |

---

## Arquitetura

```mermaid
flowchart LR
    U[Usuários] --> API[API NestJS]
    API --> WR[Sala de Espera<br/>Redis]
    WR -->|liberado| RS[Serviço de Reserva]
    RS --> LOCK[Lock / Estoque<br/>Redis]
    RS --> DB[(PostgreSQL)]
    RS --> Q[Fila de Jobs]
    Q --> EXP[Expiração de Reservas]
    PAY[Gateway de Pagamento<br/>mock] -->|webhook| API
    EXP --> DB
```

---

## Estratégias comparadas

O endpoint de reserva possui implementações intercambiáveis, todas submetidas ao **mesmo teste de carga**:

| # | Estratégia | Ideia |
|---|---|---|
| 1 | **Ingênua** | Lê o estoque e depois grava (demonstra o overselling) |
| 2 | **Lock pessimista** | `SELECT ... FOR UPDATE` no PostgreSQL |
| 3 | **Lock otimista** | Coluna `version` + retry em caso de conflito |
| 4 | **Redis atômico** | `DECR` / script Lua com persistência assíncrona |
| 5 | **Fila** | Reservas processadas em ordem por um consumer |

---

## Resultados

> Cenário: 500 ingressos · 10.000 usuários virtuais · k6

| Estratégia | Vendidos | Oversell | p95 (ms) | Throughput (req/s) | Taxa de erro |
|---|---|---|---|---|---|
| Ingênua | — | — | — | — | — |
| Lock pessimista | — | — | — | — | — |
| Lock otimista | — | — | — | — | — |
| Redis atômico | — | — | — | — | — |
| Fila | — | — | — | — | — |

<!-- Adicionar gráficos do k6 em /docs/benchmarks -->

---

## Como rodar

### Pré-requisitos
- Docker e Docker Compose
- Node.js 20+
- k6 (para os testes de carga)

### Subindo o ambiente

```bash
git clone https://github.com/yyhago/nestjs-ticket-rush.git
cd nestjs-ticket-rush
cp .env.example .env
docker compose up -d
```

### Rodando os testes de carga

```bash
# Escolha a estratégia: naive | pessimistic | optimistic | redis | queue
STRATEGY=pessimistic k6 run load-tests/reservation.js
```

---

## Estrutura do projeto

```
nestjs-ticket-rush/
├── apps/
│   ├── api/              # API NestJS
│   └── web/              # Front-end (fila e reserva em tempo real)
├── load-tests/           # Scripts k6
├── docs/
│   └── benchmarks/       # Gráficos e resultados
├── docker-compose.yml
└── README.md
```

---

## Decisões e trade-offs

<!-- Preencher conforme o desenvolvimento -->
- **Por que Redis para a sala de espera?** —
- **Pessimista vs otimista: quando usar cada um?** —
- **Consistência entre Redis e PostgreSQL** —

---

## Roadmap

- [ ] Modelagem de eventos, ingressos e reservas
- [ ] Estratégia ingênua + teste provando o overselling
- [ ] Lock pessimista e otimista
- [ ] Estratégia com Redis atômico
- [ ] Estratégia com fila
- [ ] Sala de espera (fila virtual)
- [ ] Expiração de reservas com TTL
- [ ] Pagamento mock com webhook
- [ ] Idempotência
- [ ] Front-end com posição na fila em tempo real
- [ ] Testes de carga com k6 + gráficos
- [ ] CI com GitHub Actions

---

## Limitações conhecidas

- Pagamento é simulado (mock), sem integração com gateway real
- Assentos não numerados no MVP (apenas quantidade por setor)

---

## Autor

**Yhago Felipe**
[LinkedIn](https://www.linkedin.com/in/yhagofelipe/) · [Portfólio](https://portfoliodev-yhagofelipe.vercel.app/)
