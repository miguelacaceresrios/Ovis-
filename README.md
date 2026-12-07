<p align="center">
  <img src="assets/banner.svg" alt="Ovis canadensis — Stack Técnico (Ruta C)" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/estado-diseño-f59e0b" alt="Estado: diseño">
  <img src="https://img.shields.io/badge/C1-Fluxer-6366f1" alt="C1: Fluxer">
  <img src="https://img.shields.io/badge/C2-Matrix-0dbd8b" alt="C2: Matrix">
  <img src="https://img.shields.io/badge/voz%20y%20video-LiveKit-ef4444" alt="Voz y video: LiveKit">
  <img src="https://img.shields.io/badge/despliegue-Docker-2496ed" alt="Despliegue: Docker">
</p>

# Ovis canadensis — Stack Técnico (Ruta C)

Documento de arquitectura y decisiones técnicas para el despliegue de Ovis canadensis en su variante de funcionalidad completa.

> [!NOTE]
> **Estado:** idea inicial / fase de diseño. Las decisiones de este documento están abiertas a revisión (ver [sección 8](#8-decisiones-pendientes)).

## Resumen

| | C1 — Fluxer | C2 — Matrix |
| :--- | :--- | :--- |
| **Ideal para** | Experiencia tipo Discord nativa | Interoperabilidad y puente con Discord |
| **Voz y video** | LiveKit | Element Call + LiveKit |
| **Despliegue** | Docker Compose (~20 contenedores) | Playbook Ansible |
| **RAM recomendada** | 8 GB | 8 GB (menos con Tuwunel) |
| **Punto débil** | Proyecto joven, sin puente a Discord | Más piezas; riesgo de ToS en puppeting |

## Índice

1. [Alcance](#1-alcance)
2. [Variante C1 — Fluxer](#2-variante-c1--fluxer)
3. [Variante C2 — Matrix (Synapse) con puentes](#3-variante-c2--matrix-synapse-con-puentes)
4. [Comparativa](#4-comparativa)
5. [Backups](#5-backups)
6. [Red y puertos](#6-red-y-puertos)
7. [Hoja de ruta](#7-hoja-de-ruta)
8. [Decisiones pendientes](#8-decisiones-pendientes)
9. [Estructura del repositorio](#9-estructura-del-repositorio)

## 1. Alcance

La Ruta C define el stack de mayor madurez y cobertura funcional del proyecto. Está orientada a despliegues de largo plazo, con soporte para texto, voz, video, búsqueda, almacenamiento de archivos e interoperabilidad con plataformas externas.

Se contemplan dos variantes:

- **C1 — Fluxer**: plataforma tipo Discord, autoalojada, con funcionalidad completa.
- **C2 — Matrix (Synapse)**: protocolo descentralizado con puentes hacia Discord y llamadas mediante Element Call.

La elección entre ambas depende de si el requisito prioritario es la experiencia nativa (C1) o la interoperabilidad entre plataformas (C2).

---

## 2. Variante C1 — Fluxer

### 2.1 Descripción

Fluxer es una plataforma de chat autoalojada que reimplementa la experiencia de Discord con un stack moderno. Su despliegue oficial comprende aproximadamente veinte contenedores orquestados con Docker Compose.

### 2.2 Componentes

| Componente | Tecnología | Función |
| :--- | :--- | :--- |
| API | TypeScript | Lógica de negocio y endpoints HTTP |
| Gateway | Erlang | Conexiones WebSocket en tiempo real |
| Voz y video | LiveKit | SFU para audio y video |
| Mensajería interna | NATS | Comunicación entre servicios |
| Caché | Valkey | Almacenamiento en memoria |
| Búsqueda | Meilisearch | Indexación y búsqueda de mensajes |
| Almacenamiento de archivos | SeaweedFS | Objetos y adjuntos |
| Base de datos | PostgreSQL | Persistencia principal |
| Proxy y TLS | Caddy | Reverse proxy y certificados |
| Orquestación | Docker Compose | Despliegue de contenedores |

### 2.3 Requisitos

| Recurso | Mínimo | Recomendado |
| :--- | :--- | :--- |
| CPU | 2 núcleos | 4 núcleos |
| Memoria | 4 GB | 8 GB |
| Disco | 20 GB | 50 GB+ (crece con adjuntos e índice de búsqueda) |
| Software | Docker y Docker Compose | — |
| Red | Dominio apuntando al servidor, puertos UDP para LiveKit (ver [sección 6](#6-red-y-puertos)) | IP pública fija |

> [!TIP]
> El mínimo de 4 GB es ajustado para ~20 contenedores (Meilisearch, PostgreSQL, Erlang y LiveKit son los de mayor consumo). Para uso real se recomiendan 8 GB.

### 2.4 Evaluación

**Ventajas**

- Cobertura funcional completa: texto, voz, video, búsqueda y archivos.
- Ecosistema activo con SDKs de bots en múltiples lenguajes.
- Arquitectura moderna y mantenida.

**Limitaciones**

- Consumo de recursos elevado.
- El despliegue y el mantenimiento requieren experiencia en DevOps.
- No incorpora puente nativo hacia Discord.
- **Madurez por validar:** es un proyecto joven. Antes de adoptarlo a largo plazo conviene revisar actividad del repositorio, número de mantenedores, licencia y frecuencia de releases.

---

## 3. Variante C2 — Matrix (Synapse) con puentes

### 3.1 Descripción

Matrix es un protocolo de comunicación descentralizado. El homeserver se implementa con Synapse y los usuarios acceden mediante clientes como Element o Element X. La interoperabilidad con Discord se obtiene mediante bridges, siendo `mautrix-discord` la implementación de referencia.

Las llamadas de voz y video se resuelven con **Element Call** (MatrixRTC), que utiliza **LiveKit** como SFU, el mismo motor que emplea C1.

### 3.2 Componentes

| Componente | Tecnología | Función |
| :--- | :--- | :--- |
| Homeserver | Synapse (Python) | Núcleo del protocolo Matrix |
| Autenticación | Matrix Authentication Service (MAS) | Login OIDC, requerido por Element X |
| Base de datos | PostgreSQL | Persistencia del homeserver y de MAS |
| Cliente | Element / Element X | Interfaz de usuario (web, escritorio, móvil) |
| Voz y video | Element Call + LiveKit | Llamadas grupales mediante SFU |
| Bridge a Discord | mautrix-discord | Sincronización de mensajes con Discord |
| Proxy y TLS | Caddy | Reverse proxy y certificados |
| Despliegue | [matrix-docker-ansible-deploy](https://github.com/spantaleev/matrix-docker-ansible-deploy) | Playbook Ansible sobre contenedores Docker |

**Alternativa de homeserver:** [Tuwunel](https://github.com/matrix-construct/tuwunel) (Rust, sucesor de conduwuit). Consume una fracción de la memoria de Synapse, a cambio de menor madurez y compatibilidad más limitada con bridges. Se documenta como opción para hardware modesto.

### 3.3 Requisitos

| Recurso | Mínimo | Recomendado |
| :--- | :--- | :--- |
| CPU | 2 núcleos | 4 núcleos |
| Memoria | 4 GB | 8 GB |
| Disco | 20 GB | 50 GB+ (crece con media y salas federadas) |
| Software | Docker, Ansible (en la máquina de despliegue) | — |
| Red | Dominio y subdominios (`matrix.`, `element.`, `call.`, `auth.`), puertos UDP para LiveKit | IP pública fija |

> [!TIP]
> Synapse aumenta su consumo de memoria de forma notable al unirse a salas federadas grandes. Con federación cerrada y pocos usuarios, 4 GB puede ser suficiente.

### 3.4 Bridge a Discord: modos de operación

| Modo | Funcionamiento | Riesgo |
| :--- | :--- | :--- |
| **Puppeting** | Cada usuario conecta su cuenta de Discord; los mensajes aparecen como enviados por él | Equivale a un *self-bot*: **contraviene los Términos de Servicio de Discord** y puede derivar en suspensión de cuentas |
| **Bot / relay** | Un bot oficial de Discord reenvía los mensajes en nombre de los usuarios de Matrix | Permitido por Discord. La integración visual es menos natural |

> [!WARNING]
> **Decisión por defecto:** modo **bot / relay**. El puppeting solo se habilitaría con aceptación explícita del riesgo por parte de cada usuario.

### 3.5 Evaluación

**Ventajas**

- Protocolo abierto y descentralizado.
- Puentes oficiales y comunitarios hacia Discord, Telegram, IRC y otras plataformas.
- Interoperabilidad real entre plataformas.
- Voz y video sobre LiveKit mediante Element Call.
- Despliegue automatizado y reproducible con el playbook Ansible.

**Limitaciones**

- Consumo de recursos elevado (Synapse).
- Más piezas que coordinar (MAS, Element Call, bridges), aunque el playbook las gestiona.
- El bridge a Discord en modo puppeting implica riesgo de ToS.

---

## 4. Comparativa

| Criterio | C1 — Fluxer | C2 — Matrix + Bridge |
| :--- | :--- | :--- |
| Cobertura funcional | Alta | Alta |
| Puente a Discord | No nativo | Sí (mautrix-discord, modo bot recomendado) |
| Voz y video | LiveKit (nativo) | LiveKit (Element Call) |
| Consumo de recursos | Alto | Alto (Synapse) / Medio (Tuwunel) |
| Complejidad de despliegue | Alta | Media (con playbook Ansible) |
| Madurez del ecosistema | Joven, por validar | Muy maduro |
| Experiencia tipo Discord | Nativa | Aproximada |

---

## 5. Backups

Requisito común a ambas variantes.

| Elemento | Método | Frecuencia sugerida |
| :--- | :--- | :--- |
| PostgreSQL | `pg_dump` programado (cron o contenedor dedicado) | Diaria |
| Archivos / media | Copia de volúmenes (SeaweedFS en C1, media store en C2) | Diaria |
| Configuración y secretos | `.env`, claves de firma del homeserver, configuración del bridge | En cada cambio |
| Copia externa | Sincronización fuera del servidor (p. ej. `restic` o `borg` hacia almacenamiento remoto) | Diaria |

> [!IMPORTANT]
> Un backup no se considera válido hasta haber probado su restauración.

---

## 6. Red y puertos

LiveKit (presente en ambas variantes) requiere tráfico UDP directo. Sin él, la voz y el video fallan detrás de NAT.

| Puerto | Protocolo | Uso |
| :--- | :--- | :--- |
| 80, 443 | TCP | HTTP/HTTPS (Caddy) |
| 7881 | TCP | LiveKit RTC sobre TCP (respaldo) |
| 50000–60000 | UDP | LiveKit RTC (medios) |
| 3478 | UDP | TURN (incluido en LiveKit) |
| 8448 | TCP | Federación Matrix (solo C2, si se federa) |

> [!WARNING]
> Los rangos exactos dependen de la configuración final. En redes con CGNAT o IP dinámica se requiere un VPS o un túnel con soporte UDP.

---

## 7. Hoja de ruta

### Tier S — Aplicado en este documento

- [x] Corrección de voz y video en C2 (Element Call + LiveKit).
- [x] Requisitos de memoria recomendados en 8 GB.
- [x] Advertencia de ToS para el bridge a Discord y modo bot por defecto.
- [x] Plan de backups.

### Tier A — Aplicado en este documento / pendiente de validar

- [x] Despliegue de C2 con matrix-docker-ansible-deploy.
- [x] Matrix Authentication Service (MAS) en C2.
- [x] Tuwunel documentado como alternativa a Synapse.
- [x] Requisitos de red para LiveKit.
- [ ] Evaluación de madurez de Fluxer (actividad, mantenedores, licencia, releases).

### Tier B — Cuando exista un despliegue funcional

- [ ] Monitoreo: Uptime Kuma como mínimo; Prometheus + Grafana como objetivo.
- [ ] SMTP para verificación y recuperación de cuentas.
- [ ] SSO (Authentik o Keycloak) si se suman más servicios.
- [ ] Moderación en Matrix con Draupnir.

### Tier C — Opcional

- [ ] Federación abierta en C2 (iniciar cerrada).
- [ ] Bridges adicionales: Telegram, IRC.
- [ ] Variante C3 de referencia (Stoat, Zulip) para comparación.

---

## 8. Decisiones pendientes

1. **¿El puente a Discord es imprescindible?** Si lo es, C2 es la opción natural.
2. **Usuarios esperados** (10 / 50 / 500): define hardware y la elección Synapse vs. Tuwunel.
3. **Infraestructura:** VPS, servidor doméstico u otro. En casa, verificar CGNAT e IP dinámica.
4. **Mantenimiento:** quién opera el servicio y con qué disponibilidad.
5. **Dominio:** disponibilidad y si se desea federar con otros servidores Matrix.

---

## 9. Estructura del repositorio

Estructura propuesta; se irá creando a medida que avance el proyecto.

```text
Ovis-/
├── README.md               # Este documento
├── assets/
│   └── banner.svg
├── docs/
│   ├── decisiones/         # Registros de decisiones (ADR)
│   └── comparativa.md
├── c1-fluxer/
│   ├── docker-compose.yml  # Basado en el compose oficial de Fluxer
│   ├── .env.example
│   ├── Caddyfile
│   └── README.md
├── c2-matrix/
│   ├── inventory/          # Inventario y variables del playbook Ansible
│   ├── bridges/
│   │   └── mautrix-discord/
│   └── README.md
└── scripts/
    ├── backup.sh           # pg_dump + volúmenes + copia externa
    └── healthcheck.sh
```
