# Packet Tracer MCP — Edición Minimalista Local

Controla **Cisco Packet Tracer** con IA desde tu propio equipo: describe una red en lenguaje natural y tu agente la planifica, la despliega en vivo, configura routers/switches/PCs y verifica conectividad real con `ping` y simulación capa por capa.

> **Licencia MIT:** Sí, puedes usar, modificar y redistribuir libremente este proyecto manteniendo la atribución original (ver sección de [Créditos](#créditos-y-licencia)).

---

## Cómo se ve en acción

### 1. MCP Control Center (tu extensión compilada en local)
Interfaz minimalista integrada dentro de Packet Tracer con tema oscuro/claro automático, estado del puente en tiempo real, consola JavaScript y acciones rápidas en la pestaña **Tools**:

![MCP Control Center](assets/mcp-control-center.jpg)

### 2. Despliegue y simulación en vivo sobre el lienzo
Topologías creadas, cableadas, direccionadas y simuladas en tiempo real desde tu agente IA:

![Topología en Packet Tracer](assets/pt-topology.png)

---

## Por qué esta edición

- **Cero binarios `.pts` descargados de internet:** compilas tu propia extensión directamente dentro de Packet Tracer a partir de 4 archivos en texto plano (`1_Script_Engine/` y `2_Custom_Interfaces/`).
- **Seguridad local:** el puente HTTP escucha únicamente en `127.0.0.1:54321` con token por máquina guardado en `%LOCALAPPDATA%`, y si cierras la ventana del Control Center, el *File Bridge* sigue ejecutando comandos automáticamente.
- **Interfaz MCP Control Center mejorada:** además del registro de actividad y consola JS, incluye botones interactivos directos:
  - **List devices** — lista al instante todos los dispositivos del lienzo.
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

## Arquitectura

```text
Tu Agente IA (Antigravity / Claude / Cursor / Codex)
        │  MCP (stdio / :39400)
        ▼
Servidor Python local (.venv)
        │  HTTP Bridge (:54321 + token local)  ó  File Bridge (%LOCALAPPDATA%)
        ▼
MCP Control Center (tu propio .pts compilado en Cisco Packet Tracer)
        │  IpcAPI / Script Engine
        ▼
Cisco Packet Tracer (dispositivos, cables, CLI, pings y simulación en vivo)
```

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
