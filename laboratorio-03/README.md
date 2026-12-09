# Gestor de inventario orientado a objetos (Laboratorio 03)

Aplicación de consola en Python que administra productos mediante Programación Orientada a Objetos, separando la lógica de negocio de la interacción con el usuario.

## Ejecución

```bash
cd gestor_inventario
python main.py
```

## Módulos

| Archivo | Responsabilidad |
|---|---|
| `producto.py` | Clase `Producto` con encapsulamiento, propiedades y validaciones de código, nombre, categoría, precio y cantidad |
| `inventario.py` | Clase `Inventario` que administra la colección independiente de productos, búsquedas, actualizaciones, eliminaciones y resumen |
| `main.py` | Menú interactivo, lectura de entradas por consola y presentación de resultados |

## Pruebas realizadas

Ejecutar desde `gestor_inventario/`:

```bash
python pruebas_obligatorias.py
python pruebas_independencia.py
python pruebas_ampliacion.py
```

- **Obligatorias:** Registro, rechazo de códigos duplicados, vacíos, categoría inválida, precio `<= 0` y cantidad `< 0`; búsqueda, actualización, eliminación y resumen.
- **Independencia:** Verificación de que dos instancias de `Inventario` mantienen colecciones separadas.
- **Ampliación:** Búsqueda por categoría, ordenamiento por nombre, actualización de precio y producto de mayor valor.
