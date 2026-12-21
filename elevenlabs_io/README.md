# ElevenLabs IO — MCP Linkedin (`linkedin`)

**Rol de integración:** Conversión de posts B2B de alto rendimiento a píldoras de audio/vídeo

## Estructura

- **`inbox/`**: archivos producidos por este proyecto para enviar a ElevenLabs (Borradores de posts/carruseles y ganchos en TXT/MD/JSON).
- **`outbox/`**: audios generados por ElevenLabs listos para consumir por este proyecto (Narración de marca personal es-ES para vídeos nativos LinkedIn).

## Uso con `ELEVENLABS_MCP_BASE_PATH`

Las herramientas upstream (`speech_to_text`, `isolate_audio`, `speech_to_speech`, `video_to_music`, `upload_music_for_inpainting`) solo leen ficheros dentro de `MCP ElevenLabs\output`.

Usa las herramientas puente del MCP `elevenlabs`:

1. **Entrada hacia ElevenLabs**: `elevenlabs_stage_file(project="linkedin", source_path="<archivo_en_inbox>")` → crea un hardlink NTFS (0 bytes extra) dentro de `output/_bridge/linkedin/` y devuelve `staged_path`.
2. **Salida hacia este proyecto**: `elevenlabs_export_to_project(source_path="<archivo_en_output>", project="linkedin")` → entrega el audio en `outbox/` con verificación SHA-256.
3. **Inspección**: `elevenlabs_scan_project_audio(project="linkedin")`.
