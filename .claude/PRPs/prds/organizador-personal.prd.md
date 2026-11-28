# Organizador personal · Agenda, tareas y hábitos, metas y finanzas

## Planteamiento del problema

El trabajo en la clínica, el emprendimiento de motores y la vida personal compiten por el mismo tiempo y el mismo dinero. Repartir la agenda en un calendario, las tareas en otra app, las metas en la cabeza y las finanzas en Bs y USD en una hoja hace que se pierdan pendientes y que no se sepa si el mes va bien.

## Evidencia

- Pedido directo (2026-11-28): agenda de actividades, tareas y hábitos, metas y objetivos, y finanzas personales en Bs/USD.
- Hay actividades fijas que se repiten varias veces al día, como las revisiones por turno de las 08:10, 12:10, 18:10 y 00:10.
- Herramientas actuales y qué falla en ellas: **supuesto, validar en la fase 1**.

## Solución propuesta

Una sola app web instalable en el celular (PWA) con cuatro secciones que se conectan entre sí:
- **Agenda**: bloques de tiempo, actividades repetidas y recordatorios.
- **Tareas y hábitos**: pendientes por área (Clínica, Motores, Personal) y hábitos diarios con rachas.
- **Metas**: metas anuales divididas en pasos, que se vuelven tareas.
- **Finanzas**: cuentas en Bs y USD, ingresos y gastos con el tipo de cambio de cada movimiento, y presupuesto mensual.

Una pantalla "Hoy" junta la agenda del día, las tareas que vencen, los hábitos pendientes y el gasto del mes.

## Hipótesis clave

Creemos que una sola pantalla "Hoy" con agenda, tareas, hábitos y gasto del mes hará que no se pierdan pendientes y que el mes cierre dentro del presupuesto.
Sabremos que acertamos cuando se use a diario durante 4 semanas seguidas y el gasto mensual quede dentro del presupuesto en 2 de 3 meses.

## Lo que NO construimos

- App para equipos o familia: es personal (un usuario) en el MVP.
- Sincronización bancaria automática: los bancos bolivianos no ofrecen una API abierta conocida; los movimientos se cargan a mano.
- Asistente de IA que agende solo: queda como idea para después.

## Métricas de éxito

| Métrica | Meta | Cómo se mide |
|---|---|---|
| Días de uso seguidos | 28 | Registro de actividad |
| Tareas vencidas sin cerrar al final de la semana | < 5 | Panel |
| Meses dentro del presupuesto | 2 de 3 | Reporte de finanzas |

## Preguntas abiertas

- [ ] ¿Sincronizar con Google Calendar o con el calendario del celular, o basta con la agenda propia?
- [ ] ¿Recordatorios por notificación del navegador, por correo o por WhatsApp?
- [ ] ¿Qué cuentas de dinero se manejan (efectivo, bancos, billeteras) y en qué monedas?
- [ ] ¿Separar las finanzas del emprendimiento de motores de las personales? El sistema de motores ya lleva el negocio.

---

## Usuarios y contexto

**Usuario principal**
- **Quién**: el dueño de la app: Jefe de Sistemas de la clínica y emprendedor.
- **Comportamiento actual**: TBD, necesita investigación.
- **Detonante**: empieza el día, llega una actividad, hace un gasto o revisa la semana.
- **Estado de éxito**: abre "Hoy" y sabe qué hacer, qué hábito le falta y cuánto le queda del presupuesto.

**Trabajo por hacer**
Cuando empiezo el día, quiero ver en una pantalla mi agenda, mis pendientes, mis hábitos y mi presupuesto, para decidir rápido en qué uso el tiempo y el dinero.

**No usuarios**
Otras personas (sin cuentas compartidas en el MVP).

---

## Detalle de la solución

### Capacidades (MoSCoW)

| Prioridad | Capacidad | Justificación |
|---|---|---|
| Must | Pantalla "Hoy" | Núcleo del valor |
| Must | Agenda con bloques, actividades repetidas (diaria, semanal, días específicos, varias horas al día) y recordatorios | Pedido explícito |
| Must | Tareas por área con prioridad y fecha | Pedido explícito |
| Must | Hábitos diarios con racha | Pedido explícito |
| Must | Metas con pasos que se convierten en tareas | Pedido explícito |
| Must | Finanzas: cuentas en Bs y USD, movimientos con tipo de cambio, categorías y presupuesto mensual | Pedido explícito |
| Should | Revisión semanal y mensual guiada | Hábito de planificación |
| Should | Reporte de finanzas descargable (Excel/PDF) | Control |
| Could | Sincronización con Google Calendar | Pregunta abierta |
| Won't | Cuentas compartidas | Fuera del MVP |

### Alcance del MVP

"Hoy", agenda con repetición y recordatorios en el navegador, tareas, hábitos, metas con pasos y finanzas con presupuesto.

### Flujo de usuario

Abrir la app en el celular → "Hoy" muestra la agenda, las tareas, los hábitos y el presupuesto → marcar un hábito, cerrar una tarea, anotar un gasto → el domingo, la revisión semanal convierte los pasos de las metas en tareas de la semana.

---

## Enfoque técnico

**Factibilidad**: ALTA. Es un CRUD personal; lo más delicado son las repeticiones de agenda y los recordatorios.

**Notas de arquitectura**
- Repeticiones con reglas tipo RRULE (RFC 5545) guardadas como texto, expandidas en el servidor (ADR-0002).
- Recordatorios: Web Push en la PWA; correo como respaldo (validar en la fase 2).
- Dinero: el mismo patrón que el sistema de motores (centavos y tipo de cambio por movimiento).

**Riesgos técnicos**

| Riesgo | Probabilidad | Mitigación |
|---|---|---|
| Notificaciones push poco confiables en iPhone | M | PWA instalada y correo de respaldo |
| Repeticiones complejas (varias horas al día) | M | Librería RRULE probada y pruebas |
| Abandono por fricción al cargar gastos | A | Carga rápida desde "Hoy" en 2 toques |

---

## Fases de implementación

| # | Fase | Descripción | Estado | Paralelo | Depende | Plan PRP |
|---|---|---|---|---|---|---|
| 1 | Base y "Hoy" | Stack, PWA, inicio de sesión, pantalla "Hoy" vacía | pending | - | - | - |
| 2 | Agenda | Bloques, repeticiones y recordatorios | pending | con 3, 4 | 1 | - |
| 3 | Tareas, hábitos y metas | Pendientes por área, rachas, metas con pasos | pending | con 2, 4 | 1 | - |
| 4 | Finanzas | Cuentas Bs/USD, movimientos, presupuesto | pending | con 2, 3 | 1 | - |
| 5 | Revisiones y reportes | Revisión semanal y mensual, reportes | pending | - | 2, 3, 4 | - |

### Detalle de fases

**Fase 1: Base y "Hoy"**: app instalable en el celular. Éxito: se instala desde el navegador y abre "Hoy".

**Fase 2: Agenda**: actividades con repetición. Éxito: las 4 revisiones diarias aparecen cada día con su recordatorio.

**Fase 3: Tareas, hábitos y metas**: pendientes y avance. Éxito: un paso de meta se vuelve tarea y la racha de un hábito se mantiene.

**Fase 4: Finanzas**: dinero en dos monedas. Éxito: el gasto del mes en Bs y USD cuadra con los movimientos.

**Fase 5: Revisiones y reportes**: planificación periódica. Éxito: la revisión semanal arma la semana siguiente.

### Notas de paralelismo

Las fases 2, 3 y 4 son secciones independientes que solo comparten la pantalla "Hoy", que cada una alimenta por separado. Pueden ir en paralelo después de la fase 1.

---

## Registro de decisiones

| Decisión | Elección | Alternativas | Justificación |
|---|---|---|---|
| Una app o cuatro | Una app con cuatro secciones | Apps separadas | Decisión del dueño (2026-11-28) |
| Plataforma | PWA instalable | App nativa | Mismo stack web; se instala desde el navegador |
| Tipo de cambio | Por movimiento | Fijo | Mismo criterio que el sistema de motores |
