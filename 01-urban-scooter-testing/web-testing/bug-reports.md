
# Bug Reports — Urban Scooter

Documentación de los defectos identificados durante las pruebas funcionales de la aplicación Urban Scooter.

**Entorno de pruebas:**
- Google Chrome
- Opera
- Resolución: 1280 × 720

---

## FP-2 — El campo Nombre no acepta caracteres cirílicos

**Campo:** Nombre  
**Tipo de prueba:** Validación de caracteres

**Pasos para reproducir:**
1. Acceder a la aplicación Urban Scooter.
2. Hacer clic en "Hacer pedido".
3. Introducir el valor `Лелис` en el campo Nombre.

**Resultado esperado:**

El valor debe ser aceptado sin mostrar ningún mensaje de error.

**Resultado obtenido:**

El valor no es aceptado y aparece el mensaje "Introduzca un nombre válido".

**Estado:** Reprobado

**Jira:** https://lelis07.atlassian.net/jira/browse/FP-2

---

## FP-3 — El campo Apellido no acepta caracteres cirílicos

**Campo:** Apellido  
**Tipo de prueba:** Validación de caracteres

**Pasos para reproducir:**
1. Acceder a la aplicación Urban Scooter.
2. Hacer clic en "Hacer pedido".
3. Introducir el valor `Лелис` en el campo Apellido.

**Resultado esperado:**

El valor debe ser aceptado sin mostrar ningún mensaje de error.

**Resultado obtenido:**

El valor no es aceptado y aparece el mensaje "Introduzca un nombre válido".

**Estado:** Reprobado

**Jira:** https://lelis07.atlassian.net/jira/browse/FP-3

---

## FP-4 — El campo Dirección no acepta el límite máximo de caracteres

**Campo:** Dirección  
**Tipo de prueba:** Análisis de valores límite

**Pasos para reproducir:**
1. Acceder a la aplicación Urban Scooter.
2. Hacer clic en "Hacer pedido".
3. Introducir una dirección de 50 caracteres.

**Resultado esperado:**

El valor debe ser aceptado sin mostrar ningún mensaje de error.

**Resultado obtenido:**

El valor no es aceptado y aparece el mensaje "Introduzca un número válido".

**Estado:** Reprobado

**Jira:** https://lelis07.atlassian.net/jira/browse/FP-4

---

## FP-5 — El campo Apellido acepta más de 15 caracteres

**Campo:** Apellido  
**Tipo de prueba:** Análisis de valores límite

**Pasos para reproducir:**
1. Acceder a la aplicación Urban Scooter.
2. Hacer clic en "Hacer pedido".
3. Introducir un apellido de 16 caracteres.

**Resultado esperado:**

El valor no debe ser aceptado y debe aparecer el mensaje "Introduzca un nombre válido".

**Resultado obtenido:**

El valor es aceptado sin mostrar ningún mensaje de error.

**Estado:** Reprobado

**Jira:** https://lelis07.atlassian.net/jira/browse/FP-5

---

## FP-6 — El campo Dirección acepta caracteres cirílicos

**Campo:** Dirección  
**Tipo de prueba:** Validación de caracteres

**Pasos para reproducir:**
1. Acceder a la aplicación Urban Scooter.
2. Hacer clic en "Hacer pedido".
3. Introducir el valor `Еспанха` en el campo Dirección.

**Resultado esperado:**

El valor no debe ser aceptado y debe aparecer el mensaje "Introduzca un número válido".

**Resultado obtenido:**

El valor es aceptado sin mostrar ningún mensaje de error.

**Estado:** Reprobado

**Jira:** https://lelis07.atlassian.net/jira/browse/FP-6

---

## FP-7 — El campo Dirección no se valida como obligatorio

**Campo:** Dirección  
**Tipo de prueba:** Validación de campo obligatorio

**Pasos para reproducir:**
1. Acceder a la aplicación Urban Scooter.
2. Hacer clic en "Hacer pedido".
3. Dejar el campo Dirección vacío.

**Resultado esperado:**

El valor vacío no debe ser aceptado y debe aparecer el mensaje "Introduzca un nombre válido".

**Resultado obtenido:**

El campo vacío es aceptado sin mostrar ningún mensaje de error.

**Estado:** Reprobado

**Jira:** https://lelis07.atlassian.net/jira/browse/FP-7

---

## Resumen

| ID | Campo | Resultado |
|---|---|---|
| FP-2 | Nombre | Reprobado |
| FP-3 | Apellido | Reprobado |
| FP-4 | Dirección | Reprobado |
| FP-5 | Apellido | Reprobado |
| FP-6 | Dirección | Reprobado |
| FP-7 | Dirección | Reprobado |

**Total de defectos documentados: 6**
