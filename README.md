# Packet Tracer MCP — Edición Minimalista Local

Controla **Cisco Packet Tracer** con IA desde tu propio equipo: describe una red en lenguaje natural y tu agente la planifica, la despliega en vivo, configura routers/switches/PCs y verifica conectividad real con `ping` y simulación paso a paso.

Esta edición está pensada para **máxima sencillez, limpieza y seguridad local**:
- **Sin binarios `.pts` descargados de internet:** compilas tu propia extensión directamente dentro de Packet Tracer a partir de 4 archivos en texto plano (`1_Script_Engine/` y `2_Custom_Interfaces/`).
- **Interfaz MCP Control Center mejorada:** diseño minimalista oscuro/claro adaptable a Packet Tracer con acciones interactivas directas en la pestaña **Tools** (*List devices*, *Fast Forward STP*, *Toggle Simulation*, *Reset Simulation*, *Check bridge*, *Canvas summary* y consola JS).
- **111 herramientas MCP:** topologías automáticas, OSPF/EIGRP/RIP/BGP/HSRP, VLANs/STP/EtherChannel, ACLs/NAT, simulación PDU capa por capa y generación de exámenes `.pka`.

---

## Arquitectura rápida

```text
Tu Agente IA (Antigravity / Claude / Cursor / Codex)
        │  MCP (stdio / :39400)
        ▼
Servidor Python local (.venv)
        │  HTTP Bridge (:54321 + token local)  ó  File Bridge (%LOCALAPPDATA%)
        ▼
MCP Control Center (tu propio .pts en Cisco Packet Tracer)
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
