# SaaS de Agendamento

Sistema de agendamentos para pequenos negócios de atendimento — como barbearias, estúdios de lash/brow, clínicas e salões — que precisam organizar horários sem depender de planilha ou conversa solta no WhatsApp.

> Este repositório público reúne o **protótipo funcional (MVP)** do sistema. A versão completa, em desenvolvimento, separa front-end e back-end em repositórios próprios (privados por enquanto) e está descrita na seção [Evolução do projeto](#evolução-do-projeto).

## O problema

Pequenos negócios perdem agendamentos por conflito de horário, esquecimento e falta de uma visão clara da agenda. O sistema centraliza serviços, horários disponíveis e reservas, evitando duplicidade e facilitando a confirmação com o cliente.

## Funcionalidades do MVP

- Lista de serviços oferecidos
- Consulta de horários disponíveis por serviço e data
- Criação de agendamento com prevenção de horários duplicados
- Listagem e cancelamento de agendamentos
- Envio da solicitação de agendamento direto para o WhatsApp do negócio
- Páginas públicas de agendamento e cancelamento

## Arquitetura do MVP

```mermaid
flowchart LR
    Cliente[Cliente no navegador] --> Front[HTML, CSS e JavaScript<br/>pasta public/]
    Front --> API[API Node.js + Express<br/>server.js]
    API --> DB[(SQLite<br/>tabela bookings)]
    Front --> WA[WhatsApp do negócio]
```

| Camada | Tecnologia |
| --- | --- |
| Front-end | HTML, CSS e JavaScript |
| Back-end | Node.js + Express |
| Banco de dados | SQLite |
| Configuração | Variáveis de ambiente via `.env` (modelo em `.env.example`) |

## Endpoints da API

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/api/services` | Lista os serviços |
| `GET` | `/api/available-slots` | Horários disponíveis por serviço/data |
| `POST` | `/api/book` | Cria um agendamento |
| `GET` | `/api/bookings` | Lista agendamentos |
| `DELETE` | `/api/bookings/:id` | Cancela um agendamento |

## Como rodar localmente

Pré-requisito: Node.js instalado.

```bash
git clone https://github.com/GabriielSantana/SaaS_Sistema_de_Agendamento.git
cd SaaS_Sistema_de_Agendamento
npm install
cp .env.example .env
npm start
```

Depois, ajuste as variáveis no seu `.env` local:

| Variável | Descrição |
| --- | --- |
| `PORT` | Porta em que o servidor roda |
| `WHATSAPP_PHONE` | Telefone de WhatsApp que recebe as solicitações |

> Nunca versione o arquivo `.env` com valores reais. Ele está no `.gitignore`; o repositório traz apenas o `.env.example`, sem segredos.

## Evolução do projeto

A versão completa do SaaS está em desenvolvimento com arquitetura separada:

- **Front-end:** React 19 + Vite, React Router, calendários, gráficos (Recharts), máscaras de entrada e integração com Stripe
- **Back-end:** Node.js + Express 5, PostgreSQL, autenticação JWT com bcrypt, Helmet, rate-limit, validação de dados, upload de imagens (Cloudinary), e-mails (Nodemailer), tarefas agendadas (node-cron) e notificações push
- **Pagamentos:** Stripe

## Próximos passos

- [ ] Publicar demonstração online do MVP
- [ ] Adicionar testes automatizados e CI com GitHub Actions
- [ ] Abrir a vitrine da versão completa com capturas de tela

## Autor

**Gabriel Santana** — Analista de TI / Suporte e Sistemas, formado em Análise e Desenvolvimento de Sistemas (2024).

- GitHub: https://github.com/GabriielSantana
- LinkedIn: https://www.linkedin.com/in/gabriel-gomes-25a8451b9
