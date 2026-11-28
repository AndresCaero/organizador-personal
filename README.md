# Organizador personal

App personal instalable en el celular (PWA) con agenda de actividades y recordatorios, tareas y hábitos, metas con pasos y finanzas personales en Bs y USD, reunidas en una pantalla "Hoy".

**Estado:** archivado (solo lectura). Se cerró en la etapa de plan: tiene el PRD y las decisiones de arquitectura, pero no tiene código.

## Documentos

- Requisitos del producto (PRD, formato ECC): [`.claude/PRPs/prds/organizador-personal.prd.md`](.claude/PRPs/prds/organizador-personal.prd.md)
- Decisiones de arquitectura: [`docs/adr/`](docs/adr/README.md)
- Guía para trabajar con Claude Code + ECC: [`CLAUDE.md`](CLAUDE.md)

## Fases

1. Base, PWA y pantalla "Hoy"
2. Agenda (en paralelo con 3 y 4)
3. Tareas, hábitos y metas
4. Finanzas Bs/USD
5. Revisiones y reportes

## Stack

Next.js 16 · Prisma 7 + Neon · Better Auth · Tailwind CSS 4 · Vercel. Ver [ADR-0001](docs/adr/0001-stack-base.md).
