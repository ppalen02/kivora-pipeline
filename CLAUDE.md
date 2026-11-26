# Kivora pipeline

Pipeline de ventas en Python y SQLite. Lee `data/inbox/` y `data/reference/`, ejecuta las consultas de `sql/` y genera `output/warehouse.db`, `daily_sales.csv` y `top_customers.csv`.

## Ejecutar desde la raíz

```powershell
uv sync
uv run python tasks.py setup
uv run python tasks.py run
uv run python tasks.py test
uv run python tasks.py check
```

Plataforma usa esta interfaz y sus valores por defecto.

```powershell
uv run python -m kivora --inbox data/inbox --reference data/reference --out output
```

## Trabajar en el proyecto

- Lee el [enunciado](assignment.md), el ticket activo, las [fuentes](docs/sources.md) y el [contrato de daily_sales](docs/data-contracts/daily_sales.md). El [análisis de KIV-100](docs/analysis.md) documenta el comportamiento observado y los defectos de partida.
- Conserva la interfaz de ejecución. Mantén intactos `data/inbox/` y `deliveries/`. Recibe entregas con `uv run python tasks.py deliver N` únicamente cuando corresponda a la fase activa. En KIV-100, consulta solo los datos ya recibidos y limita los cambios a la documentación.
- Da el trabajo por terminado cuando estén listos los entregables del ticket y sus comprobaciones tengan evidencia reproducible. `tasks.py test` ejecuta pytest y `tasks.py check` realiza comprobaciones básicas. Contrasta también las reglas del contrato que apliquen al cambio. Sigue el cierre de la fase definido en el enunciado y las indicaciones de revisión del usuario.
- Haz commits frecuentes, conserva la línea `Co-Authored-By` en los commits del agente y, al cerrar cada fase, crea el tag `phase-N` sobre su último commit según el enunciado.
