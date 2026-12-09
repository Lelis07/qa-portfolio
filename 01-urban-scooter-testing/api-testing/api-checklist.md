
# API Testing - Checklist

## 1. Creación de repartidores

**Endpoint:** `POST /api/v1/courier`

- [x] Crear un repartidor correctamente.
- [x] Intentar crear un repartidor con un login existente.
- [x] Intentar crear un repartidor sin el parámetro `login`.
- [x] Intentar crear un repartidor sin el parámetro `password`.

## 2. Eliminación de repartidores

**Endpoint:** `DELETE /api/v1/courier/:id`

- [x] Eliminar un repartidor existente.
- [x] Intentar eliminar dos veces el mismo repartidor.
- [x] Intentar eliminar un repartidor inexistente.
- [x] Intentar eliminar un repartidor con el parámetro `id` vacío.
- [x] Intentar eliminar un repartidor sin el parámetro `id`.

## 3. Resultados de ejecución

| Categoría | Casos ejecutados | Aprobados | Fallidos |
|---|---:|---:|---:|
| Creación de repartidores | 4 | 4 | 0 |
| Eliminación de repartidores | 5 | 5 | 0 |
| **Total** | **9** | **9** | **0** |

**Resultado general:** Todos los casos documentados fueron aprobados.
