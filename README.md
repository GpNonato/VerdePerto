# Verde Perto — Sistema de Gestão de Floricultura e Entrega Local

> O Verde Perto é uma plataforma web para gestão de pedidos de arranjos florais personalizados e entregas locais, centralizando pedidos, preparação, agendamento, notificações, avaliações e histórico de status em um fluxo rastreável.

<table>
  <tr>
    <td width="800px">
      <div align="justify">
        O <b>Verde Perto</b> foi projetado para digitalizar a gestão completa de uma floricultura. A proposta é centralizar o fluxo de pedidos de arranjos personalizados — desde a solicitação do cliente até a entrega local — eliminando controles informais, garantindo rastreabilidade e oferecendo uma base sólida para evolução futura do produto. Este repositório reúne a documentação de projeto e os diagramas UML produzidos como artefatos do Trabalho 2 da disciplina <b>Projeto de Software</b>.
      </div>
    </td>
    <td>
      <div align="center">
        <h1>🌿</h1>
        <strong>Verde Perto</strong><br/>
        <sub>Floricultura & Entrega Local</sub>
      </div>
    </td>
  </tr>
</table>

---

## Status do Projeto

![Status](https://img.shields.io/badge/status-documentação%20de%20projeto-green)
![Versão](https://img.shields.io/badge/versão-1.0-green)
![Diagramas](https://img.shields.io/badge/diagramas-PlantUML-pink)
![Arquitetura](https://img.shields.io/badge/arquitetura-camadas-brightgreen)
![Backend](https://img.shields.io/badge/backend-Node.js%20%2B%20Fastify-68A063)
![Frontend](https://img.shields.io/badge/frontend-React%2019%20%2B%20TypeScript-61DAFB)
![Banco](https://img.shields.io/badge/banco-PostgreSQL-336791)
![Fila](https://img.shields.io/badge/fila-BullMQ%20%2B%20Redis-DC382D)

O projeto está em fase de **modelagem e documentação de software**. As tecnologias representam a proposta técnica para uma implementação futura da aplicação.

---

## Índice

- [Links Úteis](#-links-úteis)
- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades Principais](#-funcionalidades-principais)
- [Tecnologias Propostas](#-tecnologias-propostas)
- [Arquitetura](#-arquitetura)
- [Diagramas UML](#-diagramas-uml)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Autores](#-autores)
- [Licença](#-licença)

---

## Links Úteis

- 📄 **Documentação de Projeto (DOCX):** [Verde Perto - Documentacao de Projeto.docx](./Verde%20Perto%20-%20Documentacao%20de%20Projeto.docx)
- 🖼️ **Diagramas Renderizados (PNG):** [imagens/](./imagens)

---

## Sobre o Projeto

O Verde Perto existe para digitalizar a gestão de uma floricultura com entrega local. Em cenários comuns, pedidos de arranjos personalizados são feitos por mensagens avulsas, sem controle de status, confirmação estruturada ou rastreabilidade. Isso dificulta o acompanhamento dos pedidos, a organização dos floristas e o histórico das entregas.

A plataforma proposta centraliza esse fluxo:

1. O **cliente** registra um pedido de arranjo personalizado com categoria, descrição e endereço de entrega.
2. O **florista** (funcionário interno) recebe o pedido, confirma a data de entrega e prepara o arranjo.
3. O **sistema** acompanha cada etapa: confirmação, preparo, saída para entrega e conclusão.
4. Após a entrega, o cliente pode avaliar o serviço.

O projeto foi desenvolvido no contexto da disciplina **Projeto de Software** da PUC Minas, com foco em documentação, requisitos, arquitetura e modelagem UML.

---

## Funcionalidades Principais

- 🔐 **Cadastro e autenticação** — criação de contas para clientes, floristas e administradores via JWT.
- 🌸 **Pedido de arranjo** — registro de categoria, endereço de entrega e descrição da personalização.
- 📋 **Gestão de pedidos** — floristas visualizam pedidos pendentes e confirmam data de entrega.
- 📦 **Acompanhamento de preparo** — registro das etapas de preparação e saída para entrega.
- 🚫 **Cancelamento** — clientes ou administradores cancelam pedidos com motivo registrado.
- 🏁 **Confirmação de entrega** — floristas registram a entrega concluída.
- ⭐ **Avaliação** — clientes avaliam arranjos e entregas concluídas.
- 🔔 **Notificações assíncronas** — eventos de pedido processados via fila BullMQ + Redis.
- 🧭 **Histórico de status** — rastreamento completo das mudanças de estado.
- 🛡️ **Administração** — gestão de clientes, floristas, categorias e relatórios.

---

## Tecnologias Propostas

### Front-end

| Tecnologia | Uso |
| :--- | :--- |
| React 19 + TypeScript | Framework principal da SPA |
| Vite | Build tool |
| Tailwind CSS | Estilização |
| TanStack Query | Cache e estado do servidor |
| Zustand | Estado global |
| React Hook Form + Zod | Formulários e validação |
| Axios | Cliente HTTP |

### Back-end

| Tecnologia | Uso |
| :--- | :--- |
| Node.js 22 LTS + TypeScript | Runtime e linguagem |
| Fastify | Framework HTTP |
| Prisma ORM | Acesso ao banco de dados |
| JWT (`jose`) | Autenticação e autorização |
| Zod | Validação de entrada (schemas) |
| BullMQ | Fila de notificações assíncronas |

### Banco de Dados e Infraestrutura

| Tecnologia | Uso |
| :--- | :--- |
| PostgreSQL 16+ | Banco de dados relacional |
| Prisma Migrate | Migrações de schema |
| Redis | Fila BullMQ e cache |
| Docker + Docker Compose | Ambiente local |

---

## Arquitetura

O Verde Perto adota uma arquitetura **cliente-servidor** com comunicação via **API REST**. O backend é organizado como um **monólito modular** em Node.js com **Arquitetura em Camadas**:

| Camada | Responsabilidade |
| :--- | :--- |
| **Rotas (Routes)** | Recebe requisições HTTP, valida entrada com Zod e aplica middleware JWT |
| **Serviços (Services)** | Contém as regras de negócio, transições de estado e publicação de eventos na fila |
| **Repositórios (Repositories)** | Encapsula o acesso ao banco PostgreSQL via Prisma ORM |

As notificações são processadas de forma **assíncrona** via fila BullMQ + Redis: o serviço publica um job na fila e retorna a resposta HTTP imediatamente. Um worker em background consome a fila e executa o envio, sem impactar o fluxo principal.

**Padrões utilizados:** Repository, Service Layer, DTO/Schema Validation (Zod), State Machine (PedidoArranjo e EntregaAgendada), Queue Pattern (BullMQ), JWT stateless.

---

## Diagramas UML

Todos os diagramas estão disponíveis em [`imagens/`](./imagens) e embutidos no [documento de projeto](./Verde%20Perto%20-%20Documentacao%20de%20Projeto.docx).

### Arquitetura e Componentes

| Visão Arquitetural | Componentes do Backend |
| :---: | :---: |
| <img src="./imagens/diagrama-de-arquitetura.png" width="420px"/> | <img src="./imagens/diagrama-de-componentes.png" width="420px"/> |
| **Pacotes** | **Implantação** |
| <img src="./imagens/diagrama-de-pacotes.png" width="420px"/> | <img src="./imagens/diagrama-de-implantacao.png" width="420px"/> |

### Domínio e Dados

| Classes de Domínio | Modelo de Dados |
| :---: | :---: |
| <img src="./imagens/diagrama-de-classes.png" width="420px"/> | <img src="./imagens/diagrama-de-modelo-dados.png" width="420px"/> |

### Comportamento

| Estados — PedidoArranjo | Estados — EntregaAgendada |
| :---: | :---: |
| <img src="./imagens/diagrama-de-estados-pedido.png" width="420px"/> | <img src="./imagens/diagrama-de-estados-entrega.png" width="420px"/> |

### Sequência do Sistema (DSS)

| UC03 — Fazer Pedido | UC07 — Confirmar Pedido |
| :---: | :---: |
| <img src="./imagens/diagrama-de-sequencia-sistema-fazer-pedido.png" width="420px"/> | <img src="./imagens/diagrama-de-sequencia-sistema-confirmar-pedido.png" width="420px"/> |

| UC10 — Registrar Entrega |
| :---: |
| <img src="./imagens/diagrama-de-sequencia-sistema-registrar-entrega.png" width="420px"/> |

### Sequência de Projeto e Comunicação

| DSP UC03 — Fazer Pedido | DSP UC07 — Confirmar Pedido |
| :---: | :---: |
| <img src="./imagens/diagrama-de-sequencia-projeto-fazer-pedido.png" width="420px"/> | <img src="./imagens/diagrama-de-sequencia-projeto-confirmar-pedido.png" width="420px"/> |

| Comunicação UC03 | Comunicação UC07 |
| :---: | :---: |
| <img src="./imagens/diagrama-de-comunicacao-fazer-pedido.png" width="420px"/> | <img src="./imagens/diagrama-de-comunicacao-confirmar-pedido.png" width="420px"/> |

### Casos de Uso

| Diagrama de Casos de Uso |
| :---: |
| <img src="./imagens/diagrama-de-caso-de-uso.png" width="840px"/> |

---

## Estrutura do Repositório

```
VerdePerto/
├── README.md
├── LICENSE
├── Verde Perto - Documentacao de Projeto.docx 
└── imagens/                                      
    ├── diagrama-de-arquitetura.png
    ├── diagrama-de-caso-de-uso.png
    ├── diagrama-de-classes.png
    ├── diagrama-de-componentes.png
    ├── diagrama-de-comunicacao-confirmar-pedido.png
    ├── diagrama-de-comunicacao-fazer-pedido.png
    ├── diagrama-de-estados-entrega.png
    ├── diagrama-de-estados-pedido.png
    ├── diagrama-de-implantacao.png
    ├── diagrama-de-modelo-dados.png
    ├── diagrama-de-pacotes.png
    ├── diagrama-de-sequencia-projeto-confirmar-pedido.png
    ├── diagrama-de-sequencia-projeto-fazer-pedido.png
    ├── diagrama-de-sequencia-sistema-confirmar-pedido.png
    ├── diagrama-de-sequencia-sistema-fazer-pedido.png
    └── diagrama-de-sequencia-sistema-registrar-entrega.png
```

---

## Autores

| Nome | Disciplina |
| :--- | :--- |
| Gabriel Pedrosa do Carmo Nonato | Projeto de Software — PUC Minas |

---

## Licença

Este projeto é distribuído conforme os termos descritos no arquivo [LICENSE](./LICENSE).

---
