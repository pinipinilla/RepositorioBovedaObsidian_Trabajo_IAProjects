---
tipo: proyecto
dominio: empresa
estado: especificado
ultima_actualizacion: 2026-12-06
ultimo_agente: gemini
ultimo_equipo: equipo1
ruta_local: C:\trabajo\ScriptsInterflora
repo_git: ""
tiene_graphify: false
tags: [empresa, python, api, slack, swan]
---

# ScriptsInterflora

> Script standalone en Python (especificado, pendiente de implementar) para consultar pedidos pendientes en la API FloristGate/SWAN cuya `DeliveryDate` sea anterior o igual al día previo y enviar el resumen por mensaje directo de Slack a destinatarios configurables.

## Último estado y traspaso
- **Último agente / fecha:** `[claude]` — 2026-06-24 (`equipo1`, registrado en la bóveda por `[gemini]` el 2026-12-06).
- **Último cambio:** Especificación funcional completa capturada antes de escribir código; carpeta preparada solo con `.handoff/handoff-2026-06-24-1038.md`.
- **Último handoff:** `C:\trabajo\ScriptsInterflora\.handoff\handoff-2026-06-24-1038.md`.

## Arquitectura y ficheros clave (desarrollo y depuración)
- **Fuente de arquitectura:** `.handoff/handoff-2026-06-24-1038.md` (`tiene_graphify: false`).
- **Stack / runtime previsto:** Python + `requests` (y opcionalmente `slack_sdk` según método elegido para Slack).
- **Estructura prevista en diseño:**
  - `C:\trabajo\ScriptsInterflora\conf\` *(por crear)* — credenciales SWAN (`username`, `password`) y lista configurable de destinatarios Slack, leídas mediante `Path(__file__).parent / "conf"`.
  - Script principal `.py` *(por crear, p. ej. `get_pending_orders.py`)*:
    1. **Auth (`POST https://floristgate.com/swan_api/token`):** `application/x-www-form-urlencoded` con `grant_type=password` para obtener token Bearer de vida corta en runtime.
    2. **Consulta (`POST https://floristgate.com/swan_api/v4/message/get`):** `Direction=1`, `MessageType=1`, `MessageStatus=1`, `MessageDateMax="<AYER>T23:59:59.000Z"`.
    3. **Filtrado y proyección:** filtrar `OrderMessages` con `DeliveryDate <= ayer` y extraer únicamente `ToUnitMessageID`, `FromUnitMessageID`, `FromUnitID`, `DeliveryDate`, `GFSgateNumber`, `CreatedDate` + conteo total.
    4. **Notificación Slack:** DM configurable por defecto al usuario + destinatarios/grupos externos a código.

## Decisiones tomadas
- **2026-06-24 (`[claude]`):** Obtener el token en runtime en cada ejecución (nunca guardar tokens Bearer fijos).
- **2026-06-24 (`[claude]`):** Leer `conf/` con ruta relativa a `__file__` (no al directorio de trabajo actual) para que funcione desde tareas programadas.
- **2026-06-24 (`[claude]`):** Cumplimiento estricto de privacidad: prohibido guardar datos reales de destinatarios/pedidos o credenciales en el script, tests o fixtures.

## Problemas resueltos
- *(Sin ejecuciones ni errores previos registrados todavía; pendiente de implementación).*

## Comandos clave
```powershell
cd C:\trabajo\ScriptsInterflora
# Pendiente de implementar script principal y crear conf/
```

## Tareas pendientes
- [ ] Decidir formato del fichero de credenciales en `conf/` (`.env` / `.ini` / `.json`).
- [ ] Decidir mecanismo de Slack (Slack Web API `chat.postMessage` + `users.lookupByEmail` recomendado frente a Webhook fijo por soporte de DM y grupos).
- [ ] Confirmar el campo exacto del token en la respuesta JSON de `/swan_api/token` (previsiblemente `access_token`).
- [ ] Implementar paso 1 (auth), paso 2 (`message/get`), filtrado, envío Slack y manejo de errores HTTP.
