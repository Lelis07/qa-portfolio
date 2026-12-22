# Casos de prueba — Urban Scooter

## 1. Pruebas web

**Proyecto:** Urban Scooter  
**Tipo de pruebas:** Funcionales, clases de equivalencia y valores límite.  
**Navegadores:** Google Chrome y Opera.  
**Resolución:** 1280 × 720.

### 1.1 Campo: Nombre

| ID | Caso de prueba | Datos de prueba | Resultado esperado | Resultado obtenido | Chrome | Opera |
|---|---|---|---|---|---|---|
| 1 | Aceptar entre 2 y 15 caracteres | Lelis | Aceptar | Aceptado | Aprobado | Aprobado |
| 2 | Rechazar menos de 2 caracteres | L / vacío | Rechazar y mostrar error | Rechazado con mensaje de error | Aprobado | Aprobado |
| 3 | Rechazar más de 15 caracteres | 16 caracteres | Rechazar y mostrar error | Rechazado con mensaje de error | Aprobado | Aprobado |
| 4 | Aceptar letras latinas | Gustavo | Aceptar | Aceptado | Aprobado | Aprobado |
| 5 | Aceptar letras cirílicas | Лелис | Aceptar | Rechazado; muestra error | Reprobado | Reprobado |
| 6 | Permitir espacio antes de las letras | " Lelis" | Aceptar | Aceptado | Aprobado | Aprobado |
| 7 | Permitir espacio entre las letras | "Le lis" | Aceptar | Aceptado | Aprobado | Aprobado |
| 8 | Permitir espacio después de las letras | "Lelis " | Aceptar | Aceptado | Aprobado | Aprobado |
| 9 | Permitir guion | "Le-lis" | Aceptar | Aceptado | Aprobado | Aprobado |
| 10 | Rechazar caracteres especiales | "L€Li$" | Rechazar | Rechazado con mensaje de error | Aprobado | Aprobado |
| 11 | Rechazar números | "Lelis7" | Rechazar | Rechazado con mensaje de error | Aprobado | Aprobado |
| 12 | Validar campo obligatorio | Vacío | Rechazar y mostrar error | Rechazado con mensaje de error | Aprobado | Aprobado |

**Incidencia relacionada:** FP-2 — El campo Nombre no acepta letras cirílicas.

### 1.2 Campo: Apellidos

| ID | Caso de prueba | Datos de prueba | Resultado esperado | Resultado obtenido | Chrome | Opera |
|---|---|---|---|---|---|---|
| 1 | Aceptar entre 2 y 15 caracteres | Lelis | Aceptar | Aceptado | Aprobado | Aprobado |
| 2 | Rechazar menos de 2 caracteres | L / vacío | Rechazar y mostrar error | Rechazado con mensaje de error | Aprobado | Aprobado |
| 3 | Rechazar más de 15 caracteres | 16 caracteres | Rechazar y mostrar error | Aceptado | Reprobado | Reprobado |
| 4 | Aceptar letras latinas | Gustavo | Aceptar | Aceptado | Aprobado | Aprobado |
| 5 | Aceptar letras cirílicas | Лелис | Aceptar | Rechazado; muestra error | Reprobado | Reprobado |
| 6 | Permitir espacio antes de las letras | " Lelis" | Aceptar | Aceptado | Aprobado | Aprobado |
| 7 | Permitir espacio entre las letras | "Le lis" | Aceptar | Aceptado | Aprobado | Aprobado |
| 8 | Permitir espacio después de las letras | "Lelis " | Aceptar | Aceptado | Aprobado | Aprobado |
| 9 | Permitir guion | "Le-lis" | Aceptar | Aceptado | Aprobado | Aprobado |
| 10 | Rechazar caracteres especiales | "L€Li$" | Rechazar | Rechazado con mensaje de error | Aprobado | Aprobado |
| 11 | Rechazar números | "Lelis7" | Rechazar | Rechazado con mensaje de error | Aprobado | Aprobado |
| 12 | Validar campo obligatorio | Vacío | Rechazar y mostrar error | Rechazado con mensaje de error | Aprobado | Aprobado |

**Incidencias relacionadas:**
- FP-3 — El campo Apellidos no acepta letras cirílicas.
- FP-5 — El campo Apellidos acepta 16 caracteres.

### 1.3 Campo: Dirección

| ID | Caso de prueba | Resultado esperado | Resultado real | Chrome | Opera |
|---|---|---|---|---|---|
| 1 | Introducir una dirección de entre 5 y 50 caracteres | La dirección debe aceptarse | Se muestra un error: "Introduzca un número válido" | Reprobado (FP-4) | Reprobado (FP-4) |
| 2 | Introducir menos de 5 caracteres | La dirección debe rechazarse | La dirección se rechaza | Aprobado | Aprobado |
| 3 | Introducir más de 50 caracteres | La dirección debe rechazarse | La dirección se rechaza | Aprobado | Aprobado |
| 4 | Introducir letras latinas | La dirección debe aceptarse | La dirección se acepta | Aprobado | Aprobado |
| 5 | Introducir letras cirílicas | La dirección debe rechazarse | La dirección se acepta | Reprobado (FP-6) | Reprobado (FP-6) |
| 6 | Introducir espacios al principio | La dirección debe aceptarse | La dirección se acepta | Aprobado | Aprobado |
| 7 | Introducir espacios entre palabras | La dirección debe aceptarse | La dirección se acepta | Aprobado | Aprobado |
| 8 | Introducir espacios al final | La dirección debe aceptarse | La dirección se acepta | Aprobado | Aprobado |
| 9 | Introducir un guion | La dirección debe aceptarse | La dirección se acepta | Aprobado | Aprobado |
| 10 | Introducir caracteres especiales | La dirección debe rechazarse | La dirección se rechaza | Aprobado | Aprobado |
| 11 | Introducir números | La dirección debe aceptarse | La dirección se acepta | Aprobado | Aprobado |
| 12 | Introducir un punto | La dirección debe aceptarse | La dirección se acepta | Aprobado | Aprobado |
| 13 | Introducir una coma | La dirección debe aceptarse | La dirección se acepta | Aprobado | Aprobado |
| 14 | Dejar el campo vacío | El campo debe ser obligatorio | El formulario acepta el campo vacío | Reprobado (FP-7) | Reprobado (FP-7) |

### 1.4 Campo: Estación de metro

| ID | Caso de prueba | Resultado esperado | Resultado real | Chrome | Opera |
|---|---|---|---|---|---|
| 1 | Dejar el campo vacío | El campo debe ser obligatorio y mostrar un mensaje de error | El campo se rechaza y muestra un mensaje de error | Aprobado | Aprobado |

### 1.5 Campo: Teléfono

| ID | Caso de prueba | Resultado esperado | Resultado real | Chrome | Opera |
|---|---|---|---|---|---|
| 1 | Introducir un teléfono de 10, 11 o 12 dígitos | El teléfono debe aceptarse | El teléfono se acepta | Aprobado | Aprobado |
| 2 | Introducir menos de 10 dígitos | El teléfono debe rechazarse | El teléfono se rechaza | Aprobado | Aprobado |
| 3 | Introducir más de 12 dígitos | El teléfono debe rechazarse | El teléfono se rechaza | Aprobado | Aprobado |
| 4 | Introducir números | El teléfono debe aceptarse | El teléfono se acepta | Aprobado | Aprobado |
| 5 | Introducir el signo + al principio | El teléfono debe aceptarse | El teléfono se acepta | Aprobado | Aprobado |
| 6 | Introducir el signo + al final | El teléfono debe rechazarse | El teléfono se rechaza | Aprobado | Aprobado |
| 7 | Introducir letras latinas | El teléfono debe rechazarse | El teléfono se rechaza | Aprobado | Aprobado |
| 8 | Introducir un guion | El teléfono debe rechazarse | El teléfono se rechaza | Aprobado | Aprobado |
| 9 | Introducir otros símbolos especiales | El teléfono debe rechazarse | El teléfono se rechaza | Aprobado | Aprobado |
| 10 | Dejar el campo vacío | El campo debe ser obligatorio | El campo se rechaza y muestra un mensaje de error | Aprobado | Aprobado |

---

### Incidencias registradas

- **FP-2:** El campo Nombre rechaza caracteres cirílicos.
- **FP-3:** El campo Apellidos rechaza caracteres cirílicos.
- **FP-4:** El campo Dirección rechaza una dirección válida.
- **FP-5:** El campo Apellidos acepta más de 15 caracteres.
- **FP-6:** El campo Dirección acepta caracteres cirílicos.
- **FP-7:** El campo Dirección permite dejar el campo vacío.

---

## Resumen de resultados

| Campo | Casos | Aprobados | Reprobados |
|---|---:|---:|---:|
| Nombre | 12 | 11 | 1 |
| Apellidos | 12 | 10 | 2 |
| Dirección | 14 | 11 | 3 |
| Estación de metro | 1 | 1 | 0 |
| Teléfono | 10 | 10 | 0 |
| **Total** | **49** | **43** | **6** |
