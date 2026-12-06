---
tipo: proyecto
dominio: empresa
estado: activo
ultima_actualizacion: 2026-12-06
ultimo_agente: gemini
ultimo_equipo: equipo1
ruta_local: C:\trabajo\AIProjects\SplitDocumento
repo_git: ""
tiene_graphify: false
tags: [empresa, python, openxml, docx, procedimientos]
---

# SplitDocumento

> Pipeline en Python sobre OpenXML (`zipfile` + `xml.etree.ElementTree`) para reparar imágenes perdidas en un documento maestro de Word (`.docx`), dividirlo por secciones (`Ttulo2`) en documentos individuales y validar su integridad estructural para Microsoft Word.

## Último estado y traspaso
- **Último agente / fecha:** `[gemini]` — 2026-12-06 (`equipo1`) — Alta inicial en la bóveda.
- **Último cambio:** Estado en disco verificado (`06/06/2026`): existen los scripts `restore_consolidated_images.py`, `split_docx.py`, `validate_docx.py` y `validate_batch.py`, y la carpeta `procedimientos/` contiene **489** archivos `.docx` generados.
- **Último handoff:** no existe `.handoff/` en la carpeta; las especificaciones viven en `Agents.md` y `Goals.md`.

## Arquitectura y ficheros clave (desarrollo y depuración)
- **Fuente de arquitectura:** inspección directa del directorio (`tiene_graphify: false`).
- **Stack / runtime:** Python estándar (`zipfile`, `xml.etree.ElementTree`, `unicodedata`, `re`, `shutil`). No depende de librerías propietarias de Office.
- **Puntos de entrada y módulos clave:**
  - `Agents.md` — reglas de flujo en 3 fases (preparación, prueba unitaria, generación masiva) y autonomía en el workspace.
  - `Goals.md` — requisitos de integridad OpenXML (`document.xml`, `document.xml.rels`, `[Content_Types].xml`) y flujo de validación.
  - `restore_consolidated_images.py` — recupera nodos XML de dibujo/imágenes desde `Procedimientos_Consolidado.docx` hacia `Procedimientos Nuevo Sistema_corregido.docx` generando `Procedimientos Nuevo Sistema_restaurado.docx`.
  - `split_docx.py` — divide el consolidado restaurado por encabezados de estilo `Ttulo2` en `procedimientos/`, manteniendo namespaces completos (`NAMESPACES_TO_REGISTER`).
  - `validate_docx.py` — función `validate_docx(docx_path)` que valida que el `.docx` es ZIP válido y contiene `[Content_Types].xml`, `word/document.xml` y `word/_rels/document.xml.rels` sin corrupción.
  - `validate_batch.py` — ejecuta `validate_docx` en lote sobre todos los `.docx` de `procedimientos/` (actualmente tiene ruta fija `c:\trabajo\AIProjects\SplitDocumento`).

## Decisiones tomadas
- **2026-06-06:** Manipular OpenXML directamente (`zipfile` + `ElementTree` con registro explícito de `NAMESPACES_TO_REGISTER`) en lugar de depender solo de `python-docx`, para evitar corrupción de relaciones de imágenes y conservar dibujos complejos.
- **2026-06-06:** Validar primero un caso de prueba unitario en Microsoft Word (p. ej. procedimiento 91 con relaciones de imágenes complejas) antes de lanzar el lote completo.
- **2026-06-06:** Pre-requisito de restauración de imágenes desde `Procedimientos_Consolidado.docx` porque la autorreparación previa de Word había eliminado nodos de imagen rotos en `_corregido.docx`.

## Problemas resueltos
- **Síntoma:** Word mostraba error de "contenido no legible" o perdía capturas al dividir el consolidado → **Causa:** relaciones huérfanas o rotas en `document.xml.rels`, namespaces no registrados al serializar XML y nodos eliminados durante la reparación de Word → **Solución:** `restore_consolidated_images.py` reinyecta dibujos desde el consolidado original, `split_docx.py` registra `NAMESPACES_TO_REGISTER` y `validate_docx.py` verifica ZIP + relaciones.

## Comandos clave
```powershell
cd C:\trabajo\AIProjects\SplitDocumento
python .\restore_consolidated_images.py
python .\split_docx.py
python .\validate_batch.py
```

## Tareas pendientes
- [ ] (Opcional) Parametrizar `workspace` en `validate_batch.py` si el proyecto se mueve de ruta.
- [ ] Enlazar o catalogar en Fase 2 los procedimientos resultantes en `wiki/procedimientos/` si se decide incorporarlos a la bóveda sin subir los `.docx` pesados.
