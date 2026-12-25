# Kaleidum | SaaS multissegmentos

**Plataforma multi-tenant de gestão e agendamentos para negócios de serviços.**

[Galeria dos dez segmentos](docs/DEMONSTRATION.md) · [Fluxo demonstrativo de agendamento](docs/FLUXO-DEMONSTRATIVO.md)

O Kaleidum é um produto de software comercial em desenvolvimento, pensado para pequenas e médias empresas de serviços organizarem agendamentos, equipe, clientes e operações. A experiência de reserva pública e os fluxos de gestão são adaptados a diferentes segmentos.

> **Repositório exclusivo de portfólio.** Contém capturas selecionadas e documentação de alto nível. O código proprietário, backend, frontend, banco de dados, documentação interna e infraestrutura de produção não são publicados. As capturas utilizam dados demonstrativos. Não se trata de uma aplicação executável ou de um ambiente de produção.

## Acesso ao sistema

**Login — versão Android**

<p align="center"><img src="media/acesso/login-android.png" width="360" alt="Login no aplicativo Android do Kaleidum"></p>

**Login web — captura histórica (11/12/2026)**

![Interface de login web em etapa anterior à identidade visual atual](media/acesso/login-web.png)

## Demonstração do produto

**Painel de gestão — desktop**

![Painel de gestão de uma barbearia demonstrativa](media/barbearia/management.webp)

**Agendamento público — celular**

<p align="center"><img src="media/barbearia/public-booking.webp" width="340" alt="Agendamento público demonstrativo em celular"></p>

**Experiência de agendamento e gestão**

O fluxo demonstrativo permite acompanhar a jornada do cliente e a evolução do atendimento no painel de gestão.

<p align="center"><img src="media/demo/cliente-passo-02.webp" width="340" alt="Etapa do agendamento público"> <img src="media/demo/cliente-passo-05.webp" width="340" alt="Etapa posterior da reserva pública"></p>

![Painel de gestão durante o fluxo demonstrativo](media/demo/painel-realizado.webp)

**Agenda — aplicativo Android**

<p align="center"><img src="media/acesso/agenda-android.png" width="360" alt="Agenda demonstrativa no Android"></p>

[Veja o fluxo demonstrativo completo](docs/FLUXO-DEMONSTRATIVO.md) · [Explore as capturas dos dez segmentos](docs/DEMONSTRATION.md).

## Segmentos demonstrados

| Segmento | Fluxo ilustrado |
| --- | --- |
| Barbearia | Agenda individual e da equipe. |
| Salão de beleza | Catálogo de serviços e agendamentos. |
| Estética e bem-estar | Agendamentos e fluxos por sessão; a demonstração atual usa um estúdio de Pilates. |
| Pet shop | Reservas por espécie e porte. |
| Estética automotiva | Reserva de serviços por categoria de veículo. |
| Aulas | Agendamento de aulas e navegação voltada às presenças. |
| Fotografia | Agendamento de ensaios e navegação voltada às entregas. |
| Quadras esportivas | Reservas de quadras por horário. |
| Coworking | Reservas de salas e espaços compartilhados. |
| Serviços residenciais | Solicitação e agendamento de visitas. |

## Diferenciais de engenharia

- Arquitetura multi-tenant com autorização no servidor e dados isolados por estabelecimento.
- Disponibilidade de agendas e recursos baseada em duração de serviços e regras de negócio.
- Agendamento público responsivo, gestão de equipe e navegação adaptada ao segmento.
- Gestão de clientes, agendas, catálogo de serviços e acompanhamento financeiro.
- Testes automatizados e validação progressiva de funcionalidades.

## Tecnologias

| Área | Stack |
| --- | --- |
| Backend | Java, Spring Boot |
| Frontend | Angular, TypeScript |
| Persistência | PostgreSQL |
| Mobile | Aplicativo Android e base para iOS |
| Qualidade | Testes automatizados de backend e frontend |

As capturas da galeria dos dez segmentos foram registradas em ambiente demonstrativo em 23/12/2026. As telas de acesso e do aplicativo incluem registros anteriores, identificados nesta apresentação. As imagens representam etapas do desenvolvimento, sem comprovar disponibilidade comercial ou homologação da produção.

## Sobre este repositório

O Kaleidum é um projeto comercial proprietário. Este repositório público está limitado ao material de apresentação e não distribui nem licencia o código-fonte da aplicação.

**Lucas Tompson** · Desenvolvimento de produto e portfólio de engenharia de software
