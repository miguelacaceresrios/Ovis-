<p align="center">
  <img src="assets/banner.svg" alt="Ovis canadensis — Stack Técnico (Ruta C)" width="100%">
</p>

# Ovis canadensis — Stack Técnico (Ruta C)

Plataforma de comunicación autoalojada con texto, voz, video, búsqueda y archivos. Este documento define el stack y las decisiones técnicas de la Ruta C (funcionalidad completa, despliegue a largo plazo).

> [!NOTE]
> **Fase de diseño.** Todavía no hay nada desplegado. Las decisiones abiertas están en [Decisiones pendientes](#4-decisiones-pendientes).

## Cuál elegir

| | C1 — Fluxer | C2 — Matrix |
| :--- | :--- | :--- |
| **Elegir si…** | Se quiere una experiencia tipo Discord y no hace falta conectar con Discord | Hace falta puente con Discord u otras plataformas |
| **Voz y video** | LiveKit | Element Call + LiveKit |
| **Puente a Discord** | No | Sí (mautrix-discord) |
| **Despliegue** | Docker Compose (~20 contenedores) | Playbook Ansible (lo automatiza casi todo) |
| **Madurez** | Proyecto joven, por validar | Muy madura |
| **Riesgo principal** | Continuidad del proyecto | Más piezas que operar; ToS de Discord en modo puppeting |

**Regla rápida:** si el puente a Discord es imprescindible → C2. Si no, depende de la evaluación de madurez de Fluxer.

---

## 1. Variante C1 — Fluxer

Plataforma de chat autoalojada que reimplementa la experiencia de Discord. El despliegue oficial son unos veinte contenedores con Docker Compose.

| Componente | Tecnología | Función |
| :--- | :--- | :--- |
| API | TypeScript | Lógica de negocio y endpoints HTTP |
| Gateway | Erlang | WebSocket en tiempo real |
| Voz y video | LiveKit | SFU de audio y video |
| Mensajería interna | NATS | Comunicación entre servicios |
| Caché | Valkey | Almacenamiento en memoria |
| Búsqueda | Meilisearch | Búsqueda de mensajes |
| Archivos | SeaweedFS | Objetos y adjuntos |
| Base de datos | PostgreSQL | Persistencia principal |
| Proxy y TLS | Caddy | Reverse proxy y certificados |

**A favor:** voz, video, búsqueda y archivos de serie; experiencia nativa tipo Discord.

**En contra:**

- Sin puente a Discord.
- Muchos servicios que mantener y actualizar.
- **Madurez sin validar.** Antes de comprometerse, revisar actividad del repositorio, número de mantenedores, licencia y ritmo de releases.

---

## 2. Variante C2 — Matrix con puentes

Matrix es un protocolo abierto y federado. El homeserver es Synapse; los usuarios entran con Element (web/escritorio) o Element X (móvil). Las llamadas usan Element Call, que corre sobre LiveKit, el mismo SFU que C1.

| Componente | Tecnología | Función |
| :--- | :--- | :--- |
| Homeserver | Synapse | Núcleo del protocolo |
| Autenticación | Matrix Authentication Service (MAS) | Login OIDC, necesario para Element X |
| Base de datos | PostgreSQL | Persistencia de Synapse y MAS |
| Clientes | Element / Element X | Web, escritorio y móvil |
| Voz y video | Element Call + LiveKit | Llamadas grupales |
| Puente a Discord | mautrix-discord | Sincroniza mensajes con Discord |
| Proxy y TLS | Caddy o Traefik (según el playbook) | Reverse proxy y certificados |

**Despliegue:** [matrix-docker-ansible-deploy](https://github.com/spantaleev/matrix-docker-ansible-deploy). Un solo playbook instala y actualiza todos los componentes anteriores. Es lo que hace viable C2 para una persona sola.

**Homeserver alternativo:** [Tuwunel](https://github.com/matrix-construct/tuwunel) (Rust, sucesor de conduwuit). Usa mucha menos memoria que Synapse, pero es menos maduro y la compatibilidad con bridges es menor. Solo vale la pena con hardware muy justo.

### Puente a Discord: qué modo usar

| Modo | Cómo funciona | Riesgo |
| :--- | :--- | :--- |
| **Bot / relay** | Un bot de Discord reenvía los mensajes de los usuarios de Matrix | Permitido por Discord. Se ve menos natural |
| **Puppeting** | Cada usuario conecta su propia cuenta de Discord | Funciona como *self-bot*: **va contra los ToS de Discord** y puede acabar en suspensión de la cuenta |

> [!WARNING]
> Usar **bot / relay** por defecto. Puppeting solo para quien acepte el riesgo de forma explícita.

**A favor:** protocolo abierto; puentes a Discord, Telegram, IRC y más; despliegue reproducible.

**En contra:** Synapse consume bastante memoria; más piezas en juego (MAS, Element Call, bridges).

---

## 3. Requisitos comunes

### Hardware

| Recurso | Mínimo | Recomendado |
| :--- | :--- | :--- |
| CPU | 2 núcleos | 4 núcleos |
| RAM | 4 GB | 8 GB |
| Disco | 20 GB | 50 GB+ (crece con adjuntos, media e índice de búsqueda) |

Con 4 GB, C1 va justo (Meilisearch, PostgreSQL y LiveKit son los que más consumen). C2 aguanta con 4 GB si hay pocos usuarios y la federación está cerrada; unirse a salas federadas grandes dispara la memoria de Synapse.

### Red

- Un dominio propio con DNS apuntando al servidor. C2 necesita además varios subdominios (homeserver, Element, Element Call…); el playbook indica cuáles.
- IP pública. **Con CGNAT o IP dinámica (habitual en conexiones domésticas) la voz no funciona** sin un VPS o un túnel que soporte UDP.

| Puerto | Protocolo | Uso |
| :--- | :--- | :--- |
| 80, 443 | TCP | HTTP/HTTPS |
| 7881 | TCP | LiveKit, respaldo por TCP |
| 50000–60000 | UDP | LiveKit, audio y video |
| 3478 | UDP | TURN (incluido en LiveKit) |
| 8448 | TCP | Federación Matrix (solo C2 y solo si se federa; se puede delegar al 443) |

Los rangos exactos dependen de la configuración final.

### Backups

| Qué | Cómo | Cuándo |
| :--- | :--- | :--- |
| PostgreSQL | `pg_dump` programado | Diario |
| Archivos y media | Copia de volúmenes (SeaweedFS en C1, media store en C2) | Diario |
| Secretos y configuración | `.env`, clave de firma del homeserver, config del bridge | En cada cambio |
| Copia externa | `restic` o `borg` hacia almacenamiento fuera del servidor | Diario |

> [!IMPORTANT]
> Perder la **clave de firma del homeserver** (C2) obliga a rehacer la identidad del servidor ante la federación. Un backup no cuenta hasta haber probado la restauración.

---

## 4. Decisiones pendientes

1. **¿El puente a Discord es imprescindible?** Decide entre C1 y C2.
2. **Usuarios esperados** (10 / 50 / 500). Define hardware y Synapse vs. Tuwunel.
3. **Dónde corre:** VPS o servidor doméstico. En casa, comprobar CGNAT antes de nada.
4. **Quién lo mantiene** y con qué disponibilidad.
5. **Dominio** y si se quiere federar con otros servidores Matrix.

## 5. Próximos pasos

1. [ ] Responder las decisiones pendientes.
2. [ ] Evaluar la madurez de Fluxer (actividad, mantenedores, licencia, releases).
3. [ ] Prueba de concepto de la variante elegida en un VPS de 4–8 GB: texto, una llamada de voz y, en C2, el puente a Discord en modo bot.
4. [ ] Backups automáticos con una restauración probada.
5. [ ] Monitoreo básico (Uptime Kuma) y SMTP para recuperar cuentas.
6. [ ] Más adelante, si hace falta: moderación (Draupnir en C2), SSO (Authentik o Keycloak), más bridges, federación abierta.

---

## 6. Estructura del repositorio

Propuesta; se irá creando a medida que avance el proyecto.

```text
Ovis-/
├── README.md
├── .gitignore              # Excluye .env, secretos y datos
├── assets/
│   └── banner.svg
├── docs/
│   └── decisiones/         # Una nota por decisión tomada (ADR)
├── c1-fluxer/
│   ├── docker-compose.yml  # Adaptado del compose oficial
│   ├── .env.example
│   └── Caddyfile
├── c2-matrix/
│   └── inventory/          # Variables del playbook Ansible
└── scripts/
    └── backup.sh           # pg_dump + volúmenes + copia externa
```

> [!CAUTION]
> El inventario de Ansible (`vars.yml`) y los `.env` contienen contraseñas y claves. **Nunca se suben al repositorio**: solo plantillas `.example`.
