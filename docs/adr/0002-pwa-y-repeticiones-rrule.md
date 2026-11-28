# ADR-0002: PWA de un usuario con repeticiones RRULE

**Date**: 2026-11-28
**Status**: accepted
**Deciders**: Andrés Caero, Claude

## Context

La app es personal, se usa sobre todo en el celular y debe manejar actividades que se repiten (diarias, semanales, varias veces al día, como las revisiones de las 08:10, 12:10, 18:10 y 00:10) con recordatorios.

## Decision

Construirla como PWA instalable (manifest y service worker), para un solo usuario en el MVP. Las repeticiones se guardan como reglas RRULE (RFC 5545) en texto y se expanden en el servidor con una librería probada. Los recordatorios usan Web Push, con correo como respaldo.

## Alternatives Considered

### Alternative 1: App nativa (React Native/Expo)
- **Pros**: notificaciones más confiables.
- **Cons**: otro stack, publicación en tiendas.
- **Why not**: la PWA reutiliza el stack web y se instala desde el navegador.

### Alternative 2: Guardar cada ocurrencia como fila
- **Pros**: consultas simples.
- **Cons**: miles de filas y edición de series complicada.
- **Why not**: RRULE es el estándar de calendarios y facilita una futura sincronización con Google Calendar.

## Consequences

### Positive
- Mismo stack que los demás proyectos, y la puerta abierta a sincronizar con calendarios estándar.

### Negative
- Web Push en iPhone requiere la PWA instalada en la pantalla de inicio.

### Risks
- Notificaciones poco confiables: correo como respaldo y pruebas en Android y iPhone.
