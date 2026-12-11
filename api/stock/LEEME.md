# API de stock inmovilizado y oportunidades — IBACETA

Datos del informe **Análisis de Stock × Ventas por Tienda** (Equipamiento + Hogar), listos para que los
agentes del equipo de marketing los lean por URL y armen campañas para mover los productos.

- **Dirección base:** `https://rribaceta-ui.github.io/ibaceta-reportes/api/stock/`
- **Formato:** JSON (UTF-8). Solo lectura: se consulta con un `GET`, sin usuario ni clave.
- **Actualización:** una vez por día, de noche. Los datos llegan hasta el cierre del día anterior.
  El campo `generado` de cada archivo dice cuándo se armó. Puede tardar hasta 10 minutos en verse después de publicarse.
- **Fechas:** `AAAA-MM-DD`. **Importes:** pesos argentinos, número sin formato (ej. `1489969.65`).

> Es una dirección pública: cualquiera que tenga el link puede leer los datos, **incluidos costo y valor del
> stock**. Tratalo como información interna y no lo difundas fuera del equipo.

## Archivos

| Archivo | Qué trae |
|---|---|
| `index.json` | Empezá por acá: lista de períodos, definiciones, tiendas y diccionario de campos. |
| `stock_30d.json` | Período: últimos 30 días |
| `stock_60d.json` | Últimos 60 días |
| `stock_90d.json` | Últimos 90 días |
| `stock_ytd.json` | Todo el año |

No hay período a medida: son estos cuatro.

Cada `stock_*.json` tiene las mismas cuatro secciones:

| Sección | Qué es |
|---|---|
| `resumen_por_tienda` | Por tienda: posiciones inmovilizadas y valor inmovilizado. |
| `inmovilizados_por_producto` | **Una fila por producto**, con las tiendas donde está parado y sus totales (es la vista principal del informe). Ordenado por valor, de mayor a menor. |
| `inmovilizados_por_tienda` | **Una fila por producto y tienda**: stock, costo, valor, última venta en esa tienda. |
| `oportunidades` | Productos que se venden en algunas tiendas y no tienen stock en otras. |

## Qué significa cada cosa

- **Inmovilizado:** el producto **ya estaba en stock en la tienda al empezar el período y no se vendió ahí**
  durante el período. Lo que llegó adentro del período no cuenta.
- **Ventas:** se miran las del canal tiendas (salones, web y calle). Quedan afuera Mercado Libre y Mayorista.
- **Oportunidad:** se vendió en al menos una tienda en el período y hay tiendas activas sin stock de ese producto.
- **`codigo`:** clave del ERP `SECTOR*ARTICULO` (ej. `3*16326`). El número solo se repite entre sectores, la clave completa no.
- **`ultima_venta_tienda: null`:** no hay ninguna venta registrada de ese producto en esa tienda.
- **`vendido_sistema_unidades`:** unidades que sí se vendieron del producto **en todas las tiendas** durante el período.
  Si es `0`, el producto no se mueve en ningún lado. Si es mayor que `0`, se vende en otras tiendas y el stock de esta está parado: es el caso típico para redistribuir.

### Campos de `inmovilizados_por_tienda`

`codigo`, `producto`, `sector`, `rubro`, `tienda`, `stock`, `costo_unitario`, `valor_stock`, `precio_lista`,
`ultima_venta_tienda`, `vendido_sistema_unidades`, `vendido_sistema_ultima_venta`.

### Campos de `inmovilizados_por_producto`

`codigo`, `producto`, `sector`, `rubro`, `tiendas_con_stock` (lista), `stock_total`, `valor_total`, `precio_lista`,
`ultima_venta` (la más reciente entre las tiendas), `vendido_sistema_unidades`, `vendido_sistema_ultima_venta`.

### Campos de `oportunidades`

`codigo`, `producto`, `sector`, `rubro`, `unidades_vendidas_periodo`, `tiendas_donde_vende` (lista),
`tiendas_sin_stock` (lista), `n_tiendas_vende`, `n_tiendas_sin_stock`.

`precio_lista` es un dato extra que no está en las tablas del informe: es el precio de lista de venta del ERP.
El diccionario completo, con la descripción de cada campo, está en `index.json` → `diccionario_de_campos`.

## Ejemplos

```bash
# Índice y diccionario
curl -s https://rribaceta-ui.github.io/ibaceta-reportes/api/stock/index.json

# Todo lo inmovilizado en los últimos 90 días
curl -s https://rribaceta-ui.github.io/ibaceta-reportes/api/stock/stock_90d.json
```

```python
import requests

BASE = "https://rribaceta-ui.github.io/ibaceta-reportes/api/stock/"
d = requests.get(BASE + "stock_60d.json", timeout=60).json()

# Productos parados que SÍ se venden en otras tiendas (candidatos a campaña o a redistribuir)
candidatos = [p for p in d["inmovilizados_por_producto"] if p["vendido_sistema_unidades"] > 0]

# Lo inmovilizado en una tienda, de mayor a menor valor
alameda = sorted(
    (x for x in d["inmovilizados_por_tienda"] if x["tienda"] == "ALAMEDA"),
    key=lambda x: -x["valor_stock"],
)

# Productos de un rubro
picadoras = [p for p in d["inmovilizados_por_producto"] if p["rubro"] == "PICADORASDECARNE"]
```

## Para conectarlo a un agente

Cada archivo pesa entre 1 y 1,6 MB. Conviene que el agente baje el archivo, filtre por rubro, tienda o producto,
y trabaje solo con las filas que necesita en lugar de leerlo entero.

Ejemplo de instrucción para el agente:
«Los datos de stock inmovilizado y oportunidades de IBACETA están en
`https://rribaceta-ui.github.io/ibaceta-reportes/api/stock/`. Leé primero `index.json` para ver los períodos y el
significado de los campos. Usá `stock_30d.json`, `stock_60d.json`, `stock_90d.json` o `stock_ytd.json` según el
período, y filtrá por `rubro`, `tienda` o `codigo`. No inventes datos que no estén en el archivo.»
