# Packet Tracer MCP — Edición Minimalista Local

![Packet Tracer MCP Banner](assets/hero-banner.jpg)

Controla **Cisco Packet Tracer** con IA desde tu propio equipo: describe una red en lenguaje natural y tu agente la planifica, la despliega en vivo, configura routers/switches/PCs y verifica conectividad real con `ping` y simulación capa por capa.

> **Licencia MIT:** Puedes usar, modificar y redistribuir libremente este proyecto manteniendo la atribución original (ver sección de [Créditos](#créditos-y-licencia)).

---

## Arquitectura y flujo en vivo

```mermaid
flowchart LR
    A["Agente IA<br/>(Antigravity / Claude / Cursor)"] -->|"MCP (stdio / :39400)"| B["Servidor Python Local<br/>(.venv + 111 tools)"]
    B -->|"HTTP Bridge :54321<br/>(Ventana abierta)"| C["MCP Control Center<br/>(Tu .pts en Packet Tracer)"]
    B -.->|"File Bridge %LOCALAPPDATA%<br/>(Ventana cerrada)"| D["Script Engine<br/>(core.js + main.js)"]
    C --> D
    D -->|"IpcAPI en vivo"| E["Cisco Packet Tracer<br/>(Topología, CLI, Pings, Simulación)"]
```

### Ciclo de despliegue y verificación

```mermaid
sequenceDiagram
    participant U as Usuario
    participant AI as Agente IA (MCP)
    participant PT as Packet Tracer (Control Center)
    U->>AI: "Crea una red con 1 Switch y 4 PCs y haz ping"
    AI->>PT: pt_add_device / pt_add_link / pt_host_ip_config
    PT-->>AI: Dispositivos y cables creados en vivo
    AI->>PT: pt_fast_forward (convergencia STP)
    AI->>PT: pt_verify_connectivity (ping real)
    PT-->>AI: 4/4 paquetes recibidos (0% pérdida)
    AI-->>U: Topología verificada + captura
```

---

## Cómo se ve en acción

### 1. MCP Control Center (tu extensión compilada en local)
Interfaz minimalista integrada dentro de Packet Tracer con tema oscuro/claro automático, estado del puente en tiempo real, consola JavaScript y acciones rápidas en la pestaña **Tools**:

![MCP Control Center](assets/mcp-control-center.jpg)

### 2. Despliegue y simulación en vivo sobre el lienzo
Topologías creadas, cableadas, direccionadas y simuladas en tiempo real desde tu agente IA:

![Topología en Packet Tracer](assets/pt-topology.png)

---

## Funciones interactivas del MCP Control Center

Además del registro de actividad y la consola JS integrada, la pestaña **Tools** incluye botones de acción directa:

- **List devices** — lista al instante todos los dispositivos del lienzo.
- **Show IPs & ports** — escanea las direcciones IPv4 configuradas en los puertos.
- **Quick Lab (SW + 2 PCs)** — despliega un laboratorio listo para hacer ping (`192.168.1.10` y `192.168.1.20`) en 1 clic.
- **Fast Forward (STP)** — adelanta el reloj de PT para converger puertos de switches al instante.
- **Toggle Simulation** — alterna entre modo *Realtime* y *Simulation*.
- **Reset Simulation** — limpia la lista de eventos y reinicia temporizadores.
- **Clear canvas** — vacía el lienzo activo en un clic.
- **Check bridge / Canvas summary / Reload token / Copy diagnostics**.

---

## Qué puedes hacer (111 herramientas MCP)

| Área | Capacidades principales |
| :--- | :--- |
| **Construcción** | Topologías completas desde una frase (`pt_full_build`), validación, auto-layout y despliegue en vivo |
| **Routing** | Rutas estáticas, OSPF, EIGRP, RIP, HSRP, BGP y QoS aplicados por CLI con verificación línea a línea |
| **Switching y Wi-Fi** | VLANs, trunks, router-on-a-stick, STP, Port Security, EtherChannel y Access Points |
| **Seguridad y Servicios** | ACLs, NAT, hardening (SSH, usuarios, banners), DHCP, DNS, HTTP y Email en `Server-PT` |
| **Verificación** | `ping` real desde PCs/routers, lectura de tablas MAC, rutas, OSPF, ARP, CDP y STP |
| **Simulación PDU** | Envío de PDUs simples, avance paso a paso y lectura de decisiones capa por capa |
| **Exámenes `.pka`** | Creación, apertura, marcado de ítems y calificación automática con el Activity Wizard |

---

## Instalación rápida (Windows)

1. **Clonar e instalar entorno local con `uv`:**
   ```powershell
   git clone https://github.com/lucasmdg/MCP-Packet-Tracer.git "C:\MCP packet tracer"
   cd "C:\MCP packet tracer"
   uv sync --extra ui
   ```
2. **Compilar tu extensión en Packet Tracer:** sigue la guía paso a paso en [PASO_A_PASO.md](PASO_A_PASO.md) usando las carpetas `1_Script_Engine\` y `2_Custom_Interfaces\`.
3. **Conectar tu cliente MCP** apuntando a:
   ```json
   {
     "mcpServers": {
       "packet-tracer": {
         "command": "C:\\MCP packet tracer\\.venv\\Scripts\\packet-tracer-mcp.exe",
         "args": ["--stdio"]
       }
     }
   }
   ```

---

## Créditos y Licencia

- Basado en el proyecto original **[MCP-Packet-Tracer](https://github.com/Mats2208/MCP-Packet-Tracer)** creado por **Mateo (`@Mats2208`)**, publicado bajo licencia **MIT**.
- Capa de Script Engine inspirada originalmente en **[PTBuilder](https://github.com/kimmknight/PTBuilder)** de **Kim Knight (`@kimmknight`)**.
- Distribuido bajo la misma **[Licencia MIT](LICENSE)**.

---

## Mapa de protocolos y tecnologías soportadas

```mermaid
graph TB
    MCP["Packet Tracer MCP (111 Tools)"]
    MCP --> R["Routing"]
    MCP --> S["Switching & Wi-Fi"]
    MCP --> SEC["Seguridad & Servicios"]
    MCP --> SIM["Simulación & Exámenes"]

    R --> R1["Estático / Flotante"]
    R --> R2["OSPF / EIGRP / RIP"]
    R --> R3["BGP / HSRP / QoS"]

    S --> S1["VLANs & Trunks (802.1Q)"]
    S --> S2["STP / EtherChannel"]
    S --> S3["Port Security & AP Wi-Fi"]

    SEC --> SEC1["ACLs Estándar/Extendidas"]
    SEC --> SEC2["NAT / PAT / Hardening SSH"]
    SEC --> SEC3["DHCP / DNS / HTTP / Email"]

    SIM --> SIM1["PDU paso a paso (Capas OSI)"]
    SIM --> SIM2["Pings reales & Tablas MAC"]
    SIM --> SIM3["Generador de exámenes .pka"]
```

---

## Ejemplos de prompts para empezar

- *"Crea una red con 1 switch 2960 y 4 PCs en la subred 172.16.10.0/24, haz ping entre ellos y simula el tráfico."*
- *"Construye 3 routers en triángulo con OSPF, DHCP en cada LAN y 2 PCs por router."*
- *"Audita la seguridad de todos los routers, configura SSH y añade una ACL."*
- *"Crea un examen práctico .pka de VLANs con 1 switch y 4 PCs en español."*

---

## Compatibilidad con clientes MCP

Funciona con cualquier cliente compatible con **Model Context Protocol (MCP)**:
- **Antigravity** (`~/.gemini/config/mcp_config.json`)
- **Claude Code** (`claude mcp add --scope user --transport stdio packet-tracer "--" ...`)
- **Cursor** (`~/.cursor/mcp.json`)
- **VS Code Copilot** (`.vscode/mcp.json`)
- **Codex / OpenCode**

---

## Simulación y Exámenes `.pka`

![Simulation & PKA Showcase](assets/simulation-showcase.jpg)

---

## Solución de problemas frecuentes (Troubleshooting)

Basado en los problemas más comunes reportados por la comunidad al automatizar Cisco Packet Tracer:

| Problema | Causa | Solución |
| :--- | :--- | :--- |
| **Windows Defender bloquea el `.pts`** | Un `.pts` descargado de internet no está firmado digitalmente | Compila tu propio `.pts` localmente dentro de Packet Tracer usando `1_Script_Engine/` y `2_Custom_Interfaces/` (ver [PASO_A_PASO.md](PASO_A_PASO.md)) |
| **El primer `ping` falla tras cablear un switch** | STP tarda ~30 s en pasar los puertos de naranja a verde (*Forwarding*) | Pulsa **Fast Forward (STP)** en el Control Center o usa `pt_fast_forward()` |
| **El puente HTTP `:54321` no responde** | El servidor MCP aún no ha arrancado o rotó el token | Inicia tu agente MCP, pulsa **Reload token** o usa **Health Check**; si cierras la ventana, el **File Bridge** toma el relevo |
| **Comandos IOS rechazados** | Packet Tracer no soporta el 100 % de IOS-XE | El servidor verifica cada línea y devuelve `rejected_lines` sin colgar Packet Tracer |
