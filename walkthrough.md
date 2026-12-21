# Walkthrough: Integración de REA MCP en MCP LinkedIn (Fase 19)

## 📌 1. Visión General y Objetivos de la Integración

Esta fase implementa la integración técnica y funcional entre el motor de ingeniería inversa y telemetría **REA MCP** y el servidor de automatización **MCP LinkedIn**, resolviendo la fragilidad estructural del raspado por selectores DOM (CSS/Ember.js) y desplegando una arquitectura híbrida de alta resiliencia.

### Las 4 Sinergias Estratégicas
1. **Sinergia A (Voyager API)**: Lectura directa de endpoints privados `/voyager/api/` (protocolo Rest.li / GraphQL), extrayendo perfiles, feeds, puestos y empresas como JSON estructurado nativo sin dependencia de clases CSS.
2. **Sinergia B (Diagnóstico Pasivo Pre-Vuelo)**: Auditoría atómica de cookies y frescura de sesión mediante CDP pasivo sin evaluar JavaScript, sin clics y sin provocar bucles de redirección `HTTP 302` / Cloudflare `Clear-Site-Data`.
3. **Sinergia C (Arquitectura Móvil Android)**: Mapeo de cabeceras de firma y rutas móviles oficiales (`com.linkedin.android`), con decodificación empírica de manifiestos binarios AXML sin stubs ni datos inventados.
4. **Sinergia D (Calibración Algorítmica de Dwell Time)**: Análisis estático de telemetría de LinkedIn (`li-tracking.js`), descubriendo los umbrales empíricos de retención (<1.0s micro-dwell, $\ge$1.5s qualified, $\ge$4.0s high-engagement) y click-to-expand ("Ver más") para optimizar los ganchos y el alcance orgánico.

---

## 🏗️ 2. Arquitectura de Módulos Implementada

```mermaid
flowchart TD
    subgraph ClientLayer["FastMCP Server (linkedin_server.py)"]
        Tools["37 Herramientas MCP"]
        Router{"Routing Híbrido"}
    end

    subgraph REASynergies["Sinergias REA MCP"]
        Voyager["linkedin_voyager.py<br/>(API Privada Voyager Rest.li 2.0)"]
        Preflight["linkedin_preflight.py<br/>(Diagnóstico Pasivo CDP 0.05s)"]
        Mobile["linkedin_mobile_api.py<br/>(Rutas Android + Parser AXML Real)"]
        Dwell["linkedin_dwell.py<br/>(Dwell Time & Telemetría Algorítmica)"]
    end

    subgraph FallbackLayer["Capa de Ejecución y Escritura"]
        CDP["linkedin_cdp.py<br/>(WebSocket Pasivo Brave 9222)"]
        Playwright["Playwright Headless<br/>(Escritura Tiptap e Imágenes)"]
        DOMFallback["linkedin_extended.py<br/>(Fallback Selectores DOM)"]
    end

    Tools --> Router
    Router -->|Lectura Rápida JSON| Voyager
    Router -->|Verificación Silenciosa| Preflight
    Router -->|Inteligencia Editorial| Dwell
    Router -->|Auditoría APK Android| Mobile
    Router -->|Publicar / Comentar| CDP
    Voyager -.->|Fallback si API cambia| DOMFallback
```

---

## ⚖️ 3. Auditoría del Árbitro Adversarial (The Gauntlet Loop)

### Balance de Rondas
- **Total Rondas Ejecutadas**: 2
- **Veredicto Final**: **APROBADO Y CERTIFICADO (100% DEL LISTÓN SUPERADO)**

### Registro de Objeciones y Correcciones

| Ronda | Componente / Archivo | Objeción del Árbitro (Qué y Dónde) | Corrección Aplicada | Estado |
| :---: | :--- | :--- | :--- | :---: |
| 1 | `linkedin_mobile_api.py:127-148` | Hardcoding de valores ficticios (versiones, permisos fijos) en inspección de APK | Eliminadas constantes simuladas; implementado decodificador nativo AXML del pool de cadenas binario con conteos reales de dex, so y permisos. | **Resuelto** |
| 1 | `README.md` / `README_EN.md` | Desfase documental y ruptura de la Barrera de Salida Universal (catálogo en 32 en vez de 37) | Sincronizados ambos READMEs y `GUIA_USO.md` con paridad bilingüe, versión v1.2.0, catálogo de 37 tools y Sección G completa. | **Resuelto** |
| 1 | `pyproject.toml:37-43` | Dependencia `websockets` faltante para `linkedin_cdp.py` | Añadido `"websockets>=12.0"` a `dependencies` en `pyproject.toml`. | **Resuelto** |
| 1 | `linkedin_server.py:1489-1534` | Las herramientas Voyager lanzaban Playwright headless concurrente violando la Regla II.32 | Se verifica primero si Brave CDP está activo (`is_brave_cdp_available`) y se consulta mediante `BraveLinkedInCDP` por WebSocket pasivo sin subprocesos concurrentes. | **Resuelto** |
| 1 | `linkedin_dwell.py:14, 150-176` | `THRESHOLD_MICRO_DWELL_SEC` era código muerto y textos vacíos computaban DTPI=35 | Guarda atómica implementada: cadenas vacías devuelven explícitamente `dtpi=0.0`, `dwell=0.0` y `expand=0.0`. Umbral de 1.0s plenamente integrado. | **Resuelto** |
| 1 | `linkedin_voyager.py:124, 282` | Omisión de la colección `elements` en Dash API | Añadida inspección de `raw.get("elements", [])[0]` en `parse_profile` y `parse_job_posting`. | **Resuelto** |
| 1 | `dist/` | Faltaban los paquetes compilados oficiales de v1.2.0 | Compilados con `python -m build`: `mcp_linkedin-1.2.0-py3-none-any.whl` y `mcp_linkedin-1.2.0.tar.gz`. | **Resuelto** |

### Certificación del Listón de Aceptación (C1 - C7)
- [x] **C1 (Zero Mocks / Stubs)**: Certificado con 0 stubs en lógica de producción y parsers basados en fuentes primarias.
- [x] **C2 (Voyager API Rest.li Desacoplado)**: Certificado con deserialización JSON pura para perfiles, feed y empleos.
- [x] **C3 (Diagnóstico Pasivo Pre-Vuelo)**: Certificado mediante WebSocket pasivo (`Storage.getCookies`) sin bucles de redirección.
- [x] **C4 (Mapeo Móvil Android y Enlace REA)**: Certificado con catálogo de rutas móviles y parser AXML binario empírico.
- [x] **C5 (Métricas Empíricas de Dwell Time)**: Certificado con umbrales de 1.0s, 1.5s y 4.0s, DTPI y visibilidad de corte fold.
- [x] **C6 (Auditoría AST Limpia)**: Certificado con 10/10 archivos pasando `verify_ast_clean.py` con 0 NameError.
- [x] **C7 (Paridad Bilingüe y Exit Gate)**: Certificado con paridad total en `README.md`, `README_EN.md` y `GUIA_USO.md`.


---

## Actualización y Blindaje Post-Migración: SDK MCP 2.x (31/10/2026)
- **Cabecera Dual FastMCP 2.x**: En `linkedin_server.py` se implementó `try: from mcp.server.mcpserver import MCPServer as FastMCP except (ImportError, ModuleNotFoundError): from mcp.server.fastmcp import FastMCP` e inyección de `sys.path` dinámico.

---

## Integración `strix-security-audit` (Pre-Release Sin Docker Local) — 2026-12-02
- Vinculada la skill global `strix-security-audit` como fase de auditoría de seguridad previa a releases (`github-plus`).
- Sin dependencia de Docker Desktop en local: en Windows se ejecuta auditoría estática/dinámica ligera (`verify_ast_clean.py`, `Obscura`, `REA`) y Strix completo queda reservado para runners Linux en GitHub Actions (`ubuntu-latest`).


---

## Integración Capa Gratuita Local (Edge TTS) y Píldoras HyperFrames 9:16 — 2026-12-21
- Añadidas 3 herramientas en `linkedin_server.py` sin duplicar código (vía `MCP ElevenLabs/elevenlabs_local_client.py` y `MCP Instagram/engine/video_engine.py`):
  - `linkedin_generate_voice_local` (`pitch`, `rate`, `export_to_project="linkedin"`).
  - `linkedin_build_video_pill` (prefijo anti-colisión `linkedin-*`, `try/except`).
  - `linkedin_render_video_pill` (render MP4 `1080×1920` con `hyperframes lint` y certificación REA `reel_video`).
- Verificación real (`MCP ElevenLabs/tests/test_cross_project_local_media.py`, Python 3.14): **5/5 PASS en 24.267 s** incluyendo render MP4 real `rea_certified=True` y ruta negativa controlada.
- Árbitro Adversarial Transversal: **2 rondas → `APROBADO`**.

---

## Publicación en GitHub y Release Oficial `v1.3.0` (2026-12-21)
- **Versión y empaquetado**: Bump de `pyproject.toml` a `1.3.0`, AST limpio en `linkedin_server.py` (`0 undefined references`) y compilación de `dist/mcp_linkedin-1.3.0-py3-none-any.whl` y `dist/mcp_linkedin-1.3.0.tar.gz`.
- **Documentación sincronizada (paridad bilingüe)**:
  - `README.md` y `README_EN.md`: catálogo ampliado de 37 a **42 herramientas** (nueva Sección H), tabla comparativa, comando `pip install`, bloque de Roadmap `v1.3.0` y créditos.
  - `GUIA_USO.md`: actualizado a `v1.3.0` (Bloque 8, herramientas 38–42).
  - `TODO.md`: sección `Versión 1.3.0 - Completado` y backlog movido a `Versión 1.4.0`.
  - `elevenlabs_io/README.md` versionado; `.gitignore` excluye artefactos temporales en `elevenlabs_io/{inbox,outbox}/*`.
- **GitHub & CI/CD**:
  - Commit `91fc52d` en `origin/main`.
  - Workflow `Build & Release Package Distribution` ([run 50918696854](https://github.com/solari21/mcp-linkedin/actions/runs/50918696854)): **success** — tag y Release `v1.3.0` publicados y sincronizados localmente (`git fetch --tags`).
  - Tablero **Projects V2 #2** actualizado con `v1.3.0: Audio ElevenLabs, Edge TTS Local, Píldoras de Vídeo 9:16 y SDK MCP 2.x (42 tools)` en `Done`.

---

## Auditoría del Árbitro Adversarial — v1.3.0 (Gauntlet Loop)

### Registro de Objeciones (Ronda 1 — RECHAZADO → Subsanado)
| Ronda | Componente / Archivo | Objeción del Árbitro | Corrección Aplicada | Estado |
| :---: | :--- | :--- | :--- | :---: |
| 1 | `linkedin_server.py:1936-1958` | Sin `try/except` en `linkedin_prepare_elevenlabs_audio` y `linkedin_list_elevenlabs_audio` | Envueltos ambos cuerpos en `try ... except Exception as exc: return {"ok": False, "error": str(exc)}` | Resuelto |
| 1 | `README.md:26,67` · `README_EN.md:25,66` | Conteos residuales de `37` herramientas | Actualizados los 4 textos a `42` | Resuelto |
| 1 | `GUIA_USO.md:3,47` | Enlace absoluto con usuario hardcodeado (Regla II.15) y mención `1.1.0` | Cambiado a `./linkedin_server.py` y `1.3.0` | Resuelto |
| 1 | `TODO.md:108` · `README_EN.md:64` | `linkedin_rea_check_preflight` erróneo y `(Lifecycle Lifecycle)` duplicado | Corregido a `linkedin_passive_preflight` y `(Lifecycle)` | Resuelto |
| 1 | `elevenlabs_io/` | MP3 residual de smoke test y ausencia de `.gitkeep` | Eliminado `smoke_linkedin_b2b.mp3` y creados/trackeados `inbox/.gitkeep` y `outbox/.gitkeep` | Resuelto |
| 1 | `linkedin_server.py:1925-1969,2021` | Helper duplicado y `project_slug` sin sanear | Extraído `_ensure_elevenlabs_path()` y saneado `base_slug` con regex antes del prefijo `linkedin-` | Resuelto |
| 1 | Working tree git | `task.md` y `walkthrough.md` sin commitear tras `91fc52d` | Commiteados y pusheados junto con los fixes y binarios `dist/` recompilados | Resuelto |

### Evidencias Post-Corrección
- AST (`verify_ast_clean.py`): **9/9 módulos PASS** (`0 undefined references`).
- Suite real (`scratch/verify_v130_real.py`): **15/15 PASS, 0 FAIL** (incluyendo `prepare`, `list`, `list` error guard, `generate_voice_local` MP3 33696 B hardlinkeado, `render_video_pill` ruta negativa, `slug_sanitization_rule`, `humanize`, `detect_ai`, `dwell_time`, `passive_preflight`, wheel metadata `1.3.0`).

---

## Actualización de Diagramas Editoriales v1.3.0 (42 Tools) y Créditos ElevenLabs MCP (2026-12-22)
- **Arquitectura** (`assets/infografia_mcp_linkedin.{svg,png}`): regenerada con `diagram-design` (Taste Gate **100/100**, 0 errores, 0 warnings) mostrando 5 capas, SDK MCP 2.x dual, Voyager/REA/Dwell Time, puente ElevenLabs/Edge TTS/HyperFrames 9:16 y **8 bloques funcionales = 42 herramientas** (`22.063 B` SVG, `439.954 B` PNG 2x).
- **Flujo operativo** (`assets/diagrama_flujo_mcp_linkedin.{svg,png}`): regenerado con `diagram-design` (Taste Gate **100/100**, 0 errores, 0 warnings) incluyendo `analyze_dwell_time`, `prepare_elevenlabs_audio`, `generate_voice_local`, `build_video_pill`, `render_video_pill`, `passive_preflight`, `voyager_get_*`, `list_elevenlabs_audio` y `rea_inspect_apk` (`27.507 B` SVG, `423.940 B` PNG 2x).
- **Créditos**: añadidos enlaces oficiales a **[ElevenLabs MCP](https://github.com/elevenlabs/elevenlabs-mcp)** y **[edge-tts](https://github.com/rany2/edge-tts)** en `README.md` y `README_EN.md`, además de cache-buster `?v=1.3.0` en `README.md`, `README_EN.md` y `GUIA_USO.md`.
