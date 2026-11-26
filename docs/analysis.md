# KIV-100 · Análisis del pipeline de ventas

**Conclusión.** El pipeline genera los ficheros y los cuatro tests pasan. Aun así, `daily_sales` incumple el contrato. Con los datos iniciales cuenta 67 ventas y suma 7.840,72 en monedas mezcladas. El recálculo en EUR da 7.905,15 al convertir y redondear cada venta antes de agregar.

## 1. Flujo de entrada a salida

1. `tasks.py run` llama a `python -m kivora` desde la raíz. La CLI admite `--inbox`, `--reference` y `--out`, con valores por defecto `data/inbox`, `data/reference` y `output`. El pipeline crea el directorio de salida y reemplaza `warehouse.db` si existe. [tasks.py, líneas 19–21](../tasks.py#L19-L21) y [42–44](../tasks.py#L42-L44) · [CLI, líneas 16–28](../kivora/__main__.py#L16-L28) · [pipeline.py, líneas 26–37](../kivora/pipeline.py#L26-L37)
2. La ingesta recorre las subcarpetas de `data/inbox/` por orden de nombre. Carga pedidos, clientes y pagos como texto en `raw_*`, añade `_day` y omite los CSV diarios ausentes. Carga `data/reference/fx_rates.csv` en `ref_fx_rates`. El diagnóstico del apartado 5 cuenta 70 filas de pedidos, 31 de clientes, 73 de pagos y 3 tasas. [ingest.py, líneas 6–42](../kivora/ingest.py#L6-L42)
3. `staging.sql` aplica `DISTINCT` a las columnas seleccionadas de pedidos y clientes, convierte los importes a `REAL` y obtiene la fecha del pedido recortando `created_at`. Conserva todas las filas de pagos. Quedan 68 pedidos, 30 clientes y 73 pagos. Las copias de `K-10059`, `K-10060` y `C005` desaparecen de staging. [staging.sql, líneas 4–35](../sql/staging.sql#L4-L35)
4. `daily_sales` hace un cruce interno con pagos capturados y con clientes. Filtra filas de pedidos cancelados y agrupa por fecha y país. `top_customers` cruza pedidos con pagos capturados, aplica el mismo filtro de cancelación y agrupa por cliente, con un límite de diez y orden descendente por importe. Ambos cuentan las filas resultantes y suman el importe del pedido. El pipeline conserva la base SQLite y exporta ambos CSV con cabecera. En la muestra, `daily_sales` tiene 16 filas y `top_customers`, 10. [daily_sales.sql, líneas 5–19](../sql/daily_sales.sql#L5-L19) · [top_customers.sql, líneas 4–16](../sql/top_customers.sql#L4-L16) · [pipeline.py, líneas 12–23 y 34–45](../kivora/pipeline.py#L12-L23)

## 2. Contrato de daily_sales

### Incumplimientos observados en los datos actuales

| Regla | Evidencia |
| --- | --- |
| Fecha de venta en `Europe/Madrid` | El SQL recorta la fecha UTC. `K-10053` y `K-10054` corresponden al 2 de septiembre, `K-10055` al 3 y `K-10056` al 4. El CSV termina el día 3. [Contrato, línea 15](data-contracts/daily_sales.md#L15) · [staging.sql, línea 14](../sql/staging.sql#L14) |
| País vacío como `UNKNOWN` | `C007` y `C019` tienen el país vacío. El CSV contiene tres filas con país vacío que agrupan cinco ventas. [Contrato, línea 16](data-contracts/daily_sales.md#L16) · [customers.csv del 1 de septiembre, línea 8](../data/inbox/2026-09-01/customers.csv#L8) y [línea 20](../data/inbox/2026-09-01/customers.csv#L20) · [daily_sales.sql, líneas 7–8](../sql/daily_sales.sql#L7-L8) |
| Importe en EUR y conciliación del total | La ingesta carga las tasas, pero el SQL suma los importes originales. La fila del 3 de septiembre para `US` muestra 196.07 por `K-10052`. Son 196.07 USD, equivalentes a 180.38 EUR con la tasa 0.92. El CSV suma 7.840,72 y el recálculo por venta suma 7.905,15 EUR. [Contrato, líneas 29–40](data-contracts/daily_sales.md#L29-L40) · [orders.csv del 3 de septiembre, línea 19](../data/inbox/2026-09-03/orders.csv#L19) · [fx_rates.csv, líneas 1–4](../data/reference/fx_rates.csv#L1-L4) · [daily_sales.sql, líneas 9–18](../sql/daily_sales.sql#L9-L18) |
| Dos decimales en `gross_amount` | El SQL redondea numéricamente, pero la exportación escribe el valor tal como se recibe. El CSV contiene `2026-09-01,PT,1,201.0`. [Contrato, línea 18](data-contracts/daily_sales.md#L18) · [daily_sales.sql, línea 10](../sql/daily_sales.sql#L10) · [pipeline.py, líneas 17–23](../kivora/pipeline.py#L17-L23) |

En la muestra, ambos cálculos cuentan 67 ventas. Las 16 claves fecha–país del CSV son únicas y los dos CSV de una segunda ejecución son idénticos byte a byte a los de la primera. Estos resultados se reproducen en el apartado 5. [Grano, líneas 7–9](data-contracts/daily_sales.md#L7-L9) · [Garantías, líneas 37–41](data-contracts/daily_sales.md#L37-L41)

### Incumplimientos demostrados con datos sintéticos

Los datos iniciales tienen cero IDs de pedido o de cliente duplicados en staging, cero pedidos con varios cobros capturados y cero monedas sin tasa. El apartado 5 reproduce los fallos de esta sección con entradas temporales.

| Regla | Resultado del diagnóstico |
| --- | --- |
| Evaluar la última versión | Un pedido cobrado de 20 EUR cuya última versión está cancelada aparece como una venta de 20.0. `DISTINCT` retiene ambas versiones y el filtro conserva la anterior. [Contrato, líneas 20–27](data-contracts/daily_sales.md#L20-L27) · [staging.sql, líneas 4–15](../sql/staging.sql#L4-L15) · [daily_sales.sql, líneas 11–18](../sql/daily_sales.sql#L11-L18) |
| Contar cada venta una vez | Un pedido de 10 EUR con dos cobros capturados de 5 EUR aparece como dos ventas de 20.0 en total. El cruce cuenta y suma por fila de pago. [Contrato, líneas 22–27](data-contracts/daily_sales.md#L22-L27) · [daily_sales.sql, líneas 9–18](../sql/daily_sales.sql#L9-L18) |
| Excluir e informar monedas sin tasa | Un pedido de 30 CHF aparece como 30.0. La ejecución genera los tres artefactos habituales y su salida de consola carece de aviso. [Contrato, líneas 29–35](data-contracts/daily_sales.md#L29-L35) · [daily_sales.sql, líneas 5–19](../sql/daily_sales.sql#L5-L19) · [pipeline.py, líneas 34–45](../kivora/pipeline.py#L34-L45) |
| Contar cada venta una vez al unir clientes | Dos fichas con el mismo ID y distinto país hacen que una venta de 40 EUR aparezca entera en dos países. La unión usa solo `customer_id` y staging conserva ambas fichas. [Contrato, líneas 22–27](data-contracts/daily_sales.md#L22-L27) · [staging.sql, líneas 17–24](../sql/staging.sql#L17-L24) · [daily_sales.sql, líneas 15–18](../sql/daily_sales.sql#L15-L18) |

### Riesgo potencial

El SQL de agregación ordena al crear la tabla. La consulta que exporta el CSV carece de `ORDER BY` y depende del orden de lectura de SQLite. Las dos ejecuciones observadas fueron idénticas. [daily_sales.sql, líneas 18–19](../sql/daily_sales.sql#L18-L19) · [pipeline.py, líneas 17–23](../kivora/pipeline.py#L17-L23)

### Decisiones de negocio pendientes

- **Fichas de clientes.** El contrato indica qué hacer con un país vacío y deja pendiente qué ficha usar ante versiones distintas y cómo tratar un cliente ausente. La fuente de clientes carece de una marca de modificación. El diagnóstico sintético comprobó que, si falta toda la ficha, el cruce interno excluye una venta cobrada de 50 EUR. [Contrato, líneas 15–27](data-contracts/daily_sales.md#L15-L27) · [Fuentes, líneas 28–37](sources.md#L28-L37) · [daily_sales.sql, líneas 15–18](../sql/daily_sales.sql#L15-L18)
- **Empates y avisos.** El contrato exige la última versión del pedido y que se informe de las monedas sin tasa. Quedan pendientes el desempate ante versiones distintas con el mismo `updated_at` y el canal o formato de ese aviso. El diagnóstico usa `ROUND_HALF_UP` para hacer explícito el modo de redondeo del recálculo. El contrato pide dos decimales y deja sin especificar el tratamiento de empates de redondeo. [Contrato, líneas 20–35](data-contracts/daily_sales.md#L20-L35) · [Fuentes, líneas 19–26](sources.md#L19-L26)

## 3. Alcance de los tests y de check

| Test | Aserción real |
| --- | --- |
| `test_pipeline_generates_daily_sales` | Abre el CSV y exige al menos una fila. [Líneas 41–44](../tests/test_pipeline.py#L41-L44) |
| `test_sales_dates_are_iso` | Busca el patrón de dígitos `AAAA-MM-DD`. La expresión acepta fechas inválidas como `2026-99-99` y no comprueba el día de Madrid. [Líneas 47–50](../tests/test_pipeline.py#L47-L50) |
| `test_exact_duplicate_orders_counted_once` | Usa dos copias idénticas de un pedido, un pago y un cliente. Comprueba que el contador de la primera fila sea `1`. [Líneas 53–63](../tests/test_pipeline.py#L53-L63) |
| `test_gross_matches_source_total` | Compara el total global con los importes originales de las filas distintas con algún cobro capturado y estado distinto de cancelado. El esperado suma las monedas mezcladas y tampoco selecciona la última versión por ID. [Líneas 66–75](../tests/test_pipeline.py#L66-L75) |

La suite carece de aserciones sobre los importes y conteos por grupo, la medianoche en Madrid, `UNKNOWN`, la conversión a EUR y la falta de tasa, las versiones y cancelaciones, los cobros múltiples, el cruce con clientes y la repetibilidad. Llama a `run()` directamente y solo lee `daily_sales.csv`. [test_pipeline.py, líneas 7–12 y 41–75](../tests/test_pipeline.py#L41-L75)

`tasks.py check` comprueba que existan ambos CSV, que incluyan las columnas requeridas y que ningún importe bruto sea menor que cero. Puede devolver éxito con los incumplimientos descritos. [check.py, líneas 7–36](../kivora/check.py#L7-L36)

## 4. Fiabilidad de la documentación y verificación en PowerShell

- **README.** La descripción de las dos tablas, el punto de entrada y sus valores por defecto coincide con el código. «El pipeline funciona» se confirma como ejecución que genera archivos. La validez del resultado se debe contrastar con el contrato. [README.md, líneas 13–27 y 41–77](../README.md#L13-L27) · [CLI, líneas 16–28](../kivora/__main__.py#L16-L28)
- **Fuentes y contrato.** Las cabeceras y los ejemplos revisados coinciden con los formatos, las fechas UTC, el país opcional y las monedas descritas. El contrato recoge los requisitos que se usan para evaluar el CSV. [sources.md, líneas 3–59](sources.md#L3-L59) · [Contrato, líneas 7–41](data-contracts/daily_sales.md#L7-L41)
- **CLAUDE.md heredado.** Las líneas 7–13 de la versión inicial se pueden consultar con `git show 6bb9902:CLAUDE.md`. `python run.py` falla por falta del fichero y `python -m unittest discover tests` descubre 0 tests. El lanzador real usa pytest, el SQL está en `sql/` y la referencia contiene EUR, GBP y USD. La descripción del proyecto y la ruta de salida por defecto sí eran correctas. [tasks.py, líneas 42–49](../tasks.py#L42-L49) · [pipeline.py, líneas 9–14](../kivora/pipeline.py#L9-L14) · [fx_rates.csv, líneas 1–4](../data/reference/fx_rates.csv#L1-L4)

**Verificación personal del autor de la práctica.** Los siguientes resultados fueron comprobados por el autor en PowerShell desde la raíz del repositorio.

| Comando | Resultado comunicado |
| --- | --- |
| `uv sync` | Entorno y dependencias instalados correctamente. |
| `uv run python tasks.py setup` | `Python 3.12.10 OK. Dependencias OK.` |
| `uv run python tasks.py run` | 3 días procesados, del 1 al 3 de septiembre de 2026, 68 pedidos en staging y generación de `daily_sales.csv` y `top_customers.csv`. |
| `uv run python tasks.py test` | `4 passed in 0.37s`. |
| `uv run python tasks.py check` | `OK: output/ tiene los ficheros y columnas esperados`. |

**Incidencia en la ejecución del agente.** El primer intento falló con `PermissionError [WinError 5]` al preparar `tmp_path` en el directorio temporal predeterminado de pytest. Al repetir `tasks.py test` con `--basetemp` apuntando a un directorio temporal alternativo, los cuatro tests pasaron (`4 passed in 0.34s`). El autor ejecutó correctamente el comando habitual en PowerShell, con el resultado de la tabla anterior.

## 5. Diagnósticos reproducibles

Ejecuta los bloques en PowerShell desde la raíz, tras `uv sync`. Ambos usan directorios temporales para las salidas. El segundo genera también sus entradas en un temporal.

### Datos actuales, conciliación en EUR y repetibilidad

El bloque ejecuta dos veces la CLI, consulta el SQLite generado y recalcula el resultado desde las fuentes. Selecciona cada pedido por su mayor `updated_at`, comprueba si tiene un cobro capturado, convierte la fecha a Madrid y multiplica el importe original por la tasa. Suma los importes ya redondeados a céntimos por venta.

```powershell
@'
import csv
import sqlite3
import subprocess
import sys
from collections import defaultdict
from contextlib import closing
from datetime import datetime
from decimal import Decimal, ROUND_HALF_UP
from pathlib import Path
from tempfile import TemporaryDirectory
from zoneinfo import ZoneInfo

def read_csv(path):
    with path.open(encoding="utf-8", newline="") as stream:
        return list(csv.DictReader(stream))

inbox = Path("data/inbox")
reference = Path("data/reference")
days = sorted(day for day in inbox.iterdir() if day.is_dir())
orders = [row for day in days for row in read_csv(day / "orders.csv")]
countries = {row["customer_id"]: row["country"]
             for day in days for row in read_csv(day / "customers.csv")}
paid = {row["order_id"] for day in days for row in read_csv(day / "payments.csv")
        if row["status"] == "captured"}
rates = {row["currency"]: Decimal(row["rate_to_eur"])
         for row in read_csv(reference / "fx_rates.csv")}
latest = {row["order_id"]: row for row in sorted(orders, key=lambda row: row["updated_at"])}
units = defaultdict(int)
gross = defaultdict(Decimal)
shifted = []
for order_id, order in latest.items():
    if order_id not in paid or order["status"] == "cancelled" or order["currency"] not in rates:
        continue
    timestamp = order["created_at"]
    local_day = datetime.fromisoformat(timestamp).astimezone(ZoneInfo("Europe/Madrid")).date().isoformat()
    if local_day != timestamp[:10]:
        shifted.append((order_id, local_day))
    group = (local_day, countries[order["customer_id"]] or "UNKNOWN")
    units[group] += 1
    converted = Decimal(order["total_amount"]) * rates[order["currency"]]
    gross[group] += converted.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

queries = {
    "duplicados pedidos raw": "SELECT order_id, COUNT(*) FROM raw_orders GROUP BY order_id HAVING COUNT(*) > 1 ORDER BY order_id",
    "duplicados pedidos staging": "SELECT order_id, COUNT(*) FROM stg_orders GROUP BY order_id HAVING COUNT(*) > 1",
    "duplicados clientes raw": "SELECT customer_id, COUNT(*) FROM raw_customers GROUP BY customer_id HAVING COUNT(*) > 1",
    "duplicados clientes staging": "SELECT customer_id, COUNT(*) FROM stg_customers GROUP BY customer_id HAVING COUNT(*) > 1",
    "varios cobros": "SELECT order_id, COUNT(*) FROM stg_payments WHERE status = 'captured' GROUP BY order_id HAVING COUNT(*) > 1",
    "monedas sin tasa": "SELECT DISTINCT o.currency FROM stg_orders o LEFT JOIN ref_fx_rates r ON r.currency = o.currency WHERE r.currency IS NULL",
    "grano duplicado": "SELECT sales_date, country, COUNT(*) FROM daily_sales GROUP BY sales_date, country HAVING COUNT(*) > 1",
    "paises vacios": "SELECT sales_date, orders_count, gross_amount FROM daily_sales WHERE country = '' ORDER BY sales_date",
}

with TemporaryDirectory(prefix="kivora-kiv100-") as folder:
    first, second = Path(folder) / "first", Path(folder) / "second"
    for out in (first, second):
        subprocess.run([sys.executable, "-m", "kivora", "--inbox", str(inbox),
                        "--reference", str(reference), "--out", str(out)], check=True)
    with closing(sqlite3.connect(first / "warehouse.db")) as db:
        for table in ("raw_orders", "raw_customers", "raw_payments", "ref_fx_rates",
                      "stg_orders", "stg_customers", "stg_payments", "daily_sales", "top_customers"):
            print(table, db.execute(f"SELECT COUNT(*) FROM {table}").fetchone()[0])
        for label, query in queries.items():
            print(label, db.execute(query).fetchall())

    rows = read_csv(first / "daily_sales.csv")
    print("CSV, filas / ventas / total:", len(rows), sum(int(row["orders_count"]) for row in rows),
          sum(Decimal(row["gross_amount"]) for row in rows))
    print("Recalculo, filas / ventas / EUR:", len(gross), sum(units.values()), sum(gross.values()))
    print("Cambios de fecha:", sorted(shifted))
    for key in (("2026-09-01", "PT"), ("2026-09-03", "US"), ("2026-09-04", "GB")):
        actual = [(row["orders_count"], row["gross_amount"]) for row in rows
                  if (row["sales_date"], row["country"]) == key]
        print(key, "CSV:", actual, "referencia:", units[key], gross[key])
    for name in ("daily_sales.csv", "top_customers.csv"):
        print(name, "identico:", (first / name).read_bytes() == (second / name).read_bytes())
'@ | uv run python -
```

Resultados principales del bloque.

```text
raw_orders 70
raw_customers 31
raw_payments 73
ref_fx_rates 3
stg_orders 68
stg_customers 30
stg_payments 73
daily_sales 16
top_customers 10
duplicados pedidos raw [('K-10059', 2), ('K-10060', 2)]
duplicados pedidos staging []
duplicados clientes raw [('C005', 2)]
duplicados clientes staging []
varios cobros []
monedas sin tasa []
grano duplicado []
paises vacios [('2026-09-01', 3, 314.95), ('2026-09-02', 1, 173.58), ('2026-09-03', 1, 81.25)]
CSV, filas / ventas / total: 16 67 7840.72
Recalculo, filas / ventas / EUR: 16 67 7905.15
Cambios de fecha: [('K-10053', '2026-09-02'), ('K-10054', '2026-09-02'), ('K-10055', '2026-09-03'), ('K-10056', '2026-09-04')]
('2026-09-01', 'PT') CSV: [('1', '201.0')] referencia: 1 201.00
('2026-09-03', 'US') CSV: [('1', '196.07')] referencia: 1 180.38
('2026-09-04', 'GB') CSV: [] referencia: 1 106.87
daily_sales.csv identico: True
top_customers.csv identico: True
```

### Versiones, cobros múltiples, moneda sin tasa y cruce con clientes

```powershell
@'
import csv
import subprocess
import sys
from pathlib import Path
from tempfile import TemporaryDirectory

created = "2026-09-01T08:00:00Z"
updated = "2026-09-01T09:00:00Z"
paid = "2026-09-01T08:01:00Z"
orders = [
    ("MULTI", "A", created, created, "confirmed", "EUR", 10),
    ("STALE", "B", created, created, "confirmed", "EUR", 20),
    ("STALE", "B", created, updated, "cancelled", "EUR", 20),
    ("NOFX", "C", created, created, "confirmed", "CHF", 30),
    ("CCOPY", "D", created, created, "confirmed", "EUR", 40),
    ("MISSING", "E", created, created, "confirmed", "EUR", 50),
]
customers = [(key, key, country, "2025-01-01") for key, country in
             [("A", "ES"), ("B", "US"), ("C", "CH"), ("D", "FR"), ("D", "DE")]]
payments = [(f"P{i}", order_id, paid, method, "captured", amount)
            for i, (order_id, method, amount) in enumerate([
                ("MULTI", "card", 5), ("MULTI", "paypal", 5), ("STALE", "card", 20),
                ("NOFX", "card", 30), ("CCOPY", "card", 40), ("MISSING", "card", 50),
            ], start=1)]

with TemporaryDirectory(prefix="kivora-kiv100-synthetic-") as folder:
    inbox, out = Path(folder) / "inbox", Path(folder) / "out"
    day = inbox / "2026-09-01"
    day.mkdir(parents=True)
    for name, columns, rows in (
        ("orders", "order_id,customer_id,created_at,updated_at,status,currency,total_amount", orders),
        ("customers", "customer_id,name,country,signup_date", customers),
        ("payments", "payment_id,order_id,paid_at,method,status,amount", payments),
    ):
        with (day / f"{name}.csv").open("w", encoding="utf-8", newline="") as stream:
            writer = csv.writer(stream)
            writer.writerow(columns.split(","))
            writer.writerows(rows)
    subprocess.run([sys.executable, "-m", "kivora", "--inbox", str(inbox),
                    "--reference", "data/reference", "--out", str(out)], check=True)
    print((out / "daily_sales.csv").read_text(encoding="utf-8"), end="")
    print("Artefactos:", ", ".join(sorted(path.name for path in out.iterdir())))
'@ | uv run python -
```

La ejecución procesa un día y deja seis filas de pedido en staging. Su salida de consola se limita al resumen habitual de días, staging y CSV. El CSV muestra CHF en `CH`, la ficha duplicada en `DE` y `FR`, dos conteos para el pedido de `ES` y la versión anterior del pedido de `US`. La venta sin ficha de cliente no aparece.

```text
sales_date,country,orders_count,gross_amount
2026-09-01,CH,1,30.0
2026-09-01,DE,1,40.0
2026-09-01,ES,2,20.0
2026-09-01,FR,1,40.0
2026-09-01,US,1,20.0
Artefactos: daily_sales.csv, top_customers.csv, warehouse.db
```
