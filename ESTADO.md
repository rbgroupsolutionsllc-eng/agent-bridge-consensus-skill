# ESTADO — agent-bridge-consensus-skill

Última actualización: 2026-12-09 (sesión de mejoras P0/P1/P2 sobre `v3a-control-plane-contracts`, ahora fusionada en `main`).

## Arquitectura

- `bin/agent-turns` orquesta un bucle de consenso entre Claude (implementador) y Codex (revisor), con escalado a un juez de terceros (OpenCode, con fallback a `agy`) cuando hay desacuerdo. Protocolo estricto STATUS/CHANGED/EVIDENCE/NEXT/HANDOFF, validado con `validate_turn_protocol`/`validate_judge_protocol`.
- Independencia de revisión forzada por rondas: un proveedor no puede autovalidarse (exclusión `exclude` en `call_fallback`).
- Proveedores de fallback: `ask-opencode`, `ask-antigravity` (agy), `ask-ks`. Cada uno es un script bash independiente invocado con `timeout -k 10` desde `agent-turns`.
- Fallos de sesión: `_failed_until`/`_failed_kind` (asociativos) + `is_failed`/`mark_failed`. Un timeout real (124/137) se recupera tras una ventana acotada (`TIMEOUT_BACKOFF`); cualquier otro fallo sigue marcando al proveedor como no disponible por el resto de la sesión (diseño original, conservador a propósito).
- `quota_hook_blocked()` + `provider_unavailable()`: señal externa opcional (`AGENT_BRIDGE_QUOTA_HOOK`) que solo puede restar disponibilidad, nunca añadirla, y se ignora si el hook está roto. Nunca se cachea.
- `record_failure_evidence()`: cada fallo real (con stderr capturado por sitio de llamada) queda en `$run_dir/failures.log` — evidencia pasiva para escribir reglas futuras basadas en datos reales, no en suposiciones.
- `snapshot_dirty()`/`record_touched()`: ledger de archivos tocados por ronda/rol vía fingerprint de contenido (`cksum`, no `git status --porcelain`, que es ciego a un archivo ya sucio que se vuelve a tocar).
- Catálogo de modelos auto-descubierto en `ask-opencode`/`ask-antigravity`: solo se activa si el usuario NO eligió modelo explícitamente (env var o directiva `[opencode:model]`/`[agy:model]`); valida el default hardcodeado contra `opencode models`/`agy models` en vivo y cae a un modelo real si el default quedó obsoleto.

## Congelado

- Protocolo STATUS/CHANGED/EVIDENCE/NEXT/HANDOFF y su validación estricta — no tocado esta sesión, probado por 170 casos existentes.
- Semántica de fallo "permanente por sesión" para cualquier error que no sea timeout real — decisión de diseño explícita, documentada en el propio script, no se amplía sin romper tests existentes a propósito.
- La rama pública `main` ahora es un fast-forward puro de `v3a-control-plane-contracts` (commit `54f0636`), sin merge commit.

## Decisiones

- **No se replicó el enfoque de orchestra para cuotas reales** (scraping de pantalla vía pty de `/status`/`/usage`). Verificado en vivo: `codex` no tiene subcomando de cuota no-interactivo, y `codex`/`agy` pasan por un wrapper "kairo-sentinel" desconocido en esta máquina (`agy usage` devuelve `SENTINEL_PROTECTION_UNAVAILABLE`/`ADMISSION_DENIED`). Se prefirió un hook opt-in que solo resta disponibilidad + captura pasiva de evidencia, sobre inventar regex sin poder validarlas (recomendación de una segunda opinión de Opus, aceptada).
- **ABC es una herramienta independiente**: no tiene relación con ningún otro proyecto (p. ej. Cronos Factory); cualquier inferencia previa en sentido contrario fue incorrecta y quedó retractada.
- **Fallback de modelo "primero del catálogo" fue probado y rechazado para OpenCode**: en vivo aterrizó en un modelo `deep-research` que nunca respondió en 120s con un prompt trivial. Se usa en su lugar el namespace `opencode/*-free` (verificado respondiendo en segundos), excluyendo explícitamente `deep-research`.
- **P1-6 (ampliar matriz a gemini/qwen/junie/copilot) pospuesto**: ninguno de esos CLIs está instalado en esta máquina; escribir wrappers sin poder probarlos contra un binario real contradice la disciplina de verificación de este proyecto.

## En curso

- Nada abierto de esta sesión. P0, P1 y P2 del roadmap derivado de la comparación con orchestra quedaron implementados, probados (170 casos + smoke tests manuales) y pusheados a `v3a-control-plane-contracts` y fusionados (fast-forward) en `main`.

## Descartado y por qué

- **Regex de parsing de cuota por pty para codex/agy**: descartado por falta de formato real verificable y por el riesgo de que una regex mal hecha desbloquee un proveedor caído dentro del consenso (peor que el comportamiento actual).
- **Wrappers `ask-gemini`/`ask-qwen`/`ask-junie`/`ask-copilot`**: descartados por ahora — ninguno de esos CLIs existe en esta máquina para validarlos contra algo real.
- **Fallback "primer modelo del catálogo" para OpenCode**: descartado tras prueba real (ver Decisiones); sustituido por preferencia de namespace `*-free` con exclusión de `deep-research`.
- **Verificación end-to-end completa de `ask-antigravity`**: no se pudo completar — el fix de flags se verificó hasta pasar el parseo de argumentos, pero la llamada real se queda colgada indefinidamente por el wrapper sentinel. Documentado como limitación conocida, no como "arreglado sin pruebas".
