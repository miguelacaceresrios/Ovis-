# Ovis canadensis — Stack Técnico (Ruta C)

Documento de arquitectura y decisiones técnicas para el despliegue de Ovis canadensis en su variante de funcionalidad completa.

## 1. Alcance

La Ruta C define el stack de mayor madurez y cobertura funcional del proyecto. Está orientada a despliegues de largo plazo, con soporte para texto, voz, video, búsqueda, almacenamiento de archivos e interoperabilidad con plataformas externas.

Se contemplan dos variantes:

- **C1 — Fluxer**: plataforma tipo Discord, autoalojada, con funcionalidad completa.
- **C2 — Matrix (Synapse)**: protocolo descentralizado con puentes hacia Discord.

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

### 2.3 Requisitos mínimos

| Recurso | Mínimo |
| :--- | :--- |
| CPU | 2 núcleos |
| Memoria | 4 GB |
| Disco | 20 GB |
| Software | Docker y Docker Compose |
| Red | Dominio apuntando al servidor |

### 2.4 Evaluación

**Ventajas**

- Cobertura funcional completa: texto, voz, video, búsqueda y archivos.
- Ecosistema activo con SDKs de bots en múltiples lenguajes.
- Arquitectura moderna y mantenida.

**Limitaciones**

- Consumo de recursos elevado.
- El despliegue y el mantenimiento requieren experiencia en DevOps.
- No incorpora puente nativo hacia Discord.

---

## 3. Variante C2 — Matrix (Synapse) con puentes

### 3.1 Descripción

Matrix es un protocolo de comunicación descentralizado. El homeserver se implementa con Synapse y los usuarios acceden mediante clientes como Element. La interoperabilidad con Discord se obtiene mediante bridges, siendo `mautrix-discord` la implementación de referencia.

### 3.2 Componentes

| Componente | Tecnología | Función |
| :--- | :--- | :--- |
| Homeserver | Synapse (Python) | Núcleo del protocolo Matrix |
| Base de datos | PostgreSQL | Persistencia del homeserver |
| Cliente | Element | Interfaz de usuario |
| Bridge a Discord | mautrix-discord | Sincronización de mensajes con Discord |
| Proxy y TLS | Caddy o Nginx | Reverse proxy y certificados |
| Orquestación | Docker Compose | Despliegue de contenedores |

### 3.3 Requisitos mínimos

| Recurso | Mínimo |
| :--- | :--- |
| CPU | 2 núcleos |
| Memoria | 4 GB |
| Disco | 20 GB |
| Software | Docker y Docker Compose |
| Red | Dominio y subdominio para federación (opcional) |

### 3.4 Evaluación

**Ventajas**

- Protocolo abierto y descentralizado.
- Puentes oficiales y comunitarios hacia Discord, Telegram, IRC y otras plataformas.
- Interoperabilidad real entre plataformas.

**Limitaciones**

- Consumo de recursos elevado.
- La experiencia de voz no alcanza la fluidez de las alternativas nativas.
- La configuración inicial es más compleja.

---

## 4. Comparativa

| Criterio | C1 — Fluxer | C2 — Matrix + Bridge |
| :--- | :--- | :--- |
| Cobertura funcional | Alta | Media |
| Puente a Discord | No nativo | Sí (mautrix-discord) |
| Consumo de recursos | Alto | Alto |
| Complejidad de despliegue | Alta | Alta |
| Madurez del ecosistema | Activo | Muy maduro |
| Voz y video | LiveKit (nativo) | Limitado |

---

## 5. Estructura del repositorio


Ovis canadensis
