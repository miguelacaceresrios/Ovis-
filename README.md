<p align="center">
  <img src="assets/banner.svg" alt="Ovis canadensis — Un espacio de comunidad propio" width="100%">
</p>

<p align="center">
  <b>Texto, voz, video y archivos en un servidor que controlamos nosotros.</b><br>
  <a href="#cuál-elegir">Cuál elegir</a> ·
  <a href="#1-variante-c1--fluxer">C1 Fluxer</a> ·
  <a href="#2-variante-c2--matrix-con-puentes">C2 Matrix</a> ·
  <a href="#3-requisitos">Requisitos</a> ·
  <a href="#5-próximos-pasos">Próximos pasos</a>
</p>

## Qué es Ovis

Un espacio de comunidad propio: canales de texto, salas de voz y video, búsqueda y archivos compartidos. Este documento define el stack de la **Ruta C**, la de funcionalidad completa, pensada para durar.

El nombre viene del borrego cimarrón (*Ovis canadensis*): vive en terreno propio, alto y difícil, y no se mueve de ahí. Esa es la idea.

### Principios

- **Nuestros datos, nuestro servidor.** Nada depende de una plataforma que pueda cambiar las reglas o cerrar.
- **Código abierto.** Todo el stack es libre y se puede auditar, migrar o bifurcar.
- **Simple de mantener.** Si una persona no puede operarlo sola, está mal diseñado.
- **Abierto hacia afuera cuando haga falta.** Poder conectar con otras comunidades sin obligarlas a mudarse.

> [!NOTE]
> **Fase de diseño.** Todavía no hay nada desplegado. Las decisiones abiertas están en [Decisiones pendientes](#4-decisiones-pendientes). Datos verificados a diciembre de 2026.

## Cuál elegir

| | C1 — Fluxer | C2 — Matrix |
| :--- | :--- | :--- |
| **Elegir si…** | La prioridad es una plataforma completa y simple de operar | La prioridad es conectar con otras plataformas y redes |
| **Voz y video** | LiveKit (incluido) | Element Call + LiveKit |
| **Interoperabilidad** | Ninguna | Puentes a Discord, Telegram, IRC y federación Matrix |
| **Despliegue** | Un contenedor con Docker Compose | Playbook Ansible (varios contenedores) |
| **RAM** | 2 GB mín. / 4 GB recomendado | 4 GB mín. / 8 GB recomendado |
| **Madurez** | Joven (enero de 2026), muy activo | Muy madura |
| **Riesgo principal** | Depende casi por completo de una persona | Más piezas que operar |

**Regla rápida:** si hay que conectar con comunidades que ya viven en otras plataformas → C2. Si no, C1 es bastante más simple de operar, siempre que se acepte el riesgo de depender de un solo mantenedor.

---

## 1. Variante C1 — Fluxer

[Fluxer](https://github.com/fluxerapp/fluxer) es una plataforma de comunidad autoalojada y de código abierto: servidores con canales de texto, voz y video, compartir pantalla, hilos, foros, roles y moderación. Los mismos clientes de escritorio y móvil sirven para la instancia oficial y para las autoalojadas.

### Arquitectura

Desde finales de 2026, **toda la instancia corre en un único contenedor**. Dentro, `fluxerd` arranca, vigila y reinicia cada parte. Todos los datos (base de datos, archivos, índice de búsqueda, certificados, claves y backups) viven en un único volumen, `fluxer-data`.

```mermaid
flowchart LR
    U(["Usuarios<br/>web · escritorio · móvil"])
    subgraph C["Contenedor fluxer"]
        direction LR
        E["Caddy<br/>HTTPS"] --> A["API<br/>TypeScript"]
        E --> G["Gateway<br/>Gleam"]
        A <--> Q["NATS"]
        G <--> Q
        A --> DB[("PostgreSQL")]
        A --> S["Meilisearch"]
        A --> F[("Archivos")]
        LK["LiveKit"]
    end
    U -- "443" --> E
    U -- "7881 / 7882 voz" --> LK
```

<details>
<summary><b>Detalle de componentes</b></summary>

| Parte | Tecnología | Función | ¿Opcional? |
| :--- | :--- | :--- | :--- |
| `fluxerd` | Go / Rust | Supervisor; incluye el proxy (Caddy) y la cola de mensajes (NATS) | No |
| API y worker | TypeScript | Lógica de negocio, endpoints HTTP, tareas en segundo plano | No |
| Gateway | Gleam (BEAM/Erlang) | WebSocket en tiempo real | No |
| Servicios Rust | Rust | Usuarios, mensajes, push, media-proxy, previsualización de enlaces… | Previews: sí |
| Base de datos | PostgreSQL | Persistencia; también caché y rate limits | Se puede usar uno externo |
| Archivos | Disco local | Adjuntos en el volumen de datos | Se puede usar S3 externo |
| Búsqueda | Meilisearch | Búsqueda de mensajes | Sí, o externo |
| Voz y video | LiveKit | SFU de audio y video | Sí, o en otra máquina |

Valkey y SeaweedFS solo aparecen en instalaciones antiguas; las nuevas no los usan.

</details>

### Evaluación de madurez

| Criterio | Estado |
| :--- | :--- |
| Antigüedad | Publicado en enero de 2026 (~11 meses) |
| Licencia | AGPL-3.0 |
| Actividad | Muy alta: commits y releases a diario |
| Comunidad | ~11 400 estrellas, ~900 forks en GitHub |
| Mantenedores | **Un desarrollador principal con ~96 % de los commits** |
| Alta disponibilidad | No: una instancia no puede correr en dos copias |
| Recuperación | Backup integrado (`fluxerd backup`); sin recuperación a un punto en el tiempo con la base incluida |

**A favor:** todo en un contenedor, instalación de unos minutos, backup integrado, requisitos bajos para lo que ofrece.

**En contra:**

- Isla cerrada: no se conecta con otras plataformas.
- **Riesgo de continuidad:** si el desarrollador principal lo deja, el proyecto queda en el aire. La licencia AGPL permite que la comunidad lo continúe con un fork, pero eso no está garantizado.
- La arquitectura cambia rápido (pasó de unos 20 contenedores a uno en pocos meses): habrá migraciones.

---

## 2. Variante C2 — Matrix con puentes

Matrix es un protocolo abierto y federado: cada servidor es independiente, pero puede hablar con el resto de la red y, mediante puentes, con otras plataformas. El homeserver es Synapse; los usuarios entran con Element (web/escritorio) o Element X (móvil). Las llamadas usan Element Call, que corre sobre LiveKit, el mismo SFU que C1.

```mermaid
flowchart LR
    U(["Usuarios<br/>Element · Element X"])
    subgraph S["Nuestro servidor"]
        T["Traefik<br/>HTTPS"] --> MAS["MAS<br/>login"]
        T --> SY["Synapse"]
        T --> EC["Element Call"]
        SY --> DB[("PostgreSQL")]
        SY --- BR["Puentes<br/>mautrix"]
        EC --> LK["LiveKit"]
    end
    U -- "443" --> T
    U -- "7881 / 7882 voz" --> LK
    BR --- X(["Otras plataformas"])
    SY -.- M(["Red Matrix<br/>(opcional)"])
```

<details>
<summary><b>Detalle de componentes</b></summary>

| Componente | Tecnología | Función |
| :--- | :--- | :--- |
| Homeserver | Synapse | Núcleo del protocolo |
| Autenticación | Matrix Authentication Service (MAS) | Login OIDC, necesario para Element X |
| Base de datos | PostgreSQL | Persistencia de Synapse y MAS |
| Clientes | Element / Element X | Web, escritorio y móvil |
| Voz y video | Element Call + LiveKit | Llamadas grupales |
| Puentes | mautrix-discord, mautrix-telegram… | Conectan salas con otras plataformas |
| Proxy y TLS | Traefik (por defecto en el playbook) | Reverse proxy y certificados |

</details>

**Despliegue:** [matrix-docker-ansible-deploy](https://github.com/spantaleev/matrix-docker-ansible-deploy). Un solo playbook instala y actualiza todos los componentes anteriores. Es lo que hace viable C2 para una persona sola.

**Homeserver alternativo:** [Tuwunel](https://github.com/matrix-construct/tuwunel) (Rust, sucesor de conduwuit). Usa mucha menos memoria que Synapse, pero es menos maduro y la compatibilidad con bridges es menor. Solo vale la pena con hardware muy justo.

### Puentes: modo de operación

Ejemplo con Discord, el caso más delicado por sus términos de servicio:

| Modo | Cómo funciona | Riesgo |
| :--- | :--- | :--- |
| **Bot / relay** | Un bot de Discord reenvía los mensajes de los usuarios de Matrix | Permitido por Discord. Se ve menos natural |
| **Puppeting** | Cada usuario conecta su propia cuenta de Discord | Funciona como *self-bot*: **va contra los ToS de Discord** y puede acabar en suspensión de la cuenta |

> [!WARNING]
> Usar **bot / relay** por defecto. Puppeting solo para quien acepte el riesgo de forma explícita.

**A favor:** protocolo abierto; federación y puentes a otras plataformas; despliegue reproducible; ecosistema con muchos mantenedores.

**En contra:** Synapse consume bastante memoria; más piezas en juego (MAS, Element Call, bridges).

---

## 3. Requisitos

### Hardware

| Recurso | C1 — Fluxer | C2 — Matrix |
| :--- | :--- | :--- |
| CPU | 2 núcleos | 2 núcleos (4 recomendado) |
| RAM | 2 GB mín. / 4 GB con uso intenso | 4 GB mín. / 8 GB recomendado |
| Disco | 20 GB+ (crece con adjuntos e índice) | 20 GB+ (crece con media y salas federadas) |
| Sistema | Linux 64 bits, Docker 24+ con Compose | Linux, Docker; Ansible en la máquina desde la que se despliega |

C2 aguanta con 4 GB si hay pocos usuarios y la federación está cerrada; unirse a salas federadas grandes dispara la memoria de Synapse.

### Red

- Un dominio propio con DNS apuntando al servidor. C2 necesita además varios subdominios (homeserver, Element, Element Call…); el playbook indica cuáles.
- IP pública. **Con CGNAT o IP dinámica (habitual en conexiones domésticas) la voz no funciona** sin un VPS o un túnel que soporte UDP.

| Puerto | C1 | C2 | Uso |
| :--- | :---: | :---: | :--- |
| 80/tcp, 443/tcp | ✔ | ✔ | HTTP/HTTPS |
| 443/udp | ✔ | | HTTP/3 |
| 7881/tcp | ✔ | ✔ | LiveKit, ICE por TCP |
| 7882/udp | ✔ | ✔ | LiveKit, audio y video |
| 3479/udp, 5350/tcp | | ✔ | TURN integrado en LiveKit |
| 30000–30020/udp | | ✔ | Rango de relay TURN |
| 8448/tcp | | Opcional | Federación Matrix (se puede delegar al 443) |

### Backups

| | C1 — Fluxer | C2 — Matrix |
| :--- | :--- | :--- |
| Cómo | `fluxerd backup` genera un único `.tar.zst` con base de datos, archivos, claves y certificados | `pg_dump` de PostgreSQL + copia del media store + configuración del playbook |
| Dónde se guarda por defecto | Dentro del propio volumen (`/var/lib/fluxer/backups`) | Donde se configure |
| Copia externa | Obligatoria: si se pierde el volumen, se pierden también los backups | `restic` o `borg` hacia almacenamiento fuera del servidor |

> [!IMPORTANT]
> Los backups contienen **todas las contraseñas y claves**: deben guardarse cifrados. En C2, perder la clave de firma del homeserver obliga a rehacer la identidad del servidor ante la federación. Un backup no cuenta hasta haber probado la restauración.

---

## 4. Decisiones pendientes

1. **¿Hay que conectar con comunidades en otras plataformas?** Decide entre C1 y C2.
2. **¿Es aceptable depender de un solo mantenedor (C1)?**
3. **Usuarios esperados** (10 / 50 / 500). Define hardware y Synapse vs. Tuwunel.
4. **Dónde corre:** VPS o servidor doméstico. En casa, comprobar CGNAT antes de nada.
5. **Quién lo mantiene** y con qué disponibilidad.
6. **Dominio** y si se quiere federar con otros servidores Matrix.

## 5. Próximos pasos

1. [ ] Responder las decisiones pendientes.
2. [x] Evaluar la madurez de Fluxer (ver [Evaluación de madurez](#evaluación-de-madurez)).
3. [ ] Prueba de concepto de la variante elegida en un VPS: texto, una llamada de voz y, en C2, un puente en modo bot.
4. [ ] Backups automáticos con copia externa y una restauración probada.
5. [ ] Monitoreo básico (Uptime Kuma) y SMTP para recuperar cuentas.
6. [ ] Más adelante, si hace falta: moderación (Draupnir en C2), SSO (Authentik o Keycloak), más bridges, federación abierta.

---

## 6. Estructura del repositorio

Propuesta; se irá creando a medida que avance el proyecto.

```text
Ovis-/
├── README.md
├── .gitignore              # Excluye .env, secretos, datos y backups
├── assets/
│   └── banner.svg
├── docs/
│   └── decisiones/         # Una nota por decisión tomada (ADR)
├── c1-fluxer/
│   ├── compose.yaml        # Basado en el compose oficial (un servicio)
│   └── fluxer.env.example
├── c2-matrix/
│   └── inventory/          # Variables del playbook Ansible
└── scripts/
    └── backup.sh           # Backup + copia externa cifrada
```

> [!CAUTION]
> `fluxer.env`, el inventario de Ansible (`vars.yml`) y los backups contienen contraseñas y claves. **Nunca se suben al repositorio**: solo plantillas `.example`.
