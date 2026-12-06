# CLAUDE.md — Esquema de la bóveda Trabajo (LLM-Wiki)

Esta bóveda es la **base de conocimiento de proyectos y procedimientos de empresa** compartida entre **Claude** y **Gemini / Antigravity** en todos los equipos del usuario (`F:\BovedasObsidian\Trabajo` en Equipo 1 y `C:\trabajo\BovedasObsidian\Trabajo` en Equipo 2).

Su objetivo es que cualquier agente retome el desarrollo, entienda la arquitectura (`graphify`), conozca qué hizo el agente anterior y resuelva fallos **consumiendo el mínimo de tokens posible**.

---

## 1. Regla de oro de eficiencia (Carga progresiva en 3 niveles)

Nunca leas toda la bóveda ni varios proyectos a la vez:

1. **Nivel 0 (arranque):** lee únicamente `index.md` (~1 línea por proyecto) para saber qué existe y dónde está.
2. **Nivel 1 (proyecto concreto):** cuando la tarea trate sobre `<Proyecto>`, lee **únicamente** `wiki/proyectos/<Proyecto>.md` y busca las últimas entradas relevantes en `log.md` filtrando por `[<Proyecto>]` (con `rg` o lectura parcial del final), nunca el historial entero.
3. **Nivel 2 (código y análisis profundo):** salta directamente a las rutas de código listadas en la ficha (`C:\trabajo\...` o `C:\trabajo\AIProjects\...`), a su `graphify-out/GRAPH_REPORT.md` o a su `.handoff/` más reciente.

---

## 2. Estructura

```text
/
├── CLAUDE.md              Esquema y reglas para Claude
├── AGENTS.md              Puntero equivalente para Gemini / Antigravity
├── Inicio.md              Portada navegable en Obsidian
├── index.md               Catálogo compacto (Nivel 0: 1 línea por página)
├── log.md                 Registro cronológico append-only parseable
├── templates/             Plantillas de ficha de proyecto, procedimiento y handoff
├── raw/                   Fuentes inmutables (reservado para Fase 2: documentos)
│   └── documentos/        Hueco preparado para .docx / .pdf futuros
└── wiki/
    ├── proyectos/         1 ficha técnica por proyecto de empresa
    ├── arquitectura/      Integraciones y patrones entre sistemas
    └── procedimientos/    Procedimientos operativos y guías reproducibles
```

---

## 3. Convenciones de archivos

### Nombres
- Fichas de proyecto: `wiki/proyectos/<NombreProyecto>.md` (coincidiendo con el nombre de carpeta del proyecto cuando sea claro).
- Enlaces internos: usar `[[NombrePagina]]` de Obsidian para mantener vivo el graph view.
- Sin páginas huérfanas: toda página nueva en `wiki/` debe figurar en `index.md`.

### Frontmatter obligatorio en `wiki/proyectos/<Proyecto>.md`

```yaml
---
tipo: proyecto
dominio: empresa
estado: activo | mantenimiento | pausado | archivado
ultima_actualizacion: YYYY-MM-DD
ultimo_agente: claude | gemini
ultimo_equipo: equipo1 | equipo2
ruta_local: C:\trabajo\...
repo_git: ""
tiene_graphify: false
tags: [empresa]
---
```

---

## 4. Operaciones

### 4.1 Ingest / Actualización tras trabajar en un proyecto
1. Sincroniza antes si hay remoto (`git pull --ff-only`, sin pisar cambios locales sin avisar).
2. Lee en el proyecto origen **solo** lo necesario para entender arquitectura, nuevas funcionalidades y depuración: estructura de ficheros clave, `CLAUDE.md`/`AGENTS.md`/`README.md`, `graphify-out/GRAPH_REPORT.md` (si existe) y `.handoff/` reciente.
3. Actualiza únicamente:
   - `wiki/proyectos/<Proyecto>.md` (estado actual, qué hizo el último agente, arquitectura, ficheros clave, decisiones, errores resueltos, comandos y pendientes).
   - `index.md` (1 línea concisa para `<Proyecto>`).
   - `log.md` añadiendo al **final** una línea con formato estricto:
     `## [YYYY-MM-DD HH:MM] [claude|gemini] [equipo1|equipo2] [Proyecto] | <resumen corto>`
4. No vuelques bloques extensos de código dentro de la bóveda: guarda el mapa de ficheros y el porqué técnico.

### 4.2 Query (consultar antes de actuar)
1. Lee `index.md` (Nivel 0).
2. Lee solo `wiki/proyectos/<Proyecto>.md` y las últimas líneas de `log.md` de ese proyecto (Nivel 1).
3. Responde o actúa directamente sobre los ficheros señalados en el disco (Nivel 2).

### 4.3 Lint (chequeo de salud)
Revisar periódicamente: páginas huérfanas, proyectos en `wiki/proyectos/` no listados en `index.md`, frontmatter incompleto, contradicciones entre fichas o secretos filtrados por error.

---

## 5. Seguridad y privacidad (INNEGOCIABLE)

- **Cero secretos:** nunca copiar contenido de `.env`, API keys, tokens, contraseñas, cadenas de conexión con credenciales ni `client_secret_*.json`.
- **Cero datos reales de clientes o personas:** si aparecen nombres, emails, teléfonos, direcciones o pedidos reales de clientes (p. ej. Interflora), redactar u omitir siempre antes de escribir en la wiki.
- **Solo proyectos de empresa:** los proyectos personales van en otra bóveda aparte (`Bookmarks` u otra bóveda personal).
