# Urban Scooter — Pruebas Web y de API

**Idiomas:** [Español](README.md) | [Português](README.pt-BR.md)

Proyecto práctico de QA realizado durante mi formación como Analista de QA en TripleTen.

## 🎯 Objetivo del proyecto

Validar el formulario de pedido de la aplicación web Urban Scooter y comprobar los endpoints de la API de creación y eliminación de repartidores.

## 🧪 Metodología

### Pruebas web
Casos de prueba funcionales, positivos y negativos, para el formulario "About Customer" (primera etapa del pedido).

- **Campos:** nombre, apellido, dirección, estación de metro y teléfono
- **Técnicas:** clases de equivalencia, análisis de valores límite, campos obligatorios, caracteres permitidos y no permitidos
- **Entorno:** Google Chrome 85 o superior y Opera 71 o superior, resolución 1280 × 720

### Pruebas de API

| Operación | Endpoint | Escenarios |
| --- | --- | --- |
| Crear repartidor | `POST /api/v1/courier` | Creación correcta, login existente, sin login, sin password |
| Eliminar repartidor | `DELETE /api/v1/courier/:id` | Existente, dos veces, inexistente, ID vacío, sin ID |

**Códigos HTTP verificados:** 201, 200, 400, 404 y 409

## 📊 Resultado

- **Web:** se identificaron 6 defectos en la validación de los campos Nombre, Apellido y Dirección, documentados en Jira.
- **API:** 9 casos ejecutados, 9 aprobados, 0 fallidos.

## 🛠️ Herramientas utilizadas

Jira · Google Chrome · Opera · GitHub

## 📚 Lo que aprendí

- Diseñar y ejecutar casos de prueba positivos y negativos
- Aplicar clases de equivalencia y análisis de valores límite
- Identificar y documentar defectos en Jira
- Validar una API mediante sus códigos HTTP

## 🚀 Mejoras posibles

- Automatizar los 9 casos de API con Python y Pytest
- Añadir capturas como evidencia de los resultados
- Ampliar la cobertura a las siguientes etapas del pedido y a otros endpoints

## 📁 Cómo ver el proyecto

- [Casos de prueba web](web-testing/test-cases.md)
- [Informes de errores](web-testing/bug-reports.md)
- [Casos de prueba de API](api-testing/test-cases.md)
- [Checklist de API](api-testing/api-checklist.md)
