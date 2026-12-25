# Kaleidum | Multi-segment SaaS

**A multi-tenant management and scheduling platform for service businesses.**

[Português](README.pt-BR.md) · [Full visual demonstration](docs/DEMONSTRATION.md)

Kaleidum is a commercial software product under development, designed to help small and medium-sized service businesses organize appointments, teams, customers and daily operations. The product adapts its public booking experience and management workflows to different business segments.

> **Portfolio showcase only.** This repository contains selected screenshots and high-level documentation. The proprietary application, backend, frontend, database, internal documentation and production infrastructure are not published here. All screenshots use demonstration data. This is a visual demonstration, not an executable application or a live production environment.

## Product preview

**Management panel — desktop**

![Desktop management panel for a demonstration barbershop](media/barbearia/management.webp)

**Public booking — mobile**

<p align="center"><img src="media/barbearia/public-booking.webp" width="340" alt="Mobile public booking for a demonstration barbershop"></p>

[Explore the screenshots for all ten segments](docs/DEMONSTRATION.md).

## Demonstrated use cases

| Business segment | Workflow illustrated |
| --- | --- |
| Barbershop | Appointment planning by professional and team. |
| Beauty salon | Service catalog and customer appointments. |
| Beauty & wellness | Service scheduling and session-based workflows; the current demo uses a Pilates studio. |
| Pet care | Pet-specific booking by species and size. |
| Automotive detailing | Vehicle-specific service booking. |
| Classes | Class scheduling and attendance-oriented navigation. |
| Photography | Photo-session scheduling and delivery-oriented navigation. |
| Sports courts | Court bookings by time slot. |
| Coworking | Room and shared-space booking. |
| Home services | Request intake and visit scheduling. |

## Engineering focus

- Multi-tenant application architecture with server-side authorization and tenant-scoped data.
- Appointment and resource availability based on service duration and business rules.
- Responsive public booking, team operations and business-specific navigation.
- Customer and schedule management, service catalogs, and financial visibility.
- Automated testing and staged feature validation as part of ongoing development.

## Technology

| Area | Stack |
| --- | --- |
| Backend | Java, Spring Boot |
| Frontend | Angular, TypeScript |
| Persistence | PostgreSQL |
| Mobile | Android application with iOS groundwork |
| Quality | Automated backend and frontend tests |

The screenshots were captured from a demonstration environment on December 23, 2026. They illustrate the product at that point in development, not a promise of commercial availability or production readiness.

## About this repository

Kaleidum is a proprietary commercial project. This public repository is intentionally limited to portfolio presentation material; it does not distribute or license the application source code.

**Lucas Tompson** · Product development and software engineering portfolio
