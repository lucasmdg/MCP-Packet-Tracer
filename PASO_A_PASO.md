# Mi propio MCP para Cisco Packet Tracer

Todo tu servidor MCP y el código fuente abierto de la extensión están instalados localmente en esta carpeta (`C:\MCP packet tracer`), sin depender de ningún archivo `.pts` descargado de internet.

## Estructura de esta carpeta

- `1_Script_Engine\` -> Contiene `core.js` y `main.js` (código JavaScript limpio que va en la pestaña **Script Engine** de Packet Tracer).
- `2_Custom_Interfaces\` -> Contiene `index.html` e `interface.js` (interfaz visual que va en la pestaña **Custom Interfaces** de Packet Tracer).
- `proyectos\` -> Carpeta donde el MCP guardará tus redes (`.pkt`), exámenes (`.pka`), planes y capturas.
- `.venv\` -> Entorno local de Python ya instalado y conectado a Antigravity.
- `src\` -> Código fuente completo en Python de las 111 herramientas MCP.

---

## Paso a paso para crear y activar tu extensión dentro de Cisco Packet Tracer (solo se hace una vez)

Al compilar el módulo tú mismo desde dentro de tu propio Cisco Packet Tracer usando los archivos `.js` y `.html` en texto plano, **Packet Tracer genera tu propio archivo `.pts` local** sin bloqueos de descargas externas.

### Paso 1: Abrir el creador de módulos en Packet Tracer
1. En Cisco Packet Tracer, ve al menú superior:
   **Extensions → Scripting → New PT Script Module**

### Paso 2: Configurar la pestaña `General`
1. Haz clic en la pestaña **General** (arriba).
2. Rellena los datos básicos:
   - **Name:** `MCP-Control-Center` (o `Mi MCP Packet Tracer`)
   - **ID:** `com.usuario.mcp`
3. Baja un poco en esa misma pestaña hasta la sección **Startup** y selecciona:
   - **On Startup**
4. Baja hasta abajo del todo a **Security Privileges** y **marca todas las casillas** (para permitir que el MCP cree dispositivos, lea archivos del puente local en `%LOCALAPPDATA%\packet-tracer-mcp`, use IPC y controle la simulación).

### Paso 3: Cargar los scripts en la pestaña `Script Engine` (¡IMPORTANTE EL ORDEN!)
1. Haz clic en la pestaña **Script Engine**.
2. Si aparece algún archivo vacío en la lista de la izquierda, selecciónalo y pulsa el botón **`-`** para quitarlo.
3. Pulsa el botón **`Import`** (abajo) y selecciona **PRIMERO**:
   `C:\MCP packet tracer\1_Script_Engine\core.js`
4. Vuelve a pulsar **`Import`** y selecciona **SEGUNDO**:
   `C:\MCP packet tracer\1_Script_Engine\main.js`
   *(Verifica en la columna izquierda que `core.js` esté arriba y `main.js` debajo).*

### Paso 4: Cargar la ventana en la pestaña `Custom Interfaces`
1. Haz clic en la pestaña **Custom Interfaces**.
2. Pulsa el botón **`Import Dir`** (o `Import` dos veces) y selecciona la carpeta:
   `C:\MCP packet tracer\2_Custom_Interfaces`
   *(Verás que aparecen `index.html` e `interface.js` en la columna izquierda).*

### Paso 5: Exportar tu propio `.pts` local
1. Vuelve a la primera pestaña (**Info**).
2. Abajo del todo, en **6. Saving**, pulsa el botón **`Export`**.
3. Guárdalo dentro de esta misma carpeta como:
   `C:\MCP packet tracer\Mi-MCP-Packet-Tracer.pts`
4. Cierra la ventana *Scripting - New PT Script Module*.

### Paso 6: Registrar y arrancar tu módulo en Packet Tracer
1. En el menú superior de Packet Tracer ve a:
   **Extensions → Scripting → Configure PT Script Modules**
2. Pulsa **`Add...`** y selecciona el archivo que acabas de crear:
   `C:\MCP packet tracer\Mi-MCP-Packet-Tracer.pts`
3. Confirma los permisos (**OK** / **Yes**) y asegúrate de que aparezca como **Running** (o pulsa **Start** si sale *Stopped*).
4. Verás en el menú **Extensions → MCP BUILDER** y se abrirá la ventana **MCP Control Center** conectada automáticamente al puente local (`127.0.0.1:54321`).

---

## Cómo probarlo conmigo en Antigravity

Una vez tengas la ventana **MCP Control Center** abierta en Packet Tracer, simplemente pídeme en el chat:
- *"Comprueba el estado del puente de Packet Tracer"*
- *"Crea una red con 1 switch y 2 PCs en Packet Tracer y haz ping entre ellos"*
- *"Construye 3 routers en triángulo con OSPF, DHCP y 2 PCs por cada router"*
