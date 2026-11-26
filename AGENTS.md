# Instrucciones para Codex

Lee [CLAUDE.md](CLAUDE.md) al iniciar la sesión. Allí están el contexto compartido, los comandos, las restricciones y los criterios de finalización.

- Delimita el trabajo al ticket y la fase activos. Sustenta los hallazgos con referencias relativas al repositorio o con comandos y resultados.
- Usa `--out` con una ruta temporal para los diagnósticos. Antes de entregar cambios, revisa `git status --short` y `git diff`, e inspecciona también los archivos nuevos que aparezcan con `??`.
