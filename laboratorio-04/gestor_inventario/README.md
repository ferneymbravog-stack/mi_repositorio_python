# Gestor de inventario persistente

Aplicación de consola en Python que registra, busca, actualiza y elimina productos, y conserva el inventario entre ejecuciones mediante JSON. También exporta un reporte CSV.

## Ejecución

```
cd gestor_inventario
python main.py
```

## Módulos

| Archivo | Responsabilidad |
|---|---|
| `producto.py` | Representa y valida un producto; lo convierte a y desde diccionario |
| `inventario.py` | Administra la colección de productos |
| `almacenamiento.py` | Lee y escribe `datos/productos.json` |
| `reportes.py` | Exporta `reportes/inventario.csv` |
| `main.py` | Menú, lectura de entradas y mensajes |

## Estado

Todas las funcionalidades del menú están implementadas. Si `productos.json` está dañado, la aplicación informa el error, no lo sobrescribe y bloquea las operaciones de modificación.

## Pruebas realizadas

- Primera ejecución sin JSON: inventario vacío.
- Registro de P001, P002 y P003: 3 productos, 6 unidades, valor 1740000.0, sin existencias: Mouse, 2 categorías.
- Código duplicado, `inf` y texto como precio: rechazados.
- Mouse actualizado a 5 y reinicio: 11 unidades, valor 1965000.0.
- CSV: P002 con valor de inventario 225000.0.

