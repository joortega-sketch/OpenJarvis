# Memoria del proyecto OpenJarvis

> Punto de referencia para que el equipo conozca el propósito, la arquitectura, las funciones y el mantenimiento del proyecto.
>
> La sección **Estado actualizado automáticamente** está reservada para reflejar información generada por el workflow. La descripción de funciones debe revisarse manualmente cuando cambien la arquitectura o las interfaces públicas.

## Propósito

OpenJarvis es un framework de IA personal *local-first*. Permite ejecutar asistentes y agentes en dispositivos personales, combinar motores de inferencia locales y servicios externos y evaluar calidad, costo, latencia y consumo energético.

**Requisitos principales:** Python 3.11–3.13 y `uv`. El repositorio también incluye código Rust y componentes web/escritorio; algunas funciones requieren Node.js o dependencias opcionales específicas.

## Arquitectura y capacidades

La aplicación se organiza en cinco primitivas principales:

1. **Intelligence:** catálogo de modelos y selección/enrutamiento.
2. **Engine:** interfaz común para motores de inferencia.
3. **Agents:** agentes de conversación, investigación, herramientas y tareas persistentes.
4. **Memory:** almacenamiento y recuperación de contexto.
5. **Learning:** trazas, evaluación y optimización basada en resultados.

Capacidades complementarias:

- **Motores:** Ollama, vLLM, SGLang, llama.cpp, MLX, LM Studio, LiteLLM, proveedores cloud y Apple Foundation Models, entre otros. La disponibilidad depende del hardware y de los extras instalados.
- **Agentes:** chat simple, ReAct, orquestación de herramientas, investigación profunda, generación/ejecución de código, tareas programadas y monitorización continua.
- **Memoria:** SQLite/FTS5, FAISS, ColBERT, BM25 e índices híbridos.
- **Skills y herramientas:** herramientas extensibles y skills que los agentes pueden descubrir e invocar.
- **Interfaz:** CLI `jarvis`, SDK Python, API HTTP compatible con OpenAI, GUI web/escritorio y canales de mensajería.
- **Operación:** scheduler, MCP, telemetría, evaluaciones, benchmarks y métricas de energía/costo/latencia.
- **Seguridad:** guardrails, auditoría, políticas de archivos y sandbox de contenedores.

## Estructura del repositorio

- `src/openjarvis/`: aplicación Python y sus módulos.
- `rust/`: workspace Rust y extensión Python PyO3.
- `frontend/` y `desktop/`: interfaz web y aplicación de escritorio.
- `configs/`: configuraciones y presets.
- `docs/`: guías, arquitectura y referencia API.
- `tests/`: pruebas automatizadas.
- `deploy/` y `scripts/`: instalación, despliegue y mantenimiento.
- `CHANGELOG.md`: historial de funciones, correcciones y cambios relevantes.
- `pyproject.toml` y `uv.lock`: dependencias y configuración Python.
- `.github/workflows/`: CI, seguridad y automatizaciones.

## Desarrollo y validación

Instalación básica del entorno de desarrollo:

```bash
uv sync --locked --extra dev
uv run pre-commit install
```

Validaciones Python:

```bash
uv run pytest tests/ -v
uv run ruff check src/ tests/
uv run ruff format --check src/ tests/
```

Validaciones Rust desde `rust/`:

```bash
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

Para funciones opcionales, instala los extras adecuados indicados en `pyproject.toml` y consulta las guías relacionadas en `docs/`.

## Mantenimiento del proyecto

- Registra cambios funcionales, correcciones importantes y cambios incompatibles en `CHANGELOG.md`.
- Actualiza la documentación de usuario y arquitectura cuando cambien comandos, configuración o interfaces públicas.
- Agrega o ajusta pruebas para los comportamientos modificados.
- Antes de proponer un cambio grande o una dependencia nueva, revisa las guías de contribución y el impacto de compatibilidad.
- Revisa los resultados de CI, análisis de seguridad y pruebas específicas del sistema afectado.
- No expongas servicios a la red sin configurar autenticación y revisar la guía de seguridad correspondiente.

## Estado actualizado automáticamente

<!-- BEGIN AUTO-GENERATED -->
El workflow de mantenimiento actualizará esta sección con el estado del repositorio.
<!-- END AUTO-GENERATED -->

## Guía para el equipo

Esta memoria es una vista rápida del estado del producto, no sustituye al código, las pruebas, el `CHANGELOG.md` ni las guías detalladas. Mantén actualizada la sección **Arquitectura y capacidades** cuando cambie el comportamiento del sistema; la automatización puede resumir actividad del repositorio, pero no puede deducir de forma fiable la intención funcional de cada cambio.
