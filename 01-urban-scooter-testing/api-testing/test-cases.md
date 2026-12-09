
# API Testing - Test Cases

## 1. Crear repartidores

**Endpoint:** `POST /api/v1/courier`

| ID | Caso de prueba | Precondición | Datos de prueba | Resultado esperado | Resultado real | Estado |
|---|---|---|---|---|---|---|
| 1 | Crear un repartidor | Ninguna | `{"login":"ninja","password":"1234","firstName":"saske"}` | 201 Created | 201 Created | PASS |
| 2 | Crear un repartidor con un login existente | Ya existe un repartidor con ese login | `{"login":"ninja","password":"1234","firstName":"saske"}` | 409 Conflict | 409 Conflict | PASS |
| 3 | Crear un repartidor sin el parámetro login | Ninguna | `{"password":"1234","firstName":"saske"}` | 400 Bad Request | 400 Bad Request | PASS |
| 4 | Crear un repartidor sin el parámetro password | Ninguna | `{"login":"ninja","firstName":"saske"}` | 400 Bad Request | 400 Bad Request | PASS |

## 2. Eliminar repartidores

**Endpoint:** `DELETE /api/v1/courier/:id`

| ID | Caso de prueba | Precondición | Parámetro ID | Resultado esperado | Resultado real | Estado |
|---|---|---|---|---|---|---|
| 5 | Eliminar un repartidor existente | Existe un repartidor registrado | `1` | 200 OK | 200 OK | PASS |
| 6 | Eliminar dos veces el mismo repartidor | El repartidor ya fue eliminado | `1` | 404 Not Found | 404 Not Found | PASS |
| 7 | Eliminar un repartidor inexistente | Existe un repartidor registrado | `77` | 404 Not Found | 404 Not Found | PASS |
| 8 | Eliminar un repartidor con el parámetro ID vacío | Existe un repartidor registrado | `""` | 404 Not Found | 404 Not Found | PASS |
| 9 | Eliminar un repartidor sin el parámetro ID | Existe un repartidor registrado | No enviado | 404 Not Found | 404 Not Found | PASS |

## 3. Resumen de resultados

- Total de casos de prueba: 9
- Casos de creación: 4
- Casos de eliminación: 5
- Casos aprobados: 9
- Casos fallidos: 0

**Resultado:** Todos los casos de prueba de API documentados fueron aprobados.
