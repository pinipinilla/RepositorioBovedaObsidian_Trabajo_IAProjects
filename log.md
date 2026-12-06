# Log

Registro cronológico append-only de operaciones sobre la bóveda de empresa. Las entradas nuevas se añaden al **final** del archivo.

Formato estricto del encabezado:
```markdown
## [YYYY-MM-DD HH:MM] [claude|gemini] [equipo1|equipo2] [Proyecto|meta] | Título corto
```

Para consultar sin gastar tokens, filtra por proyecto con `rg`:
`rg -n "\[NombreProyecto\]" log.md`

---

## [2026-12-06 14:27] [gemini] [equipo1] [meta] | Inicialización de la bóveda Trabajo

Creada la estructura base LLM-Wiki de empresa en `F:\BovedasObsidian\Trabajo`:
- `CLAUDE.md`, `AGENTS.md`, `Inicio.md`, `index.md`, `log.md`, `.gitignore`
- `templates/` (`proyecto.md`, `procedimiento.md`, `handoff-resumen.md`)
- `wiki/proyectos/`, `wiki/arquitectura/`, `wiki/procedimientos/` y `raw/documentos/` (preparado para Fase 2).

## [2026-12-06 14:28] [gemini] [equipo1] [SplitDocumento] | Alta inicial de ficha técnica en bóveda Trabajo

Documentados flujo de 3 fases (`Agents.md`/`Goals.md`), pipeline OpenXML (`restore_consolidated_images.py`, `split_docx.py`, `validate_docx.py`, `validate_batch.py`), estado actual (489 `.docx` en `procedimientos/`) y errores resueltos.

## [2026-12-06 14:28] [gemini] [equipo1] [ScriptsInterflora] | Alta inicial desde handoff de Claude

Importado contexto técnico desde `.handoff/handoff-2026-06-24-1038.md` (API FloristGate/SWAN + Slack DM) redactando datos personales y dejando visibles las decisiones abiertas para implementar en cualquier equipo o agente.

