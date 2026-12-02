# KIV-101 · Devoluciones y métricas diarias por cliente

Especificación de fase 2 para revisión final. [Aclaraciones](#aclaraciones) recoge las decisiones aprobadas por el responsable del pipeline.

## 1. Objetivo y alcance

Finanzas necesita conciliar la actividad diaria de ventas y devoluciones por cliente, en EUR, con una explicación de los registros que quedan fuera y de las anomalías que permiten conservar una venta. La métrica representa ventas válidas y la fecha efectiva del reembolso. La conciliación de caja y la liquidación de cobros pertenecen a otros procesos.

El alcance incluye todo el histórico recibido, las tres nuevas salidas del ticket, la corrección de `daily_sales` según su contrato y la compatibilidad de las salidas existentes. Quedan fuera el plan de implementación, los cambios de formato de entregas posteriores, la obtención de tipos de cambio externos y la modificación de los ficheros de origen. El alcance se apoya en [KIV-101](../../tickets/KIV-101.md), [el enunciado de la fase 2](../../../assignment.md#L117), [las fuentes](../../sources.md), [el contrato de daily_sales](../../data-contracts/daily_sales.md) y [el análisis de KIV-100](../../analysis.md).

## 2. Contrato de entradas y salidas

### Entradas

| Fichero | Grano y campos del contrato |
| --- | --- |
| `<inbox>/AAAA-MM-DD/orders.csv` | Una versión por fila. `order_id`, `customer_id`, `created_at`, `updated_at`, `status` (`confirmed` o `cancelled`), `currency` y `total_amount` en la moneda del pedido. |
| `<inbox>/AAAA-MM-DD/customers.csv` | Una ficha por fila. `customer_id`, `name`, `country` y `signup_date`. `country` puede venir vacío o nulo. La carpeta da la precedencia de la ficha. |
| `<inbox>/AAAA-MM-DD/payments.csv` | Un intento por fila. `payment_id`, `order_id`, `paid_at`, `method`, `status` (`captured` o `failed`) y `amount` en la moneda del pedido. |
| `<inbox>/AAAA-MM-DD/refunds.json` | Lista JSON, una devolución por objeto. `refund_id`, `order_id`, `refunded_at`, `amount` numérico y `currency`. La ausencia del fichero equivale a cero devoluciones para esa carpeta. |
| `<reference>/fx_rates.csv` | Tabla fija `currency,rate_to_eur`, en euros por unidad de moneda original. |

Las carpetas contienen registros nuevos o modificados. Los sellos temporales de los movimientos se reciben en ISO 8601 UTC con `Z`. La fecha de la carpeta indica procedencia.

Un CSV diario con las columnas requeridas y solo la cabecera representa cero filas. La ausencia de `refunds.json` es normal. La ausencia de `customers.csv` equivale a cero altas o modificaciones ese día y se registra como incidencia. La ausencia de `orders.csv` o `payments.csv` en una carpeta diaria, o de `fx_rates.csv` en la referencia, es un error estructural. También son errores estructurales un fichero de fuente ilegible, una cabecera sin los campos del contrato o un `refunds.json` presente que no pueda interpretarse como lista. Un registro individual legible con campos inválidos es una incidencia recuperable.

### Salidas bajo `--out`

| Fichero | Contrato |
| --- | --- |
| `daily_customer_metrics.csv` | Cabecera `metric_date,customer_id,country,orders_count,gross_amount,refunded_amount,net_amount,refunds_count,last_purchase_date`. Fechas en `AAAA-MM-DD`, última compra vacía cuando corresponda, conteos enteros no negativos e importes en EUR con punto y exactamente dos decimales. Clave única `(metric_date, customer_id)`. |
| `rejected.csv` | Cabecera mínima `source,record_id,reason`. Una fila por pedido o devolución inutilizable por una incidencia. Se publica la cabecera incluso con cero rechazos. Los motivos y las otras categorías se describen en la sección 4. |
| `quality_report.json` | Objeto con las listas `checks` e `incidents`. Cada control contiene `name` (texto), `passed` (booleano), `failed_records` (entero no negativo) y `failed_record_ids` (lista de unidades fallidas). La sección 4 define sus poblaciones y el registro de incidencias. |
| `daily_sales.csv` | Conserva `sales_date,country,orders_count,gross_amount` y el grano día–país. Se corrige según su [contrato](../../data-contracts/daily_sales.md). |
| `top_customers.csv` | Conserva `customer_id,orders_count,gross_amount` y el ranking de hasta 10 clientes del periodo. Cuenta cada venta válida una vez y ordena por su bruto acumulado en EUR, en orden descendente, con desempate ascendente por `customer_id`. |
| `warehouse.db` | Se mantiene como artefacto SQLite de la ejecución y conserva las tablas de negocio `daily_sales` y `top_customers`. El CSV es la interfaz mínima exigida para la métrica nueva. |

## 3. Requisitos numerados y reglas de negocio

### Funcionales

| ID | Requisito |
| --- | --- |
| RF-01 | Reconstruir a partir de todo el histórico disponible, incluidos los días anteriores a la llegada de devoluciones. Reevaluar los rechazos con las entradas vigentes en cada ejecución. |
| RF-02 | Colapsar copias exactas. Resolver pedidos por `order_id` y mayor `updated_at`, fichas por `customer_id` y carpeta más reciente, pagos por `payment_id` y devoluciones por `refund_id`. Una ficha reenviada conserva la precedencia de su ubicación más reciente. Conservar devoluciones con IDs distintos de un mismo pedido. Aplicar las reglas de resolución de conflictos indicadas abajo. |
| RF-03 | Considerar venta un pedido con estado `confirmed` en su versión vigente y con al menos un pago capturado utilizable. Para contribuir a la métrica debe poder atribuirse a un `customer_id` válido y convertirse a EUR. Cada venta cuenta una vez y su bruto usa `total_amount` de la última versión. La discrepancia con lo capturado se informa y, por sí sola, permite conservar la venta. |
| RF-04 | Conservar el `customer_id` informado y utilizar `UNKNOWN` si falta país o ficha. Informar de la ficha ausente. Rechazar el pedido sin identificador de cliente válido. Utilizar una sola ficha en los cruces. |
| RF-05 | Admitir devoluciones parciales, completas y múltiples de ventas válidas. Atribuir cada devolución al cliente de su pedido. Rechazar la devolución huérfana o de moneda distinta; excluir y documentar la vinculada a un pedido no elegible, incluido el cancelado. Una anomalía de la devolución permite mantener la compra cuando es válida. |
| RF-06 | Por pedido, ordenar devoluciones comparables por el instante `refunded_at` ascendente y desempatar por `refund_id` ascendente. Comparar en la moneda original la suma de las ya aceptadas más el importe íntegro del candidato contra el importe vigente. Rechazar el candidato que supere el límite y mantener el acumulado anterior para evaluar los siguientes. La igualdad con el total está permitida. |
| RF-07 | Usar `Decimal` y el multiplicador `rate_to_eur`. Rechazar e informar del movimiento que carezca de tasa utilizable. Redondear el EUR de cada pedido o devolución aceptados a dos decimales con `ROUND_HALF_UP` antes de sumar. |
| RF-08 | Derivar el día de compra de `created_at` y el de devolución de `refunded_at`, ambos en `Europe/Madrid`. Emitir una fila por cliente y día con al menos una compra o devolución válida. Sumar cada tipo de movimiento por separado y calcular `net_amount = gross_amount - refunded_amount`. La ausencia de compras implica `orders_count=0` y `gross_amount=0.00`. La ausencia de devoluciones implica `refunds_count=0` y `refunded_amount=0.00`. El neto puede ser negativo. |
| RF-09 | En cada fila, calcular `last_purchase_date` como el máximo día de compra válida de ese cliente menor o igual que `metric_date`. Exportar vacío si el conjunto está vacío. |
| RF-10 | Documentar errores, exclusiones de negocio e incidencias de calidad. Identificar con un motivo estable cada pedido o devolución inutilizable en `rejected.csv`. No multiplicar rechazos por copias, versiones sustituidas ni motivos concurrentes. |
| RF-11 | Conservar y corregir `daily_sales.csv`. Agrupar las ventas válidas por fecha Madrid y país, usar `UNKNOWN` y conciliar conteo y bruto con el universo de ventas de la métrica. Las devoluciones solo afectan a la métrica de cliente. |
| RF-12 | Conservar `top_customers.csv` y `warehouse.db`. Calcular el ranking con el bruto en EUR de las mismas ventas válidas y contar cada pedido una vez. Mantener las columnas heredadas, un máximo de diez clientes y el desempate ascendente por `customer_id`. |

### Calidad y restricciones técnicas

| ID | Requisito |
| --- | --- |
| RQ-01 | Validar identificadores, fechas, estados, importes y campos obligatorios para cada uso. Exigir `updated_at >= created_at` cuando se comparan los dos instantes. Aplicar las reglas de validez y precedencia de esta sección y las de disponibilidad de fuentes de la sección 2. |
| RQ-02 | Informar como mínimo de los cinco controles de la sección 4, con población, unidad de fallo y resultado definidos. Los controles de origen deben poder detectar incidencias excluidas del agregado final. |
| RQ-03 | Conciliar los conteos de pedidos y devoluciones con los IDs aceptados y los importes con los movimientos convertidos. Comprobar la unicidad cliente–día y la identidad del neto por fila y en total. |
| RQ-04 | Establecer orden explícito de salida. Métrica por `metric_date,customer_id`; ventas por `sales_date,country`; rechazos por `source,record_id`; ranking por bruto en EUR descendente e ID ascendente en empate. Mantener orden estable de controles e incidencias. Con entradas y entorno idénticos, exigir igualdad byte a byte de los CSV y JSON e igualdad de los esquemas y del contenido lógico de las tablas de negocio de `warehouse.db`. |
| RQ-05 | Terminar con código 0 y salidas completas cuando las incidencias sean recuperables, aunque haya controles con `passed=false`. Un fallo estructural que impida generar resultados fiables requiere un código distinto de 0. |
| RT-01 | Mantener la invocación `uv run python -m kivora --inbox <carpeta> --reference <carpeta> --out <carpeta>`. Una ejecución exitosa deja todas las salidas bajo `--out`. |
| RT-02 | Mantener intactos los ficheros de entrada y sus carpetas. Los diagnósticos que escriban salidas usan un directorio temporal con `--out`. |
| RT-03 | Aplicar las mismas reglas a otros IDs, fechas e importes del mismo formato, incluidos los casos de ausencia de fichero según el contrato. |

### Validez de registros y resolución de versiones

Se usan IDs de texto no vacíos tras eliminar los espacios exteriores, sellos UTC ISO 8601 calendáricamente válidos e importes finitos. Los importes de pedidos y pagos deben ser no negativos. Los de devoluciones y las tasas deben ser estrictamente positivos. Una devolución anterior a la creación del pedido tiene una fecha inválida. Un país informado que carezca de formato alfa-2 se exporta como `UNKNOWN` y se informa como incidencia.

Para un pedido identificable, un `updated_at` ilegible o anterior a `created_at` deja la versión vigente sin resolver. Se rechaza el ID una vez con `invalid_timestamp`, aunque exista otra versión con fechas válidas. Si la precedencia puede resolverse, se valida el `created_at` de la versión vigente. Un `created_at` inválido genera `invalid_timestamp`. El estado vigente debe ser `confirmed` o `cancelled`. Un estado desconocido en la versión vigente genera un rechazo `invalid_record` para el pedido entero. Una versión sustituida con un estado desconocido carece de efecto sobre la validez de la versión vigente.

Un pago solo puede tener estado `captured` o `failed`. Si tiene un estado desconocido, se aísla y se registra `invalid_record` como incidencia de calidad del pago. Ese intento queda fuera del conteo de capturas y de su suma. Otra captura utilizable puede acreditar la venta. Si el pedido es válido en los demás campos y carece de otra captura, se documenta también la exclusión comercial del pedido por falta de captura.

Las copias exactas se determinan comparando los campos del contrato y dejando fuera su ubicación. Para las contradicciones se aplican estas reglas.

- Si dos contenidos del mismo pedido empatan en el mayor `updated_at`, se rechaza el ID una vez con `conflicting_records`. Las devoluciones se tratan como de pedido presente pero no elegible. El empate deja la versión sin resolver y se descartan las versiones anteriores para el cálculo.
- Si un `payment_id` es contradictorio, se aísla ese pago e informa del conflicto. Otra captura utilizable puede acreditar la venta.
- Si un `refund_id` es contradictorio, se rechaza el ID una vez y su contribución es cero.
- Si hay fichas contradictorias del mismo cliente en su última carpeta, se preservan sus ventas, se asigna `UNKNOWN` y se informa del conflicto.
- Las tasas contradictorias para una moneda dejan esa tasa inutilizable. Se informa del conflicto y se aplica el tratamiento de tasa ausente a los movimientos afectados.

## 4. Controles de calidad y registro de incidencias

En cada control, `passed` vale `true` si y solo si `failed_records = 0`. La población vacía da `true` y cero. Los controles se publican en el orden de esta tabla. La validez a efectos de un control depende de los campos que necesita ese control.

| Control | Población y regla exacta | Unidad y muestra esperada |
| --- | --- | --- |
| `net_amount_consistency` | Todas las filas que se exportan en `daily_customer_metrics.csv`. Comparar exactamente los importes a céntimos de la fila. Falla si `net_amount != gross_amount - refunded_amount`. | Una fila incorrecta. **0**, `true`. |
| `refunds_within_order_amount` | Devoluciones deduplicadas con ID y enlace resolubles, importe positivo y finito, fecha válida igual o posterior a la creación y moneda coincidente. El pedido debe tener una versión vigente resoluble, fecha de creación válida y total original válido. Sumar los importes originales por pedido antes de aplicar el límite y el filtro de elegibilidad de venta. La comparación puede realizarse aunque falte la tasa o el pedido esté cancelado. | Un `order_id` cuyo acumulado de origen supera el total vigente. **1**, `false`, `K-10148`. Incluye los 50 USD de `R-1009`. |
| `unique_customer_day` | Todas las filas que se exportan. Agrupar por `metric_date,customer_id` y detectar cardinalidad mayor que uno, con independencia del país. | Una clave duplicada, una vez aunque aparezca más de dos veces. **0**, `true`. |
| `refund_order_integrity` | Devoluciones de origen agrupadas por `refund_id` válido con un único `order_id` válido para ese ID, antes de rechazar por importe, fecha, moneda o estado comercial. Comprobar si el ID del pedido aparece en las entradas, aunque el pedido presente sea inutilizable. Un conflicto que impida identificar la relación se informa como conflicto. | Un `refund_id` sin pedido en el origen. **1**, `false`, `R-1003`. |
| `payment_amount_consistency` | Pedidos con versión vigente resoluble, estado `confirmed`, fechas e importe original válidos y al menos un pago capturado utilizable tras deduplicar y validar los pagos. Sumar exclusivamente esas capturas en moneda original y comparar exactamente con el total vigente. El control es independiente de las devoluciones, la ficha y la tasa. | Un `order_id` con suma capturada distinta. **1**, `false`, `K-10151` (64.00 frente a 58.50 EUR). |

### Clasificación y registro de incidencias

`rejected.csv` recoge pedidos y devoluciones inutilizables por incidencias de datos o de asociación. Las exclusiones comerciales se documentan aparte porque el registro es utilizable y su exclusión aplica la definición de venta. Una devolución de un pedido excluido carece de una venta válida a la que atribuirse y se registra como rechazo.

| Categoría | Registro y criterio |
| --- | --- |
| **Rechazo** | Un pedido o devolución inutilizable genera una única fila en `rejected.csv` con `source=orders` o `source=refunds` y su ID de origen. Cuando falta un ID, se usa una referencia estable `fecha/fichero#posición` (línea de inicio del registro CSV o posición JSON, ambas desde 1). Se toma el primer motivo aplicable según el siguiente orden de precedencia. Primero, identificación o estructura del registro. Después, conflicto de identidad o versión, datos obligatorios inválidos, relación ausente o pedido no elegible, moneda incompatible, tasa ausente y exceso acumulado. Los códigos de la muestra son `order_not_found`, `order_cancelled` y `refund_exceeds_order`. Los demás códigos son `invalid_id`, `invalid_customer_id`, `invalid_timestamp`, `invalid_amount`, `invalid_record`, `conflicting_records`, `order_not_eligible`, `currency_mismatch` y `missing_fx_rate`. |
| **Exclusión normal** | Un pedido vigente utilizable que está cancelado o carece de captura queda fuera de ventas. Se registra como `business_exclusion`, con motivo `order_cancelled` o `no_captured_payment`. Su devolución se registra como rechazo por asociación inutilizable, con `order_cancelled` para el cancelado y `order_not_eligible` en los demás casos. Cada motivo se explica de forma estable. |
| **Incidencia de procesamiento o calidad** | Las copias y versiones sustituidas se registran como `processing`, con `exact_duplicate` o `superseded_version`. Las fichas ausentes y defectos de pagos, fichas o tasas que puedan aislarse se registran como `quality_warning`. Los controles identifican sus fallos, incluida la diferencia de capturas, aunque el registro siga siendo utilizable. |

La lista `incidents` acompaña a `checks` y registra exclusiones, copias, versiones e incidencias mediante `category,source,record_id,reason,occurrences`. `occurrences` cuenta ocurrencias adicionales o afectadas por esa combinación. Las filas de rechazo se publican solo en `rejected.csv`, con un único motivo principal. Cada control incluye `failed_record_ids` con las unidades fallidas, ordenadas por identificador o clave de fila. Ambas listas se publican vacías cuando corresponda. Se ordenan las incidencias por `category,source,record_id,reason`.

Para una devolución de moneda coincidente sobre un pedido comercialmente elegible, si la tasa ausente es la única causa de que la compra sea inutilizable, ambos movimientos llevan `missing_fx_rate`. Para un pedido cancelado, la devolución mantiene el motivo de asociación `order_cancelled`. Los avisos incluyen `conflicting_records` para conflictos aislados de pagos, fichas o tasas, `customer_not_found` para una ficha ausente y `source_missing` para un CSV diario de clientes ausente.

## Aclaraciones

### Decisiones aprobadas por el responsable del pipeline

| ID | Ambigüedad y alternativas consideradas | Decisión y justificación |
| --- | --- | --- |
| A-01 | Día de compra según UTC, hora de Madrid, cobro o carpeta; comenzar con el primer fichero de devoluciones o abarcar toda la entrada. | `created_at` en Madrid y todo el histórico. Continúa el corte de `daily_sales` y conserva las compras anteriores. `K-10143` cae el 05/09 y `K-10151` conserva su día de compra pese al reenvío. |
| A-02 | Imputar un reembolso al evento, a la compra o al día de recepción. | `refunded_at` en Madrid. Representa actividad diaria sin reimputar el reembolso a la venta. `K-10068` aporta devolución en los días 4 y 6. |
| A-03 | Emitir solo días de compra, todos los días del calendario o solo los días con actividad; limitar el neto a cero o permitir negativos. | Emitir la unión de días de compra y devolución válidas. Permitir neto negativo para reflejar toda la actividad. Ejemplo `C020` el día 7. |
| A-04 | Última compra global, solo compras del propio día o última compra válida hasta el corte. | Usar el máximo hasta el cierre local de la fila, con vacío cuando proceda. El día 4, `C020` conserva el 01/09 frente al 06/09 que daría el máximo de todo el lote. |
| A-05 | Contar confirmados, capturas o pedidos con captura; usar el total vigente o el cobro como bruto. | Usar la definición de venta heredada y el importe vigente. Mantiene un conteo por pedido y permite investigar el desfase de `K-10151` mediante el control. |
| A-06 | Colapsar solo filas idénticas, contar por IDs y versiones, o agrupar todas las devoluciones del pedido. | Aplicar los IDs y precedencias de RF-02. Distingue una copia como `R-1006` de los eventos distintos de `K-10068`. La ficha de `C005` del día 5 da una sola relación de cliente. |
| A-07 | Resolver empates contradictorios por orden de lectura, aplicar una precedencia de negocio adicional o aislar el grupo en conflicto. | Aplicar la resolución de conflictos de la sección 3 a pedidos, pagos, devoluciones, fichas y tasas. Aislar el registro o dato contradictorio preserva las relaciones y ventas que siguen siendo válidas y evita que el orden de lectura determine las cifras. |
| A-08 | Excluir ventas con país o ficha ausente, agruparlas bajo un ID común o conservar su identificación. | `UNKNOWN` conserva el ID y el importe. Una ficha ausente genera aviso. El pedido sin ID válido se rechaza para mantener la atribución. Caso real `C032`. |
| A-09 | Imputar una devolución huérfana a una cuenta provisional o rechazarla; mantener o excluir el reembolso de un cancelado. | Rechazar la huérfana y excluir las devoluciones de pedidos no elegibles. La cancelación excluye también la venta para medir ventas válidas. Los nuevos datos pueden resolver un rechazo al reconstruir. Casos `R-1003` y `R-1005`. |
| A-10 | Mantener un exceso con aviso, limitarlo al saldo, rechazar todas las devoluciones del pedido o rechazar el evento que rebasa el límite. | Rechazar íntegro el evento infractor tras ordenar por fecha e ID. Preserva el movimiento de origen y los anteriores válidos. `R-1004` se admite por 60 USD y `R-1009` se rechaza por 50 USD. El control de origen mantiene visible el exceso. |
| A-11 | Ante moneda incoherente, usar la del pedido, usar la del reembolso o rechazar; redondear por movimiento o al agregar. | Rechazar la devolución discrepante y los movimientos sin tasa. Convertir con la referencia y redondear por movimiento con `Decimal` y `ROUND_HALF_UP`; se concilian los céntimos exportados. Para `C022` el 04/09 da 325.17 EUR, frente a 325.16 EUR al redondear al final. |
| A-12 | Registrar todos los descartes como rechazos o distinguir errores, exclusiones e incidencias de proceso. | Mantener las categorías, motivos normalizados, `incidents` y `failed_record_ids` definidos en la sección 4. Separar las exclusiones por cancelación o falta de captura permite que `rejected.csv` identifique registros inutilizables por incidencias, como la devolución `R-1005`. |
| A-13 | Tratar todas las ausencias como fuentes vacías, fallar ante cualquier defecto o distinguir según la fuente y el registro. | Aplicar la disponibilidad de la sección 2 y la validación de la sección 3. Una ausencia estructural impide conciliar; los defectos aislables permiten completar con incidencias. Las fechas de actualización inválidas impiden resolver versiones y los estados desconocidos carecen de valor como evidencia de venta o captura. |
| A-14 | Retirar las salidas heredadas, mantener sus cifras actuales o alinear sus ventas al contrato. | Mantener los tres artefactos, corregir `daily_sales` y calcular `top_customers` con el bruto en EUR de las mismas ventas válidas, hasta diez clientes y desempate por ID. Comparar un único valor monetario hace coherente el ranking. |
| A-15 | Comparar todos los artefactos por bytes o comprobar la base de datos por su esquema y sus datos. | Exigir igualdad byte a byte de CSV y JSON e igualdad lógica de las tablas de negocio de `warehouse.db`. La comprobación de SQLite preserva el contrato de datos con independencia de su almacenamiento físico. |

## 5. Escenarios de aceptación

### Casos reales de la primera entrega y del histórico previo

Cada caso se comprueba ejecutando la CLI sobre las siete carpetas recibidas y la [referencia FX](../../../data/reference/fx_rates.csv), salvo que se indique otra condición. En las referencias, `DD/fichero:línea` se resuelve como `data/inbox/2026-09-DD/fichero`, desde la raíz del repositorio. En el JSON la línea apunta al `refund_id` del objeto.

Las tuplas esperadas enumeran, en este orden, `country, orders_count, gross_amount, refunded_amount, net_amount, refunds_count, last_purchase_date`. La fecha e ID en el texto identifican la clave de la fila. Cada tupla debe aparecer exactamente una vez con los importes mostrados.

#### EA-01 · Pedido duplicado

**RF-02, RF-03, RF-08, RF-10.** `K-10156` tiene dos copias por 23.10 EUR y la captura `P-30166`. La clave `2026-09-06,C017` debe ser `(ES,1,23.10,0.00,23.10,0,2026-09-06)`. El ID tiene una copia adicional en `incidents` y cero filas en rechazados. Fuentes `06/orders.csv:26–27` y `06/payments.csv:28`.

#### EA-02 · Varios pagos capturados

**RF-02, RF-03, RF-07, RF-08, RQ-02.** `K-10145` suma 84.00 y 126.00 GBP en capturas. `K-10146` suma 53.80 y 80.70 EUR. Verificar `2026-09-04,C018 = (GB,1,245.70,0.00,245.70,0,2026-09-04)` y `2026-09-06,C006 = (ES,1,134.50,0.00,134.50,0,2026-09-06)`. Ninguno falla `payment_amount_consistency`. Fuentes `04/orders.csv:23`, `04/payments.csv:23–24`, `06/orders.csv:22` y `06/payments.csv:23–24`.

#### EA-03 · Versión vigente y discrepancia de cobro

**RF-02, RF-03, RF-08, RQ-02.** `K-10151` se crea el 04/09 por 64.00 EUR, tiene una captura del mismo importe y se actualiza el 05/09 a 58.50 EUR. Con `K-10076` por 199.82 EUR, verificar `2026-09-04,C010 = (ES,2,258.32,0.00,258.32,0,2026-09-04)`. `K-10151` no genera otro pedido el día 5 ni aparece en rechazados. El único pedido fallido del control de pagos es `K-10151`, con diferencia de 5.50 EUR. Fuentes `04/orders.csv:9,28`, `04/payments.csv:29` y `05/orders.csv:20`.

#### EA-04 · País vacío

**RF-04, RF-08, RF-11.** `C032` tiene ficha con país vacío y la venta `K-10081` de 139.44 EUR. Verificar `2026-09-04,C032 = (UNKNOWN,1,139.44,0.00,139.44,0,2026-09-04)` y cero rechazos para `K-10081`. Fuentes `04/customers.csv:3`, `04/orders.csv:14` y `04/payments.csv:14`.

#### EA-05 · Ficha modificada y cruce sin multiplicación

**RF-02, RF-04, RF-05, RF-08.** `C005` tiene dos fichas idénticas y un cambio de nombre posterior, todas con país ES. El 04/09 compra `K-10088` por 91.98 EUR y recibe `R-1015`, de 18.96 EUR, sobre `K-10008`. Verificar `2026-09-04,C005 = (ES,1,91.98,18.96,73.02,1,2026-09-04)`. Fuentes `01/customers.csv:6`, `02/customers.csv:2`, `05/customers.csv:2`, `04/orders.csv:21`, `01/orders.csv:9` y `04/refunds.json:17`.

#### EA-06 · Devolución reenviada

**RF-01, RF-02, RF-05, RF-08, RF-10.** Dos ficheros contienen `R-1006` por 12.00 EUR para `K-10157`, ambos con `refunded_at=2026-09-05T16:20:00Z`. Verificar `2026-09-05,C028 = (ES,1,39.21,12.00,27.21,1,2026-09-05)`, con `K-10095` como compra del día. El 06/09 carece de fila para `C028` y `R-1006` carece de rechazo. Fuentes `04/orders.csv:29`, `05/orders.csv:8`, `05/refunds.json:31` y `06/refunds.json:10`.

#### EA-07 · Dos devoluciones parciales del mismo pedido

**RF-05, RF-06, RF-08, RF-09.** `K-10068`, 89.90 EUR, recibe `R-1001` por 20.00 EUR el 04/09 y `R-1007` por 15.50 EUR el 06/09. Ambas se aceptan. Comprobar estas tres filas de `C011`.

| Fecha | Tupla esperada |
| --- | --- |
| 2026-09-03 | `(ES,2,256.61,0.00,256.61,0,2026-09-03)` |
| 2026-09-04 | `(ES,1,49.04,20.00,29.04,1,2026-09-04)` |
| 2026-09-06 | `(ES,2,164.64,15.50,149.14,1,2026-09-06)` |

Fuentes `03/orders.csv:3,24`, `04/orders.csv:10`, `06/orders.csv:5,13`, `04/refunds.json:3` y `06/refunds.json:3`.

#### EA-08 · Devolución huérfana

**RF-05, RF-10, RQ-02, RQ-05.** `R-1003`, 25.00 EUR el 05/09, apunta a `K-19999`, ausente en todo el origen. Verificar que sus 25.00 EUR aportan cero a la métrica, que se publica un único rechazo `refunds,R-1003,order_not_found` y que `refund_order_integrity` devuelve `false,1` con `R-1003` como unidad fallida. La ejecución finaliza con código 0. Fuente `05/refunds.json:10` y ficheros `orders.csv` de las siete carpetas.

#### EA-09 · Exceso acumulado

**RF-05, RF-06, RF-07, RF-10, RQ-02.** El pedido `K-10148` tiene un total de 100.00 USD. Se acepta `R-1004` (60.00 USD, 55.20 EUR) y se rechaza íntegra `R-1009` (50.00 USD). `refunds_within_order_amount` debe devolver `false,1` por los 110.00 USD de origen. Verificar `2026-09-05,C022 = (US,2,85.59,55.20,30.39,1,2026-09-05)` y `2026-09-07,C022 = (US,1,56.19,0.00,56.19,0,2026-09-07)`. Existe una fila `refunds,R-1009,refund_exceeds_order`. Fuentes `04/orders.csv:25`, `05/refunds.json:17`, `07/refunds.json:3`, `05/orders.csv:6,15` y `07/orders.csv:8`.

#### EA-10 · Cancelación después de capturar y pedido sin cobro

**RF-02, RF-03, RF-05, RF-10.** `K-10149` se cobra por 75.00 EUR el día 4, se cancela el día 5 y genera `R-1005` por 75.00 EUR ese mismo día. Verificar `2026-09-04,C014 = (ES,2,244.19,0.00,244.19,0,2026-09-04)`, procedente de los otros dos pedidos, y cero filas de `C014` el día 5. El pedido figura como exclusión y la devolución como `refunds,R-1005,order_cancelled`. `K-10062` tiene dos fallos por 99.00 EUR y aporta cero ventas. Verificar `2026-09-02,C024 = (ES,1,197.51,0.00,197.51,0,2026-09-02)` y la exclusión `no_captured_payment` para `K-10062`. Ambos pedidos tienen cero filas en `rejected.csv`. Fuentes `04/orders.csv:15,20,26`, `04/payments.csv:27`, `05/orders.csv:21`, `05/refunds.json:24`, `02/orders.csv:4,22` y `02/payments.csv:22–23`.

#### EA-11 · Medianoche de Madrid y día de solo devolución

**RF-05, RF-08, RF-09.** `R-1008` devuelve 20.00 EUR de `K-10152` y su instante `2026-09-06T22:40:00Z` es el 07/09 a las 00:40 en Madrid. Verificar `2026-09-07,C020 = (ES,0,0.00,20.00,-20.00,1,2026-09-06)` y `2026-09-06,C020 = (ES,1,64.02,0.00,64.02,0,2026-09-06)`. Además, `K-10143` (188.26 EUR) cae el 05/09 en Madrid y, junto a `K-10099` (75.49 EUR), produce `2026-09-05,C002 = (ES,2,263.75,0.00,263.75,0,2026-09-05)`. Fuentes `06/refunds.json:17`, `05/orders.csv:22`, `06/orders.csv:7`, `04/orders.csv:22` y `05/orders.csv:12`.

#### EA-12 · Dos devoluciones de pedidos distintos en un día

**RF-02, RF-05, RF-08, RQ-03.** El 05/09, `C013` compra `K-10091` por 112.60 EUR y recibe `R-1002` y `R-1020` por 30.00 y 41.83 EUR. Verificar `2026-09-05,C013 = (ES,1,112.60,71.83,40.77,2,2026-09-05)`. Fuentes `05/orders.csv:4`, `04/orders.csv:24`, `01/orders.csv:12` y `05/refunds.json:3,45`.

#### EA-13 · Conversión a céntimos y devolución íntegra

**RF-05, RF-06, RF-07, RF-08.** Los pedidos de `C022` del día 4 son 179.88, 73.56 y 100.00 USD, que convierten a 165.49, 67.68 y 92.00 EUR. Verificar `2026-09-04,C022 = (US,3,325.17,0.00,325.17,0,2026-09-04)`. `R-1017` devuelve 33.62 GBP de `K-10060`. Verificar `2026-09-04,C021 = (GB,1,203.83,39.34,164.49,1,2026-09-04)`, con `K-10075` como compra de ese día. `R-1011` devuelve los 36.40 GBP completos de `K-10153`; verificar `2026-09-07,C025 = (GB,0,0.00,42.59,-42.59,1,2026-09-06)`. Fuentes `04/orders.csv:3,8,12,25`, `02/orders.csv:21`, `04/refunds.json:31`, `06/orders.csv:23`, `07/refunds.json:17` y `data/reference/fx_rates.csv:1–4`.

#### EA-14 · Última compra al cierre de un día anterior

**RF-01, RF-08, RF-09.** `R-1014` devuelve 21.83 EUR de `K-10001`, comprado el 01/09 por 72.77 EUR. El 04/09, `C020` solo tiene el reembolso; sus compras del 05/09 y 06/09 ya están en el lote. Verificar `2026-09-04,C020 = (ES,0,0.00,21.83,-21.83,1,2026-09-01)`. Fuentes `01/orders.csv:2`, `04/refunds.json:10`, `05/orders.csv:22` y `06/orders.csv:7`.

#### EA-15 · Repetibilidad e integridad de la entrada

**RQ-04, RQ-05, RT-01, RT-02.** Con las siete carpetas de [inbox](../../../data/inbox/) y la [referencia FX](../../../data/reference/fx_rates.csv) idénticas, ejecutar la CLI dos veces en rutas temporales distintas. Ambas ejecuciones devuelven 0 y producen los seis artefactos de la sección 2. Comparar byte a byte cada par de CSV y de JSON. En `warehouse.db`, comprobar que coinciden las tablas de negocio, las definiciones de su esquema y sus filas con sus multiplicidades, con independencia del orden físico. Comprobar la igualdad de los hashes de entrada antes y después y el orden de los CSV y JSON según RQ-04.

#### EA-16 · Compatibilidad y contrato de ventas

**RF-07, RF-11, RF-12, RQ-03, RT-01.** Con el histórico completo, verificar las cabeceras heredadas, la presencia de `warehouse.db` y sus tablas de negocio. `daily_sales.csv` tiene **35 filas**, claves día–país únicas, **156 ventas**, bruto **18490.74 EUR** y, entre sus filas, `2026-09-04,UNKNOWN,2,172.77` por `K-10074` y `K-10081`. `top_customers.csv` tiene **10 filas**, en orden de bruto acumulado en EUR, y comienza por `C005,11,1540.18`, con un conteo por ID de pedido. Fuentes `04/orders.csv:7,14,21`, `04/customers.csv:3`, todas las carpetas para el acumulado y el [contrato heredado](../../data-contracts/daily_sales.md).

#### EA-17 · Conciliación de siete días y controles

**RF-01–RF-11, RQ-02, RQ-03, RQ-05, RT-03.** Leer las siete carpetas y la [referencia FX](../../../data/reference/fx_rates.csv). El diagnóstico independiente parte de **163 filas de pedido**, **34 fichas**, **168 pagos** y **32 filas de devolución**. Las tres copias de pedido y las dos versiones sustituidas dejan **158 pedidos vigentes**. Se excluyen comercialmente `K-10149` y `K-10062`. Se elimina una copia de devolución y de las **31 devoluciones distintas** quedan **28 válidas**. Verificar código 0 y estos totales de salida.

| Fecha local | Filas cliente–día | Pedidos válidos | Bruto EUR | Devuelto EUR | Neto EUR | Devoluciones válidas |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2026-09-01 | 17 | 22 | 2481.55 | 0.00 | 2481.55 | 0 |
| 2026-09-02 | 14 | 22 | 2760.80 | 0.00 | 2760.80 | 0 |
| 2026-09-03 | 16 | 22 | 2555.93 | 0.00 | 2555.93 | 0 |
| 2026-09-04 | 22 | 27 | 3354.34 | 249.32 | 3105.02 | 6 |
| 2026-09-05 | 17 | 20 | 2444.62 | 416.28 | 2028.34 | 8 |
| 2026-09-06 | 20 | 24 | 2642.32 | 273.17 | 2369.15 | 6 |
| 2026-09-07 | 20 | 19 | 2251.18 | 325.42 | 1925.76 | 8 |
| **Total** | **126** | **156** | **18490.74** | **1264.19** | **17226.55** | **28** |

`rejected.csv` tiene **3 filas de devolución y 0 de pedido**. Debe contener exactamente `R-1003` (`order_not_found`), `R-1005` (`order_cancelled`) y `R-1009` (`refund_exceeds_order`). En importes de origen rechazados son **100.00 EUR** y **50.00 USD**, equivalentes a **146.00 EUR** con la referencia. Su contribución al total devuelto es cero. Los cinco controles, en el orden de la sección 4, dan `(true,0), (false,1), (true,0), (false,1), (false,1)`. Verificar que la suma de las filas coincide con la última línea de la tabla. Las listas `failed_record_ids` de los tres controles fallidos contienen, respectivamente, `K-10148`, `R-1003` y `K-10151`. En los otros dos controles la lista es vacía.

### Escenarios sintéticos adicionales

Estos casos son entradas hipotéticas, separadas de `data/inbox/`. Sirven para verificar reglas con cero ejemplos en las entregas recibidas o validar otros valores y fechas.

| ID y requisitos | Condiciones de partida | Resultado y criterio de aceptación |
| --- | --- | --- |
| **EA-S01** · RF-02, RF-04, RF-07, RF-10, RQ-04, RT-03 | Variantes aisladas de una venta capturada de 10.00 EUR el 01/10/2026. Dos últimas versiones de `S-O` por 10.00 y 11.00 EUR con igual `updated_at`. Dos filas de la única captura `S-P` por 10.00 y 11.00 EUR. Dos filas del mismo `S-R` por 2.00 y 3.00 EUR. Dos países ES y PT de `S-C` en la misma carpeta más reciente. Dos tasas EUR, 1.00 y 1.01. | Pedido en conflicto: cero compras y un rechazo `conflicting_records` para `S-O`. Pago en conflicto: cero compras y un aviso `conflicting_records` para `S-P`. Devolución en conflicto: una compra por 10.00 EUR, cero devoluciones y un rechazo `conflicting_records` para `S-R`. Ficha en conflicto: una compra por 10.00 EUR, país `UNKNOWN` y un aviso `conflicting_records` para `S-C`. Tasa en conflicto: cero compras, un aviso `conflicting_records` para EUR y un rechazo `missing_fx_rate` para `S-O`. Invertir el orden de las filas de cada variante y verificar los mismos resultados. |
| **EA-S02** · RF-03–RF-07, RF-10, RQ-01, RQ-05, RT-03 | El 01/10/2026 hay tres pedidos capturados: `S-O1`, 10.00 EUR, ID `S-C1` sin ficha; `S-O2`, 5.00 EUR sin ID de cliente; y `S-O3`, 8.00 CHF con ficha ES. La referencia solo tiene EUR y GBP. `S-R1` intenta devolver 2.00 GBP de `S-O1`. | Única fila de métrica `2026-10-01,S-C1 = (UNKNOWN,1,10.00,0.00,10.00,0,2026-10-01)`. Aviso de ficha ausente, un rechazo por cada registro `S-O2`, `S-O3` y `S-R1`, con motivos A-12 `invalid_customer_id`, `missing_fx_rate` y `currency_mismatch`. Código 0. |
| **EA-S03** · RF-01, RF-05, RF-06, RQ-02, RT-03 | `S-O1`, de 10.00 EUR, se compra el 01/10/2026. Dos devoluciones del 02/10 con idéntico instante, `S-R-A` de 8.00 EUR y `S-R-B` de 3.00 EUR, se entregan en orden inverso de ID. `S-R-C` devuelve 2.00 EUR el 03/10. Otra devolución `S-R-D` por 4.00 EUR del 03/10 apunta a `S-O2`, ausente en la primera ejecución. En una segunda reconstrucción se recibe la venta capturada `S-O2` por 4.00 EUR, creada el 01/10. | En la primera ejecución se aceptan `S-R-A` y `S-R-C`, devuelto total 10.00 EUR, y se rechazan `S-R-B` y `S-R-D`. Los controles de acumulado e integridad fallan una unidad cada uno. En la segunda se acepta además `S-R-D`, total 14.00 EUR, con un único rechazo `S-R-B`. Integridad pasa con 0 y acumulado falla con 1, por `S-O1`. |
| **EA-S04** · RF-01, RQ-01, RQ-05, RT-01–RT-03 | Una carpeta de prueba del 01/10/2026 contiene un pedido confirmado y capturado por 10.00 EUR de `S-C`, con referencia FX válida, sin `customers.csv` ni `refunds.json`. En una variante, usar los tres CSV diarios con solo la cabecera. En variantes separadas de la primera entrada, quitar `orders.csv`, `payments.csv` o `fx_rates.csv`, o añadir un `refunds.json` que contenga un objeto en lugar de una lista. | La primera ejecución devuelve 0 y produce un aviso `source_missing` para clientes, una compra de 10.00 EUR y cero devoluciones. Los CSV vacíos con cabecera dan código 0, cero filas de métrica y cero rechazos. Cada variante estructuralmente inválida devuelve código distinto de 0 y un diagnóstico que identifica el fichero. Los hashes de entrada se conservan en todas las variantes. |
| **EA-S05** · RF-02, RF-03, RF-10, RQ-01, RQ-02, RQ-05 | Variantes aisladas de un pedido `S-O` de 10.00 EUR creado a las 10:00Z del 01/10/2026 con versión confirmada y captura válida de 10.00 EUR. En una variante, añadir otra versión con `updated_at=09:00Z` del mismo día. En otra, añadir una versión posterior con estado `pending`. En la tercera, añadir un pago `S-P` de 7.00 EUR con estado `pending` y repetir esta variante retirando la captura válida. | Primera variante: cero compras y un rechazo `invalid_timestamp`. Segunda: cero compras y un rechazo `invalid_record`. Tercera con captura válida: una compra de 10.00 EUR, aviso `invalid_record` para `S-P` y `payment_amount_consistency` con `true,0`. Al retirar la captura válida: cero compras, el mismo aviso y una exclusión `no_captured_payment` para `S-O`. Todas las ejecuciones devuelven 0. |

## 6. Trazabilidad y criterios de finalización

| Requisitos | Escenarios principales |
| --- | --- |
| RF-01 | EA-06, EA-14, EA-17, EA-S03, EA-S04 |
| RF-02, RF-03 | EA-01, EA-02, EA-03, EA-05, EA-06, EA-10, EA-S01, EA-S05 |
| RF-04 | EA-04, EA-05, EA-S01, EA-S02 |
| RF-05, RF-06, RF-07 | EA-02, EA-07, EA-08, EA-09, EA-10, EA-13, EA-S02, EA-S03 |
| RF-08, RF-09 | EA-07, EA-11, EA-12, EA-14, EA-17 |
| RF-10 | EA-01, EA-06, EA-08, EA-09, EA-10, EA-17, EA-S01, EA-S02, EA-S05 |
| RF-11, RF-12 | EA-04, EA-16, EA-17 |
| RQ-01, RQ-05 | EA-08, EA-15, EA-17, EA-S02, EA-S04, EA-S05 |
| RQ-02, RQ-03 | EA-03, EA-09, EA-12, EA-16, EA-17, EA-S03, EA-S05 |
| RQ-04, RT-01, RT-02 | EA-15, EA-16, EA-S01, EA-S04 |
| RT-03 | EA-17, EA-S01–EA-S05 |

La especificación incorpora las decisiones aprobadas y queda para revisión final del responsable antes de preparar el plan. La implementación se acepta cuando cumple el contrato de la CLI y de las salidas, verifica las conciliaciones y los escenarios, identifica los registros afectados por incidencias y supera las pruebas y la tarea de aceptación de la fase 4. En la muestra, la ejecución exitosa informa de tres controles con incidencias de origen.

### Evidencia de la verificación previa

`git ls-tree -r --name-only HEAD data/inbox/2026-09-04` devuelve `customers.csv`, `orders.csv`, `payments.csv` y `refunds.json` bajo esa carpeta. Los cuatro nombres y hashes Git coinciden con los ficheros locales y el diff de esa ruta está vacío. El recuento directo confirma **2 fichas, 28 pedidos, 29 pagos y 6 devoluciones**, las mismas cifras del perfilado. Los seis IDs del JSON son `R-1001`, `R-1014`, `R-1015`, `R-1016`, `R-1017` y `R-1018`.

El siguiente bloque es una comprobación independiente y de solo lectura de EA-17 sobre los siete días de la muestra. Lee los ficheros originales y reproduce en PowerShell, desde la raíz, los conteos e importes diarios. Su alcance termina en esas cifras. El tratamiento general de fuentes, registros inválidos, conflictos y salidas se rige por los requisitos de esta especificación.

```powershell
@'
import csv, json
from collections import defaultdict
from datetime import datetime
from decimal import Decimal as D, ROUND_HALF_UP
from pathlib import Path
from zoneinfo import ZoneInfo

def read_csv(path):
    with path.open(encoding="utf-8-sig", newline="") as stream:
        return list(csv.DictReader(stream))

def madrid(timestamp):
    return datetime.fromisoformat(timestamp).astimezone(ZoneInfo("Europe/Madrid")).date().isoformat()

days = sorted(Path("data/inbox").glob("2026-09-0[1-7]"))
orders = [row for day in days for row in read_csv(day / "orders.csv")]
latest = {r["order_id"]: r for r in sorted(orders, key=lambda x: datetime.fromisoformat(x["updated_at"]))}
payments = {r["payment_id"]: r for day in days for r in read_csv(day / "payments.csv")}
captured = {r["order_id"] for r in payments.values() if r["status"] == "captured"}
rates = {r["currency"]: D(r["rate_to_eur"]) for r in read_csv(Path("data/reference/fx_rates.csv"))}
sales = {k: r for k, r in latest.items()
         if r["status"] == "confirmed" and k in captured and r["customer_id"] and r["currency"] in rates}

def euros(amount, currency):
    return (D(amount) * rates[currency]).quantize(D("0.01"), rounding=ROUND_HALF_UP)

refunds = {}
for day in days:
    path = day / "refunds.json"
    if path.is_file():
        for refund in json.loads(path.read_text(encoding="utf-8"), parse_float=D):
            refunds[refund["refund_id"]] = refund

rows = defaultdict(lambda: [0, D("0.00"), D("0.00"), 0])
for sale in sales.values():
    row = rows[madrid(sale["created_at"]), sale["customer_id"]]
    row[0] += 1
    row[1] += euros(sale["total_amount"], sale["currency"])

accepted_amount = defaultdict(D)
excluded = []
for refund in sorted(refunds.values(), key=lambda r: (datetime.fromisoformat(r["refunded_at"]), r["refund_id"])):
    order_id = refund["order_id"]
    sale = sales.get(order_id)
    if sale is None or refund["currency"] != sale["currency"]:
        excluded.append(refund["refund_id"])
        continue
    candidate = accepted_amount[order_id] + D(refund["amount"])
    if candidate > D(sale["total_amount"]):
        excluded.append(refund["refund_id"])
        continue
    accepted_amount[order_id] = candidate
    row = rows[madrid(refund["refunded_at"]), sale["customer_id"]]
    row[2] += euros(refund["amount"], refund["currency"])
    row[3] += 1

def sums(group):
    orders, gross, refunded, refunds = map(sum, zip(*group))
    return len(group), orders, gross, refunded, gross - refunded, refunds

for date in sorted({date for date, _ in rows}):
    print(date, *sums([v for (d, _), v in rows.items() if d == date]))
print("TOTAL", *sums(list(rows.values())))
print("Devoluciones excluidas", sorted(excluded))
'@ | & .\.venv\Scripts\python.exe -B -
```
